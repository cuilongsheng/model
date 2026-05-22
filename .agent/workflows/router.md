# Workflow Router

先判断任务类型，再按需加载上下文。不要因为存在文件就全量读取。

## 必读最小集

每次任务只默认读取：

- `.agent/entry.md`
- `.agent/workflows/router.md`
- `.agent/rules/core.md`
- `.agent/context/project.md`

## 任务路由

### Small Change

使用 `.agent/workflows/small-change.md`。

适合：

- 少量文件改动。
- 局部 bug、样式、类型、文案、简单逻辑。
- 不改变 API、权限、Schema、业务规则。

若发现涉及 API 或业务规则，仍可继续小改动，但必须加载对应 context 并同步文档；影响面扩大时升级 spec-driven。

### Spec-driven

使用 `.agent/workflows/spec-driven.md`。

适合：

- 新功能。
- 跨前后端或跨模块。
- API、DTO、Schema、权限、鉴权、数据隔离变化。
- 业务规则需要澄清。
- 用户明确要求先 plan。

### Bootstrap

使用 `.agent/commands/bootstrap.md` 和 `.agent/skills/bootstrap/SKILL.md`。

适合：

- 新项目第一次接入 harness。
- 接手别人项目，需要扫描生成项目规范。
- 技术栈、命令、模块边界不清楚。

Bootstrap 后必须调用 `.agent/skills/skills-selection/SKILL.md`，为当前项目生成或修订 skills allowlist。

### CI Debug

使用 `.agent/skills/ci-debug/SKILL.md`。

适合：

- GitHub Actions、GitLab CI、流水线失败。
- 需要读取 CI 日志、定位失败、修复并验证。

### Deploy Debug

部署执行必须通过 `.agent/commands/deploy.md` 显式触发；部署问题排查可读取 `.agent/skills/deploy/SKILL.md`。

适合：

- 部署失败、环境变量、容器、进程、服务器日志、回滚风险。

### Frontend QA

使用 `.agent/skills/frontend-qa/SKILL.md`。

适合：

- 浏览器打开页面。
- 点击、输入、截图、移动端视口。
- 前端视觉和交互验证。

### Review

使用 `.agent/workflows/review.md`。

适合：

- 用户要求 review、检查 PR、查风险。
- 默认先列问题和证据，不直接改。

## 条件加载

- 编辑代码：读取 `.agent/rules/coding.md`。
- 提交、推送、PR、分支：读取 `.agent/rules/git.md`，再读取 `.agent/commands/commit.md` 或 `.agent/commands/pr.md`，最后读取 `.agent/skills/git/SKILL.md`。
- 技术栈实现、测试、构建：读取 `.agent/rules/stack.md`。
- 业务语义：读取 `.agent/context/business.md`。
- 模块规则：读取相关 `.agent/context/modules/*`。
- 测试：读取 `.agent/skills/test/SKILL.md`。
- lint/build/typecheck：读取 `.agent/skills/lint-build/SKILL.md`。
- API 契约和文档：读取 `.agent/skills/api-contract/SKILL.md`。
- CI：读取 `.agent/skills/ci-debug/SKILL.md`。
- 部署和日志：读取 `.agent/commands/deploy.md` 和 `.agent/skills/deploy/SKILL.md`。
- 新项目能力选择：读取 `.agent/skills/skills-selection/SKILL.md`。

## 模块路由

业务模块映射由 `.agent/context/project.md` 的“模块索引”维护。Router 不维护大表。

- 涉及鉴权/登录/会话：读取 `.agent/context/modules/auth.md`。
- 涉及角色、菜单、按钮、接口权限：读取 `.agent/context/modules/permissions.md`。
- 涉及租户、组织、机构、用户数据可见性：读取 `.agent/context/modules/data-isolation.md`。
- 涉及具体业务模块：按 `context/project.md` 的模块索引读取对应 `context/modules/*`。
