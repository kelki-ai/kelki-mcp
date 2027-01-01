# Getting started in 2 minutes

Kelki is a **remote MCP server**: nothing to install, no account, no API key.

| | |
|---|---|
| URL | `https://kelki.ai/mcp` |
| Transport | Streamable HTTP |
| Authentication | none |

## 1. Add the server to your assistant

Pick your client — each tutorial takes a minute:

- [Claude (claude.ai, Desktop, Code)](tutorials/claude.md)
- [ChatGPT](tutorials/chatgpt.md)
- [Gemini CLI](tutorials/gemini-cli.md)
- [Cursor, VS Code, Windsurf and other IDEs](tutorials/ide.md)
- [Codex, Goose and other agents](tutorials/other-agents.md)
- [n8n and Make](tutorials/automation.md)
- [Your own code (Python, TypeScript)](tutorials/build-your-own-client.md)

Generic configuration, for any MCP client:

```json
{ "mcpServers": { "kelki": { "type": "http", "url": "https://kelki.ai/mcp" } } }
```

Client that only speaks stdio? Use a bridge:

```json
{ "mcpServers": { "kelki": { "command": "npx", "args": ["-y", "mcp-remote", "https://kelki.ai/mcp"] } } }
```

## 2. Check it works

Ask your assistant to list Kelki's tools. You should see `trouver_service`, `lister_prestations`, `verifier_lieu` and
`demander_rappel` ([reference](tools-reference.md)).

## 3. Try it

> "My kitchen sink is leaking in Austin, Texas. Can someone call me back tomorrow morning?"

The assistant finds the trade, shows the services and timings, checks the town, asks for your name, phone and e-mail,
shows the consent text and — after your yes — sends the request. You receive an e-mail: **nothing reaches a professional
until you click "Confirm my request"** ([how it works](how-it-works.md)).

> Testing? Use your own name, phone and e-mail: a real e-mail is sent, and a confirmed request reaches real professionals.
