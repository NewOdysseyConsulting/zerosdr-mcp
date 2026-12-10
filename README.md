# ZeroSDR MCP server

[ZeroSDR](https://zerosdr.ai) turns a company's website into outbound offers, measures the audience for each one, finds
the people to contact and runs the email outreach.

This repository is the public home of ZeroSDR's MCP server, `https://mcp.zerosdr.ai`: how to connect it to Claude,
ChatGPT, Cursor, Claude Code or any other MCP client, and what an assistant can do with it. The server runs at ZeroSDR;
nothing here needs to be installed. From one tree it is also a Claude Code plugin and marketplace (`.claude-plugin/`,
`.mcp.json`), a Cursor plugin (`.cursor-plugin/`, `rules/`), a LobeHub manifest (`lhm.plugin.json`), an MCP registry
entry (`server.json`) and an agent skill (`skills/zerosdr/`).

- Website: [zerosdr.ai](https://zerosdr.ai) · Pricing: [zerosdr.ai/pricing](https://zerosdr.ai/pricing)
- Documentation: [zerosdr.ai/developers/mcp](https://zerosdr.ai/developers/mcp)
- Server card (JSON): [mcp.zerosdr.ai/.well-known/mcp.json](https://mcp.zerosdr.ai/.well-known/mcp.json)

## What an assistant can do

14 tools, each working in the workspace the person approved. Every tool is annotated the MCP way (`readOnlyHint`,
`destructiveHint`, `idempotentHint`), so a client can tell a read from a change before calling. The connection cannot
launch a campaign, send an email or buy anything.

### Offers

| Tool | Reads or changes | What it does |
| --- | --- | --- |
| `list_offers` | Reads | Lists your saved offer conversations |
| `get_offer` | Reads | Reads an offer's latest draft, its history and its measured assessments |
| `create_offer` | Changes | Starts an offer conversation, from your website or from an existing assessment |
| `discuss_offer` | Changes | Builds or revises an offer in plain language |

### Measuring the audience

| Tool | Reads or changes | What it does |
| --- | --- | --- |
| `measure_offer` | Changes | Measures the audience for a saved offer revision. Uses your assessment allowance |
| `list_assessments` | Reads | Lists existing assessments |
| `get_assessment` | Reads | Reads measurement progress, audience counts, fit results and adapted offers |

### Lead search (Signals plan)

| Tool | Reads or changes | What it does |
| --- | --- | --- |
| `list_lead_search` | Reads | Says whether the workspace has lead search, the values its filters accept and its saved searches |
| `search_leads` | Reads | Finds people by filter, 25 a page. No email address is returned |
| `search_companies` | Reads | Finds companies by filter, 25 a page |
| `lookup_company` | Reads | Finds one company by name, website or LinkedIn page |
| `get_company_signals` | Reads | Reads one company's headcount, people by department, open jobs and recent hires |
| `save_search_as_icp` | Changes | Keeps a search as an ICP of a campaign, which then takes leads from it |
| `stop_saved_search` | Changes | Stops a saved search feeding its campaign |

Try:

- "List my ZeroSDR offers and show me the latest draft of the first one."
- "Find heads of finance at UK software companies with 50 to 200 employees."
- "Which departments is this company hiring in?" (with a company name or LinkedIn page)

## Connect

Sign-in is OAuth 2.1 with PKCE: when you connect, the assistant sends you to ZeroSDR to sign in with your usual login,
check the workspace and approve what the assistant may do (everything, or reading only). There is no key to paste.
ZeroSDR supports dynamic client registration, so any client that speaks MCP's authorization spec connects with the
address alone. You can disconnect at any time under MCP connections in the ZeroSDR app.

You need a ZeroSDR workspace: [start at zerosdr.ai](https://zerosdr.ai).

### Claude

1. In Claude, open **Settings → Connectors** and choose **Add custom connector**.
2. Name it **ZeroSDR** and paste `https://mcp.zerosdr.ai`.
3. Choose **Connect**, sign in to ZeroSDR and choose **Connect workspace**.

### Claude Code

```sh
claude plugin marketplace add NewOdysseyConsulting/zerosdr-mcp
claude plugin install zerosdr@zerosdr
```

Or without the plugin: `claude mcp add --transport http zerosdr https://mcp.zerosdr.ai`.

### Cursor

Add to `.cursor/mcp.json` (this repository's own copy works as is):

```json
{ "mcpServers": { "zerosdr": { "type": "http", "url": "https://mcp.zerosdr.ai" } } }
```

### ChatGPT and other clients

Add a remote MCP server (in ChatGPT, a custom connector) with the address `https://mcp.zerosdr.ai` and OAuth as the
sign-in method.

### As a skill

```sh
npx skills add NewOdysseyConsulting/zerosdr-mcp
```

## For developers and directories

- Transport: Streamable HTTP at `https://mcp.zerosdr.ai`.
- OAuth discovery: [`/.well-known/oauth-authorization-server`](https://mcp.zerosdr.ai/.well-known/oauth-authorization-server)
  and [`/.well-known/oauth-protected-resource`](https://mcp.zerosdr.ai/.well-known/oauth-protected-resource).
- Scopes: `offers:write` (read and make changes), `offers:read` (reading only).
- Privacy: [zerosdr.ai/legal/privacy-policy](https://zerosdr.ai/legal/privacy-policy) · Terms:
  [zerosdr.ai/legal/terms](https://zerosdr.ai/legal/terms)

## License

MIT, for the files in this repository. The ZeroSDR service itself is not open source.
