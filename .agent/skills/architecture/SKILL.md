---
name: architecture
description: Use when designing project architecture, module boundaries, data flow, API layers, state management, or stack-specific code organization.
type: skill
---

# Architecture Skill

## Goal

根据当前项目技术栈和业务需求设计目录、模块边界、数据流、API 层、状态管理和测试策略。

## When To Use

- 新项目初始化规则。
- 新功能需要架构设计。
- 技术栈或模块边界不清晰。
- 用户要求先设计架构。

## Context Loading

读取：

- `.agent/context/project.md`
- `.agent/rules/stack.md`
- `.agent/context/business.md` 按需
- 相关 `.agent/context/modules/*` 按需
- 对应 spec/plan 按需

## Workflow

1. 识别技术栈和平台限制。
2. 复用项目既有目录和模块风格。
3. 设计模块边界、入口、API 层、状态、组件/服务职责。
4. 明确哪些是全局规则，哪些是本需求局部设计。
5. 把稳定项目规则沉淀到 `rules/stack.md` 或业务知识库。

## Output

- 架构建议。
- 影响模块。
- 需要新增或调整的规则。
- 风险和验证方式。

## Stop Conditions

- 不引入与当前项目无关的技术栈 profile。
- 不在未确认需求时写实现代码。
