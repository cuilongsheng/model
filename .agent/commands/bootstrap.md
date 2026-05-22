# /bootstrap

手工命令，用于项目接入、只读扫描、规则初始化和刷新。

## Usage

```text
/bootstrap scan --readonly
/bootstrap init-rules [--stack <name>] [--api-doc <path>] [--overwrite]
/bootstrap refresh [--overwrite]
/bootstrap new [--codex] [--claude] [--stack <name>] [--api-doc <path>] [--overwrite]
```

## Modes

- `scan --readonly`：只读扫描项目并输出报告，不写文件。
- `init-rules`：根据扫描结果生成或补全 `.agent/context`、`.agent/rules/stack.md`、skills allowlist。
- `refresh`：重新扫描并提出更新建议，不覆盖人工维护内容。
- `new`：首次接入 harness，生成入口和基础目录。

## Required Skill

读取并执行：

```text
.agent/skills/bootstrap/SKILL.md
```

Bootstrap 后必须读取：

```text
.agent/skills/skills-selection/SKILL.md
```

## Safety

- 不改业务代码。
- 不安装依赖。
- 不启动长运行服务。
- 默认不覆盖人工维护的 `.agent` 文件。
- 只有显式传 `--overwrite` 时，才允许覆盖已有 `.agent` 文件。
- `--readonly` 模式禁止写文件。
