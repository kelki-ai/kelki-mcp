# Tutorial — Kelki in Gemini CLI

## Install as an extension (recommended)

This repository is a Gemini CLI extension (`gemini-extension.json` + `GEMINI.md`):

```bash
gemini extensions install https://github.com/kelki-ai/kelki-mcp
```

## Or add the server by hand

In `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "kelki": { "httpUrl": "https://kelki.ai/mcp" }
  }
}
```

Start `gemini`, type `/mcp` to check that the four Kelki tools are listed, then describe your need.
