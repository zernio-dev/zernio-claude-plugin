# Zernio for Claude Code

Schedule, publish, and analyze social media across 18 platforms (Instagram, TikTok, X, LinkedIn, Facebook, YouTube, Threads, Pinterest, Bluesky, Google Business, Snapchat, WhatsApp, Telegram, Discord, Slack, iMessage, LINE, WeChat) directly from Claude Code, plus a unified inbox, paid ads, conversion tracking, analytics, and white-label creator campaigns. Powered by our hosted MCP server on API v2.

## Install

```
/plugin marketplace add zernio-dev/zernio-claude-plugin
/plugin install zernio@zernio
```

Then run `/mcp`, pick **zernio**, and sign in. Your browser opens the Zernio consent screen, you approve, and Claude Code stores the token. There's no API key to copy.

Already have a Zernio account? That's the one you sign in with. If you don't, create it during the flow.

## What you can do

- "List my connected social accounts" (`/zernio:accounts`)
- "Schedule a LinkedIn post for tomorrow at 9am: ..."
- "Cross-post this to X, LinkedIn, and Bluesky right now"
- "Show my unread Instagram DMs"
- "What's the best time to post this week?"
- "List my active Meta ad campaigns and their spend"
- "Create a $1 CPM creator campaign for TikTok and Reels under this user's profile and review pending clips"
- "My conversions are leaking on brand.com, fix it" (the `fix-conversion-tracking` skill: scan, install the Zernio site tag, serve it from the site's domain, forward server-side, load the pixels behind the cookie banner, verify, rescan)

## How it works

This plugin bundles a single remote MCP server, `https://mcp.zernio.com/v2/mcp` (Streamable HTTP, Zernio API v2), authenticated with OAuth 2.0 (PKCE). No local install or Python required. The server lists the most used operations as pinned tools (`list_accounts`, `create_post`, `list_conversations`...) and reaches every other API v2 operation through `search_operations` and `call_operation`, so new Zernio endpoints show up without updating the plugin.

`https://mcp.zernio.com/mcp` still serves the v1 tools (`accounts_list`, `posts_create`...) and becomes v2 on March 7, 2027. New setups should use `/v2/mcp`.

Tokens are short-lived and refresh automatically. Revoke access any time from [zernio.com/dashboard](https://zernio.com/dashboard); that kills this client alone and leaves your API keys and other integrations untouched.

### Headless and CI

`claude -p` and Agent SDK runs can't open a browser, so a machine that has never signed in can't complete OAuth. Two options:

- Sign in once interactively on that machine (`claude mcp login zernio`). The stored token refreshes on its own from then on.
- Or skip the plugin and configure the server with an API key, which needs no browser:

  ```
  claude mcp add --transport http zernio https://mcp.zernio.com/v2/mcp \
    --header "Authorization: Bearer sk_your_key"
  ```

  Create a key at [zernio.com/dashboard/api-keys](https://zernio.com/dashboard/api-keys).

## Links

- Docs: https://docs.zernio.com/mcp
- Creator campaigns guide: https://docs.zernio.com/guides/creator-campaigns-in-your-product
- Dashboard: https://zernio.com/dashboard
- Privacy policy: https://zernio.com/privacy-policy
- Support: support@zernio.com
