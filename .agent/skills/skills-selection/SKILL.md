---
name: skills-selection
description: Use after bootstrap or stack changes to recommend enabled, optional, pending, and disabled skills for the current project.
type: skill
---

# Skills Selection Skill

## Goal

根据项目扫描结果生成当前项目允许按需使用的 skills allowlist。用户不需要理解所有 ECC 或外部能力。

## When To Use

- Bootstrap 后。
- 项目技术栈、CI、部署方式变化后。
- 引入新平台或新测试体系后。

## Starter Pack

默认允许按需使用：

- local search/read/test/lint/build。
- git read：status、diff、log。
- browser local QA。
- api-contract。
- security baseline：鉴权、权限、数据隔离、敏感信息、日志脱敏。
- test strategy。

## Project Evidence Mapping

- TypeScript 配置 -> TypeScript rules。
- React/Vue/RN/Taro/uni-app -> 对应框架规则。
- Prisma/ORM/migrations -> database migration rules。
- OpenAPI/Swagger/API docs -> api-contract。
- Cypress/Playwright/e2e -> frontend-qa/e2e。
- GitHub Actions/GitLab CI/Jenkins -> ci-debug。
- Docker/Kubernetes/PM2/systemd/cloud -> deploy。
- Sentry/Datadog/日志平台 -> observability checks inside deploy/ci-debug。

## ECC Strategy

- 不 full install。
- 只把匹配当前项目证据的 ECC rule/skill 记录为候选。
- 没有明确证据的能力放 Pending，不启用。

## Output

更新或建议更新 `.agent/skills/ALLOWLIST.md`，并在 bootstrap 报告中输出：

- Enabled skills。
- Pending skills。
- Disabled skills。
- 证据来源。
