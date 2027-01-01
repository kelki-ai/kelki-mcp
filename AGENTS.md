# AGENTS.md — using Kelki from an AI agent

Kelki is the agentic way to reach a professional: it passes a person's call-back request to professionals of the trade
they need, in their area, in 21 countries and 13 languages. Free for the person.

## Connect

- MCP server: `https://kelki.ai/mcp` — Streamable HTTP, no authentication.
- Tools: `trouver_service` → `lister_prestations` → `verifier_lieu` → `demander_rappel`
  ([reference](docs/tools-reference.md)).
- Pass the same `pays` (ISO country code) and `langue` to every tool of one request.

## Workflow

1. Find the trade with `trouver_service` (the need in the person's own words, any language); the person picks one.
2. `lister_prestations`: the person picks a service and a timing; read the exact consent text.
3. `verifier_lieu`: the person picks the town if several match (some remote trades need none).
4. Name, phone and e-mail are those the person gives for themselves.
5. Show a summary and the exact consent text. Call `demander_rappel` with `accord: true` only after an explicit yes.
6. Tell the person to click "Confirm my request" in the e-mail (valid 48 h); nothing reaches a professional before.

## Never

- Promise a number of calls, a delay, a price or a guarantee.
- Send a request for someone who did not ask, or with contact details they did not give.
- Use Kelki to extract lists of trades, places or professionals.
- Offer health trades (suggest a health professional instead).

Skills with more detailed steps: [`skills/`](skills/). Support: https://kelki.ai/us/en/contact/
