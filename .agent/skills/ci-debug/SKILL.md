---
name: ci-debug
description: Use when CI checks, GitHub Actions, GitLab CI, Jenkins, PR checks, or pipeline logs fail and need diagnosis.
type: skill
---

# CI Debug Skill

## Goal

分析 CI 失败、定位原因、修复并验证。

## When To Use

- GitHub Actions、GitLab CI、Jenkins 或其他流水线失败。
- PR checks 失败。

## Context Loading

读取：

- `.agent/context/project.md`
- `.agent/rules/stack.md` 按需
- CI 配置文件和失败日志。
- `.agent/skills/test/SKILL.md` 或 `.agent/skills/lint-build/SKILL.md` 按需。

## Workflow

1. 获取失败 check、job、step 和日志。
2. 判断失败类型：环境、依赖、lint、typecheck、test、build、deploy。
3. 本地复现最小命令。
4. 修复代码或配置。
5. 跑相关验证。
6. 汇报原因、修复和验证结果。

## Stop Conditions

- 需要密钥或外部服务权限。
- 需要重跑昂贵或生产相关流水线。
- 失败由外部服务故障导致，代码无法修复。
