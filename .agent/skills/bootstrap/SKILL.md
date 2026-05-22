---
name: bootstrap
description: Use for /bootstrap commands that scan a project, initialize harness rules, refresh project context, or onboard a new project.
type: skill
---

# Bootstrap Skill

## Goal

扫描项目并生成 agent harness 所需的项目上下文、技术栈规则和能力 allowlist。

## When To Use

- `/bootstrap scan --readonly`
- `/bootstrap init-rules`
- `/bootstrap refresh`
- `/bootstrap new`
- 新项目第一次接入 harness。
- 接手已有项目并需要生成规则。

## Inputs

- 模式：`scan`、`init-rules`、`refresh`、`new`。
- 可选：`--readonly`、`--stack <name>`、`--api-doc <path>`、`--overwrite`、`--codex`、`--claude`。

## Context Loading

读取：

- `.agent/entry.md`
- `.agent/commands/bootstrap.md`
- `.agent/rules/core.md`

如果已有则按需读取：

- `.agent/context/project.md`
- `.agent/rules/stack.md`
- `.agent/context/business.md`
- `.agent/context/modules/*`

不要默认加载所有业务模块。

## Workflow

1. 识别 bootstrap 模式和参数。
2. 列出项目根目录文件，识别 manifest、README、docs、CI、部署配置、API 文档线索。
3. 按配置文件推断技术栈：
   - `package.json`：Node 生态，解析 dependencies/devDependencies。
   - `tsconfig.json`：TypeScript。
   - `vite.config.*`：Vite，并结合依赖判断 React/Vue/Svelte 等。
   - `next.config.*`：Next.js。
   - `app.json`、`project.config.json`：微信小程序/Taro/uni-app 线索。
   - `pom.xml`、`build.gradle`：Java。
   - `requirements.txt`、`pyproject.toml`：Python。
   - `go.mod`：Go。
   - `Cargo.toml`：Rust。
4. 读取 README 提取项目描述。
5. 读取目录结构提取模块边界、API 层、鉴权、权限、数据隔离入口。
6. 输出推断报告；`scan --readonly` 到此结束且不写文件。
7. `init-rules` 生成或补全项目上下文、stack 规则、业务知识库基础模块。
8. `refresh` 对比现有 `.agent`，只提出补充或过时信息。
9. `new` 生成基础入口和目录。
10. 调用 `skills-selection` 生成当前项目能力 allowlist。

## Output

- 项目扫描摘要。
- 技术栈和命令摘要。
- API 文档位置。
- 业务知识库建议。
- 推荐启用 skills。
- 写入或建议修改的文件清单。

## Stop Conditions

- 不改业务代码。
- 不安装依赖。
- 不启动服务。
- 默认不覆盖人工维护内容。
- 只有显式传 `--overwrite` 时，才允许覆盖已有 `.agent` 文件。
- `--readonly` 模式禁止写文件。
