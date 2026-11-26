# 字体改造方案（基于 Alpine Faction 源码分析）

> [!NOTE]
> 本文记录了从源码调研、免编译字体覆盖验证到显存瓶颈排查的完整过程。当前 v1.0 正式版的构建流程请参见 [BUILDING.md](../BUILDING.md)，引擎补丁细节见 [patches/README.md](../patches/README.md)。

**核心结论：Alpine Faction 已经内置了 FreeType，改造高度集中在单个文件，代码量约 200–300 行。**

> [!TIP]
> **里程碑记录（2026-07-29）**：第一步免编译字体覆盖已实测通过——主菜单与 HUD 字幕均成功切换为思源黑体，`AlpineFaction.log` 零 `ERROR`，四个字号（菜单 65/41/34、HUD 17）全部加载成功。

主要分析的源码文件：

- `game_patch/CMakeLists.txt`
- `game_patch/graphics/gr_font.cpp`（核心）
- `game_patch/hud/hud.cpp`
- `game_patch/hud/hud_internal.h`

## 一、有利条件：渲染管线本身无障碍

`CMakeLists.txt` 已经引入并链接了 `vendor/freetype`：

```cmake
target_include_directories(AlpineFaction PRIVATE ... ${CMAKE_SOURCE_DIR}/vendor/freetype/include ...)
target_link_libraries(AlpineFaction ... freetype ...)
```

`gr_font.cpp` 中的 `GrNewFont` 类已经具备一套完整的现代字体管线：

- 使用 `FT_New_Memory_Face` 从内存加载 TTF
- 使用 `FT_Load_Char` + `FT_LOAD_RENDER` 逐字形栅格化
- 通过 `TextureAtlasPacker` 将字形打包进纹理图集，且**尺寸按需自动翻倍**（`try_pack` 失败时以 `2 * atlas_size_` 重试）
- 图集上传为 `FORMAT_8888_ARGB` 位图，绘制时调用 `rf::gr::bitmap_ex` 逐字形贴图

也就是说：**FreeType 可以渲染任意 Unicode 码点，图集能够自动扩容，绘制路径本身不关心字符编码。** 原版 `.vf` 位图字体仅支持 221 个字形的限制，在 TTF 路径上并不存在。

## 二、卡点一：硬编码的 Windows-1252 映射

`GrNewFont` 构造函数中将字符集写死为 Windows-1252：

```cpp
static std::pair<int, int> win_1252_char_ranges[]{
    {0x20, 0x7E}, {0x8C, 0x8C}, {0x95, 0x95}, ... {0xF9, 0xFC},
};
...
std::fill(char_map_, char_map_ + std::size(char_map_), -1);
for (auto& range : win_1252_char_ranges) {
    for (auto c = range.first; c < range.second + 1; ++c) {
        MultiByteToWideChar(1252, 0, &windows_1252_char, 1, &unicode_char, 1);
        ...
        char_map_[char_idx] = unicode_code_points.size() - 1;
    }
}
```

成员 `int char_map_[256]` 仅支持**单字节索引**，绘制时也是逐字节遍历：

```cpp
for (auto ch : text) {                                    // 逐字节遍历
    auto glyph_idx = char_map_[static_cast<unsigned char>(ch)];
```

这也是上游 changelog 中会出现 `Support ・ in TrueType fonts`、`Support © in TrueType fonts` 这类逐字符提交的原因——`win_1252_char_ranges` 表是手工维护的。

**瓶颈不在渲染管线，而在「字节 → 字形」这一层映射。**

## 三、卡点二：普通 HUD 默认不走 TTF

`hud.cpp` 中的字体选择逻辑如下：

```cpp
const char* hud_get_small_font_name(bool big)   { return big ? "regularfont.ttf:14" : "rfpc-small.vf"; }
const char* hud_get_default_font_name(bool big) { return big ? "regularfont.ttf:17" : "rfpc-medium.vf"; }
const char* hud_get_bold_font_name(bool big)    { return big ? "boldfont.ttf:26"    : "rfpc-large.vf"; }
```

**TTF 仅在 Big HUD 模式下启用**（要求分辨率 ≥ 1024×768），普通模式仍然走原版 `.vf` 位图字体；而 `gr_init_font_hook` 遇到 `.vf` 后缀会直接交回原引擎处理：

```cpp
if (string_ends_with(name, ".vf")) {
    return gr_init_font_hook.call_target(name, reserved);
}
```

如果不修改这三处，普通 HUD 模式下将无法显示中文。

## 四、改动清单

| # | 位置 | 改动内容 | 工作量 |
| --- | --- | --- | --- |
| 1 | `gr_font.cpp` 构造函数 | 用 `unordered_map<uint32_t,int>` 替换 `char_map_[256]`；改为从字符集清单文件读取扩展字符 | 中 |
| 2 | `gr_font.cpp` `draw()` / `get_size()` | 逐字节遍历改为 UTF-8 逐码点遍历 | 小 |
| 3 | `gr_font.cpp` `gr_fit_string()` | `text.pop_back()` 会截断多字节字符，改为按码点回退 | 小 |
| 4 | `hud.cpp` 三个 `hud_get_*_font_name` | 让普通 HUD 同样走 TTF | 3 行 |
| 5 | `misc/ui.cpp` | 菜单字体路径（后续日志已证实走 TTF，见第六节） | 已核实 |

