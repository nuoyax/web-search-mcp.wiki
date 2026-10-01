[English](Installation) | **简体中文**

# 安装

## 前置条件

- **Node.js ≥ 18**（`package.json` 的 `engines.node` 中有声明）。
- **Python 3** + `curl_cffi` —— *可选*，仅用于对强风控站点的 TLS 伪装：

  ```bash
  pip install curl_cffi
  ```

- 一个可访问的代理，默认位于 `127.0.0.1:7890`。设 `PROXY_URL=""` 可禁用代理。

## 构建

克隆仓库并安装依赖：

```bash
git clone git@github.com:nuoyax/web-search-mcp.git
cd web-search-mcp
npm install
```

`package.json` 中定义了两个 npm 脚本：

| 脚本 | 命令 |
|---|---|
| `npm start` | `node index.js` |
| `npm run dev` | `node --watch index.js` |

## 接入 MCP 客户端

本 server 通过 **stdio** 传输 MCP 协议，作为一个普通 Node 进程启动，完全由 `command` / `args` / `env` 控制。

### Claude Code 用户级（所有项目可用）

```bash
claude mcp add web-search -s user -e PROXY_URL=http://127.0.0.1:7890 \
  -- node /absolute/path/to/web-search-mcp/index.js
```

### 项目级 `.mcp.json`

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

请使用 `index.js` 的**绝对路径**。仓库自带的 `.mcp.json` 使用相对路径 `./index.js`，仅在客户端工作目录为仓库根目录时有效。

### 其他 MCP 客户端

任何支持 stdio MCP server 的客户端都能以相同结构启动本服务：`command` 为 `node`，`args` 为 `[ "/absolute/path/to/web-search-mcp/index.js" ]`，再加上下文的环境变量。

## 环境变量

| 变量 | 默认 | 作用 |
|---|---|---|
| `PROXY_URL` | `http://127.0.0.1:7890` | 代理地址。设为空字符串可禁用代理。 |
| `CACHE_DISABLED` | `0` | 设为 `1` 禁用结果缓存。 |
| `CACHE_DIR` | `./cache` | 缓存目录。 |

## 验证

```bash
node index.js          # 启动 MCP server（stdio）
node test-smoke.js     # 各引擎 + fetch 冒烟测试
```

## 建议：禁用 Claude Code 内置 `WebFetch`

Claude Code 自带一个内置 `WebFetch` 工具，它走 claude.ai 服务端的域名安全校验来抓取。在受限网络下会报 `Unable to verify if domain … is safe to fetch … blocking claude.ai`，且无法使用你的代理。本 server 的 `fetch_url` 已经走 `127.0.0.1:7890` 代理（403 时还会 TLS 伪装），因此建议禁用内置的 `WebFetch`，让 Claude 使用 `fetch_url`。

在 `~/.claude/settings.json` 的 `permissions.deny` 中加入 `WebFetch`：

```jsonc
{
  "permissions": {
    "deny": ["WebFetch"]
    // 若想用 web_search 完全替代内置工具，也可加 "WebSearch"
  }
}
```

仅对当前项目生效（已 gitignore）：`.claude/settings.local.json`：

```jsonc
{ "permissions": { "deny": ["WebFetch"] } }
```

`deny` 规则在 user → project → local 各层之间叠加，且在 `bypassPermissions` 模式下仍然生效。修改后重启 Claude Code，用 `/permissions` 验证。
