# Git Rules

Git 硬政策。执行流程见 `.agent/skills/git/SKILL.md`。

## <HARD-GATE> Git Gate

- 默认不提交、不推送、不创建 PR。
- `/commit`、`/pr` 或用户明确授权后，才允许执行写入型 git 操作。
- 禁止 `git add .`、`git add -A`，除非用户明确要求。
- 禁止 force push、amend、reset/checkout 回滚用户改动、`--no-verify`，除非用户明确要求并理解风险。
- 禁止提交 `.env`、credentials、密钥、临时产物和构建缓存。

## 提交前

1. 检查 `git status`。
2. 查看相关 `git diff`。
3. 查看近期提交信息风格。
4. 只 stage 本次相关文件。
5. 确认验证结果，或在提交前说明未验证原因。

## 项目分支配置

由 bootstrap 或用户填写：

- 默认分支：
- 工作分支前缀：
- PR 目标分支：
- 提交信息格式：
- CI 必过检查：
