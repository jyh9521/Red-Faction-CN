# 重建指南

这份文档的目标很直接：**哪怕半年后换一台电脑、手里只有这个仓库，也能把整套汉化完整重建出来。** 因此下文列出了每一项外部依赖的具体版本与来源。

## 一、外部依赖

以下资源不包含在本仓库中，需要自行准备。

### 1. Alpine Faction 源码

```text
仓库：https://github.com/GooberRF/alpinefaction
标签：v1.3.0_Bakeapple
```

补丁是严格按 `v1.3.0_Bakeapple` 编写的。如果切换到 `master` 或更新的 tag，`apply_patch.py` 中会有部分锚点匹配失败（脚本会明确指出具体位置）。

> [!IMPORTANT]
> 源码目录路径**必须是纯 ASCII**。包含中文或其他非 ASCII 字符的路径会导致 MSVC 编译环节出错。

### 2. 编译环境（Windows）

- Visual Studio 2022 Build Tools（**x86** 工具链）
- CMake + Ninja
- 实测工具链版本：MSVC toolset `14.44.35207`

### 3. 中文字体：Noto Sans CJK SC

```text
包名：fonts-noto-cjk（Debian / Ubuntu）
来源：https://github.com/notofonts/noto-cjk
版本：2.004
许可：SIL Open Font License 1.1
```

`tools/build_font.py` 默认使用 Debian/Ubuntu 的字体路径：

```text
/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc
/usr/share/fonts/opentype/noto/NotoSansCJK-Bold.ttc
```

如果在其他系统上构建，修改 `build_font.SOURCES` 即可。脚本读取的是 `.ttc` 中的**索引 2**（简体中文）。

### 4. 游戏本体文件

需要原版游戏的 `tables.vpp`、`maps_en.vpp` 和 `audio.vpp`——`build_all.py` 会从中读取原文作为回填基准。

### 5. 高清标牌底图（仅重做标牌时需要）

```text
来源：Captain_Dagon 的 ESRGAN 4x AI Upscale Pack（Goober 重新打包）
地址：https://www.factionfiles.com/ff.php?action=file&id=7630
```

