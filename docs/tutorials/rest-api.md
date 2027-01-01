# Tutorial — the Kelki REST API (partners)

The MCP server is open and needs no key. For products that need more — **request tracking, webhooks, an embedded
conversational agent, your own references** — Kelki offers a REST API.

| | |
|---|---|
| Base URL | `https://kelki.ai/api/v1` |
| Specification | [OpenAPI](https://kelki.ai/api/v1/openapi.json) |
| Developer portal | https://kelki.ai/developers/en/ |
| Authentication | `Authorization: Bearer <key>` (test keys `kk_test_…`, live keys `kk_live_…`) or OAuth 2 client credentials |

Keys are created on the developer portal. **Never** put a key in client-side code or in a public repository.

## The flow

1. **Find the trade** — `POST /trade-matches` with `{"need": "...", "country": "US", "lang": "en"}`.
2. **Get services, timings and consent text** — `GET /trades/{trade_id}`.
3. **Check the place** — `GET /places?q=Austin&country=US&lang=en` → a `place_id`.
4. **Create a draft** — `POST /requests` (with an `Idempotency-Key` header):

   ```json
   {
     "country": "US", "lang": "en",
     "trade_id": "plombier", "service": "<service from step 2>", "delay": "<timing from step 2>",
     "place_id": "<from step 3>",
     "contact": { "name": "…", "phone": "+1…", "email": "…" },
     "message": "Leak under the kitchen sink, water shut off.",
     "reference": "your-own-reference"
   }
   ```

5. **Show the draft and the consent text to the person**, then launch the confirmation —
   `POST /requests/{request_id}/confirmation` with `{"method": "email", "consent_text_version": "…", "consent_given": true}`.
   The person receives the confirmation e-mail.
6. **Follow the request** — `GET /requests/{request_id}`, `GET /requests/{request_id}/events`, or webhooks
   (`/webhook-endpoints`).

With a test key, `POST /sandbox/requests/{request_id}/simulate` moves a test request forward without reaching anyone.

## Embedded agent

`POST /agent/conversations` starts a conversation with the Agent Kelki (`first_message`, `country`, `lang`); send the
person's replies with `POST /agent/conversations/{id}/messages`. The agent asks the right questions and prepares the
request with the same consent rules.

## Rules

Same lists and rules as the website and the MCP server, in every country version. Answers never contain a
professional's contact details. The API is made to use the service, not to extract data: bounded answers and rate limits.
