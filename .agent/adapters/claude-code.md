# Claude Code Adapter

Claude Code 使用 `CLAUDE.md` 作为入口，原生 slash command 放在 `.claude/commands/*`。

## 原生能力优先

优先使用 Claude Code 原生能力：

- custom slash commands。
- skills。
- hooks。
- subagents。

`.agent/` 只维护跨工具共享的命令规范、技能说明、规则、上下文和计划。

## Thin Command Adapters

`.claude/commands/*` 是薄适配层，只做三件事：

1. 读取 `.agent/entry.md`。
2. 读取对应 `.agent/commands/<name>.md`。
3. 读取对应 `.agent/skills/<skill>/SKILL.md`。

不要把真实逻辑复制到 `.claude/commands/*`。

## 不重复造轮子

- Claude 原生 command 用来触发。
- Claude 原生 skill/hook/subagent 可按项目需要接入。
- 共享业务知识和 workflow 仍维护在 `.agent/`。
