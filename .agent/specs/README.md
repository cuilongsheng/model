# Specs

记录需求是什么。每个大需求建议一个文件：

```text
.agent/specs/<feature>.md
```

推荐结构：

```text
# Spec: <feature>

## 背景
## 目标
## 非目标
## 用户场景
## 业务规则
## 权限和数据隔离
## API 契约
## 前端交互
## 验收标准
## 待确认
```

Spec 是需求事实，不写详细实现步骤。实现步骤放 `.agent/plans/*`。
