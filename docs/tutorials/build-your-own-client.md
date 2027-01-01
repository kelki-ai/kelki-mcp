# Tutorial — call Kelki from your own code

The examples below use the official MCP SDKs and only **read-only** tools. Calling `demander_rappel` sends a real e-mail:
use it only with the real details of a person who asked for a call back (or your own, to test).

## Python

```bash
pip install mcp
```

```python
import asyncio
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

async def main():
    async with streamablehttp_client("https://kelki.ai/mcp") as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()
            tools = await session.list_tools()
            print([t.name for t in tools.tools])

            trades = await session.call_tool(
                "trouver_service",
                {"besoin": "leaking pipe under the sink", "pays": "US", "langue": "en"},
            )
            print(trades.content[0].text)

            towns = await session.call_tool(
                "verifier_lieu",
                {"ville_ou_code_postal": "Austin", "pays": "US", "langue": "en"},
            )
            print(towns.content[0].text)

asyncio.run(main())
```

## TypeScript

```bash
npm install @modelcontextprotocol/sdk
```

```ts
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

const client = new Client({ name: "my-app", version: "1.0.0" });
await client.connect(new StreamableHTTPClientTransport(new URL("https://kelki.ai/mcp")));

const { tools } = await client.listTools();
console.log(tools.map((t) => t.name));

const services = await client.callTool({
  name: "lister_prestations",
  arguments: { metier: "plombier", pays: "GB", langue: "en" },
});
console.log(services.content);
```

## Raw JSON-RPC (curl)

```bash
curl -s https://kelki.ai/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Next

- [Tools reference](../tools-reference.md) — every parameter.
- Need request tracking, webhooks or an embedded agent in your product? See the [REST API tutorial](rest-api.md).
