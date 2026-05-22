# Agent Harness Template

这是一套可复制到新项目的 agent harness 模板。Codex 和 Claude Code 使用不同入口，但共享同一套 `.agent/` 上下文、规则、工作流、命令和技能。

设计目标：用工具原生能力做执行，用 `.agent/` 维护共享项目语义、知识库、门禁和工作流。不重复实现 command runner、hook engine、CI runner 或 graph memory。

## 目录

```text
AGENTS.md
CLAUDE.md
.claude/
  commands/
.agent/
  entry.md
  adapters/
  commands/
  workflows/
  rules/
  context/
  specs/
  plans/
  skills/
```

## 分层

- `workflows/`：任务路由和编排。
- `commands/`：用户显式命令入口，例如 `/bootstrap`、`/commit`、`/deploy`。
- `skills/`：具体能力包，包含 `SKILL.md`、YAML frontmatter 和可选 `scripts/`。
- `rules/`：跨任务硬规则，`<HARD-GATE>` 表示不可违反。
- `context/`：项目事实和业务知识库。
- `specs/`：需求是什么。
- `plans/`：怎么实现，包含 task 模型、依赖和验证。
- `adapters/`：Codex、Claude Code 等工具差异说明。

## 新项目使用方式

1. 将本目录内容复制到项目根目录。
2. 让 agent 读取 `AGENTS.md` 或 `CLAUDE.md`。
3. 执行 `/bootstrap scan --readonly` 查看项目扫描结果。
4. 执行 `/bootstrap init-rules`，生成或修订：
   - `.agent/context/project.md`
   - `.agent/rules/stack.md`
   - `.agent/context/business.md`
   - `.agent/context/modules/*`
   - 项目需要的 `.agent/skills/*`
   - `.agent/skills/ALLOWLIST.md`
5. Bootstrap 默认不覆盖人工维护内容；只有显式传 `--overwrite` 才允许覆盖。
6. 日常开发不需要反复 `/init`。如果已经有这套 harness，`/init` 只能作为一次性辅助扫描，不能覆盖 `.agent/`。

## 加载原则

- 不默认加载全部规则。
- 先读入口和路由，再按任务类型加载必要 rules、context、skills。
- 小改动直接执行，小 diff，最小验证，不提交。
- Spec 需求先讨论，再写 spec 和 plan，确认后执行。
- 涉及 API 的改动必须检查并按需更新 API 文档。
- 涉及权限、数据隔离、状态流、枚举、业务不变量时，必须读取并更新对应业务知识库。
- 完成前必须调用 final-check；任一硬门禁未通过，结果为 `BLOCKED`。

## 常用命令

```text
/bootstrap scan --readonly
/bootstrap init-rules
/bootstrap refresh
/commit
/pr draft
/deploy check <env>
```

`/commit`、`/pr`、`/deploy` 是显式命令入口，普通 workflow 不应自动触发。
