# 《红色派系》简体中文汉化

[Red Faction](https://store.steampowered.com/app/20530/Red_Faction/)（2001）简体中文汉化项目与可复现构建工具，基于 **Alpine Faction**，包含游戏译文、字体子集化、语音与过场字幕处理、引擎补丁及完整技术记录。

## 当前状态与注意事项

- **最新发布**：[**v1.0**](https://github.com/jyh9521/Red-Faction-CN/releases/tag/v1.0)，提供核心汉化、中文标牌与过场字幕视频三个独立下载包。
- **支持基线**：引擎补丁针对 **Alpine Faction `v1.3.0_Bakeapple`** 编写和测试，不保证兼容其他上游版本。
- **仓库内容**：本仓库仅托管译文、补丁脚本、构建工具与技术文档，不包含原版游戏文件、游戏材质、过场视频或编译好的 DLL；运行与源码重建均需自行准备正版游戏资源。

## 下载与使用（玩家）

前往 [v1.0 发布页](https://github.com/jyh9521/Red-Faction-CN/releases/tag/v1.0) 下载所需附件：

| 附件 | 说明 |
| --- | --- |
| `rfcn_core_v1.0.zip` | 核心汉化包（界面、剧情与语音字幕、中文字体、修改版引擎 DLL） |
| `rfcn_signage_v1.0.zip` | 高清中文场景标牌贴图（可选） |
| `rfcn_movies_v1.0.zip` | 带中文字幕的过场视频（可选） |

> [!TIP]
> 普通玩家直接使用发布页的压缩包即可，**不需要**编译源码。请按照包内说明安装；覆盖前建议备份同名原文件，如需卸载，还原备份并删除新增的补丁文件即可。

## 技术亮点

- **引擎文本与渲染改造**：扩展 Alpine Faction 的 FreeType 字体管线，将字形映射从单字节 Windows-1252 升级为 Unicode 码点，支持 UTF-8 解码与 CJK 断行，同时兼容原有拉丁字符集。
- **全量界面与字幕覆盖**：除原版 `strings.tbl` 与关卡字幕外，还通过独立通道实现按 `.wav` 文件名查表的 NPC 语音字幕，并翻译了 Alpine Faction 自有的硬编码界面文本。
- **按需字体子集化**：基于 **Noto Sans CJK SC** 提取译文实际用到的字形，自动转换轮廓格式并调整缩放比例，兼顾 4K 可读性与 32 位进程显存限制。

详细的引擎改动、逆向记录与字库方案见 [Alpine 改动分析](docs/ALPINE-CHANGES.md)、[目录差异记录](docs/ALPINE-DIFF.md) 和 [字体改造方案](docs/FONT-PLAN.md)。异常记录器（VEH）的上游 PR 资料保存在 [`upstream-pr-veh/`](upstream-pr-veh/)。

## 从源码重建

完整的外部依赖、版本要求与排坑说明请阅读 [重建指南](BUILDING.md)。简要流程如下：

1. 准备 Alpine Faction `v1.3.0_Bakeapple` 源码，以及 Windows 下的 **MSVC x86**、**CMake** 和 **Ninja** 构建环境（源码路径必须为纯 ASCII）。
2. 应用并校验引擎源码补丁：

   ```powershell
   python patches/apply_patch.py "D:\src\alpinefaction"
   python patches/apply_patch.py "D:\src\alpinefaction" --check
   ```

3. 按照 [BUILDING.md](BUILDING.md) 中的步骤编译 `AlpineFaction.dll`。
4. 在 Linux 环境下准备好 Noto Sans CJK SC 字体及原版游戏的 `tables.vpp`、`maps_en.vpp`、`audio.vpp`，运行 `python tools/build_all.py` 生成本地化封包。

> [!NOTE]
> 日常修订译文不需要重新运行语音识别；标牌与过场视频属于独立资源流程，不会随核心封包自动重建。

## 仓库结构与文档

| 路径 | 说明 |
| --- | --- |
| `translation/` | 界面、剧情、NPC 语音、即时演算过场与视频字幕译文 |
| `patches/` | Alpine Faction 源码补丁脚本、自有 UI 译文及说明 |
| `tools/` | VPP 解封包、字体子集化、TGA/标牌处理与一键构建工具 |
| `docs/` | 目录基线、技术笔记、标牌术语表与上游问题记录 |
| `upstream-pr-veh/` | 提交给上游的异常记录器源码与 PR 说明 |

### 文档索引

- [重建指南（BUILDING.md）](BUILDING.md) — 完整依赖清单、编译与打包步骤
- [补丁说明（patches/README.md）](patches/README.md) — 引擎源码改动原理与 VS 2022 编译细节
- [字体改造方案（docs/FONT-PLAN.md）](docs/FONT-PLAN.md) — FreeType 管线分析、字号缩放与显存优化
- [标牌术语表（docs/SIGNAGE-GLOSSARY.md）](docs/SIGNAGE-GLOSSARY.md) — 193 张场景标牌贴图对照表与改图规范
- [原版目录基线（docs/BASELINE.md）](docs/BASELINE.md) — Steam v1.21 原版文件结构分析
- [项目开发笔记（docs/项目笔记.md）](docs/项目笔记.md) — 译文 TSV 格式规范、质检与开发踩坑记录
- [第三方声明（NOTICES.md）](NOTICES.md) — 各组件版权与开源许可明细

## 版权与许可

- 本项目原创译文、语音转写与构建工具采用 [CC BY-SA 4.0](LICENSE) 许可。
- 对 [Alpine Faction](https://github.com/GooberRF/alpinefaction) 的源码修改遵循 [MPL-2.0](LICENSE-MPL-2.0.txt)，完整修改分支托管于 [jyh9521/alpinefaction (`rf-cn`)](https://github.com/jyh9521/alpinefaction/tree/rf-cn)。
- 中文字体基于 Noto Sans CJK SC，遵循 SIL OFL 1.1；高清标牌底图基于 Captain_Dagon 的 ESRGAN 4x 放大包与 Goober 的重打包，详情见 [第三方声明](NOTICES.md)。
- 《红色派系》原版游戏及商业资源归原权利人所有，不在本项目开源授权范围内。
