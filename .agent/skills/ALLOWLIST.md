# Skills Allowlist

记录当前项目允许按需使用的 skill。启用不代表每次加载，只代表任务需要时允许读取对应 `SKILL.md`。

## Starter Pack

所有项目默认允许：

- `api-contract`
- `business-coding`
- `test`
- `lint-build`
- `final-check`
- `git`，仅在 `/commit`、`/pr` 或用户明确授权时

## Project-Specific Enabled

由 `/bootstrap init-rules` 根据项目探测结果生成：

- 待填写。

## Optional

按需启用：

- `architecture`
- `frontend-qa`
- `ci-debug`
- `deploy`，必须通过 `/deploy` 或用户明确授权

## Disabled

默认禁用：

- ECC full install。
- 与当前项目技术栈无关的框架规则。
- 未使用语言/平台规则全集。
- 自动生产部署、自动回滚、自动重启。

## ECC Extraction Log

如果从 ECC 或其他外部规则集中摘取内容，记录来源和落点：

| Source | Extracted | Written To | Date |
|---|---|---|---|
| 待填写 | 待填写 | 待填写 | 待填写 |
