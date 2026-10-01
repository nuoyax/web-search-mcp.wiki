**English** | [简体中文](Installation.zh-CN)

# Installation

## Prerequisites

- **Node.js ≥ 18** (declared in `package.json` under `engines.node`).
- **Python 3** + `curl_cffi` — *optional*, only for TLS impersonation against protected sites:

  ```bash
  pip install curl_cffi
  ```

- A proxy reachable on `127.0.0.1:7890` (the default). Set `PROXY_URL=""` to disable proxying.

## Build

Clone the repository and install dependencies:

```bash
git clone git@github.com:nuoyax/web-search-mcp.git
cd web-search-mcp
npm install
```

The package declares two npm scripts (`package.json`):

| Script | Command |
|---|---|
| `npm start` | `node index.js` |
| `npm run dev` | `node --watch index.js` |

## Wire into an MCP client

The server speaks MCP over **stdio**. It is started as a normal Node process and controlled entirely through `command` / `args` / `env`.

### Claude Code, user level (available in all projects)

```bash
claude mcp add web-search -s user -e PROXY_URL=http://127.0.0.1:7890 \
  -- node /absolute/path/to/web-search-mcp/index.js
```

### Project-level `.mcp.json`

```json
{
  "mcpServers": {
    "web-search": {
      "command": "node",
      "args": ["/absolute/path/to/web-search-mcp/index.js"],
      "env": { "PROXY_URL": "http://127.0.0.1:7890" }
    }
  }
}
```

Use an **absolute path** to `index.js`. The repo ships a `.mcp.json` that uses the relative path `./index.js`, which works when the client's working directory is the repository root.

### Other MCP clients

Any client that supports stdio MCP servers can launch this one with the same shape: `command` = `node`, `args` = `[ "/absolute/path/to/web-search-mcp/index.js" ]`, plus the `env` variables below.

## Environment variables

| Variable | Default | Effect |
|---|---|---|
| `PROXY_URL` | `http://127.0.0.1:7890` | Proxy endpoint. An empty string disables proxying. |
| `CACHE_DISABLED` | `0` | Set to `1` to disable result caching. |
| `CACHE_DIR` | `./cache` | Cache directory. |

## Verify

```bash
node index.js          # start the MCP server (stdio)
node test-smoke.js     # smoke test every engine + fetch
```

## Recommended: disable Claude Code's built-in `WebFetch`

Claude Code ships a built-in `WebFetch` tool that fetches through claude.ai's server-side domain-safety check. On a restricted network it fails with `Unable to verify if domain … is safe to fetch … blocking claude.ai`, and it cannot use your proxy. Since this server's `fetch_url` already fetches through `127.0.0.1:7890` (and TLS-impersonates on 403), disabling the built-in tool routes Claude to `fetch_url`.

Add `WebFetch` to `permissions.deny` in `~/.claude/settings.json`:

```jsonc
{
  "permissions": {
    "deny": ["WebFetch"]
    // also common: "WebSearch" if you want web_search to fully replace it
  }
}
```

Project-only (gitignored): `.claude/settings.local.json`:

```jsonc
{ "permissions": { "deny": ["WebFetch"] } }
```

`deny` rules stack across the user → project → local layers and are honored even in `bypassPermissions` mode. Restart Claude Code after editing, and verify with `/permissions`.
