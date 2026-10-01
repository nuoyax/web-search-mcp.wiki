**English** | [简体中文](Usage.zh-CN)

# Usage

The server exposes three MCP tools. Parameters, types, and defaults below are taken from the tool schemas registered in `index.js`.

## Tools

### `web_search`

Search the web across engines. Auto-selects CN or international engines based on the query language; international engines route through the configured proxy.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `query` | string (min length 1) | — | Search query. |
| `num` | integer (1–30) | `8` | Max results per engine. |
| `engine` | string | `auto` | `auto` \| `all` \| `brave` \| `wikipedia` \| `duckduckgo` \| `bing` \| `bingcn` \| `baidu` \| `sogou` \| `so` |
| `queries` | array of strings | — | Optional sub-queries to fan out and fuse (multi-query). ≤ 3 recommended. When set, `query` is only the label / cache key. |
| `allowed_domains` | array of strings | — | Keep only results whose URL host matches one of these domains. |
| `blocked_domains` | array of strings | — | Drop results whose URL host matches one of these domains. |

`engine: "auto"` picks the top two engines for the query language; `engine: "all"` fans out across every registered engine.

### `fetch_url`

Fetch a URL, strip boilerplate, and return the page content as markdown. International hosts auto-route through the proxy; CN hosts go direct.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `url` | string (URL) | — | URL to fetch. |
| `max_chars` | integer (500–50000) | `16000` | Max characters of markdown to return. |

### `deep_research`

Multi-engine deep research: fan out across engines, dedupe and rank results, fetch the top pages, then synthesize a cited markdown report.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `query` | string (min length 1) | — | Research question / query. |
| `engines` | array of strings | — | Engines to use; omit for auto-selection based on query language. |
| `num_per_engine` | integer (1–20) | `8` | Results per engine. |
| `fetch_top_k` | integer (0–10) | `4` | Number of top pages to fetch. |
| `fetch_chars` | integer (1000–20000) | `6000` | Max characters fetched per page. |
| `allowed_domains` | array of strings | — | Keep only results whose URL host matches one of these domains. |
| `blocked_domains` | array of strings | — | Drop results whose URL host matches one of these domains. |

The pipeline is: engine selection → fan-out search → Baidu redirect resolution → two-stage dedup (exact URL, then SimHash) → RRF ranking → fetch top-K → cited report.

## Search engines

| Engine value | Region | Route | Notes |
|---|---|---|---|
| `duckduckgo` | international | proxy | `html.duckduckgo.com/html/` no-key HTML endpoint |
| `brave` | international | proxy | Brave Search |
| `wikipedia` | international | proxy | Wikipedia search |
| `bing` | international | proxy | `setmkt=en-US&cc=US`; reconstructs the real URL from `<cite>` |
| `bingcn` | CN | direct | `cn.bing.com` |
| `baidu` | CN | direct | Detects CAPTCHA interstitial and errors out |
| `sogou` | CN | direct | Mobile + desktop dual fallback to dodge anti-bot |
| `so` (360) | CN | direct | `www.so.com` |

### Routing

- Queries containing CJK characters default to CN engines first; pure-Latin queries go international first.
- `engine='auto'` uses the first two engines from the language-based order; `engine='all'` fans out to every engine.
- Proxying is decided per host and re-decided on each redirect hop: CN domains go direct, international hosts go through the proxy.

## Output conventions

- Cached responses are prefixed with `_cached (age Nmin, ttl Mmin)_`.
- Fetched pages include a header with the title, URL, HTTP status, whether the proxy was used, and the TLS path (`native (undici)` or `impersonated (curl_cffi)`).
- Search results are tagged with their originating engine via `[source: …]`.
- Low-recall responses include a `needs_followup` hint suggesting query reformulation or sub-queries.

## Caching

| Site category | TTL |
|---|---|
| Search-engine result pages | 30 min |
| News aggregators | 1 h |
| Docs / API / encyclopedia | 7 d |
| Other | 6 h |

Set `CACHE_DISABLED=1` to disable caching, or `CACHE_DIR` to change the cache directory.
