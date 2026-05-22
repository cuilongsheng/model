---
name: final-check
description: Use before completing any change, spec-driven task, commit, or PR to block missing API docs, knowledge updates, validation, or authorization.
type: skill
---

# Final Check Skill

## Goal

任务结束前做统一收尾检查，避免漏文档、漏知识库、漏验证或误触发高风险动作。

任一硬门禁未通过，结果必须是 `BLOCKED`，不能用“基本完成”替代。

## When To Use

- small-change 完成前。
- spec-driven 验收报告前。
- commit/PR 前。

## Checks

- 是否改动了 API；若是，API 文档是否同步。
- 是否发现稳定业务规则；若是，知识库是否更新。
- 是否涉及权限或数据隔离；若是，相关模块是否检查。
- 是否执行了合适的测试、lint、typecheck 或 build。
- 是否展示了验证命令和关键输出，或明确说明无法运行原因。
- 是否有未说明的验证缺口。
- 是否触发了 commit、push、deploy、rollback 等高风险动作；若是，是否有用户明确授权。

## <HARD-GATE> Block Conditions

以下任一情况必须输出 `BLOCKED`：

- API 相关改动未检查或未同步 API 文档。
- 稳定业务规则变更未更新知识库。
- 权限、鉴权、数据隔离变更未读取相关 context module。
- 没有验证输出，也没有可接受的未验证说明。
- 高风险动作缺少用户明确授权。
- 存在破坏性数据库或生产操作风险未确认。

## Output

- `READY` / `BLOCKED`。
- 已完成检查。
- 未完成检查和原因。
- 验证命令和关键输出。
- 残留风险。
