# Kelki skills

Agent skills that teach an AI assistant how to use the [Kelki MCP server](../README.md) well: the right steps, consent
first, no promises. They follow the open `SKILL.md` format (name + description + instructions) used by Claude, Claude
Code and other agents that support skills.

| Skill | When it is used |
|---|---|
| [`find-a-local-pro`](find-a-local-pro/SKILL.md) | Any need for a local professional, any trade — the general skill. |
| [`urgent-home-repair`](urgent-home-repair/SKILL.md) | Leaks, power cuts, locked out, broken window, no heating — safety first, then a fast call back. |
| [`plan-a-home-project`](plan-a-home-project/SKILL.md) | Renovation, roofing, insulation, garden, moving — describe the project clearly. |
| [`business-and-advice-services`](business-and-advice-services/SKILL.md) | Accountant, lawyer, translator, IT, cleaning company… — often without a town. |
| [`everyday-services`](everyday-services/SKILL.md) | Beauty at home, cleaning, appliance and car repair, lessons, events. |

All skills require the Kelki MCP server: `https://kelki.ai/mcp` (no key).

## Install

- **Claude Code**: `/plugin marketplace add kelki-ai/kelki-mcp` then `/plugin install kelki@kelki` (server + all skills).
- **Claude (claude.ai / Desktop)**: add the connector `https://kelki.ai/mcp`, then upload a skill folder in
  Settings → Capabilities → Skills.
- **Other agents**: copy the skill folder into the agent's skills directory (for example `.claude/skills/` or
  `~/.agents/skills/`), or point the agent to [`AGENTS.md`](../AGENTS.md).
