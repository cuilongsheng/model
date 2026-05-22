---
name: api-contract
description: Use when any API route, request, response, DTO, validation, auth, header, cookie, upload/download, import/export, or API documentation changes.
type: skill
---

# API Contract Skill

## Goal

确保 API 代码、类型、调用方和文档一致。

## When To Use

任何 API 相关改动，包括 URL、method、query、params、body、DTO、校验、响应结构、分页、错误码、权限、鉴权、Header、Cookie、上传、下载、导入、导出。

## Context Loading

读取：

- `.agent/context/project.md` 中的 API 文档位置。
- `.agent/context/business.md` 按需。
- 相关 `.agent/context/modules/*`。
- 前后端 API 调用方、DTO、类型、controller/service/client。

## Workflow

1. 定位 API 文档位置和对应章节。
2. 对比后端契约、前端调用、共享类型和文档。
3. 同步 URL、method、参数、body、响应、错误码、权限和示例。
4. 如果文档不存在或没有对应章节，在最终报告明确说明。
5. 建议或执行相关类型检查和测试。

## Output

- API 契约变化摘要。
- 已同步的文档位置。
- 前后端调用方检查结果。
- 未能同步的原因。

## Stop Conditions

- API 权限边界不明确。
- 文档源不明确且无法从项目中发现。
