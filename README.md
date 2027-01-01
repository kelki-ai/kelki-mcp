# Kelki — MCP server (remote)

<img src="assets/kelki-logo-400.png" alt="Kelki" width="96">

**Kelki** turns a need described in everyday words into a call-back request sent to professionals of the right trade in the
person's area — plumbers, electricians, locksmiths, roofers, accountants, lawyers, movers and 1,000+ other trades — in
**21 countries and 13 languages**. The service is free for the person who asks.

This repository contains **documentation only**: how to connect an AI assistant to the hosted Kelki MCP server. The server
itself is operated by Kelki; no code, keys or data are published here.

| | |
|---|---|
| MCP endpoint | `https://kelki.ai/mcp` (Streamable HTTP, no authentication) |
| Registry name | `ai.kelki/kelki` |
| Website | https://kelki.ai/ |
| Connector page | https://kelki.ai/us/en/mcp-connector/ · https://kelki.ai/fr/fr/connecteur-mcp/ |
| Developer portal (REST API) | https://kelki.ai/developers/en/ |
| A2A agent card | https://kelki.ai/.well-known/agent-card.json |

## Tools

| Tool | What it does | Read-only |
|---|---|---|
| `trouver_service` | Finds the trades matching a need written in any language ("leaking pipe under the sink"), with their services. | yes |
| `lister_prestations` | Returns the closed lists of one trade in a country version: services, possible timings, exact consent text. | yes |
| `verifier_lieu` | Checks a town or postcode in the country and returns the matching towns. | yes |
| `demander_rappel` | Creates the call-back request and e-mails the person a confirmation link. | no |

Every tool accepts `pays` (country code) and `langue` (language) to select the country version.

## Consent comes first

1. The assistant collects the need, the town and the person's contact details **in the conversation**, and shows the exact
   consent text returned by `lister_prestations`.
2. `demander_rappel` only sends an e-mail to the person.
3. **Nothing reaches a professional until the person clicks "Confirm my request"** in that e-mail (link valid 48 h). Without
   a click, the request and the contact details are deleted.

The assistant may ask 2–3 short questions about the need (the `precisions` field); questions about contact details or
private matters are filtered out by the server.

## Fair use

The connector is made to **use** the service — one person, one need. Answers are bounded on purpose (no complete lists,
no full pagination) and rate limits apply. Bulk extraction of trades, places or professionals is not allowed.
Terms: https://kelki.ai/us/en/terms-of-use/ · Privacy: https://kelki.ai/us/en/privacy-policy/

## Connect your assistant

See [`examples/`](examples/): Claude, ChatGPT, Cursor, VS Code, Mistral Vibe, n8n, Make, generic MCP clients, A2A.

## Claude Code plugin and skill

This repository is also a Claude Code plugin marketplace. It adds the Kelki MCP server and the
[`find-a-local-pro`](skills/find-a-local-pro/SKILL.md) skill (the steps an assistant follows, consent first):

```
/plugin marketplace add kelki-ai/kelki-mcp
/plugin install kelki@kelki
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md). The connector is maintained: each change gets a new version here and in the MCP registry.

## Help and support

A question, a problem, an idea? Write to us — we answer every message.

- Support page: https://kelki.ai/us/en/contact/ (French: https://kelki.ai/fr/fr/contact/)
- E-mail: contact@kelki.ai
- Developers: https://kelki.ai/developers/en/support/
- Security reports: see [SECURITY.md](SECURITY.md).
