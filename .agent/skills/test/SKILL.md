---
name: test
description: Use when choosing or running unit, integration, e2e, regression, or local reproduction tests after code changes or CI failures.
type: skill
---

# Test Skill

## Goal

按改动风险选择最小但有效的测试。

## When To Use

- 代码修改后。
- 修复 bug 后。
- spec-driven 阶段验证。
- CI 失败本地复现。

## Context Loading

读取：

- `.agent/context/project.md`
- `.agent/rules/stack.md`
- 项目 manifest 和测试配置。

## Workflow

1. 从项目配置识别测试命令。
2. 小改动优先跑相关测试。
3. API/类型变化增加类型检查或契约测试。
4. 跨模块变化按 plan 跑更完整验证。
5. 记录命令和结果。

## Output

- 执行的测试命令。
- 结果。
- 未执行测试的原因。
- 残留风险。

## Stop Conditions

- 测试命令会修改 repo-tracked 文件。
- 需要外部服务、密钥或生产数据且未授权。
