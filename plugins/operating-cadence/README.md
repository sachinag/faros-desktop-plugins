# Operating Cadence — a Faros Power Up

**Give every product an AI-native operating rhythm.** Run a daily reliability loop, a daily product and growth loop, and a weekly executive review. Move from ad hoc requests to evidence-backed operations that keep learning week after week.

Inspired by Elad Gil's December 17, 2026 essay, [AI 10X in 2027](https://blog.eladgil.com/p/ai-10x-in-2027), and its discussion of aggressive AI adoption, agent teams and evaluation-driven workflows. The cadence, safety model and reporting contracts are Faros's own implementation; this is not an official Elad Gil method or endorsement.

## What it does

| Mode | Result |
| --- | --- |
| Setup | A project-specific profile, permission boundaries, metrics and recurring task prompts. |
| Daily reliability | CI and releases, critical flows, data integrity, confirmed regressions and bounded fixes if explicitly authorized. |
| Daily product & growth | Rotating user journeys, accessibility, discovery, conversion, and measured experiments. |
| Weekly CEO briefing | Last seven complete days vs prior seven; shipped vs live, funnel and incident evidence, experiments, one competitor observation, top three moves and decisions. |

By default all work is read-only. Owners can separately authorize limited daily repairs, PRs, merges and releases under their existing protections. Weekly briefings never edit anything. Daily runs notify only on confirmed material problems, validated changes, or new blockers where quiet delivery is supported. Missing access or data is treated as unknown.

## Start here

Install the plugin from this repository using a compatible agent-plugin host, or install the standalone [Agent Skill](skills/operating-cadence/SKILL.md) by copying the complete `skills/operating-cadence/` directory into that host's supported skills location. The plugin has a portable Agent Plugins manifest and a Claude-style manifest; no server, hooks, network dependency or secret is bundled.

For GitHub Copilot CLI, install directly:

```sh
copilot plugin install sachinag/faros-desktop-plugins:plugins/operating-cadence
```

Or use the compatible marketplace catalog in the repository. For other hosts, use their documented local plugin import or standalone skill mechanism. A host must actually support the plugin/skill format, the relevant connected tools, and scheduling if recurring tasks are desired.

Try:

- "Use Operating Cadence to set up this repo's daily reliability and product checks and weekly CEO briefing. Start read-only and propose schedules."
- "Run the reliability lane for this project. Follow the current release runbook, and report only material exceptions."
- "Run the weekly CEO briefing for this project. Compare the last seven complete local days with the preceding seven."

Review the proposed profile before granting write permissions or setting up schedules. Keep real profiles, customer data and credentials private. The included skill contains reusable instructions and templates, not an account integration or scheduler.

## Structure

- `plugin.json`: portable Agent Plugins manifest.
- `.claude-plugin/plugin.json`: Claude-style manifest.
- `skills/operating-cadence/SKILL.md`: shared workflow and safety gates.
- `skills/operating-cadence/references/`: setup and task templates, weekly analysis, and reporting contracts.
