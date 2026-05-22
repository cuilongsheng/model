# Small Change Workflow

用于小 bug、局部样式、类型修复、简单逻辑调整。目标是快速、低上下文、低风险完成。

## 适用条件

- 通常少于 3 个文件。
- 不新增大模块。
- 不改变数据库 Schema。
- 不改变权限边界。
- 不引入新的业务规则。

涉及 API 的小改动仍可使用本 workflow，但必须同步 API 文档。

## 启动加载

必读：

- `.agent/rules/core.md`
- `.agent/context/project.md`

按需：

- 编辑代码：`.agent/rules/coding.md`
- 技术栈实现或测试：`.agent/rules/stack.md`
- API 相关：`.agent/skills/api-contract/SKILL.md`
- 业务规则：`.agent/context/business.md` 和相关 `.agent/context/modules/*`
- 跑测试：`.agent/skills/test/SKILL.md`
- lint/build/typecheck：`.agent/skills/lint-build/SKILL.md`

## 流程

1. 确认任务是否仍属于 small change。
2. 搜索并读取相关文件。
3. 如涉及 API、业务规则、权限、数据隔离，加载对应上下文。
4. 做最小 diff。
5. 按需更新 API 文档和业务知识库。
6. 运行最小验证。
7. 汇报改动、验证、未跑命令的原因。

## 验证

优先选择最小验证：

- 单元测试。
- 类型检查。
- lint。
- build。
- 浏览器局部验证。

如果验证成本明显高，说明替代检查和残留风险。

## 禁止

- 无关重构。
- 大范围格式化。
- 覆盖用户手动改动。
- 默认提交或推送。
