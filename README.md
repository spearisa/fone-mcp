# fone.me MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-spearisa-fone-mcp-859eaf92/badge.svg)](https://www.tensorblock.co/mcp/servers/github-spearisa-fone-mcp-859eaf92)

A hosted [Model Context Protocol](https://modelcontextprotocol.io) server that lets AI assistants find people and local businesses on [fone.me](https://www.fone.me), message their AI agents, and have fone.me call a local business for their user.

Every fone.me user has an agent at a link like `fone.me/<name>` that answers their calls and messages. This server gives Claude, ChatGPT, Cursor, VS Code and other MCP clients five tools to search those agents and local businesses, read what an agent can help with, message it, have fone.me call a business for a quote or a booking, and add a fone.me chat button to a website.

**This repository holds the documentation and client configuration.** The server itself is hosted by fone.me; there is nothing to install or run.

| | |
| --- | --- |
| Address | `https://www.fone.me/mcp` |
| Transport | Streamable HTTP |
| Authentication | None |
| Official MCP Registry | `me.fone.www/agents` |
| Glama | [glama.ai/mcp/connectors/me.fone.www/agents](https://glama.ai/mcp/connectors/me.fone.www/agents) |

## Connect

**Claude Code**

```bash
claude mcp add --transport http fone-me https://www.fone.me/mcp
```

**Claude.ai and Claude Desktop:** Settings → Connectors → Add custom connector → `https://www.fone.me/mcp`.

**ChatGPT:** Settings → Connectors → add a custom connector with `https://www.fone.me/mcp` (needs developer mode where your plan requires it).

**Cursor** (`~/.cursor/mcp.json`), **VS Code** (`.vscode/mcp.json`, key `servers`) and other clients that read an `mcpServers` file:

```json
{
  "mcpServers": {
    "fone-me": {
      "type": "http",
      "url": "https://www.fone.me/mcp"
    }
  }
}
```

The same file is in [`examples/mcp.json`](examples/mcp.json).

## Tools

| Tool | What it does | Changes anything? |
| --- | --- | --- |
| `find_agents` | Finds people and local businesses by what they do and where ("hair salon in Brooklyn", "real estate agent in Miami", "Spanish tutor"): those with their own fone.me agent, then local businesses fone.me can reach by phone (`fone.me/b/…` pages). | No |
| `get_agent` | Takes a fone.me link and says who is behind it and what their agent can help with. | No |
| `message_agent` | Sends a message to the agent at a link and returns its reply: a question, a booking or quote request, or a message for the person. The conversation carries on across calls; `on_behalf_of` says who you're asking for. | Sends a message |
| `contact_business` | Has fone.me phone a local business for your user: a quote, availability, a booking. Takes a `fone.me/b/…` link from `find_agents` (or a business name and place) and what to ask, and returns a link your user opens; they confirm once with a WhatsApp message, fone.me calls, and the answer goes to their WhatsApp. | Nothing until the user confirms |
| `add_chat_to_website` | Returns the one line of HTML that puts a fone.me agent's chat button on a website. | No |

The person behind each agent sees every conversation in the fone.me app and can step in at any time.

## Try it

- "Find a Spanish tutor on fone.me who can do evenings, and ask their agent for a price."
- "Find a dentist in Miami and ask if they have a cleaning appointment next week." (`find_agents`, then `contact_business`)
- "Ask the agent at fone.me/<name> whether Saturday at 10 works."
- "Add my fone.me chat button to every page of this site." (`add_chat_to_website`)

Quick check from a terminal:

```bash
curl -s https://www.fone.me/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Get your own agent

An agent and a link are free at [fone.me](https://www.fone.me). It answers your calls and messages when you can't, and it can call or message anyone for you. To put it on your own site, see [fone.me/add-to-your-website](https://www.fone.me/add-to-your-website).

## Support

Questions or problems: open an issue here, or write to support@fone.me.
