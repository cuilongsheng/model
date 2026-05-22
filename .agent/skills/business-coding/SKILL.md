---
name: business-coding
description: Use when implementing business logic, pages, components, services, API clients, permissions, data isolation, states, enums, or dictionaries.
type: skill
---

# Business Coding Skill

## Goal

在业务规则、权限、数据隔离和项目代码风格约束下实现页面、组件、服务、接口调用和业务逻辑。

## When To Use

- 实现业务功能。
- 修改页面、组件、hook、store、service。
- 处理权限、数据隔离、状态流、枚举/字典。

## Context Loading

读取：

- `.agent/rules/core.md`
- `.agent/rules/coding.md`
- `.agent/rules/stack.md`
- `.agent/context/project.md`
- `.agent/context/business.md` 按需
- 相关 `.agent/context/modules/*` 按需
- 相关 spec/plan 按需

## Workflow

1. 读取目标文件和调用方。
2. 识别业务规则和数据边界。
3. 复用已有 helper、类型、API client 和组件模式。
4. 做最小 diff。
5. 涉及 API 时调用 `api-contract`。
6. 涉及稳定业务规则时更新知识库。
7. 调用 test 或 lint-build 做验证。

## Checks

- 不覆盖用户手动改动。
- 机器字段使用 code/value/enum，不用中文。
- 中文只用于展示字段。
- 不绕过权限和统一请求层。

## Stop Conditions

- 业务规则冲突。
- 权限或数据隔离无法确认。
- 需要破坏性迁移或生产操作。
