---
description: 模糊需求梳理与高效提示词生成；也支持诊断、瘦身优化、试跑既有提示词
argument-hint: <模糊想法/口述需求 | 待诊断或优化的提示词/规则文档>
allowed-tools: Read, Glob, Grep, WebSearch, WebFetch
---

按 `.claude/skills/prompt-system/SKILL.md` 的单源加载步骤读取 `rtf-meta-prompt-system.md` 的 `## Prompt` 主协议（并在匹配具体场景或中高风险核验时按需读取 `references/scenario-patterns.md` 或 `references/reliability-checks.md`），然后按协议处理下面的输入。

输入：

$ARGUMENTS

按协议自行判断操作类型（梳理与生成、诊断、优化、试跑、元问题）与清晰度分流（清晰直出 / 模糊先复述对齐），直接输出结果。输入为空时，简短询问用户要梳理的想法或待处理的提示词，不要自拟话题。不写文件，不加多余寒暄。
