**English** | [简体中文](FAQ.zh-CN)

# FAQ

### Does it require API keys?

No. The engines are queried through public endpoints — for example DuckDuckGo is accessed via the no-key `html.duckduckgo.com/html/` HTML endpoint. There are no API keys or credentials to configure. The only environment variables are `PROXY_URL`, `CACHE_DISABLED`, and `CACHE_DIR`.

### Is it self-hosted?

Yes. The repository is a Node.js MCP server you run yourself. There is no hosted service and no third-party search API.

### Does it need a proxy?

By default it expects a proxy at `http://127.0.0.1:7890`. International engines and hosts are routed through the proxy, while Chinese hosts go direct (routing is re-decided on each redirect hop). If you already have a global VPN, set `PROXY_URL=""` to disable proxy routing. DuckDuckGo specifically requires the proxy.

### Which MCP clients work?

Any client that can launch a stdio MCP server. Installation documents Claude Code (user-level via `claude mcp add`, or project-level via `.mcp.json`), and the same `command` / `args` / `env` shape applies to other clients.

### Are there rate limits?

The server self-throttles to avoid anti-bot detection: per host it allows 1 concurrent request with at least a 120 ms interval, applies exponential backoff (`500·2^attempt + jitter`, up to 2 retries) on 429/5xx and network errors, and honors the `Retry-After` header. Different hosts still run in parallel. Network requests time out in 20–25 s. Individual engines can still block the server — for example Baidu occasionally returns a CAPTCHA interstitial, in which case that engine errors and `deep_research` falls back to the others.

### Is Python required?

No, Python 3 with `curl_cffi` is optional. It enables TLS/JA3 impersonation for hard-case sites such as `docs.anthropic.com`. Without it, the server degrades to undici-only and those protected sites return 403.

### How many search engines are supported?

Eight: `duckduckgo`, `brave`, `wikipedia`, `bing`, `bingcn`, `baidu`, `sogou`, and `so`. See [Usage](Usage) for the routing table.

### What is the license?

MIT. See the `LICENSE` file in the repository.

### How do I report bugs or request features?

Open an issue on GitHub: <https://github.com/nuoyax/web-search-mcp/issues>.
