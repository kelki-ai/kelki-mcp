# Installing the Kelki MCP server (for AI agents)

Kelki is a **remote** MCP server. Nothing to install, no API key.

- Transport: Streamable HTTP
- URL: `https://kelki.ai/mcp`

Generic client configuration:

```json
{ "mcpServers": { "kelki": { "type": "http", "url": "https://kelki.ai/mcp" } } }
```

For clients that only support stdio, use a bridge such as `mcp-remote`:

```json
{ "mcpServers": { "kelki": { "command": "npx", "args": ["-y", "mcp-remote", "https://kelki.ai/mcp"] } } }
```

Check: call `tools/list`; you should see `trouver_service`, `lister_prestations`, `verifier_lieu`, `demander_rappel`.
Always show the consent text from `lister_prestations` to the person before calling `demander_rappel`.
