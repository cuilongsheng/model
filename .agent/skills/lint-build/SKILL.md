---
name: lint-build
description: Use when lint, typecheck, build, code generation, or formatter-related validation is needed.
type: skill
---

# Lint Build Skill

## Goal

执行或建议 lint、typecheck、build、代码生成等工程验证。

## When To Use

- 类型或构建风险。
- 修改共享类型、API、配置、构建链路。
- 收尾验证。

## Context Loading

读取：

- `.agent/context/project.md`
- `.agent/rules/stack.md`
- manifest、tsconfig、build/lint 配置。

## Workflow

1. 识别 lint、typecheck、build 命令。
2. 优先选择与改动范围匹配的最小命令。
3. 不运行会重写文件的 formatter，除非用户明确要求。
4. 汇报命令、结果和失败原因。

## Stop Conditions

- 命令会长期运行。
- 命令会安装依赖或重写大量文件。
- 命令需要未授权网络或生产环境。
