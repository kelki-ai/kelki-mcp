# Tools, prompts and resources reference

Server: `https://kelki.ai/mcp` · transport **Streamable HTTP** · **no authentication** · protocol `2025-06-18` · server
version **1.1.1**. Live schemas: call `tools/list` — this page mirrors them in plain English.

All tools accept two optional parameters that select the **country version** (lists, towns, phone format, language):

| Parameter | Values | Default |
|---|---|---|
| `pays` | `FR` `BE` `CH` `LU` `US` `GB` `CA` `AU` `IE` `NZ` `DE` `AT` `NL` `NO` `DK` `SE` `FI` `ES` `IT` `PT` `IL` | `FR` |
| `langue` | one of the country's languages on Kelki: `fr` `en` `nl` `de` `it` `nb` `da` `sv` `fi` `es` `ca` `pt` `he` | main language of the country |

Pass the **same** `pays` and `langue` to every tool of one request. See [countries and languages](countries-and-languages.md).

---

## `trouver_service` — find the right trade

Read-only · idempotent.

Finds, among Kelki's trades, those matching a need described in everyday words, **in any language**
("leaking pipe under the sink", "Rohrbruch", "coupe de cheveux à domicile"). Returns for each likely trade its
identifier (used as `metier` by the other tools), its name and its list of services, in the language of the country version.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `besoin` | string | yes | The need in the person's own words, any language. |
| `pays`, `langue` | string | no | Country version. |

## `lister_prestations` — services, timings and consent text of a trade

Read-only · idempotent.

Returns the closed lists of the "Call me back" form of the Kelki site, for one trade in one country version: its
**services** (plus "other need", described in a few words), the possible **timings** (label and detail) and the **exact
consent text** the person accepts to send the request.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `metier` | string | yes | Trade identifier returned by `trouver_service`, e.g. `plombier`. |
| `pays`, `langue` | string | no | Country version. |

## `verifier_lieu` — check a town or postcode

Read-only · idempotent.

Checks a town or a postcode in the country and returns the matching existing towns: name, postcode when known, region or
county code — the most populated first, **10 at most**. This is where the service is needed.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `ville_ou_code_postal` | string | no | Town, postcode or both: "Créteil 94000", "Berlin", "10001", "SW1A 1AA". |
| `metier` | string | no | Trade identifier (some trades are served nationally, without a town). |
| `pays`, `langue` | string | no | Country version. |

## `demander_rappel` — send a call-back request

Not read-only · not idempotent · open world (sends an e-mail).

Creates a call-back request and **e-mails the person a confirmation link**, in the language of the country version.
The request goes to one or more professionals of the trade in the person's area **only after the person clicks
"Confirm my request"** (link valid 48 h). Without a click, the request and the contact details are deleted.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `metier` | string | yes | Trade identifier from `trouver_service`. |
| `prestation` | string | yes | One service from `lister_prestations`, or its "other need" label (then `besoin_libre` is required). |
| `besoin_libre` | string | with "other need" | The need in a few words. |
| `delai` | string | yes | One timing label from `lister_prestations` (country language). |
| `ville` | string | no | Town returned by `verifier_lieu`. Optional for a trade served nationally. |
| `code_postal` | string | no | Postcode returned by `verifier_lieu` or given by the person. |
| `zone` | string | no | Region / county code returned by `verifier_lieu`. |
| `nom` | string | yes | Name of the person to call back. |
| `telephone` | string | yes | The person's phone number: national format for that country, or international (`+44 20 7946 0958`). |
| `email` | string | yes | The person's e-mail — it receives the confirmation link. |
| `message` | string | no | Free comment from the person (availability, details). |
| `precisions` | array | no | 2–3 short clarification questions and answers about the need (kind of equipment, size, access…). Never personal matters. |
| `accord` | boolean | yes | `true` only after the person explicitly accepted the consent text of `lister_prestations`. |
| `pays`, `langue` | string | no | Country version. |

---

## Prompt

| Name | Title | Arguments |
|---|---|---|
| `trouver_un_professionnel` | Get called back by a professional near me | `besoin` (required), `ville` (optional) |

## Resources

| URI | What it is |
|---|---|
| `ui://kelki/demande-v1.html` | In-chat request form (**MCP Apps**, `text/html;profile=mcp-app`): service, timing, town, contact details, consent. |
| `kelki://accord` | Consent text and how the e-mail confirmation works (`text/plain`). |

## Limits and fair use

Answers are **bounded on purpose** (no complete lists, no full pagination) and rate limits apply. The connector is made to
**use** the service — one person, one need — never to extract trades, places or professionals in bulk.
