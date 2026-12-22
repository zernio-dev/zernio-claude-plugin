# Installing the Zernio MCP server (for AI agents such as Cline)

Zernio's MCP server is hosted. There is nothing to clone, build or run locally.

- Endpoint: `https://mcp.zernio.com/v2/mcp` (Zernio API v2; `https://mcp.zernio.com/mcp` still serves v1 and becomes v2 on March 7, 2027)
- Transport: Streamable HTTP
- Auth: OAuth 2.1 (PKCE, dynamic client registration) or an API key sent as `Authorization: Bearer <key>`

## Steps

1. Ask the user for a Zernio API key. They can create one at https://zernio.com/dashboard/api-keys (sign-up is free). Keys start with `sk_`.
2. Add this entry to the MCP settings file (for Cline: `cline_mcp_settings.json`), pasting the key itself in place of `sk_your_key`:

```json
{
  "mcpServers": {
    "zernio": {
      "type": "streamableHttp",
      "url": "https://mcp.zernio.com/v2/mcp",
      "headers": {
        "Authorization": "Bearer sk_your_key"
      },
      "disabled": false
    }
  }
}
```

3. Reload the MCP servers. The tool list comes from the server, so no further setup is needed. Operations without a tool of their own run through `search_operations` and `call_operation`.
4. Check the connection by calling the `list_accounts` tool. It returns the social accounts connected to the user's Zernio workspace (it may be empty for a new account; the user connects accounts at https://zernio.com/dashboard).

If the client supports MCP OAuth, the `headers` block can be left out: the client opens a browser and the user signs in with their Zernio account instead.

## What the server does

Unified API for AI agents: publish and schedule posts across 18 social platforms, manage a unified inbox (DMs and comments), SMS, WhatsApp, calls, paid ads, conversion tracking, analytics, and white-label creator campaigns.

Docs: https://docs.zernio.com/mcp/setup
