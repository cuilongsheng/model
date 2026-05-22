# /deploy

手工命令，用于部署、部署前检查、部署失败排查或回滚计划。

## Usage

```text
/deploy check <env>
/deploy run <env>
/deploy logs <env>
/deploy rollback-plan <env>
```

## Required Skill

读取并执行：

```text
.agent/skills/deploy/SKILL.md
```

## Safety

- 生产部署、重启、回滚、迁移必须用户明确确认。
- 不自动修改生产环境变量。
- 不自动执行破坏性数据库操作。
- 日志和报告必须脱敏。
