# Spec-driven Workflow

用于新功能、跨模块改动、API/DTO/Schema/权限变化、业务规则不清晰的任务。

## 阶段

### 1. 需求澄清

读取：

- `.agent/rules/core.md`
- `.agent/context/project.md`
- 按需读取 `.agent/context/business.md`
- 按需读取相关 `.agent/context/modules/*`

输出：

- 明确目标。
- 明确非目标。
- 明确业务规则和待确认问题。
- 若信息不足，先问关键问题，不直接实现。

门控：

- 信息不足时，必须先提问。
- 权限、数据隔离、API 契约不明确时，禁止进入 Plan。

### 2. Spec

在 `.agent/specs/<feature>.md` 记录：

- 背景。
- 用户目标。
- 业务规则。
- 权限和数据隔离。
- API 契约要求。
- 前端交互或页面要求。
- 验收标准。
- 非目标。

门控：

- 没有 spec，禁止进入 plan。
- Spec 中涉及业务规则时，必须引用或更新相关 context module。

### 3. Plan

在 `.agent/plans/<feature>.md` 记录：

- 影响范围。
- 文件和模块。
- 任务拆分。
- 依赖顺序。
- 可并行任务。
- 验证命令。
- API 文档同步点。
- 业务知识库同步点。
- 风险和回滚方案。

Task 模型：

```yaml
tasks:
  - id: "1"
    description: "..."
    files: []
    depends_on: []
    parallel: false
    verification: "..."
```

Plan 需要用户确认后再执行，除非用户明确授权自动执行。

门控：

- Plan 未确认，禁止写业务代码。
- 每个 task 必须有文件边界、依赖关系和验证方式。

### 4. 执行

读取：

- 对应 spec。
- 对应 plan。
- `.agent/rules/coding.md`
- 按需 `.agent/rules/stack.md`
- 相关 context modules。
- 按需 `.agent/skills/*/SKILL.md`

执行规则：

- 任务间无依赖时可以并行分析；文件写入避免冲突。
- 有依赖时串行。
- 每个阶段完成后跑最小验证。
- 每个 task 完成后必须执行该 task 的 `verification`，无法执行时说明原因。
- 连续修复 3 次仍失败时停止并说明。

门控：

- Task 验证失败且无法修复时，整体状态为 `BLOCKED`。
- 两个并行 task 会编辑同一文件时，必须改为串行。

### 5. 统一验证

根据 plan 跑：

- 类型检查。
- 单元测试。
- 集成测试。
- build。
- 前端浏览器 QA。
- API 文档一致性检查。
- 最终收尾检查。

门控：

- `final-check` 任一硬门禁未通过，验收报告必须标记 `BLOCKED`。

### 6. 验收报告

最终报告包含：

- 完成的任务。
- 影响范围。
- API 文档是否已同步。
- 业务知识库是否已更新。
- 验证命令和结果。
- 遗留风险。
- 是否需要用户确认 commit/PR。

状态必须是：

- `READY`：所有门禁通过。
- `BLOCKED`：存在未通过门禁、未验证风险或待用户确认事项。

## 安全边界

以下操作必须停止并请求用户明确确认：

- 破坏性数据库操作。
- 删除数据。
- 不兼容迁移。
- 启动长运行服务。
- 杀端口或重启服务。
- 提交、推送、创建 PR。
