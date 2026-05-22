# Codex Adapter

Codex 使用 `AGENTS.md` 作为入口，真实规则仍维护在 `.agent/`。

## 原生能力优先

优先使用 Codex 已有能力：

- 本地命令和文件搜索。
- Browser / Chrome 做前端验证。
- GitHub plugin 做 PR、review、CI 检查。
- Automations 做定时或后续跟进。
- Codex skills 做已安装能力。

## Slash-like Commands

Codex 若没有项目级原生 slash command，就按文本约定处理：

- `/bootstrap ...` -> `.agent/commands/bootstrap.md`
- `/commit ...` -> `.agent/commands/commit.md`
- `/deploy ...` -> `.agent/commands/deploy.md`
- `/pr ...` -> `.agent/commands/pr.md`

命令文件只负责入口和参数，具体执行读取对应 skill。

## 不重复造轮子

- 不实现自己的 hook engine。
- 不实现自己的 CI runner。
- 不实现自己的 graph memory。
- 工具已有能力优先，`.agent` 只补共享项目语义和流程。
