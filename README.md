<p align="center">
  <img src="assets/social-preview.png" alt="Kelki — Kelki's agent searches. A pro calls you back." width="820">
</p>

<h1 align="center">Kelki — remote MCP server, A2A agent and skills</h1>

<p align="center">
  <strong>The agentic way to reach a professional.</strong><br>
  A need written in everyday words becomes a call-back request sent to professionals of the right trade in the person's
  area — <strong>21 countries, 13 languages, 1,000+ trades</strong>. Free for the person who asks.
</p>

<p align="center">
  <a href="https://kelki.ai/mcp"><img alt="MCP remote server" src="https://img.shields.io/badge/MCP-remote%20server-111111"></a>
  <a href="docs/getting-started.md"><img alt="No API key" src="https://img.shields.io/badge/auth-no%20key-96BE6C"></a>
  <a href="docs/countries-and-languages.md"><img alt="21 countries" src="https://img.shields.io/badge/countries-21-96BE6C"></a>
  <a href="docs/countries-and-languages.md"><img alt="13 languages" src="https://img.shields.io/badge/languages-13-96BE6C"></a>
  <a href="skills/"><img alt="5 agent skills" src="https://img.shields.io/badge/agent%20skills-5-111111"></a>
  <a href="CHANGELOG.md"><img alt="Server version" src="https://img.shields.io/badge/server-1.1.1-111111"></a>
  <a href="LICENSE"><img alt="License CC BY 4.0" src="https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey"></a>
</p>

<p align="center">
  <a href="docs/getting-started.md">Getting started</a> ·
  <a href="docs/tools-reference.md">Tools</a> ·
  <a href="docs/tutorials/">Tutorials</a> ·
  <a href="skills/">Skills</a> ·
  <a href="docs/faq.md">FAQ</a> ·
  <a href="https://kelki.ai/us/en/">kelki.ai</a>
</p>

---

## Contents

