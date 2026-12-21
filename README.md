# Lyssna

Cursor plugin that connects agents to [Lyssna](https://lyssna.com) through the official Lyssna [Model Context Protocol](https://modelcontextprotocol.io/) server.

From chat, you can:

- Explore study results, summarize responses, and search across transcripts.
- Draft usability tests, surveys, and interview studies, and edit existing drafts.
- Check whether the Lyssna panel can fill your audience, and turn on a recruitment link to invite your own participants.

## Install

1. Open **Cursor Settings → Plugins**.
2. Search for **Lyssna**.
3. Click **Install**, then complete the Lyssna sign-in prompt.

Or run `/add-plugin lyssna` in chat.

## MCP

```json
{
  "mcpServers": {
    "lyssna": {
      "type": "http",
      "url": "https://mcp.lyssna.com/mcp",
      "auth": {
        "CLIENT_ID": "lyssna-cursor"
      }
    }
  }
}
```

Auth is OAuth 2.0 with PKCE against your Lyssna account. The client ID above is a pre-registered public client, so there is no secret to configure; Cursor opens the Lyssna consent screen when the plugin connects.

## Notes

- The Lyssna MCP is available on all plans, including Free. An account admin can turn it off for the whole account from **Settings → Feature access**.
- Tool calls run as the Lyssna user who authorizes the connection and follow that user's existing Lyssna permissions.
- New studies are saved as drafts for you to review in Lyssna. Agents can only create and edit studies while an admin has **Write access** turned on in **Settings → Feature access**, and viewers always have read-only access.
- Turning on a recruitment link launches the study. Agents never place Lyssna panel orders: you review and place those in Lyssna.
- Disconnect at any time from **Settings → Profile → Lyssna MCP** in Lyssna.

## Docs

- Lyssna MCP guide: https://help.lyssna.com/en/articles/16071364-lyssna-mcp-server
- Server URL: https://mcp.lyssna.com/mcp

## License

MIT
