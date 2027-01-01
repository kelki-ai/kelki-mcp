# Tutorial — Codex, Goose, Mistral and other agents

## OpenAI Codex (CLI and IDE)

`~/.codex/config.toml`:

```toml
[mcp_servers.kelki]
url = "https://kelki.ai/mcp"
```

The repository also ships an [`AGENTS.md`](../../AGENTS.md) that any agent reading that convention can follow.

## Goose

`goose configure` → **Add Extension** → **Remote Extension (Streamable HTTP)** → name `kelki`, URL `https://kelki.ai/mcp`.

## Mistral (Le Chat)

**Connectors → Add a connector → Custom MCP** → URL `https://kelki.ai/mcp`, no authentication.

## Any other MCP client

```json
{ "mcpServers": { "kelki": { "type": "http", "url": "https://kelki.ai/mcp" } } }
```

Stdio-only client: `npx -y mcp-remote https://kelki.ai/mcp`.
