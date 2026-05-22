# Codex Entry

本项目使用共享 agent harness。Codex 开始任何代码任务前，先读取：

1. `.agent/entry.md`
2. `.agent/workflows/router.md`

不要默认加载全部 `.agent/rules`、`.agent/context`、`.agent/skills`。先通过 router 判断任务类型，再按需加载。

## Slash-like Commands

Codex 若没有项目级原生 slash command，也按本约定处理：

- 用户输入 `/bootstrap ...`：读取 `.agent/commands/bootstrap.md`，再读取 `.agent/skills/bootstrap/SKILL.md`。
- 用户输入 `/commit ...`：读取 `.agent/rules/git.md`、`.agent/commands/commit.md`，再读取 `.agent/skills/git/SKILL.md`。
- 用户输入 `/deploy ...`：读取 `.agent/commands/deploy.md`，再读取 `.agent/skills/deploy/SKILL.md`。
- 用户输入 `/pr ...`：读取 `.agent/rules/git.md`、`.agent/commands/pr.md`，再读取 `.agent/skills/git/SKILL.md`。

## Codex 约束

- 小改动直接执行，小 diff，最小验证，默认不提交。
- Spec-driven 需求先讨论并形成 plan，用户确认后执行。
- 不覆盖用户手动改动，不做无关重构。
- 涉及 API 的改动必须检查并按需更新 API 文档。
- 涉及业务规则、权限、数据隔离、枚举、状态流时，必须读取并维护 `.agent/context` 下对应知识库。
- 需要 commit、push、PR 时，必须通过 `/commit` 或 `/pr` 命令路径，或由用户明确授权后读取 `.agent/skills/git/SKILL.md`。
