# Final Check Skill

## Goal

任务结束前做统一收尾检查，避免漏文档、漏知识库、漏验证或误触发高风险动作。

## When To Use

- small-change 完成前。
- spec-driven 验收报告前。
- commit/PR 前。

## Checks

- 是否改动了 API；若是，API 文档是否同步。
- 是否发现稳定业务规则；若是，知识库是否更新。
- 是否涉及权限或数据隔离；若是，相关模块是否检查。
- 是否执行了合适的测试、lint、typecheck 或 build。
- 是否有未说明的验证缺口。
- 是否触发了 commit、push、deploy、rollback 等高风险动作；若是，是否有用户明确授权。

## Output

- Ready / Blocked。
- 已完成检查。
- 未完成检查和原因。
- 残留风险。
