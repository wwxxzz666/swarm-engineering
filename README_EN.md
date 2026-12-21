# Swarm Engineering

[简体中文](README.md) · [Skill instructions](skills/swarm-engineering/SKILL.md) · [MITNC-1.0](LICENSE)

A Codex skill for splitting software tasks across agents while keeping file ownership, integration, and verification explicit. The skill instructions and UI metadata are in Chinese. You can ask Codex to work and report in English.

For example, a login page sends duplicate requests. One agent can reproduce the issue while another checks the API contract. A single owner edits the page. The lead then repeats the original steps and reports what changed.

## Install

Send this request to Codex after reviewing the [instructions](skills/swarm-engineering/SKILL.md).

```text
Use $skill-installer to install swarm-engineering from https://github.com/wwxxzz666/swarm-engineering/tree/main/skills/swarm-engineering
```

Alternatively, copy the `skills/swarm-engineering` directory into `$CODEX_HOME/skills/` (default `~/.codex/skills/`). Restart Codex and try a read-only request in a new chat.

```text
$swarm-engineering Review the startup path and test coverage in parallel.
Do not edit files. Report the top three issues with file locations
and reproduction steps. Respond in English.
```

## Try a change

```text
$swarm-engineering Add pagination to the orders page. Agree on the API
contract before splitting frontend and backend work. Test empty results
and page boundaries. Preserve my local edits and explain how to roll
back only this change.
```

The lead checks existing changes, coordinates one writer per file, and verifies the integrated result. For critical changes, an agent outside the implementation team reviews the diff. The final report distinguishes tested behavior from remaining gaps.

Parallel execution requires [Codex subagent support](https://developers.openai.com/codex/subagents/). Simple tasks may use one agent. Parallel work can consume more tokens, and coordination costs can outweigh time savings.

## License

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE). Review the full terms, especially Section 2, before use or redistribution. See the [author's license statement](https://github.com/wwxxzz666/open-knowledge-mitnc).
