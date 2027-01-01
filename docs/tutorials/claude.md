# Tutorial — Kelki in Claude

## claude.ai and Claude Desktop

1. **Settings → Connectors → Add custom connector.**
2. Name: `Kelki` · URL: `https://kelki.ai/mcp` · no authentication.
3. In a new chat, open the tools menu and make sure **Kelki** is enabled.
4. Ask: *"My front door lock is broken in Manchester, can a locksmith call me back this afternoon?"*

## Claude Code

```bash
claude mcp add --transport http kelki https://kelki.ai/mcp
```

Or install the **Kelki plugin** (MCP server + all Kelki skills) from this repository:

```
/plugin marketplace add kelki-ai/kelki-mcp
/plugin install kelki@kelki
```

## Skills

The [skills](../../skills/) of this repository teach Claude the right steps (country, trade, service, town, consent,
e-mail confirmation). With the plugin they are installed automatically; you can also add a skill folder to your
project's `.claude/skills/`.

## What you should see

Claude calls `trouver_service`, then `lister_prestations` and `verifier_lieu`, shows you a summary and the consent text,
and calls `demander_rappel` only after your yes. Check your inbox and click **"Confirm my request"**.
