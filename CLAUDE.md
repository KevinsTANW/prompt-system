# 项目入口

@AGENTS.md

需求梳理与提示词相关工作（模糊想法梳理、生成、诊断、规则瘦身优化、试跑）先按项目级 Skill（`.agents/skills/prompt-system/SKILL.md` 或 `.claude/skills/prompt-system/SKILL.md`）加载 `rtf-meta-prompt-system.md` 主协议，并按需读取 `references/` 下的场景模式与最小检查目录，再执行。

可用入口：

- 直接在项目会话中输入模糊想法、口述记录或待审提示词（默认进入需求梳理与提示词工作流）。
- `/prompt <模糊想法 | 待处理提示词>`：Claude Code 显式命令入口，工具限只读，不会写文件。
- `prompt-designer` 子代理：需要与主会话上下文隔离时委派。
