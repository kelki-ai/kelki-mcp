# How it works

Kelki is *the agentic way to reach a professional*: a need written in everyday words becomes a call-back request sent to
professionals of the right trade in the person's area. It is free for the person who asks.

```mermaid
sequenceDiagram
    autonumber
    actor P as Person
    participant A as AI assistant
    participant K as Kelki MCP server
    participant E as Person's inbox
    participant Pro as Professionals of the trade
    P->>A: "My sink is leaking, call me back"
    A->>K: trouver_service (need, country, language)
    K-->>A: matching trades and their services
    A->>K: lister_prestations (trade)
    K-->>A: services, timings, exact consent text
    A->>K: verifier_lieu (town or postcode)
    K-->>A: matching towns
    A->>P: summary + consent text
    P->>A: explicit "yes" + own name, phone, e-mail
    A->>K: demander_rappel (accord = true)
    K->>E: confirmation e-mail (link valid 48 h)
    P->>E: clicks "Confirm my request"
    E->>Pro: request passed to professionals of the trade nearby
    Pro-->>P: call back
```

## The four promises of the connector

1. **Same lists as the website.** Trades, services, timings and consent text are the closed lists of the "Call me back"
   form of the Kelki site, in the country and language of the request.
2. **Consent first.** The assistant shows the exact consent text and sends the request only after the person's explicit
   yes. Then the person must still confirm by e-mail.
3. **Nothing without the click.** Without a click on "Confirm my request" within 48 hours, the request and the contact
   details are deleted.
4. **Made to use, not to extract.** One person, one need. Answers are bounded (no complete lists, no full pagination) and
   rate limits apply.

## What Kelki does not do

- It does not publish rankings or reviews of named professionals.
- It does not offer health trades: the assistant suggests contacting a health professional directly.
- It never promises a number of calls, a delay, a price or a guarantee.

## Where else Kelki is available

The same service, with the same rules, is available on the Kelki website (form and Agent Kelki), through the REST API for
partners ([tutorial](tutorials/rest-api.md)) and as an A2A agent ([tutorial](tutorials/a2a.md)).