字符集无需全量预载。译文实际用到的汉字是确定的（1929 条文本约 1500–2500 个不重复汉字），按需扫描生成字符集清单正好契合 `TextureAtlasPacker` 构造时一次性打包的现有架构，无需重写为动态图集。

早期显存估算：2000 个字形 @ 26 px 粗体约 135 万像素 → 2048×2048 ARGB8888 ≈ 16 MB/字体，三套字体约 30–50 MB（4K 下多字号实例的实测数据见下文第六节）。

## 五、字体文件可通过 packfile 直接覆盖

`GrNewFont` 通过 `rf::File` 加载字体，走引擎的 packfile 虚拟文件系统。因此，**只需在 `client_mods` 的 VPP 中放入同名的 `regularfont.ttf` / `boldfont.ttf`，即可整体替换为中文字体，无需修改代码。**

字体名格式为 `文件名:字号Y:字号X:标志`（`parse_font_name` 按 `:` 拆分），其中标志位 `d` 表示仅包含数字。

## 六、实施路线与实测记录

原定三步路线：

1. **免编译验证字体覆盖**：制作仅含中文 TTF 的 `client_mods` 封包，开启 Big HUD 进入游戏，确认英文界面字形发生变化且 packfile 覆盖链路生效。
2. **改造字符集映射**：本地编译 Alpine Faction，落地改动 1–4，用中文测试串验证渲染。
3. **评估上游合并策略**：改动 1–3 属于通用多语言基础设施，兼容原有拉丁语系，有机会向上游提交；改动 4 会影响所有玩家的 HUD 观感，适合保留在本地补丁中或做成开关。

### 6.1 第一步验证包

