# Coding Rules

代码编辑时读取本文件。

## 用户改动保护

- 修改前读取当前文件内容。
- 如果 worktree 已有改动，识别哪些不是本轮 agent 产生的。
- 不回滚用户改动。
- 不为了统一风格重写整文件。
- 不做大范围格式化，除非用户要求或项目命令自动格式化。

## 小 Diff

- 改动范围贴近任务。
- 复用现有模式、工具函数、类型和目录结构。
- 不引入无关抽象。
- 不复制业务类型或 enum。

## Value / Code 规则

机器字段不要用中文。包括：

- `key`
- `value`
- `code`
- `type`
- `status`
- `source`
- `category`
- `role`

应使用稳定 code、变量值、枚举值或后端约定值。

中文用于展示字段，例如：

- `label`
- `name`
- `title`
- `text`
- `description`

允许例外：

- `keyword`
- `searchText`
- `query`
- 其他明确表示用户输入搜索内容的字段

示例：

```ts
// 不推荐
{ key: '已付款', value: '已付款' }

// 推荐
{ key: 'paid', value: 'paid', label: '已付款' }
{ code: 'PAID', label: '已付款' }
```

## API 和类型

- API 契约变化必须同步调用方、类型定义和 API 文档。
- 后端 DTO、Schema、响应结构变化时，前端类型和调用方必须一起检查。
- 不确定是否属于 API 变化时，按 API 变化处理。

## 安全

- 不输出 token、密码、密钥、个人敏感信息。
- 不把临时 debug 日志留在代码里。
- 不降低权限校验来绕过问题。
