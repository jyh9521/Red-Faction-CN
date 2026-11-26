# 原版游戏目录基线清单

> [!NOTE]
> 本文为项目初期（2026-07-29）在安装社区补丁前记录的原版游戏目录基线。当时原计划评估 Dash Faction，随后改用 Alpine Faction；安装后的目录差异分析见 [ALPINE-CHANGES.md](ALPINE-CHANGES.md)。

- **快照文件**：`snapshots/00-vanilla.json`（2026-07-29）
- **规模**：73 个文件 / 2.1 GB
- **版本**：Steam 数字版 **v1.21**（`build.ver` = 177）

> [!TIP]
> 快照记录了每个文件的大小、修改时间与 SHA-256（大于 64 MB 的文件取首尾各 4 MB 加文件大小计算部分哈希）。安装补丁后运行 `snapshot.py diff` 即可精确列出所有文件变动。

## 可执行文件

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| `RF.exe` | 2.8 MB | **游戏主程序**。Dash Faction 仅识别英文 v1.20，因此原预期此 v1.21 文件会被替换 |
| `RED.exe` | 2.0 MB | 官方关卡编辑器（Red Faction EDitor） |
| `RedFaction.exe` | 6.4 MB | 官方启动器，安装器可选将其替换为指向补丁启动器的符号链接 |
| `UpdateLauncher.exe` | 991 KB | 启动器自更新程序 |
| `Patchw32.dll` | 182 KB | RTPatch 增量补丁引擎，配合启动器更新使用 |
| `binkw32.dll` | 291 KB | Bink 视频解码器，用于播放过场动画 |
| `eax.dll` | 41 KB | Creative EAX 2.0 音效库 |

## VPP 数据包（游戏本体资源，共约 1.0 GB）

| 文件 | 大小 | 内容 |
| --- | --- | --- |
| `tables.vpp` | 1.3 MB | **29 个配置/文本表**，含 `strings.tbl`、`endgame.tbl`——界面与文本汉化主战场 |
| `levels1/2/3.vpp` | 201 MB | 战役关卡，各含 `.rfl` 关卡与 `*_text.tbl` **字幕表**——剧情字幕汉化主战场 |
| `levelsm.vpp` | 50 MB | 26 张多人地图 |
| `maps1~4.vpp` | 318 MB | 通用贴图，3447 张 `.tga` + 94 个 `.vbm` |
| `maps_en.vpp` | 12 MB | **英文场景标牌贴图 229 张**——按语言区分的贴图包，后续用于标牌汉化 |
| `ui.vpp` | 24 MB | 界面素材：162 张 `.tga` + 17 个 `.vbm` + **5 个 `.vf` 位图字体**——原版字体瓶颈所在 |
| `meshes.vpp` | 16 MB | 模型：427 个 `.v3m` + 95 个 `.v3c` + 61 个 `.vfx` |
| `motions.vpp` | 16 MB | 1009 个 `.rfa` 骨骼动画 |
| `audio.vpp` | 246 MB | 2568 个语音与音效 `.wav` |
| `music.vpp` | 209 MB | 107 个背景音乐 `.wav` |

此外，根目录下的 `bluebeard.bty`（369 KB）为音效辅助信息表，记录每个音效是否循环、循环点位置及类型，文件开头自带注释说明。

## 过场动画（172 MB，存在完整重复）

`data\movies\` 与 `RF_2\data\movies\` 两份内容完全一致：

- `intro.bik`（61 MB）、`end.bik`（46 MB）、`sumtrailer.bik`（37 MB）、`thqlogo.bik`（7 MB）
- `technochunk.exe`（20 MB）——一个 UPX 压缩的 Win32 程序，混在影片目录中，非游戏运行所需

打包分发时，这两份重复的 172 MB 均无需包含。

## 零售版安装镜像（`RF_1` / `RF_2`，约 750 MB）

Steam 版将当年的光盘安装文件一并打包进来，**游戏运行完全不需要**：

- `RF_1\` —— InstallShield 安装程序（仅 `data2.cab` 就占 512 MB）及 `directx8\` 运行库
- `RF_2\` —— `data3.cab` 及另一份 `music.vpp`（209 MB，与根目录重复）

也就是说，2.1 GB 的游戏目录中有将近 **1 GB 是重复或无用的文件**。

## 配置与运行时文件（比对时自动忽略）

| 文件 | 说明 |
| --- | --- |
| `players.cfg` | 玩家配置与按键绑定 |
| `rfd3d.id` | 显卡检测结果缓存（采样环境记录：`NVIDIA GeForce RTX 4070 Laptop`） |
| `svrlist.adr` / `favlist.adr` / `banlist.txt` | 服务器列表、收藏与封禁列表 |
| `console_history` | 控制台历史记录 |
| `dedicated_server.txt` | 专用服务器配置模板 |
| `Red\red.cfg` | 关卡编辑器配置 |
| `savegame\` | 存档目录（采样时仅含 `steam_autocloud.vdf`） |

## 其他文件

- `red.hlp` + `RED.CNT` —— 关卡编辑器的 WinHelp 帮助文档
- `README.TXT` —— 官方说明（其中提到 `Alt+Tab` 存在问题，建议使用 `Shift+Esc` 退出）
- `mods\MOD Tutorial.txt` —— 官方 mod 制作说明，记录了 `-mod` 机制的依据
- `user_maps\` —— 用户自制地图目录（初始为空）

## 打包发布思路（早期记录）

真正需要打包分发的只有三类内容：

1. 社区补丁本体（待安装后通过 diff 确认具体文件）
2. 汉化 mod：`dist/mods/rfcn/rfcn.vpp`（早期雏形约 382 KB）
3. 改造后的字体资源（视字体方案而定）

原版中约 1 GB 的冗余文件（`RF_1`、`RF_2`、重复的 movies）一概不碰、不带；`tables.vpp` 与各 `levels*.vpp` **保持只读原样**——PCGamingWiki 明确记载，德文版曾因直接修改 `tables.vpp` 导致多人联机不可用。

## 当时记录的快照比对命令

```bash
python tools/snapshot.py take .. snapshots/01-dashfaction.json --label "装 Dash Faction 后"
python tools/snapshot.py diff snapshots/00-vanilla.json snapshots/01-dashfaction.json --md DASHFACTION-DIFF.md
```