`tools/build_font.py` 使用思源黑体/宋体（Noto Sans/Serif CJK SC）生成子集字体并打包为 `rfcn_font.vpp`，放入 `<游戏目录>\client_mods\`：

```text
regularfont.ttf   126 KB   Noto Sans CJK SC        ← 覆盖官方 45 KB 字体
boldfont.ttf      179 KB   Noto Serif CJK SC Bold  ← 覆盖官方 32 KB 字体
```

当时特意为粗体选用衬线体（宋体）作为视觉探针：只要游戏内的粗体标题变为衬线体，即可一眼确认 `boldfont.ttf` 同样被成功覆盖（正式版已换回黑体）。

测试字符集取自 `translation/test_charset.txt`（640 个码点，含拉丁字母、中文标点与测试汉字）。脚本支持 `--full-cjk` 收录 CJK 基本区全部 20992 个汉字，但单个字体体积会膨胀到约 12 MB 且子集化耗时数分钟，因此正式版改为从译文精确扫描字符集。

### 6.2 字号偏小问题与 `scale` 缩放方案

覆盖链路验证通过后，实测发现思源黑体在游戏内显得偏小。测量对比显示，官方字体 `OPTIEdgar-Extended` 是**扁宽体**：

| 17 px 渲染实测 | 大写墨迹高 | `"LOADING"` 宽度 |
| --- | --- | --- |
| 官方 OPTIEdgar-Extended | 14.0 px | 117.8 px |
| 思源黑体（原始） | 13.0 px | 72.2 px（仅为官方 61%） |
| 思源黑体（`scale=1.5`） | 19.0 px | 108.2 px |

字高仅相差 8%，**宽度却窄了 39%**——视觉上显得偏小主要源于占地面积而非字高。

**实现原理**：字号 `:17` 硬编码在 DLL 中，mod 无法直接改；但 FreeType 是按 `像素字号 ÷ unitsPerEm` 缩放轮廓的，因此只需**修改 `head.unitsPerEm`（CFF 字体同步调整 `FontMatrix`），完全不动轮廓坐标**。将 upem 从 1000 调整为 667 后，渲染时所有字形、advance 和行高都会等比放大 1.5 倍（实现见 `tools/build_font.py` 的 `apply_scale()`）。

测试阶段的封包对比：

```text
client_mods/rfcn_font.vpp            scale=1.5   ← 默认方案
dist/client_mods/rfcn_font_x175.vpp  scale=1.75  ← 备选方案
```

> [!WARNING]
> `client_mods` 目录下同时放置两个字体包时会按字母序依次加载，靠后的会覆盖靠前的（如 `rfcn_font_x175.vpp` 会覆盖 `rfcn_font.vpp`）。测试时请只保留其中一个。

### 6.3 排坑记录：`FT_New_Memory_Face failed: 2`

首次测试时游戏内字形没有变化，排查 `logs\AlpineFaction.log` 发现字体加载失败：

```text
[0.11] INFO : Opened packfile ...\client_mods\rfcn_font.vpp    ← 包读到了
[0.50] INFO : UI font sizes: 65 41 34
[0.50] ERROR: FT_New_Memory_Face failed: 2
[0.50] ERROR: Failed to load font boldfont.ttf:65: failed to load font
[0.50] ERROR: Failed to load font regularfont.ttf:41: failed to load font
[0.50] ERROR: Failed to load font regularfont.ttf:34: failed to load font
[0.53] ERROR: Failed to load font regularfont.ttf:17: failed to load font
```

FreeType 错误码 `2` 对应 `unknown file format`。原因在于 **Alpine 内置的 FreeType 未编译 CFF 驱动**，仅支持 TrueType（`glyf`）轮廓，而思源黑体是 OpenType（`CFF`）轮廓；官方自带的两个字体经检查均为 `glyf`。

修复必须同时完成两步，缺一不可（详见 `tools/build_font.py` 中的 `otf_to_ttf()`）：

1. **CFF → glyf 轮廓转换**：使用 `Cu2QuPen` 将三次贝塞尔曲线转为二次曲线，重建 `glyf` / `loca` 表，将 `maxp` 从 0.5 版升级到 1.0 版并补齐字段，删除 `CFF ` 与 `VORG` 表。
2. **修正文件头 `sfntVersion`**：从 `'OTTO'`（`0x4F54544F`）改为 `0x00010000`。若漏掉此步，FreeType 仍会按 `'OTTO'` 走 CFF 分支，因找不到 CFF 表而报 `table missing`。

此外，日志中的 `UI font sizes: 65 41 34` 顺带证实了**主菜单同样走 TTF 且字号随分辨率缩放**（4K 下菜单为 65/41/34 px，HUD 为 17 px），因此字体改造可一次性覆盖主菜单与 HUD。

### 6.4 纹理图集显存瓶颈（32 位地址空间限制）

多人游戏加载自定义地图时曾出现崩溃（`abnormal program termination`），根因是**字体图集耗尽了 32 位地址空间**。

`RF_120na.exe` 是 2001 年的 **32 位程序，地址空间上限为 2 GB**。引擎构造字体时会将全部字形一次性栅格化进单张 `ARGB8888` 纹理，边长向上取 2 的幂。在 4K 分辨率下，引擎会同时实例化 8 个字体（菜单 65/41/34 px、HUD 17/13/11 px、粗体 26/20 px），每个都携带完整字符集：

| 字符集规模 | 图集总占用 | 最大单张纹理 |
| --- | --- | --- |
| 1719 个码点（含整个 CJK 标点区） | **440 MB** | 8192² = 256 MB |
| 1422 个码点（仅收译文实际用字） | **188 MB** | 4096² = 64 MB |

关键卡在 **2 的幂次边界**：1719 个字形恰好将 65 px 字体顶出 4096² 的容量，迫使其翻倍为 8192²（单张即占 256 MB）；精简到 1422 个后回落至 64 MB。

因此，`build_all.py` 现在**仅收录译文实际用到的字符**——原先整体收录的 CJK 标点区（`0x3000-0x303F`、`0xFF00-0xFFEF`，共 300 多个码点）中，译文实际只用到 11 个：`、。《》！（），：；？`。脚本每次构建都会输出图集体积估算，超过 200 MB 时给出警告。

> [!TIP]
> 将 `scale` 从 1.5 降回 1.0 可使总占用从 188 MB 降至 125 MB，仅节省约三分之一却会显著牺牲 4K 可读性，因此保留 1.5。

**长期治本方向：按需栅格化**。菜单 65 px 大标题实际只会用到几十个汉字，却为全部 1422 个字分配了纹理空间。将 `TextureAtlasPacker` 改为动态按需栅格化与增量上传，可将总占用压至 20–30 MB，适合作为后续优化项。

## 七、待核实项

- Alpine 官方发布版是否链接了 Pure Faction 反作弊：`CMakeLists.txt` 中当 `purefaction/pf_secret.cpp` 不存在时会回退到 `pf_ac_stubs.cpp`，该文件未包含在公开仓库中。
- ~~`misc/ui.cpp` 主菜单字体选择逻辑~~ — 已由日志确认走 TTF，字号 65/41/34。

## 八、编译环境说明

`CMakeLists.txt` 要求 C++23（`target_compile_features(AlpineFaction PUBLIC cxx_std_23)`）。旧版 Linux 环境自带的 mingw-w64 GCC 10.3 不支持 C++23，因此无法在该环境下直接交叉编译，实际采用以下两条路径之一：

1. **Windows 本地使用 Visual Studio 2022 编译**（参考上游 `docs/BUILDING.md` 与本项目 [BUILDING.md](../BUILDING.md)）：生成 `AlpineFaction.dll` 后替换 Alpine 目录中的原文件即可。
2. **通过 GitHub Actions 编译**：fork 上游仓库并借助其 `.github/workflows` 在 CI 中构建 DLL，无需配置本地编译环境，也便于后续向上游提交 PR。
