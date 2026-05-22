# /pr

手工命令，用于创建或更新 Pull Request。

## Usage

```text
/pr draft
/pr ready
/pr update
```

## Required Skill

先读取 Git 硬政策：

```text
.agent/rules/git.md
```

读取并执行：

```text
.agent/skills/git/SKILL.md
```

如需检查 CI，读取：

```text
.agent/skills/ci-debug/SKILL.md
```

## Rules

- 创建 PR 前必须检查当前分支、diff、验证结果。
- 默认创建 draft PR，除非用户明确要求 ready。
- PR 描述必须包含改动范围、验证和风险。