将材质包放入 `client_mods\`，然后运行 `python tools/signage.py extract-hd` 提取底图。

> [!NOTE]
> 已制作完成的 176 张中文标牌不在本仓库中，可从发布版的 `zz_rfcn_signage.vpp` 中解包获取（使用 `tools/vpp.py`）。

### 6. 语音识别模型（仅重做转写时需要）

采用 `faster-whisper` 格式的 `small` 模型（int8 量化后约 460 MB），本地默认放置在 `rf_cn/asr-model/`：

```bash
pip install faster-whisper
```

日常修订译文用不到该模型，全部转写结果已经保存在 `translation/` 目录下。

## 二、重建 DLL

先对 Alpine Faction 源码应用并校验补丁：

```bat
python patches\apply_patch.py <ALPINE_SRC>
python patches\apply_patch.py <ALPINE_SRC> --check
```

正常情况下，`--check` 会输出「142 条编辑全部可重复识别」。

随后使用 x86 工具链编译：

```bat
"<VS_BUILDTOOLS>\VC\Auxiliary\Build\vcvarsall.bat" x86
cd /d <ALPINE_SRC>
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build > build.log 2>&1
findstr /n /c:"error" build.log
```

> [!WARNING]
> **`findstr` 没有任何输出才算编译成功。** 不要只看 `cmake` 的最后一行——如果编译阶段报错导致未重新链接，`build\bin\` 下仍会保留上次编译的旧版 DLL，很容易误以为构建成功。

### `apply_patch.py` 常用参数

| 参数 | 说明 |
| --- | --- |
| `--revert` | 按倒序撤销全部补丁 |
| `--check` | 仅检查补丁状态，不修改任何文件 |
| `--no-veh` | 不安装异常记录器（**打包正式版时使用**） |
| `--no-ui-strings` | 不替换 Alpine 自有的 UI 文本 |

## 三、重建 VPP 封包

构建不含标牌的核心汉化包：

```bash
python tools/build_all.py --no-signage
```

> [!WARNING]
> **此步骤只能在 Linux 上执行。**
> `build_all.py` 需要从 Noto Sans CJK 的 `.ttc` 文件生成字体子集。在 Windows 上默认字体路径不存在，脚本会**静默跳过字体生成**——VPP 依然会正常输出，但里面不包含中文字形。安装到游戏后，**所有中文会直接消失且不报错**。
>
> 正常的 `rfcn.vpp` 包含 74 个文件、体积约 1.7 MB；缺失字体的包只有 72 个文件、约 0.46 MB。`tools/deploy.bat` 已内置体积校验，小于 1.2 MB 会直接拒绝安装。

### 同时打包高清标牌

```bash
python tools/build_all.py
```

省略 `--no-signage` 会一并构建 `zz_rfcn_signage.vpp`（前提是 `signage_hd/` 与 `work/signage_hd_orig/` 目录已就绪）。

> [!TIP]
> `zz_` 前缀不能省略。引擎按文件名字母序加载 `client_mods` 下的 VPP，后加载的覆盖先加载的；常见的高清材质包命名多为 `Z_xxx.vpp` 且包含原版英文标牌，需要靠 `zz_` 确保中文标牌最后生效。

## 四、目录约定

`tools/` 下的脚本假定自身位于 `<游戏目录>/rf_cn/tools/`，通过相对路径查找游戏本体和工作目录：

```text
rf_cn/
├── translation/            译文数据
├── patches/                引擎补丁定义与脚本
├── tools/                  构建与处理工具
├── build/                  构建输出（自动创建）
├── signage_hd/             已完成的中文标牌（不在仓库中）
├── asr-model/              语音识别模型（不在仓库中）
└── work/
    ├── signage_hd_orig/    高清包原版标牌（回封时的文件头基准）
    └── cutscene_audio/     过场音轨与语音识别结果
```

脚本中按 `GAME = os.path.dirname(ROOT)` 定位游戏根目录，因此 `rf_cn` **必须放在游戏根目录下**，脚本才能读取到 `tables.vpp` 等原版资源。

## 五、常见问题与踩坑记录

- **注入的 C++ 代码必须为纯 ASCII**
  上游源码是 UTF-8 无 BOM 格式，而 MSVC 在中文或日文 Windows 上默认按系统代码页读取。注释中的汉字在 Shift-JIS 下会被误判为双字节序列，若行尾最后一个字节恰好是前导字节，就会吞掉换行符（CRLF 下吞掉 `\r` 侥幸过编，LF 下直接吞掉 `\n`，把下一行代码注释掉）。所有需要显示的中文一律通过 `_v()` 转为 `\xNN` 转义，`apply_patch.py` 已内置硬性校验。

- **补丁定义中 `old` 不能是 `new` 的连续子串**
  否则打完补丁后 `old` 仍能匹配，重复执行脚本就会把代码再插一遍且不报错，悄悄产生重复行。解决方法是在锚点中多包含一行上下文。`apply_patch.py` 同样对此做了硬性检查。

- **`.bat` 脚本不得包含非 ASCII 字符，也不要在 `if (...)` 块内展开带 `)` 的路径**
  `cmd` 按系统 OEM 代码页解析 `.bat`，UTF-8 中文会破坏语句解析；而 `Program Files (x86)` 中的 `)` 会提前闭合 `if (` 语句块，导致脚本闪退。遇到路径判断请改用 `goto` 标签。

- **不要对同一地址重复挂钩**
  若两个钩子挂在同一个函数地址上，后安装的会静默覆盖先安装的。Alpine Faction 本身已经钩住了大量引擎函数，新增逻辑时应直接复用现有钩子，不要另开新钩子。
