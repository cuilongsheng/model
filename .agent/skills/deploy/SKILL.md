---
name: deploy
description: Use for /deploy commands, deployment checks, deployment logs, rollback planning, environment issues, or production release troubleshooting.
type: skill
---

# Deploy Skill

## Goal

执行部署前检查、部署问题排查、日志分析和回滚计划。

## When To Use

- `/deploy check <env>`
- `/deploy run <env>`
- `/deploy logs <env>`
- `/deploy rollback-plan <env>`
- 部署失败或线上日志排查。

## Context Loading

读取：

- `.agent/commands/deploy.md`
- `.agent/context/project.md`
- 部署配置、Docker/Kubernetes/PM2/systemd/cloud 配置。
- CI 配置和日志平台配置按需。

## Workflow

1. 确认环境和动作。
2. 检查部署方式、构建产物、配置、环境变量、迁移、日志入口。
3. `check` 只做部署前风险检查。
4. `logs` 读取并脱敏日志。
5. `run`、`rollback-plan` 涉及生产时必须用户确认。
6. 汇报风险、命令、结果和后续建议。

## Stop Conditions

- 未授权生产部署、重启、回滚、迁移。
- 未授权修改环境变量。
- 命令可能破坏数据。