- [Connect in 30 seconds](#connect-in-30-seconds)
- [What your assistant can do with Kelki](#what-your-assistant-can-do-with-kelki)
- [Tools](#tools)
- [Consent comes first](#consent-comes-first)
- [Works with](#works-with)
- [Agent skills](#agent-skills)
- [REST API and A2A](#rest-api-and-a2a)
- [Countries and languages](#countries-and-languages)
- [Fair use](#fair-use)
- [Documentation](#documentation)
- [Support](#support)

## Connect in 30 seconds

| | |
|---|---|
| **MCP endpoint** | `https://kelki.ai/mcp` |
| Transport | Streamable HTTP |
| Authentication | none — no account, no key |
| Registry name | `ai.kelki/kelki` |

```json
{ "mcpServers": { "kelki": { "type": "http", "url": "https://kelki.ai/mcp" } } }
```

```bash
# Claude Code
claude mcp add --transport http kelki https://kelki.ai/mcp
```

Step-by-step for your client: [Claude](docs/tutorials/claude.md) · [ChatGPT](docs/tutorials/chatgpt.md) ·
[Gemini CLI](docs/tutorials/gemini-cli.md) · [Cursor, VS Code, Windsurf, Cline](docs/tutorials/ide.md) ·
[Codex, Goose, Mistral](docs/tutorials/other-agents.md) · [n8n, Make](docs/tutorials/automation.md) ·
[Python / TypeScript](docs/tutorials/build-your-own-client.md).

## What your assistant can do with Kelki

> **You:** My kitchen sink is leaking in Austin. Can a plumber call me back tomorrow morning?
>
> **Assistant:** *(finds the trade, shows the services and timings, checks the town, asks for your name, phone and
> e-mail, shows the consent text)* — Shall I send the request?
>
> **You:** Yes.
>
> **Assistant:** Done. Open the e-mail from Kelki and click **"Confirm my request"**: professionals of the trade near you
> will then call you back.

Typical needs: leaks and blocked drains, power cuts, locked out, broken windows, heating and air conditioning, roofing,
renovation, painting, moving, cleaning, gardening, appliance and car repair, beauty at home, events, accountants,
lawyers, translators, IT support… More than 1,000 trades.

## Tools

| Tool | What it does | Read-only |
|---|---|---|
| `trouver_service` | Finds the trades matching a need written in any language ("leaking pipe under the sink"), with their services. | yes |
| `lister_prestations` | Services, possible timings and exact consent text of one trade, in the country version. | yes |
| `verifier_lieu` | Checks a town or postcode in the country and returns matching towns (10 at most). | yes |
| `demander_rappel` | Creates the call-back request and e-mails the person a confirmation link. | no |

Plus a prompt (`trouver_un_professionnel`) and an **in-chat request form** (MCP Apps resource `ui://kelki/demande-v1.html`).
Every tool accepts `pays` (country) and `langue` (language). Full details: [tools reference](docs/tools-reference.md).

## Consent comes first

1. The assistant collects the need, the town and the person's **own** contact details in the conversation and shows the
   **exact consent text** returned by `lister_prestations`.
2. `demander_rappel` is called only after the person's explicit yes — and it only sends an e-mail to the person.
3. **Nothing reaches a professional until the person clicks "Confirm my request"** (link valid 48 h). Without a click,
   the request and the contact details are deleted.

The assistant may ask 2–3 short questions about the need (`precisions`); questions about private matters are filtered
out by the server. How it works, with a diagram: [docs/how-it-works.md](docs/how-it-works.md).

## Works with

| Client | How |
|---|---|
| Claude (claude.ai, Desktop) | Settings → Connectors → custom connector `https://kelki.ai/mcp` |
| Claude Code | `claude mcp add --transport http kelki https://kelki.ai/mcp` or the [plugin](#agent-skills) |
| ChatGPT | Developer mode → Create connector → `https://kelki.ai/mcp` |
| Gemini CLI | `gemini extensions install https://github.com/kelki-ai/kelki-mcp` |
| OpenAI Codex | `[mcp_servers.kelki]` with `url = "https://kelki.ai/mcp"` in `~/.codex/config.toml` |
| Cursor | [`.cursor/mcp.json`](.cursor/mcp.json) |
| VS Code | [`.vscode/mcp.json`](.vscode/mcp.json) |
| Windsurf, Cline, Goose, Mistral | [tutorials](docs/tutorials/) |
| n8n, Make | MCP Client tool → `https://kelki.ai/mcp` ([tutorial](docs/tutorials/automation.md)) |
| Any MCP client | [`examples/generic-client.json`](examples/generic-client.json) · stdio bridge: `npx -y mcp-remote https://kelki.ai/mcp` |

## Agent skills

Five skills in the open `SKILL.md` format teach assistants the right steps — consent first, no promises:

| Skill | For |
|---|---|
| [`find-a-local-pro`](skills/find-a-local-pro/SKILL.md) | Any local professional, any trade |
| [`urgent-home-repair`](skills/urgent-home-repair/SKILL.md) | Leaks, power cuts, locked out — safety first |
| [`plan-a-home-project`](skills/plan-a-home-project/SKILL.md) | Renovation, roofing, garden, moving |
| [`business-and-advice-services`](skills/business-and-advice-services/SKILL.md) | Accountant, lawyer, translator, IT… |
| [`everyday-services`](skills/everyday-services/SKILL.md) | Beauty at home, cleaning, repairs, events |

This repository is also a **Claude Code plugin marketplace** (MCP server + all skills):

```
/plugin marketplace add kelki-ai/kelki-mcp
/plugin install kelki@kelki
```

…a **Gemini CLI extension** ([`gemini-extension.json`](gemini-extension.json)) and ships an [`AGENTS.md`](AGENTS.md) for
agents that read it.

## REST API and A2A

- **REST API for partners** — request tracking, webhooks, embedded Agent Kelki, sandbox:
  `https://kelki.ai/api/v1` · [OpenAPI](https://kelki.ai/api/v1/openapi.json) ·
  [developer portal](https://kelki.ai/developers/en/) · [tutorial](docs/tutorials/rest-api.md).
- **A2A agent** — [agent card](https://kelki.ai/.well-known/agent-card.json), skill `trouver-professionnel` ·
  [tutorial](docs/tutorials/a2a.md).
- Discovery: [ARD manifest](https://kelki.ai/.well-known/ard.json) · [MCP server card](https://kelki.ai/mcp/server-card) ·
  [llms.txt](https://kelki.ai/llms.txt).

## Countries and languages

🇫🇷 France · 🇧🇪 Belgium · 🇨🇭 Switzerland · 🇱🇺 Luxembourg · 🇺🇸 United States · 🇬🇧 United Kingdom · 🇨🇦 Canada ·
🇦🇺 Australia · 🇮🇪 Ireland · 🇳🇿 New Zealand · 🇩🇪 Germany · 🇦🇹 Austria · 🇳🇱 Netherlands · 🇳🇴 Norway · 🇩🇰 Denmark ·
🇸🇪 Sweden · 🇫🇮 Finland · 🇪🇸 Spain · 🇮🇹 Italy · 🇵🇹 Portugal · 🇮🇱 Israel —
in French, English, Dutch, German, Italian, Norwegian, Danish, Swedish, Finnish, Spanish, Catalan, Portuguese and Hebrew.
Codes and links: [countries and languages](docs/countries-and-languages.md).

## Fair use

The connector is made to **use** the service — one person, one need. Answers are bounded on purpose (no complete lists,
no full pagination) and rate limits apply. Bulk extraction of trades, places or professionals is not allowed.
Kelki publishes no rankings or reviews of named professionals and never promises a number of calls, a delay, a price or
a guarantee. Health trades are not offered.

Terms: https://kelki.ai/us/en/terms-of-use/ · Privacy: https://kelki.ai/us/en/privacy-policy/

## Documentation

| | |
|---|---|
| [Getting started](docs/getting-started.md) | Connect and try in 2 minutes |
| [How it works](docs/how-it-works.md) | The request flow, with a diagram |
| [Tools reference](docs/tools-reference.md) | Every tool, parameter, prompt and resource |
| [Tutorials](docs/tutorials/) | Claude, ChatGPT, Gemini CLI, IDEs, Codex, n8n, Make, your own code, REST API, A2A |
| [Countries and languages](docs/countries-and-languages.md) | 21 country versions |
| [FAQ](docs/faq.md) | Short answers |
| [Examples](examples/) | Ready-to-paste configurations and a sample session |
| [Changelog](CHANGELOG.md) | Every server and repository change |
| [Version française](README.fr.md) | Résumé en français |

## Support

A question, a problem, an idea? We answer every message — see [SUPPORT.md](SUPPORT.md).

- Issues: https://github.com/kelki-ai/kelki-mcp/issues
- Help: https://kelki.ai/us/en/contact/ · French: https://kelki.ai/fr/fr/contact/
- Developers: https://kelki.ai/developers/en/support/
- E-mail: contact@kelki.ai
- Security: [SECURITY.md](SECURITY.md)

Contributions are welcome: [CONTRIBUTING.md](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md).

---

<sub>Documentation, examples, skills and images: [CC BY 4.0](LICENSE) — see [NOTICE](NOTICE.md). The Kelki name and logo
are trademarks; the hosted services are governed by their terms of use.</sub>
