# Alpine Faction 中文支持补丁

本目录包含用于改造 **Alpine Faction** 源码的补丁脚本及自有 UI 译文表，打完补丁后重新编译 `AlpineFaction.dll` 即可让引擎原生支持中文渲染。

> [!NOTE]
> 本文重点说明核心字体/UI 补丁的设计原理与 Visual Studio 2022 命令行编译步骤。关于 v1.0 完整补丁集（142 条编辑，含语音字幕通道与异常记录器）的端到端重建流程，请参见根目录的 [BUILDING.md](../BUILDING.md)。

## 一、获取源码

```bash
git clone https://github.com/GooberRF/alpinefaction.git
cd alpinefaction
```

本项目以 **`v1.3.0_Bakeapple`** 为补丁基线，如需严格对齐版本，可先执行 `git tag` 查看标签后 `git checkout <对应 tag>`。补丁脚本采用精确字符串匹配，若在 `master` 上遇到不匹配的锚点会明确报错退出，不会静默改坏源码。

## 二、应用补丁

```bat
python <本目录>\apply_patch.py <alpinefaction 源码目录> --big-hud-only-off
```

> [!TIP]
> 核心补丁已在 `v1.3.0_Bakeapple-48-gb4e1e15b`（2026-07-29）上通过四轮幂等测试（打补丁 → 重打 → 撤销 → 再撤销）：11 处核心锚点全部匹配，撤销后与原文件逐字节一致，且保持原有 ASCII 编码与 CRLF 换行风格不变。

- **不加 `--big-hud-only-off`**：仅在 Big HUD 模式下显示中文（普通 HUD 维持原版位图字体）。
- **加上 `--big-hud-only-off`**：普通 HUD 同样切换为 TTF，两种模式均可显示中文。

脚本支持重复执行（已应用的补丁会自动跳过），使用 `--revert` 可完整撤销。

## 三、使用 VS 2022 命令行编译

无需使用 CMake GUI（GUI 默认平台常为 x64，容易漏改成 Win32）。以下步骤直接对齐上游 CI（`.github/workflows/ci.yml` 中的 `build-msvc` 任务），更简洁可靠。

### 1. 安装 Visual Studio 2022 Community

