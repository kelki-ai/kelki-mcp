# Tutorial — Kelki in Cursor, VS Code, Windsurf and Cline

Kelki is handy in an IDE agent when you are building an app that needs to reach local professionals, or simply to try
the tools and see their answers.

## Cursor

`~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{ "mcpServers": { "kelki": { "url": "https://kelki.ai/mcp" } } }
```

## VS Code (GitHub Copilot agent mode)

Command palette → **MCP: Add Server** → HTTP → `https://kelki.ai/mcp`, or `.vscode/mcp.json`:

```json
{ "servers": { "kelki": { "type": "http", "url": "https://kelki.ai/mcp" } } }
```

## Windsurf

`~/.codeium/windsurf/mcp_config.json`:

```json
{ "mcpServers": { "kelki": { "serverUrl": "https://kelki.ai/mcp" } } }
```

## Cline

MCP Servers → **Remote Servers** → name `kelki`, URL `https://kelki.ai/mcp`.

## Check

Ask the agent: *"List the Kelki tools and find the trade for 'my roof leaks after the storm' in Australia."*
