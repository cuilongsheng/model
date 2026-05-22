# /commit

手工命令，用于提交本次相关改动。

## Usage

```text
/commit
/commit --message "<message>"
/commit --dry-run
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

## Rules

- 只 stage 本次相关文件。
- 不使用 `git add .` 或 `git add -A`，除非用户明确要求。
- 不提交 `.env`、密钥、临时产物。
- `--dry-run` 只输出将提交的文件和建议 message，不执行提交。
- 提交前必须检查验证结果；未验证时在提交说明前向用户确认。
