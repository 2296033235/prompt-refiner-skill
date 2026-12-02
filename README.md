# Prompt Refiner Skill

Prompt Refiner 是一个通用提示词优化技能，可以把初步想法或已有提示词整理成可直接使用的成稿。适合日常写作、编程、设计、研究等任务。可以先逐轮问清需求，也可以根据模型的实际输出改进提示词。

## 安装与加载

在支持 `SKILL.md` 的工具中，将仓库根目录的 `SKILL.md` 放入该工具识别的技能目录，文件结构如下。

```text
prompt-refiner/
└── SKILL.md
```

也可以进入该工具的技能目录后，运行以下命令。

```sh
git clone https://github.com/2296033235/prompt-refiner-skill.git prompt-refiner
```

在普通对话中，可以复制 [SKILL.md](./SKILL.md) 中从「提示词精修」标题开始的正文，连同想改写的提示词一起发送。

## 使用

**直接优化一段提示词**

> 请用 prompt-refiner 优化这段提示词，保留 `{{工单}}` 和 JSON 输出格式，只给我完整提示词。原稿是“从 `{{工单}}` 提取负责人和截止日期，输出 JSON”。

**先把需求聊清楚**

> 请用 prompt-refiner 帮我梳理需求。我想让 AI 分析用户留言。每次问我一个最影响交付结果的问题，问清后写成提示词。

**接续 grillme 的研究选题**

如已安装 `grillme`，可以在同一个对话中先确定研究问题，再把已确认的方向交给 `prompt-refiner`。两者也可各自使用。

> 先用 grillme 帮我收敛研究问题。等我选定方向后，用 prompt-refiner 把结论写成一段可交给另一个模型做可行性评估的提示词。

## 来源

本技能整理了上游项目的提示词改写、变量模板、反馈迭代和对照评估方法。[Prompt Optimizer](https://github.com/linshenkx/prompt-optimizer) · [测试与评估指南](https://docs.always200.com/user/testing-evaluation/)
