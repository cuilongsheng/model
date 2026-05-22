# Review Workflow

用于代码审查、PR 审查、风险排查。

## 启动加载

必读：

- `.agent/rules/core.md`
- `.agent/context/project.md`

按需：

- `.agent/rules/stack.md`
- `.agent/rules/git.md`，仅当 review 需要 git diff、PR 或分支上下文时
- `.agent/context/business.md`
- 相关 `.agent/context/modules/*`
- `.agent/skills/git/SKILL.md`，仅当需要解释 git 状态、分支或 PR 流程时

## 输出格式

先列发现的问题，按严重程度排序。每个问题包含：

- 文件和行号。
- 风险说明。
- 触发条件。
- 建议修复。

如果没有发现问题，明确说明未发现阻塞问题，并列出未覆盖的测试或残留风险。

## 原则

- 默认不直接改代码。
- 优先找 bug、回归、权限问题、数据安全问题、缺失测试。
- 不把个人风格当问题。
- 不做无关重构建议。
