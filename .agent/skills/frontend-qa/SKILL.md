---
name: frontend-qa
description: Use when browser verification, screenshots, UI interaction, responsive layout, form behavior, permissions visibility, or frontend API integration must be checked.
type: skill
---

# Frontend QA Skill

## Goal

用浏览器验证用户可见行为，而不只是验证 build 通过。

## When To Use

- 页面、组件、样式、交互、表单、权限可见性、前端 API 集成变化。
- 用户要求浏览器测试或截图。

## Context Loading

读取：

- `.agent/context/project.md`
- `.agent/rules/stack.md` 按需
- `.agent/context/business.md` 按需
- 权限或数据隔离相关 modules 按需

## Workflow

1. 确认 URL、角色、测试数据和启动命令。
2. 启动或复用 dev server；未知长运行服务先询问用户。
3. 用 Browser 或 Chrome 打开目标页面。
4. 检查 console、network、核心交互、表单校验、加载/空/错误状态。
5. 按需检查桌面和移动端视口。
6. 涉及权限和数据隔离时，对照知识库验证。

## Output

- Target URL、角色、流程。
- Console/network 结果。
- Desktop/mobile 结果。
- Findings 和复现步骤。
- Passed / Failed / Blocked。

## Stop Conditions

- 需要真实生产账号。
- 会修改生产数据。
- 需要绕过鉴权或权限控制。
