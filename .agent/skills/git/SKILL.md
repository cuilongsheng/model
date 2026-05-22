---
name: git
description: Use for /commit, /pr, branch work, staging, commits, pushes, pull requests, diffs, or git-related review context.
type: skill
---

# Git Skill

## Goal

安全处理 commit、push、PR 和分支相关工作。

## When To Use

- `/commit`
- `/pr`
- 用户明确要求提交、推送、创建 PR、查看 diff 或处理分支。

## Context Loading

读取：

- `.agent/rules/git.md`
- `.agent/commands/commit.md` 或 `.agent/commands/pr.md`
- git status、diff、log。
- 验证结果或最终报告。

## Workflow

1. 检查 `git status`。
2. 查看相关 diff。
3. 查看近期提交信息风格。
4. 只 stage 本次相关文件。
5. 不提交密钥、`.env`、临时产物。
6. 提交或 PR 前确认验证状态。
7. PR 描述包含改动范围、验证和风险。

## Forbidden

- `git add .`
- `git add -A`
- force push。
- amend。
- reset/checkout 回滚用户改动。
- `--no-verify`。

除非用户明确要求并理解风险。
