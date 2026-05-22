# Agent Entry

这是所有 agent 的共享入口。目标是用最少上下文完成任务，同时在涉及业务规则和工程契约时不丢关键上下文。

## 启动步骤

1. 读取 `.agent/workflows/router.md`。
2. 根据任务类型选择 workflow。
3. 只加载 workflow 要求的 rules、context、skills。
4. 编辑文件前必须读取当前文件内容。
5. 完成后汇报改动、验证和遗留风险。

## 默认行为

- 小改动：直接执行，小 diff，最小验证，默认不提交。
- 大改动：先走 spec-driven，讨论需求，生成 spec 和 plan，用户确认后执行。
- 代码审查：走 review workflow，先列问题，不直接改。
- CI/CD、部署、浏览器测试：按 router 调用对应 skill；部署执行必须走 command。
- `/bootstrap`、`/commit`、`/deploy`、`/pr`：走 `.agent/commands/*`，再调用对应 skill。

## 必须升级到 Spec-driven 的情况

- 新功能或跨模块改动。
- API、DTO、Schema、权限、鉴权、数据隔离变化。
- 业务规则不明确。
- 改动会影响多个调用方。
- 小改动过程中发现影响面超过原判断。

## API 文档硬规则

任何改动只要涉及 API，必须检查并按需更新对应 API 文档。包括 URL、method、query、params、body、DTO、校验、响应结构、分页、错误码、权限、鉴权、Header、Cookie、上传下载、导入导出变化。

若 API 文档不存在或没有对应章节，最终报告必须明确说明。

## 业务知识库硬规则

只要任务涉及权限、数据隔离、状态流、枚举、字典、业务不变量、计费、风控、审批、组织边界等规则性业务逻辑，必须读取 `.agent/context/business.md` 和相关 `.agent/context/modules/*`。

新发现的稳定业务事实必须更新到对应知识库；不确定事实只能写入“待确认”。

## Commands And Skills

- `commands/` 是用户显式入口，适合高风险或独立动作。
- `skills/` 是具体能力包，适合被 workflow 或 command 调用。
- 高风险动作如 commit、push、PR、deploy、rollback、production restart 不允许由普通 workflow 自动触发。
