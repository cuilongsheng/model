# Skills

每个 skill 是一个能力包，包含 `SKILL.md` 和可选 `scripts/`。Workflow 负责决定何时调用 skill；command 负责手工入口；skill 负责具体怎么做。

## Standard Sections

每个 `SKILL.md` 建议包含：

- Goal
- When To Use
- Inputs
- Context Loading
- Workflow
- Checks
- Output
- Stop Conditions
- Optional Scripts

## Rules

- 不因为 skill 存在就默认加载。
- 高风险 skill 必须由 command 或用户明确授权触发。
- 脚本只做检查或辅助，不自动提交、部署、回滚或修改生产环境。