前往 [Visual Studio 下载页](https://visualstudio.microsoft.com/zh-hans/downloads/) 下载安装：

- 在「工作负载」中勾选 **使用 C++ 的桌面开发**
- 在「单个组件」中确认勾选 **适用于 Windows 的 C++ CMake 工具**（会一并安装 `cmake` 和 `ninja`）

> [!IMPORTANT]
> 请使用较新版本的 VS 2022。`game_patch` 使用了 C++23 的 deducing-this 特性（上游 CI 注释注明需要 GCC 14 MinGW 或同等新版本编译器），过旧的 VS 2022 会编译失败。

### 2. 打开 x86 命令行环境

从开始菜单启动 **x86 Native Tools Command Prompt for VS 2022**。

> [!WARNING]
> **必须使用 x86 版本**，不能使用 x64 或普通 cmd。Alpine Faction 仅支持 32 位构建，`CMakeLists.txt` 开头在检测到指针非 4 字节时会直接触发 `FATAL_ERROR`。

### 3. 执行编译

```bat
cd /d <ALPINE_SRC>
mkdir build
cd build
cmake .. -G Ninja -D CMAKE_BUILD_TYPE=Release
cmake --build . -j
```

首次完整编译通常需要几分钟。

### 4. 获取编译产物

`CMakeLists.txt` 将 `CMAKE_RUNTIME_OUTPUT_DIRECTORY` 设为 `${CMAKE_BINARY_DIR}/bin`，产物位于：

```text
build\bin\AlpineFaction.dll
```

## 四、替换与验证

1. **备份并替换 DLL**：先备份 `<ALPINE_DIR>\AlpineFaction.dll`，再将新编译的 DLL 复制覆盖过去。
2. **检查运行日志**：启动游戏后查看 `<游戏目录>\logs\AlpineFaction.log`，确认出现类似日志：

   ```text
   INFO: Loaded 490 extra glyphs from alpine_extra_charset.txt
   ```

   数字吻合即说明扩展字符集加载成功。随后可运行 `python tools\build_mod.py`（或 `tools/build_all.py`）生成汉化包进游戏验证。

## 核心补丁改了什么

早期核心字体与界面改动位于 `game_patch/graphics/gr_font.cpp`、`game_patch/hud/hud.cpp` 与 `game_patch/misc/ui.cpp`（基础字体补丁共 8 处，加 `--big-hud-only-off` 共 11 处）：

| # | 文件 | 改动说明 |
| --- | --- | --- |
| G2 | `gr_font.cpp` | **将通用 `.vf` 位图字体重定向至 TTF** |
| U | `ui.cpp` | **替换 Alpine 自有 UI 文本**（73 条，来源见 [`alpine_ui.tsv`](alpine_ui.tsv)） |
| A | `gr_font.cpp` | 补充 `<cstdint>` / `<string_view>` 头文件 |
| B | `gr_font.cpp` | `int char_map_[256]` → `unordered_map<uint32_t,int>` |
| C | `gr_font.cpp` | 新增 `utf8_decode()` 与 `get_extra_charset()` |
| D | `gr_font.cpp` | 构造函数：加载扩展汉字集，**同时按单字节值与 Unicode 码点注册** |
| E | `gr_font.cpp` | `draw()` 由逐字节遍历改为逐码点遍历 |
| F | `gr_font.cpp` | `get_size()` 由逐字节遍历改为逐码点遍历 |
| G | `gr_font.cpp` | `gr_fit_string()` 改为按码点回退 |
| H | `hud.cpp` | `hud_fit_string()` 改为按码点回退 |
| I–K | `hud.cpp` | *（可选）* 普通 HUD 同样改用 TTF |

### 关键设计说明

#### D 处：为什么同时注册两种键

原版 `strings.tbl` 采用 Windows-1252 编码，高位字符（例如 `ü` = `0xFC`）为单字节；汉化后的 `.tbl` 采用 UTF-8，同一字符为两字节。补丁将**字节值 `0xFC` 与码点 `U+00FC` 同时映射到同一个字形**。

由于 `0x80`–`0xFF` 单独出现时并非合法 UTF-8 起始序列，解码器遇到它们会原样回退返回单字节值。这样两套编码可以无缝并存，**不会破坏原版德文或法文版本**，也更利于向社区上游贡献。

#### C 处：扩展字符集从何而来

引擎在构造字体时一次性将全部字形打包进纹理图集，因此启动时必须明确需要哪些字符。补丁会从 packfile 读取 `alpine_extra_charset.txt`（UTF-8 文本，仅提取其中出现过的字符），由汉化包提供。当该文件不存在时，引擎行为与原版完全一致。`tools/build_font.py` 会自动将该文件与字体一起打包进 VPP。

#### G2 处：为什么还需要重定向 `.vf` 位图字体

Alpine 的 `menu_init_hook` 只将 `rf::ui` 的四个全局字体替换为 TTF，但部分界面控件（如**武器自动切换优先级列表**、**按键绑定列表**）持有独立字体句柄，仍会请求 `.vf` 位图字体。位图字体按单字节索引，UTF-8 字节会被误画为拉丁字符（例如「装填」显示为 `è£…å¡«`）。

补丁在字体加载入口对三个通用文本 `.vf` 字体进行了重定向：

| 原字体 | 重定向目标 | 字号系数 |
| --- | --- | --- |
| `rfpc-large.vf` | `boldfont.ttf` | `scale_y × 14.5` |
| `rfpc-medium.vf` | `regularfont.ttf` | `scale_y × 9.0` |
| `rfpc-small.vf` | `regularfont.ttf` | `scale_y × 7.5` |

字号系数沿用 Alpine 自身 `menu_init_hook` 的设定，确保与 UI 字体观感一致。

> [!NOTE]
> `bigfont.vf`、`smallfont.vf` 与 `biggerfont.vf` 刻意保留不动——三者仅含 32–69 个字形且 `first_ascii` 非标准（7 与 5），属于 HUD 计数器专用字形集，重定向会导致数字显示异常。

#### U 处：Alpine 自有 UI 文本与编码陷阱

`ADVANCED` 面板、`Environment Sounds Multiplier`、`Mouse scale` 等界面项硬编码在 `misc/ui.cpp` 的 C++ 字符串字面量中，不在 `strings.tbl` 内。其译文维护在 [`alpine_ui.tsv`](alpine_ui.tsv)（两列：英文、中文），由补丁脚本自动生成替换；留空或与原文一致的条目（如 `DirectInput`）会自动跳过。

生成 C++ 字面量时必须规避两个编码陷阱：

1. **保持源码纯 ASCII**：所有中文均转义为 `\xNN`。若直接写入 UTF-8 中文，MSVC 在无 BOM 情况下按系统代码页（如中文 Windows 的 GBK）解析时，部分汉字的第二字节恰好是 `0x5C`（反斜杠 `\`），会在注释或字符串中吞掉换行符或变成错误转义。
2. **C++ 十六进制转义的贪婪匹配**：`"\xe5F"` 会被解析为一个超范围的十六进制转义，而非 `\xe5` + `F`。若转义后紧跟十六进制字符（`0-9`、`a-f`、`A-F`），必须拆分为相邻字面量 `"\xe5" "F"` 交由编译期拼接。74 条译文中就有 1 条触发了该情况（`输入新的视场值（0 为自动缩放）：` 中的 `0`，`\xef\xbc\x88` + `0` 若不拆分会被误解析为 `\x880` = 2176 越界）。

`c_escape()` 已处理上述两点，并附带往返校验（严格模拟 C++ 先按字面量边界切分、各自解析转义、再拼接的词法规则）。此外，补丁脚本在读取源码时也会自动归一化 CRLF/LF，写回时还原原有换行风格，避免产生无意义的整文件 diff。

> [!WARNING]
> **维护代价**：若上游 Alpine Faction 修改了 `ui.cpp` 中的原文，这部分补丁锚点可能需要同步更新；脚本采用精确匹配，失配时会直接报错，不会静默失效。

### 已知的显存取舍

由于现有图集采用“构造时一次性打包”策略，字形越多显存占用越大。按 2000 个汉字粗略估算：

| 字号 | 图集尺寸 | 显存占用 |
| --- | --- | --- |
| 17 px（HUD） | 1024² | 4 MB |
| 34 px / 41 px（菜单） | 2048² | 各 16 MB |
| 65 px（菜单粗体） | 4096² | 67 MB |

合计约 100 MB（4K 下多字号实例的实测数据及 32 位地址空间分析见 [docs/FONT-PLAN.md](../docs/FONT-PLAN.md)）。更彻底的优化方向是改为**按需动态栅格化**，目前则通过从译文精确扫描最小字符集来控制图集体积。
