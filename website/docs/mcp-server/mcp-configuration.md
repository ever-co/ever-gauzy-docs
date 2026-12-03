---
sidebar_position: 3
---

# MCP Configuration

Configure and connect to the Ever Gauzy MCP Server.

## Environment Variables

```bash
# MCP Server Settings
MCP_SERVER_ENABLED=true
MCP_SERVER_PORT=3100
MCP_SERVER_HOST=0.0.0.0

# OAuth Configuration
MCP_OAUTH_CLIENT_ID=your-client-id
MCP_OAUTH_CLIENT_SECRET=your-client-secret
MCP_OAUTH_REDIRECT_URI=http://localhost:3100/callback

# Transport Configuration
MCP_TRANSPORT=http    # http, ws, stdio
MCP_WS_PATH=/mcp/ws
MCP_REST_PATH=/mcp/rest
```

## Client Configuration

### Claude Desktop

```json
{
  "mcpServers": {
    "ever-gauzy": {
      "url": "https://mcp.gauzy.co/sse",
      "transport": "sse",
      "headers": {
        "Authorization": "Bearer your-token"
      }
    }
  }
}
```

### VS Code (Cline / Continue)

```json
{
  "mcp.servers": {
    "ever-gauzy": {
      "url": "https://mcp.gauzy.co/mcp/rest",
      "transport": "http",
      "auth": {
        "type": "oauth2",
        "clientId": "your-client-id"
      }
    }
  }
}
```

### Stdio (Local)

Build the server from the Ever Gauzy repository (`yarn build:mcp:prod`), then
point your MCP client at the build:

```json
{
  "mcpServers": {
    "ever-gauzy": {
      "command": "node",
      "args": ["/path/to/ever-gauzy/dist/apps/mcp/index.js"],
      "env": {
        "API_BASE_URL": "http://localhost:3000",
        "GAUZY_API_TOKEN": "gzp_your-personal-api-token"
      }
    }
  }
}
```

Create the token in the Gauzy web app under **Settings → API Tokens**. The page
appears once the API runs with `GAUZY_USER_API_TOKENS_ENABLED=true`. The server
stops at start when the value is not a Gauzy token (`gzp_` followed by 43
characters).

## Related Pages

- [Ever Gauzy MCP Server](./mcp-server.md) — full guide: connecting,
  OAuth 2.0 and troubleshooting
- [MCP Overview](/mcp-server/mcp-overview) — features and capabilities
- [MCP Tool Reference](/mcp-server/mcp-tool-reference) — complete tool list
