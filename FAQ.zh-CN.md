[English](FAQ) | **简体中文**

# 常见问题

### 需要 API Key 吗？

不需要。各引擎都通过公开端点查询 —— 例如 DuckDuckGo 使用的是免 key 的 `html.duckduckgo.com/html/` HTML 端点。无需配置任何 API Key 或凭据。全部环境变量只有 `PROXY_URL`、`CACHE_DISABLED`、`CACHE_DIR` 三个。

### 是自建（self-hosted）服务吗？

是。本仓库就是一个由你自己运行的 Node.js MCP server，没有托管服务，也不依赖第三方搜索 API。

### 需要代理吗？

默认需要一个位于 `http://127.0.0.1:7890` 的代理。国际引擎和主机走代理，国内主机直连（重定向时逐跳重新判定）。如果你已经开启全局 VPN，设 `PROXY_URL=""` 即可禁用代理路由。其中 DuckDuckGo 必须走代理。

### 支持哪些 MCP 客户端？

任何能启动 stdio MCP server 的客户端都可以。安装文档给出了 Claude Code 的两种接法（用户级 `claude mcp add`，或项目级 `.mcp.json`），其他客户端使用相同的 `command` / `args` / `env` 结构即可。

### 有限速吗？

server 会主动限速以规避反爬检测：每主机允许 1 个并发请求、间隔至少 120 ms；遇 429/5xx 及网络异常时按 `500·2^attempt + 随机抖动` 指数退避，最多重试 2 次，并遵循 `Retry-After` 响应头。不同主机仍可并行。网络请求超时时间为 20–25 秒。单个引擎仍可能被封 —— 例如百度偶尔返回验证码拦截页，此时该引擎报错，`deep_research` 会自动用其他引擎兜底。

### 需要装 Python 吗？

不需要，Python 3 + `curl_cffi` 是可选的。它用于对 `docs.anthropic.com` 等强风控站点做 TLS/JA3 伪装。未安装时会降级为纯 undici，这些站点会返回 403。

### 支持多少个搜索引擎？

八个：`duckduckgo`、`brave`、`wikipedia`、`bing`、`bingcn`、`baidu`、`sogou`、`so`。路由表见[使用](Usage.zh-CN)。

### 许可证是什么？

MIT。详见仓库中的 `LICENSE` 文件。

### 如何反馈 Bug 或提需求？

在 GitHub 上开 issue：<https://github.com/nuoyax/web-search-mcp/issues>。
