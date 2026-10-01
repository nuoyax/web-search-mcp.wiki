[English](Usage) | **简体中文**

# 使用

本 server 暴露三个 MCP 工具。下表中的参数、类型与默认值均取自 `index.js` 中注册的工具 schema。

## 工具

### `web_search`

跨引擎搜索网络。按查询语言自动选择国内或国际引擎；国际引擎走已配置的代理。

| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `query` | string（最小长度 1） | — | 搜索查询。 |
| `num` | integer（1–30） | `8` | 每个引擎返回的最大结果数。 |
| `engine` | string | `auto` | `auto` \| `all` \| `brave` \| `wikipedia` \| `duckduckgo` \| `bing` \| `bingcn` \| `baidu` \| `sogou` \| `so` |
| `queries` | string 数组 | — | 可选：要扇出并融合的多个子查询（多查询）。建议 ≤ 3 条。设置后 `query` 仅作为标签 / 缓存键。 |
| `allowed_domains` | string 数组 | — | 仅保留 URL 主机匹配这些域名的结果。 |
| `blocked_domains` | string 数组 | — | 丢弃 URL 主机匹配这些域名的结果。 |

`engine: "auto"` 会按查询语言选取前两个引擎；`engine: "all"` 会在所有已注册引擎上扇出。

### `fetch_url`

抓取 URL，去除样板内容，以 markdown 返回页面正文。国际主机自动走代理，国内主机直连。

| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `url` | string（URL） | — | 要抓取的 URL。 |
| `max_chars` | integer（500–50000） | `16000` | 返回 markdown 的最大字符数。 |

### `deep_research`

多引擎深度研究：跨引擎扇出、去重与排序、抓取排名靠前的页面，最后合成带引用的 markdown 报告。

| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `query` | string（最小长度 1） | — | 研究问题 / 查询。 |
| `engines` | string 数组 | — | 使用的引擎；省略则按查询语言自动选择。 |
| `num_per_engine` | integer（1–20） | `8` | 每个引擎的结果数。 |
| `fetch_top_k` | integer（0–10） | `4` | 抓取的页面数量。 |
| `fetch_chars` | integer（1000–20000） | `6000` | 每个页面抓取的最大字符数。 |
| `allowed_domains` | string 数组 | — | 仅保留 URL 主机匹配这些域名的结果。 |
| `blocked_domains` | string 数组 | — | 丢弃 URL 主机匹配这些域名的结果。 |

流水线为：引擎选择 → 扇出搜索 → 百度重定向解析 → 两阶段去重（精确 URL，再 SimHash）→ RRF 排序 → 抓取 top-K → 带引用报告。

## 搜索引擎

| 引擎值 | 区域 | 路由 | 说明 |
|---|---|---|---|
| `duckduckgo` | 国际 | 走代理 | `html.duckduckgo.com/html/` 免 key HTML 端点 |
| `brave` | 国际 | 走代理 | Brave Search |
| `wikipedia` | 国际 | 走代理 | Wikipedia 搜索 |
| `bing` | 国际 | 走代理 | `setmkt=en-US&cc=US`；从 `<cite>` 还原真实 URL |
| `bingcn` | 国内 | 直连 | `cn.bing.com` |
| `baidu` | 国内 | 直连 | 检测到验证码页时报错 |
| `sogou` | 国内 | 直连 | 移动端 + 桌面端双重兜底绕过反爬 |
| `so`（360） | 国内 | 直连 | `www.so.com` |

### 路由

- 含中日韩字符的查询默认国内引擎优先；纯拉丁字符的查询国际引擎优先。
- `engine='auto'` 使用按语言排序后的前两个引擎；`engine='all'` 在所有引擎上扇出。
- 代理按主机判定，并在每次重定向跳转时重新判定：国内域名直连，国际主机走代理。

## 输出约定

- 命中缓存的响应前缀为 `_cached (age Nmin, ttl Mmin)_`。
- 抓取的页面带有头部信息：标题、URL、HTTP 状态、是否使用代理、TLS 路径（`native (undici)` 或 `impersonated (curl_cffi)`）。
- 搜索结果通过 `[source: …]` 标注来源引擎。
- 召回率偏低时，响应会附带 `needs_followup` 提示，建议改写查询或使用子查询。

## 缓存

| 站点类型 | TTL |
|---|---|
| 搜索引擎结果页 | 30 分钟 |
| 新闻聚合 | 1 小时 |
| 文档 / API / 百科 | 7 天 |
| 其他 | 6 小时 |

设 `CACHE_DISABLED=1` 可禁用缓存，设 `CACHE_DIR` 可更改缓存目录。
