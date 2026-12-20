# implement-tasks

A lightweight [Agent Skill](https://agentskills.io/) for implementing a list of coding tasks you've already broken down.

**A fresh context and parallel execution are separate decisions.** A dependent task can start in a fresh conversation once its inputs are ready. Two independent fixes can stay with one agent if handing them off would take longer.

## Install

Run this in your project with the [skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add Dankosik/implement-tasks
```

## Use in Codex

Invoke the skill directly with your task list or point it to an existing plan.

```text
$implement-tasks
1. Add a CSV exporter for inventory shortages.
2. Add a JSON exporter for shipping totals.
3. Register both in the existing export command. Keep the current default.
```

The agent can build the exporters in parallel while one agent owns registration. It then checks both formats through the command and verifies that the default still works.

The [skill](SKILL.md) contains only instructions. Delegation requires a host that supports subagents. The [Codex configuration](agents/openai.yaml) keeps invocation explicit.

## License

[MIT](LICENSE)
