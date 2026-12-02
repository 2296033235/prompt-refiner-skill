# Prompt Optimizer Skill

把初步想法或已有提示词整理成可直接使用的成稿。适合日常写作、编程、设计、研究等任务。可以先逐轮问清需求，也可以根据模型的实际输出改进提示词。

## 安装

将仓库根目录的 `SKILL.md` 放到 Codex 用户目录 `~/.agents/skills/prompt-optimizer/`。也可以在目标目录尚未创建时直接克隆。

**Windows PowerShell**

```powershell
git clone https://github.com/2296033235/prompt-optimizer-skill.git "$env:USERPROFILE/.agents/skills/prompt-optimizer"
```

**macOS / Linux**

```bash
git clone https://github.com/2296033235/prompt-optimizer-skill.git "$HOME/.agents/skills/prompt-optimizer"
```

## 使用

**直接优化一段提示词**

> $prompt-optimizer 帮我优化下面这段提示词，保留变量和输出格式，只给我可复制的成稿。

**先把需求聊清楚**

> $prompt-optimizer 我想让 AI 分析用户留言。每次问我一个最影响交付结果的问题，问清后写成提示词。

**接续 grillme 的研究选题**

如已安装 `grillme`，可以在同一个对话中先确定研究问题，再把已确认的方向交给 `prompt-optimizer`。两者也可各自使用。

> 先用 $grillme 帮我收敛研究问题。等我选定方向后，用 $prompt-optimizer 把结论写成一段可交给另一个模型做可行性评估的提示词。

## 来源

本技能整理了上游项目的提示词改写、变量模板、反馈迭代和对照评估方法。[Prompt Optimizer](https://github.com/linshenkx/prompt-optimizer) · [测试与评估指南](https://docs.always200.com/user/testing-evaluation/)
