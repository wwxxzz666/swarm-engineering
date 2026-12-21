# Swarm Engineering

[简体中文](README.md) · [Skill instructions](skills/swarm-engineering/SKILL.md) · [MITNC-1.0](LICENSE)

A framework-agnostic Agent Skill for software engineering. The lead agent splits work by dependency, assigns one writer per file, integrates changes, verifies behavior, and explains how to roll back the changes. The instructions are in Chinese. Ask your agent to report in English if needed.

For example, a login page sends duplicate requests. One agent can reproduce the issue while another checks the API contract. A single owner edits the page. The lead then repeats the original steps and reports what changed.

## Compatibility

The workflow lives in [SKILL.md](skills/swarm-engineering/SKILL.md) and follows the [Agent Skills format](https://agentskills.io/specification). Other tools can read it without the optional Codex UI metadata in `agents/openai.yaml`.

| Host | Project installation directory | Verification |
| --- | --- | --- |
| [OpenCode](https://opencode.ai/docs/skills/) | `.opencode/skills/swarm-engineering/` | Directory documented by the host. Untested here. |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.gemini/skills/swarm-engineering/` | Directory documented by the host. Untested here. |
| [Codex](https://developers.openai.com/codex/subagents/) | See user installation below | Installed from GitHub and compared files. No cross-project end-to-end test. |

**Loading a skill and running agents in parallel are separate capabilities.** Parallel work requires a host that can spawn agents, coordinate them, and collect results. A single agent can still investigate, implement, test, and check its own work sequentially. Self-review does not count as independent review.

## Install

Choose one method. For manual installation, copy the entire [skills/swarm-engineering](skills/swarm-engineering) directory, including LICENSE. Check that the installed path ends in `swarm-engineering/SKILL.md`.

### OpenCode and Gemini CLI

Use the project path in the table or install once for both tools at `.agents/skills/swarm-engineering/` in the project or `~/.agents/skills/swarm-engineering/` for your account. Reopen the project or run `/skills reload` in Gemini CLI.

### Codex

Send this request to Codex.

```text
Use $skill-installer to install swarm-engineering from https://github.com/wwxxzz666/swarm-engineering/tree/main/skills/swarm-engineering
```

Alternatively, copy the `skills/swarm-engineering` directory into `$CODEX_HOME/skills/` (default `~/.codex/skills/`). Restart Codex and type `$swarm-engineering` in a new chat.

### Other tools and custom agents

Register the folder according to your host's Agent Skills documentation. For a custom agent, read the name and description, load the body when relevant, and map delegation, waiting, and result collection to your own tools. Without a skill loader, supply the body as task instructions manually.

## Try a read-only task

Select the skill using your host's controls or reference it by name.

```text
Use swarm-engineering to review the startup path and test coverage in parallel.
Do not edit files. Report the top three issues with file locations
and reproduction steps. Respond in English.
```

## Try a change

```text
Use swarm-engineering to add pagination to the orders page. Agree on the API
contract before splitting frontend and backend work. Test empty results
and page boundaries. Preserve my local edits and explain how to roll
back only this change.
```

The lead checks existing changes, coordinates one writer per file, and verifies the integrated result. For critical changes, an agent outside the implementation team reviews the diff. The final report distinguishes tested behavior from remaining gaps.

Simple tasks may use one agent. Parallel work can consume more tokens, and coordination costs can outweigh time savings.

## License

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE). Review the full terms, especially Section 2, before use or redistribution. See the [author's license statement](https://github.com/wwxxzz666/open-knowledge-mitnc).
