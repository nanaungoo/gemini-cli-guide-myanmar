# Module 08: MCP Server Integration 🔴 Advanced

---

## MCP Server ဆိုတာ ဘာလဲ?

**MCP (Model Context Protocol) Server** သည် Gemini CLI ကို external system / data source များနှင့် ချိတ်ဆက်ပေးသော bridge ဖြစ်ပါသည်။

### MCP Server ဖြင့် ရနိုင်သော capability များ

| Capability | ရှင်းလင်းချက် |
|-----------|----------------|
| **Tool Discovery** | Server ရှိ tool များကို auto-discover |
| **Tool Execution** | Tool များကို call ပြီး structured response ရယူ |
| **Resource Access** | File, API, report များဖတ်ခြင်း |

---

## MCP Transport Types

| Transport | Description | အသုံးပြုပုံ |
|-----------|-------------|-------------|
| **Stdio** | Subprocess stdin/stdout | Local tool / script |
| **SSE** | Server-Sent Events | Remote HTTP server |
| **Streamable HTTP** | HTTP streaming | Remote API |

---

## MCP Server Configuration

### settings.json

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "$GITHUB_TOKEN"
      },
      "trust": false,
      "timeout": 30000
    },
    "database": {
      "command": "node",
      "args": ["./db-server.js"],
      "cwd": "./servers",
      "env": {
        "DB_HOST": "$DB_HOST",
        "DB_PASSWORD": "$DB_PASSWORD"
      }
    },
    "remote-api": {
      "url": "http://localhost:8080/sse",
      "headers": {
        "Authorization": "Bearer $API_TOKEN"
      }
    }
  }
}
```

### Configuration Properties

| Property | Type | Description |
|----------|------|-------------|
| `command` | string | Executable path (Stdio transport) |
| `url` | string | SSE endpoint URL |
| `httpUrl` | string | HTTP streaming endpoint |
| `args` | string[] | Command-line arguments |
| `headers` | object | HTTP headers |
| `env` | object | Environment variables |
| `cwd` | string | Working directory |
| `timeout` | number | Request timeout (ms, default: 600000) |
| `trust` | boolean | Auto-approve tool calls (default: false) |
| `includeTools` | string[] | Allowlist specific tools |
| `excludeTools` | string[] | Exclude specific tools |

---

## MCP CLI Management

### Add Server

```bash
# Stdio-based server
gemini mcp add github npx -y @modelcontextprotocol/server-github

# HTTP-based server
gemini mcp add api-server http://localhost:3000 --transport http

# With environment variables
gemini mcp add slack node server.js --env SLACK_TOKEN=xoxb-xxx

# User scope
gemini mcp add db node db-server.js --scope user

# Include specific tools only
gemini mcp add github npx -y @modelcontextprotocol/server-github --include-tools list_repos,get_pr
```

### List Servers

```bash
gemini mcp list
```

### Remove Server

```bash
gemini mcp remove github
```

### Interactive Commands

```
/mcp reload          # MCP server restart
/mcp auth            # OAuth authentication
/mcp auth serverName # Specific server auth
```

---

## Environment Variable Expansion

MCP server configuration ထဲတွင် environment variable များကို auto-expand လုပ်ပေးပါသည်:

```json
{
  "env": {
    "API_KEY": "$MY_EXTERNAL_TOKEN",
    "LOG_LEVEL": "$LOG_LEVEL",
    "TEMP_DIR": "%TEMP%"
  }
}
```

Supported syntax:
- `$VARIABLE_NAME` — POSIX/Bash (all platforms)
- `${VARIABLE_NAME}` — POSIX/Bash (all platforms)
- `%VARIABLE_NAME%` — Windows only

---

## MCP Resources

MCP server အချို့သည် tool များအပြင် **resource** များကိုလည်း expose လုပ်ပါသည်။

### Resource Reference

```
@server://resource/path
```

ဤ syntax ဖြင့် MCP resource ကို conversation ထဲတွင် reference လုပ်နိုင်ပါသည်။

---

## Global MCP Settings

```json
{
  "mcp": {
    "allowed": ["my-trusted-server"],
    "excluded": ["experimental-server"],
    "serverCommand": "global-command"
  }
}
```

- `allowed` — Allowlist (သာသုံး)
- `excluded` — Blocklist
- `serverCommand` — Global server command

---

## OAuth 2.0 Authentication

Remote MCP server အတွက် OAuth authentication support:

### Auto-Discovery

```json
{
  "mcpServers": {
    "discoveredServer": {
      "url": "https://api.example.com/sse"
    }
  }
}
```

Gemini CLI သည်:
1. 401 response ရသောအခါ OAuth requirement detect
2. OAuth endpoint auto-discover
3. Browser ဖွင့်ပြီး user authentication
4. Token exchange
5. Secure token storage

### Limitation

- Browser access လိုအပ်ပါသည်
- Headless environment တွင် အလုပ်မလုပ်ပါ
- SSH session (X11 forwarding မပါ) တွင် အလုပ်မလုပ်ပါ

---

## Security: Environment Sanitization

Gemini CLI သည် MCP server process ထံ sensitive environment variable များကို auto-redact လုပ်ပါသည်:

### Auto-Redacted Patterns

- `GEMINI_API_KEY`, `GOOGLE_API_KEY`
- `*TOKEN*`, `*SECRET*`, `*PASSWORD*`, `*KEY*`, `*AUTH*`, `*CREDENTIAL*`
- Certificate / private key pattern များ

### Explicit Allow

MCP server ထံ specific variable ပို့လိုပါက `env` block ထဲတွင် explicitly သတ်မှတ်ပါ:

```json
{
  "env": {
    "MY_API_TOKEN": "$MY_API_TOKEN"
  }
}
```

---

## MCP Use Cases

### 1. GitHub Integration

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_TOKEN": "$GITHUB_TOKEN" }
    }
  }
}
```

```
> List all open PRs in my repository and summarize the changes
```

### 2. Database Access

```json
{
  "mcpServers": {
    "postgres": {
      "command": "node",
      "args": ["./postgres-mcp-server.js"],
      "env": { "DATABASE_URL": "$DATABASE_URL" }
    }
  }
}
```

```
> Query the users table and show me the top 10 most recent registrations
```

### 3. Slack Integration

```json
{
  "mcpServers": {
    "slack": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-slack"],
      "env": { "SLACK_TOKEN": "$SLACK_BOT_TOKEN" }
    }
  }
}
```

---

**နောက် module:** [09 - Sandboxing & Security →](./09-sandboxing.md)
