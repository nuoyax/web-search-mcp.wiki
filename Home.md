**English** | [简体中文](Home.zh-CN)

# web-search MCP server

A self-hosted **web search MCP server** for Claude Code and any MCP client. It exposes three tools over MCP stdio, routes Chinese hosts directly while sending international hosts through a proxy, and applies research-backed optimizations: RRF rank fusion, SimHash near-duplicate dedup, per-host rate limiting with exponential backoff, frequency-aware disk caching, and TLS/JA3 fingerprint impersonation as a fallback for protected sites.

## Documentation

| Page | What it covers |
|---|---|
| [Installation](Installation) | Prerequisites, install/build commands, and MCP client configuration |
| [Usage](Usage) | The three MCP tools, their parameters, and the search engines |
| [FAQ](FAQ) | API keys, proxy, supported clients, rate limits, license |

## Key capabilities

- **Multi-engine search** — Chinese and international engines with automatic selection based on query language.
- **Three MCP tools** — `web_search`, `fetch_url`, and `deep_research` (fan-out, dedup, rank, fetch, cited report).
- **Auto proxy routing** — CN hosts go direct, international hosts go through the proxy; the route is re-decided per redirect hop.
- **RRF rank fusion** (`k=60`) across engines, without score normalization.
- **SimHash dedup** — 64-bit fingerprints, Hamming distance ≤ 3, merges syndicated copies across hosts.
- **Per-host token bucket + exponential backoff** — paces requests to avoid frequency-based anti-bot detection.
- **Disk cache** with frequency-aware TTL (search 30 min / news 1 h / docs 7 d).
- **TLS/JA3 impersonation** via `curl_cffi` for Cloudflare-protected sites.

## Tech stack

| Component | Detail |
|---|---|
| Runtime | Node.js ≥ 18, ES modules |
| MCP SDK | `@modelcontextprotocol/sdk` |
| HTTP | `undici` |
| HTML parsing | `cheerio`, `jsdom`, `@mozilla/readability` |
| HTML to Markdown | `turndown` |
| Schema validation | `zod` |
| Optional TLS impersonation | Python 3 + `curl_cffi` |

## Links

- Repository: <https://github.com/nuoyax/web-search-mcp>
- Model Context Protocol: <https://modelcontextprotocol.io>

## License

MIT
