# Claude Code Entry

本项目使用共享 agent harness。Claude Code 开始任何代码任务前，先读取：

1. `.agent/entry.md`
2. `.agent/workflows/router.md`

不要默认加载全部 `.agent/rules`、`.agent/context`、`.agent/skills`。先通过 router 判断任务类型，再按需加载。

## Claude Code Commands

Claude Code 的原生 slash command 入口放在 `.claude/commands/*`。这些文件只做薄适配，真实命令规范和执行细节仍维护在 `.agent/commands/*` 和 `.agent/skills/*/SKILL.md`。

## Claude Code 约束

- 小改动直接执行，小 diff，最小验证，默认不提交。
- Spec-driven 需求先讨论并形成 plan，用户确认后执行。
- 不覆盖用户手动改动，不做无关重构。
- 涉及 API 的改动必须检查并按需更新 API 文档。
- 涉及业务规则、权限、数据隔离、枚举、状态流时，必须读取并维护 `.agent/context` 下对应知识库。
- 需要 commit、push、PR 时，必须通过 `/commit` 或 `/pr` 命令路径，或由用户明确授权后读取 `.agent/skills/git/SKILL.md`。
