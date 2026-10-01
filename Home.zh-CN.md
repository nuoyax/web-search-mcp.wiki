[English](Home) | **简体中文**

# web-search MCP server

一个自建的 **Web 搜索 MCP server**，面向 Claude Code 和任意 MCP 客户端。它通过 MCP stdio 暴露三个工具，国内主机直连、国际主机自动走代理，并在实现中引入了多项基于论文的优化：RRF 融合排序、SimHash 近似去重、每主机限速与指数退避、频率感知的磁盘缓存，以及针对强风控站点的 TLS/JA3 指纹伪装降级。

## 文档导航

| 页面 | 内容 |
|---|---|
| [安装](Installation.zh-CN) | 前置条件、安装与构建命令、MCP 客户端配置 |
| [使用](Usage.zh-CN) | 三个 MCP 工具及其参数、搜索引擎说明 |
| [常见问题](FAQ.zh-CN) | API Key、代理、支持的客户端、限速、许可证 |

## 主要特性

- **多引擎搜索** —— 国内与国外引擎，按查询语言自动选择。
- **三个 MCP 工具** —— `web_search`、`fetch_url`、`deep_research`（扇出、去重、排序、抓取、带引用报告）。
- **代理自动路由** —— 国内主机直连，国际主机走代理；重定向时逐跳重新判定。
- **RRF 融合排序**（`k=60`）跨引擎，无需分数归一化。
- **SimHash 去重** —— 64-bit 指纹，汉明距离 ≤ 3，合并跨主机转载内容。
- **每主机令牌桶 + 指数退避** —— 控制请求频率，规避基于频率的反爬检测。
- **磁盘缓存**，频率感知 TTL（搜索 30 分钟 / 新闻 1 小时 / 文档 7 天）。
- **TLS/JA3 伪装**，经 `curl_cffi` 突破 Cloudflare 等强风控站点。

## 技术栈

| 组件 | 说明 |
|---|---|
| 运行时 | Node.js ≥ 18，ES 模块 |
| MCP SDK | `@modelcontextprotocol/sdk` |
| HTTP | `undici` |
| HTML 解析 | `cheerio`、`jsdom`、`@mozilla/readability` |
| HTML 转 Markdown | `turndown` |
| Schema 校验 | `zod` |
| 可选 TLS 伪装 | Python 3 + `curl_cffi` |

## 相关链接

- 仓库：<https://github.com/nuoyax/web-search-mcp>
- Model Context Protocol：<https://modelcontextprotocol.io>

## 许可证

MIT
