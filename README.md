# Visual Explainer

A model-agnostic Agent Skill for explaining complex concepts through text, diagrams, charts and interactive simulations.

将抽象知识转化为可观察、可操作、可验证的讲解，而非为了美观强行生成图表。

## Features

- Automatically choose between prose, tables, static diagrams and interactive simulations.
- Plan learning goals, variables, invariants and mathematical models.
- Keep controls, charts and computed results synchronized.
- Adapt to the host's actual rendering capabilities.
- Check scientific accuracy, accessibility and responsive layouts.

## Installation

Clone the repository:

```bash
git clone https://github.com/YupenBob/visual-explainer.git
```

Place the cloned `visual-explainer` folder in your agent's configured skills directory, or instruct an agent to read [SKILL.md](SKILL.md) before answering relevant questions. Installation locations and activation mechanisms depend on the host.

## Try it

Ask your agent:

- 交互式讲解理想气体状态方程。
- 画图解释下丘脑—垂体—甲状腺的负反馈。
- 用逐步演示解释二分查找。

[Ideal gas law demo](examples/ideal-gas.html): download and open the HTML file locally in a browser. No dependencies or network access are required.

## Scope

This is an independently designed skill inspired by publicly observable product behavior, not an official OpenAI implementation. Inline interaction requires a compatible host renderer; the skill alone does not supply a runtime.

## License

MIT.
