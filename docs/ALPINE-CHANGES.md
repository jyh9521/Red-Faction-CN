# Alpine Faction 安装改动分析

> [!NOTE]
> 本文为项目早期（2026-07-29）安装 Alpine Faction 后记录的目录调研笔记，保留作为技术档案。当前 v1.0 正式版的构建与发布方式请参见 [README.md](../README.md) 和 [BUILDING.md](../BUILDING.md)。

原始快照比对表见 [ALPINE-DIFF.md](ALPINE-DIFF.md)（`snapshots/00-vanilla.json` → `snapshots/01-alpinefaction.json`）。

**核心结论：Alpine Faction 对原版游戏目录几乎零侵入——原版文件无一被改写。**

## 一、游戏目录改动：新增 3 个，修改 1 个

| 文件 | 大小 | 变动性质 |
| --- | --- | --- |
| `RF_120na.exe` | 1.7 MB | **新增**。英文 1.20 NA 版游戏主程序，Alpine 实际启动的是该文件 |
| `RedFaction.exe.bak` | 6.1 MB | **新增**。原版启动器的备份 |
| `RED.exe.manifest` | 627 B | **新增**。为关卡编辑器补充的 Common-Controls 6.0 清单 |
| `RedFaction.exe` | — | **改为符号链接**，指向 Alpine 启动器 |

关键发现：

- **`RF.exe` 未被修改**（哈希不变）。原本预期它会被就地替换为 1.20 版本，实际是另放了一个 `RF_120na.exe`，原版程序完整保留。
- **所有 `.vpp` 文件均未改动**，`tables.vpp`、`levels*.vpp`、`ui.vpp` 全部维持原样。这也从设计上避开了“德文版直接修改 `tables.vpp` 导致多人联机不可用”的历史问题。
- `build.ver` 仍为 `177`，Steam 的版本标识未被篡改。
- `RedFaction.exe` 变为符号链接，用于让 Steam 的“开始游戏”按钮直接拉起 Alpine；原文件备份为 `.bak`，随时可以还原。

> [!TIP]
> 排查过程中顺带修复了快照工具的一个问题：旧版脚本会跳过符号链接，导致 `RedFaction.exe` 在首次比对中被误报为“已删除”。修复后，符号链接会被单独记录并在报告中标注指向。

## 二、Alpine Faction 自身目录：10 个文件，28.9 MB

安装在 `<ALPINE_DIR>`，与原版游戏目录完全分离。

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| `alpinefaction.vpp` | 13.0 MB | 资源包，含 250 个文件 |
| `AlpineFaction.dll` | 5.9 MB | 游戏补丁本体（注入 `RF_120na.exe`） |
| `unins000.exe` + `.dat` | 3.5 MB | 卸载程序 |
| `AlpineFactionLauncher.exe` | 2.8 MB | 启动器 |
| `AlpineEditor.dll` | 1.7 MB | 关卡编辑器补丁 |
| `CrashHandler.exe` | 1.2 MB | 崩溃处理器 |
| `d3d8to9.dll` | 842 KB | D3D8 → D3D9 转换层 |
| `LICENSE.txt` / `licensing-info.txt` | 40 KB | MPL-2.0 及第三方许可 |

`alpinefaction.vpp` 内包含：103 张 `.tga`、47 个 `.ogg`、33 个 `.tbl`、27 个 `.awp`（bot 寻路点）、14 个 `.bin`、12 个 `.v3m`、5 个 `.vbm`、4 个 `.wav`、**2 个 `.ttf`**、1 个 `.vf`、1 个 `.v3c`、1 个 `.txt`。

## 三、对汉化最重要的发现

`alpinefaction.vpp` 中确实包含源码里引用的字体文件：

```text
 45712  regularfont.ttf
 31896  boldfont.ttf
 36324  biggerfont.vf
```

两个 TTF 分别是 45 KB 和 32 KB 的纯拉丁小字体，而中文字体（全量约 5–15 MB，子集化后更小）在体积上完全可以容纳。

结合源码分析与 RF Wiki 记录的 packfile 加载优先级：

```text
1. 根目录标准 vpp
2. alpinefaction.vpp          ← 内置字体在这里
...
6. client_mods 里的 vpp       ← 汉化包放在这里，优先级更高
```

**只要在 `client_mods` 的 VPP 中放入同名 `regularfont.ttf`，即可直接覆盖内置字体，无需修改一行代码。** 这正好对应 [FONT-PLAN.md](FONT-PLAN.md) 中“第一步免编译验证”的方案。

## 四、对发布形态的影响

关于“是否需要重新分发修改后的游戏主程序”，评估结果如下：

- **有利条件**：Alpine 不覆盖原版 `RF.exe`，Steam 用户的游戏文件保持完整，校验或重装均不受影响。
- **合规考量**：`RF_120na.exe` 是基于官方 1.20 主程序打补丁得到的，随汉化包分发与直接分发 `RF.exe` 属于同类版权风险。最稳妥的方案是**不附带游戏主程序**，让用户自行安装官方 Alpine Faction，汉化项目仅发布 `client_mods` 下的 VPP 与补丁组件。

按此方案，核心汉化包体积可控制在十几 MB 以内（主要是中文字体），而非数百 MB。

## 五、当时记录的后续步骤

1. 首次启动 Alpine Faction，确认菜单交互与窗口模式正常（排查原版独占全屏卡死问题）。
2. 启动后补做一次目录快照——首次运行会生成 `alpine_settings.ini` 并导入旧版 `players.cfg`，需将其加入快照忽略名单。
3. 执行免编译的字体覆盖验证。
