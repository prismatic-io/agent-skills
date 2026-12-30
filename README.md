<div align="center">
  <img src="https://prismatic.io/favicon-48x48.png" alt="Prismatic" />
  <h1>Prismatic Agent Skills</h1>
</div>

These skills help AI coding assistants work with [Prismatic](https://prismatic.io/docs/). Use them to build connectors and integrations, migrate existing integrations to Prismatic, embed Prismatic in your app, and troubleshoot your environment. You can install each skill on its own, and all of them use the [Agent Skills format](https://agentskills.io/specification).

[![skills.sh](https://skills.sh/b/prismatic-io/agent-skills)](https://skills.sh/prismatic-io/agent-skills)

## Available skills

| Skill | Purpose |
| --- | --- |
| [orby](skills/orby/SKILL.md) | Explore, operate, and troubleshoot Prismatic environments, and coordinate tasks that involve the other skills. |
| [prismatic-components](skills/prismatic-components/SKILL.md) | Build and update custom connectors for use in low-code integrations. |
| [prismatic-integrations](skills/prismatic-integrations/SKILL.md) | Build and update code-native integrations, then verify them with local checks and test runs in Prismatic. |
| [prismatic-migrate](skills/prismatic-migrate/SKILL.md) | Move existing integrations to Prismatic from vendor exports, workflow projects, or custom code. |
| [prismatic-embedded](skills/prismatic-embedded/SKILL.md) | Embed Prismatic's marketplace and other screens in a web app, using the embedded SDK and tokens signed by your backend. |

## Installation

To use the skills, you need Node.js, npm, and the [Prism CLI](https://prismatic.io/docs/cli/) v11 or later, logged in to your Prismatic account. See the [full prerequisites](https://prismatic.io/docs/agent-skills/#prerequisites).

Run this command, then choose the skills you want and the assistant you use:

```sh
npx skills add prismatic-io/agent-skills
```

Once the skills are installed, describe what you want to do, and your assistant can select the relevant skill. For example:

```text
Show me the last 10 failed executions in Prismatic and help me understand what went wrong.
```

Run `npx skills update` to update installed skills. See the [skills CLI](https://github.com/vercel-labs/skills) for other installation options.

## Documentation

- [Prismatic agent skills](https://prismatic.io/docs/agent-skills/): supported assistants, prerequisites, and what each skill does
- [Custom connectors](https://prismatic.io/docs/custom-connectors/)
- [Code-native integrations](https://prismatic.io/docs/integrations/code-native/)
- [Embedding Prismatic](https://prismatic.io/docs/embed/)
- [Documentation for LLMs](https://prismatic.io/docs/ai/prismatic-docs/): `llms.txt` and Markdown copies of every docs page

## Related repositories

- [spectral](https://github.com/prismatic-io/spectral): TypeScript SDK for connectors and code-native integrations
- [prism](https://github.com/prismatic-io/prism): the Prism CLI, which the skills use to work with Prismatic
- [embedded](https://github.com/prismatic-io/embedded): SDK for embedding Prismatic in your app
- [examples](https://github.com/prismatic-io/examples): example connectors, integrations, and scripts

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development, evaluations, and releases.

## License

This repository is [MIT licensed](LICENSE).
