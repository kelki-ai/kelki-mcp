# Tutorial — Kelki in n8n and Make

Use case: a form, a chat or a ticket describes a need; an AI agent turns it into a Kelki call-back request. The person
still confirms the request from the e-mail they receive — automation never skips that step.

## n8n

1. Add an **AI Agent** node with your chat model.
2. Attach an **MCP Client Tool**:
   - Endpoint: `https://kelki.ai/mcp`
   - Server transport: **HTTP Streamable**
   - Authentication: **None**
3. System message for the agent (suggestion):

   > You help people get called back by a local professional with Kelki. Find the trade with `trouver_service`, get the
   > services, timings and consent text with `lister_prestations`, check the town with `verifier_lieu`. Use only the
   > contact details the person gives for themselves. Show the consent text and call `demander_rappel` with
   > `accord: true` only after an explicit yes. Then tell the person to confirm from the e-mail they receive.

## Make

In an **AI Agent** scenario, add the **MCP Client** module, create a connection with the URL `https://kelki.ai/mcp`
(no authentication) and select the tools `trouver_service`, `lister_prestations`, `verifier_lieu`, `demander_rappel`.

## Good practice

- Never send requests for people who did not ask: the consent text must be shown to the person and accepted by them.
- One person, one need: do not loop over lists of towns or trades.
