# 中文专利说明书skill

根据基本技术想法或项目材料，按内置 Word 范本生成两个文件：

- `说明书.docx`
- `说明书附图.docx`

同一事物在全文和附图中使用统一名称，标号前后一致，表达流畅易懂。材料不足时先明确关键细节，不编造实验数据或技术成果。

本技能只负责说明书与附图，不附加权利要求书、摘要、交底书、查新报告、专利布局或审查答复。

## 安装到 Codex

将本仓库完整放入个人技能目录，并保持文件夹名为 `chinese-patent-specification`：

```powershell
git clone https://github.com/JackWangSIA/chinese-patent-specification.git "$env:USERPROFILE/.codex/skills/chinese-patent-specification"
```

该命令适用于尚未安装此技能的 Windows 环境。已安装时不要重复克隆到同一路径。安装后在新对话中使用；若技能列表未刷新，重新启动 Codex。

## 使用

> 用中文专利说明书skill，根据以下基本想法写一个专利：……

也可以显式调用 `$chinese-patent-specification`。提供要解决的问题、核心技术思路及已有材料即可，不要求预先准备交底书。技能启用了自动调用。

默认输出至当前任务的 `outputs/`，多个案件或改稿使用不同子目录。两个 Word 范本位于 `assets/`，写作和核对要求见 [SKILL.md](SKILL.md)。

## 来源与授权

写作方法参考 [handsomestWei/patent-disclosure-skill](https://github.com/handsomestWei/patent-disclosure-skill)，并精简为独立的说明书与附图写作流程。保留原项目的 [MIT 授权声明](LICENSE)。内置范本用于指定 Word 版式，范本中的提示文字不作为本案技术事实或额外任务要求。
