# 第三方组件与许可声明

《红色派系》（Red Faction, 2001）简体中文汉化包由多个来源的组件构成，各部分适用不同的许可条款，说明如下。

## 1. Alpine Faction（引擎补丁）— MPL-2.0

汉化包中的 `AlpineFaction.dll` 是 **Alpine Faction** 的修改版本。

- **上游项目**：<https://github.com/GooberRF/alpinefaction>
- **上游许可**：Mozilla Public License 2.0
- **基线版本**：`v1.3.0_Bakeapple`
- **修改后的完整源码**：<https://github.com/jyh9521/alpinefaction/tree/rf-cn>

MPL-2.0 属于文件级 copyleft 许可，本项目修改过的所有源文件均同样以 MPL-2.0 发布。完整许可文本见仓库根目录的 [LICENSE-MPL-2.0.txt](LICENSE-MPL-2.0.txt)。

改动摘要（共 140 处）：

| 类别 | 内容 |
| --- | --- |
| 字体系统 | 字形索引由单字节改为 Unicode 码点，加入 UTF-8 解码 |
| 断行 | `gr_split_str` 替换为符合 CJK 规则的实现 |
| 语音字幕 | 新增独立字幕通道，按 `.wav` 文件名查表显示 |
| 界面文本 | Alpine 自有 UI 的硬编码字符串替换为中文 |
| 诊断 | 新增异常记录器（已提交上游） |

> [!NOTE]
> 如果你只需要原版未修改的 Alpine Faction，请直接从上游项目获取，不要使用本汉化包附带的 DLL。

## 2. Noto Sans CJK SC（中文字体）— SIL Open Font License 1.1

`rfcn.vpp` 内的 `regularfont.ttf` 与 `boldfont.ttf` 为 Noto Sans CJK SC 的**子集化版本**——仅保留译文实际用到的字形，以控制包体体积与 32 位进程显存占用。

- **字体**：Noto Sans CJK SC，Version 2.004
- **版权**：© 2014-2021 Adobe (<http://www.adobe.com/>)
- **许可**：SIL Open Font License, Version 1.1
- **许可全文**：<http://scripts.sil.org/OFL>（发布包内另附 `LICENSE-OFL-1.1.txt`）
- **商标声明**：Noto 是 Google Inc. 的商标

Noto Sans CJK 未声明保留字体名（Reserved Font Name），因此子集版本保留原字体族名。根据 OFL 条款，这两个字体文件不得单独出售。

## 3. 高清标牌贴图 — 基于 AI Upscale Pack

`zz_rfcn_signage.vpp` 中的中文标牌贴图，是在以下高清材质包的基础上重绘文字制作而成：

- **原始放大**：Captain_Dagon — ESRGAN 4x AI Upscale Pack
- **重新打包**：Goober
- **来源**：<https://www.factionfiles.com/ff.php?action=file&id=7630>
- **授权状态**：已获原作者许可

> [!NOTE]
> 已取得原作者使用授权；若后续原作者提出更具体的署名格式要求，将同步更新本节说明。

## 4. 原版游戏资源 — Volition / THQ Nordic

发布包中包含部分从原版游戏资源派生的内容：

- 场景标牌贴图（在原版材质基础上重绘中文）
- 过场动画 `intro.bik` / `end.bik`（在原版视频上叠加中文字幕后重新编码）

上述内容**仅供已合法拥有《红色派系》的玩家使用**，不构成对原版游戏资源的独立分发。《红色派系》版权归 Volition 及 THQ Nordic 所有，本项目与两者均无任何隶属关系。

## 5. 翻译文本与工具 — CC BY-SA 4.0

以下内容为本项目原创，不派生自上述任何第三方组件，采用 **知识共享 署名-相同方式共享 4.0 国际（CC BY-SA 4.0）** 许可发布：

- 全部简体中文译文（界面、剧情字幕、NPC 语音字幕、过场字幕）
- 573 条原版无文本语音的英文转写（语音识别后人工校对）
- 8 场即时演算过场的听写与翻译（原版游戏无内置字幕文本）
- 构建与打包工具（`rf_cn/tools/`、`rf_cn/patches/`）

许可全文：<https://creativecommons.org/licenses/by-sa/4.0/deed.zh>（另见 [LICENSE](LICENSE)）。欢迎在署名并按相同方式共享的前提下进行二次创作，例如制作繁体中文版或以此为基础开展其他语言的本地化。

## 免责声明

以上说明仅依据各开源与内容许可的常见条款整理，不构成正式法律意见。如对合规性有具体疑问，请咨询专业法律人士。
