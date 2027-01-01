# Changelog

## Repository — 2027-01-01
- Public repository `kelki-ai/kelki-mcp`, published by Kelki.
- Documentation: getting started, how it works (diagram), full tools reference, countries and languages, FAQ.
- Tutorials: Claude, ChatGPT, Gemini CLI, Cursor / VS Code / Windsurf / Cline, Codex / Goose / Mistral, n8n / Make,
  Python and TypeScript clients, REST API, A2A.
- Five agent skills: `find-a-local-pro`, `urgent-home-repair`, `plan-a-home-project`, `business-and-advice-services`,
  `everyday-services`. Claude Code plugin 1.1.0 (server + all skills), Gemini CLI extension, `AGENTS.md`,
  ready-made `.cursor/mcp.json` and `.vscode/mcp.json`.
- Full CC BY 4.0 license text, NOTICE, SUPPORT, SECURITY, CONTRIBUTING, code of conduct, issue templates, CITATION.cff.
- No change to the server (still 1.1.1).

## 1.1.1 — 2026-12-30
- Outside France, trouver_service now uses the same search engine as the 'Describe your need' field of each kelki.ai country page (21 countries, 13 languages); a need written in English is also understood in non-English countries. No change to tools, schemas or instructions.

## 1.1.0 — 2026-12-30
- In-chat request form (MCP Apps) now works in all 21 countries and 13 languages: country and language passed at every step, translated texts, right-to-left Hebrew, national trades without a town. A2A agent card and ARD manifest in US English with the countries list. Solid-background icon.

## 1.0.0 — 2026-12-09
- `demander_rappel`: optional `precisions` (2–3 short questions and answers about the need, passed to the professional).
- Trades served remotely (scope "NATIONAL") can be requested without a town in all 21 countries.
- 21 countries, 13 languages; country version selected with `pays` and `langue`.
