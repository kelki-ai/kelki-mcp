# Tutorial — Kelki as an A2A agent

Kelki also speaks **A2A (Agent2Agent)**: another agent can delegate "find a professional and get the person called back"
to the Agent Kelki.

| | |
|---|---|
| Agent card | https://kelki.ai/.well-known/agent-card.json |
| Skill | `trouver-professionnel` |
| Agent discovery (ARD) | https://kelki.ai/.well-known/ard.json |
| MCP server card | https://kelki.ai/mcp/server-card |

## Steps

1. Fetch the agent card and read the endpoint, the skill and the supported input and output modes.
2. Send a message describing the need, with the country and language when you know them.
3. Relay the Agent Kelki's questions to the person; contact details come **from the person**.
4. The person receives the confirmation e-mail and clicks "Confirm my request".

Same consent rules as everywhere: explicit yes, then e-mail confirmation.
