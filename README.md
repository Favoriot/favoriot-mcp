# Favoriot MCP Proxy & Client Configuration Guide

This guide explains how to install and configure the **Favoriot MCP Proxy** binaries (`src/proxy.ts`) — plus every supported AI client configuration (proxy, direct remote HTTP, OAuth, CLI, and Ollama-launched agents) in one place.

The proxy is a lightweight local `stdio ↔ Streamable HTTP` bridge that lets `stdio`-only AI clients (such as Claude Desktop or local CLI agents) connect to a remote Favoriot MCP server (`https://mcp.favoriot.com/mcp` by default, overridable via `FAVORIOT_SERVER_URL`).

- Authenticates using **only** the `x-api-key` header (never `Authorization: Bearer`), so it works identically whether or not OAuth is enabled on the remote server.
- Handles IDE re-`initialize` events by cleanly closing the previous remote session and opening a fresh one.

> [!NOTE]
> `favoriot-mcp` is **not** published to npm, so `npx favoriot-mcp-proxy` or `npx favoriot-mcp` will fail. Download a pre-compiled binary from GitHub Releases below, or run `node /absolute/path/to/favoriot-mcp/dist/proxy.js` from a local build.

---

## 1. Download the Proxy Binary

Download the pre-compiled proxy binary for your operating system from the [GitHub Releases](https://github.com/favoriot/favoriot-mcp/releases) page:

- **Windows**: `favoriot-mcp-proxy-windows.exe`
- **Linux**: `favoriot-mcp-proxy-linux`
- **macOS (Intel / x64)**: `favoriot-mcp-proxy-macos-x64`
- **macOS (Apple Silicon / M-series)**: `favoriot-mcp-proxy-macos-arm64`

Save the binary to a permanent location (e.g., `C:\mcp\favoriot-mcp-proxy-windows.exe` or `~/.local/bin/favoriot-mcp-proxy-linux`). On Linux, make it executable:

```bash
chmod +x ~/.local/bin/favoriot-mcp-proxy-linux
```

### macOS Specific Setup

On macOS, grant execution permissions and remove Apple's Gatekeeper quarantine flag (which can otherwise report the binary as "damaged"):

1. **Make it executable (fixes "Permission denied"):**
   ```bash
   chmod +x /path/to/favoriot-mcp-proxy-macos-arm64   # or -macos-x64
   ```

2. **Remove quarantine flag (fixes "damaged" error):**
   ```bash
   xattr -cr /path/to/favoriot-mcp-proxy-macos-arm64  # or -macos-x64
   ```

---

## 2. Get a Favoriot API Key

1. Log in or sign up at the [Favoriot Platform](https://platform.favoriot.com).
2. Copy your account **API Key** (see the [Security Tutorial](https://platform.favoriot.com/tutorial/v2/#security)).

*(Agents authenticate with the account API key and target devices via `device_developer_id`; device firmware `accesstoken` values are never needed or returned by the MCP server.)*

### Proxy Environment Variables

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `FAVORIOT_API_KEY` | Yes | — | Account API key sent as `x-api-key` to the remote MCP server |
| `FAVORIOT_SERVER_URL` | No | `https://mcp.favoriot.com/mcp` | Optional override for a self-hosted Favoriot MCP URL (e.g., `https://mcp.example.com/mcp`) |

---

## 3. What the Proxy Gives Your Client

The proxy is a **transparent** `stdio ↔ Streamable HTTP` bridge: it forwards `initialize`, `tools/list`, `tools/call`, `resources/*`, and `prompts/*` to the remote server without filtering anything. Your client automatically sees the full server surface — **46 tools**, **6 resources**, and **6 prompts**:

| Category | Tools |
|---|---|
| **Hierarchy (Macros)** | `provision_device_pipeline`, `get_hierarchy` |
| **Projects** | `list_projects`, `create_project`, `update_project`, `delete_project` |
| **Applications** | `list_applications`, `create_application`, `update_application`, `delete_application` |
| **Groups** | `list_groups`, `create_group`, `update_group`, `delete_group` |
| **Devices** | `list_devices`, `create_device`, `update_device`, `delete_device` *(device `accesstoken` omitted)* |
| **Data Streams** | `list_streams`, `upload_stream_data` *(approval-gated)*, `get_stream`, `delete_streams` *(plus deprecated `create_stream` alias)* |
| **RPC** | `send_rpc` *(approval-gated)* |
| **Rule Chains** | `list_rule_chain_nodes`, `build_rule_chain`, `validate_rule_chain`, `create_rule_chain`, `duplicate_rule_chain`, `deploy_rule_chain`, `delete_rule_chain_nodes`, `create_and_deploy_rule_chain`, `list_rule_chains`, `get_rule_chain` |
| **Machine Learning (`/v2/ml`)** | `list_ml_algorithms`, `validate_ml_configuration`, `profile_device_for_ml`, `list_ml_models`, `get_ml_model`, `get_ml_result`, `create_ml_model`, `update_ml_model`, `duplicate_ml_model`, `delete_ml_model`, `train_ml_model`, `run_ml_inference` |

- **Resources (6):**
  - `favoriot://platform/overview` *(Favoriot IoT & M2M middleware overview, architecture, 5-tier hierarchy, capability map)*
  - `favoriot://projects`
  - `favoriot://projects/{project_developer_id}/hierarchy`
  - `favoriot://rule-chain/node-catalog`
  - `favoriot://ml/config-catalog`
  - `favoriot://ml/use-case-playbook`
- **Prompts (6):** `troubleshoot_device`, `generate_daily_report`, `audit_inactive_devices`, `onboard_new_customer`, `generate_rule_chain`, `solve_iot_ml_use_case`

> [!IMPORTANT]
> **Safety & credential rules apply automatically through the proxy:** `upload_stream_data`, `send_rpc`, rule-chain writes/duplications/deploys, and ML writes/builds require explicit human approval (`confirm: true`); hierarchy/stream/ML deletes and `active: false` deactivations support `dry_run: true` impact previews; and `accesstoken` fields are stripped server-side before responses cross the bridge.

---

## 4. Config File Locations & Transport Matrix

Verified against each client's documentation. **Codex uses TOML, not JSON** — a `.codex/mcp.json` file is silently ignored.

| Client | Config file | Format | Direct remote? |
|---|---|---|---|
| **Claude Desktop** | macOS `~/Library/Application Support/Claude/claude_desktop_config.json`<br>Windows `%APPDATA%\Claude\claude_desktop_config.json` | JSON | ⚠️ Proxy or local stdio |
| **Claude Code** | `.mcp.json` (project), `~/.claude.json` (user), or `claude mcp add` | JSON / CLI | ✅ HTTP header or OAuth |
| **Claude Connectors** | Claude web / mobile Connectors UI (`https://mcp.favoriot.com/mcp`) | UI | ✅ OAuth only |
| **Codex** (CLI + IDE + Desktop) | `~/.codex/config.toml` or `.codex/config.toml` per project | **TOML** | ✅ Header, bearer env, or OAuth |
| **Antigravity** (App / IDE / CLI) | `<app-data-dir>/mcp_config.json` *(UI: Customizations → MCP Servers → Copy Config File Path)* | JSON | ✅ `serverUrl` + header or OAuth |
| **Antigravity SDK** | `<workspace>/.agents/mcp_config.json` | JSON | ✅ `serverUrl` + header or OAuth |
| **Cursor** | `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global) | JSON | ✅ `type: "http"` + header |
| **VS Code (Copilot)** | `.vscode/mcp.json` | JSON | ✅ `type: "http"` + header |
| **Windsurf** | `~/.codeium/windsurf/mcp_config.json` | JSON | ✅ `type: "http"` + header |
| **opencode** | `<project-root>/opencode.json` | JSON | ✅ `type: "local"` or `"remote"` |
| **GitHub Copilot CLI** | `~/.copilot/mcp-config.json` or `copilot mcp add` | JSON / CLI | ✅ `--transport http` + header |
| **Cline** (CLI + IDE) | `~/.cline/data/settings/cline_mcp_settings.json` or `cline mcp add` | JSON / CLI | ✅ Remote server tab + header |
| **Factory Droid** | `~/.factory/mcp.json` or `droid mcp add` | JSON / CLI | ✅ `--type http` + `--no-oauth` |
| **OpenClaw / Goose / Continue** | `~/.openclaw/mcp.json`, `goose configure`, or client `mcpServers` config | JSON | ⚠️ Proxy or local stdio |
| **Ollama-launched agents** | Configured in the launched agent (see [Section 6](#6-ollama-run-agents-any-cli)) | Varies | Depends on agent |

> [!WARNING]
> **Do not use `mcp-remote` / `remote-mcp` bridges.** They assume OAuth and fail with *"Server disconnected"* unless OAuth is enabled. Use the bundled **Favoriot MCP Proxy** binary below or connect directly over Streamable HTTP.

### Authentication Channels (for Direct Remote Clients)

| Channel | Works with OAuth OFF | Works with OAuth ON | Notes |
|---|---|---|---|
| `x-api-key: YOUR_KEY` *(or `apikey`)* | ✅ Yes | ✅ Yes | **Recommended** — portable across every server mode (used by the proxy) |
| `Authorization: Bearer YOUR_KEY` | ✅ Yes | ❌ `401` | When OAuth is enabled, Bearer tokens are validated as OAuth tokens |
| OAuth 2.1 (`PKCE S256`) | ❌ No | ✅ Yes | Used by Claude Connectors, Antigravity, Codex without storing keys in config |
| `?apiKey=YOUR_KEY` (URL query) | ❌ `401` | ❌ `401` | Rejected intentionally so keys never leak into proxy/access logs |

---

## 5. Configuration by AI Agent Platform

Replace `/absolute/path/to/favoriot-mcp-proxy` with the full path to your downloaded binary (use forward slashes like `D:/mcp/favoriot-mcp-proxy-windows.exe` in JSON on Windows). Add `"FAVORIOT_SERVER_URL": "https://your-host/mcp"` inside `env` only if targeting a self-hosted server instead of `https://mcp.favoriot.com/mcp`.

### Claude Desktop (Proxy Binary)
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "favoriot": {
      "command": "/absolute/path/to/favoriot-mcp-proxy",
      "args": [],
      "env": {
        "FAVORIOT_API_KEY": "YOUR_FAVORIOT_API_KEY"
      }
    }
  }
}
```

### Claude Code (CLI or `.mcp.json`)
Claude Code supports remote HTTP headers and OAuth natively, or you can attach the proxy binary:

```bash
# Direct remote with x-api-key (works with OAuth on or off)
claude mcp add --transport http favoriot https://mcp.favoriot.com/mcp \
  --header "x-api-key: YOUR_FAVORIOT_API_KEY"

# Direct remote with OAuth (no key in shell history)
claude mcp add --transport http favoriot https://mcp.favoriot.com/mcp

# Project-scoped (.mcp.json)
claude mcp add --scope project --transport http favoriot https://mcp.favoriot.com/mcp \
  --header "x-api-key: YOUR_FAVORIOT_API_KEY"

# Via proxy binary (stdio)
claude mcp add favoriot --env FAVORIOT_API_KEY=YOUR_FAVORIOT_API_KEY -- /absolute/path/to/favoriot-mcp-proxy
```

> [!IMPORTANT]
> In `.mcp.json` / `~/.claude.json`, any remote entry with `url` **must** include `"type": "http"` — otherwise Claude Code treats it as a stdio server and skips it. Verify with `claude mcp list` (`✔ Connected`) and `/mcp`.

### Claude Connectors (OAuth Only)
In the Claude **Connectors** UI, add `https://mcp.favoriot.com/mcp`. On first connect, a consent page asks for your Favoriot API key once (requires `MCP_OAUTH_ENABLED=true` and `MCP_OAUTH_ISSUER` on the server).

### Codex (`~/.codex/config.toml` or `.codex/config.toml`)
Codex reads **TOML** (`[mcp_servers.<name>]`), not JSON:

```toml
# Option A: Proxy binary (stdio -> remote)
[mcp_servers.favoriot]
command = "/absolute/path/to/favoriot-mcp-proxy"
args = []

[mcp_servers.favoriot.env]
FAVORIOT_API_KEY = "YOUR_FAVORIOT_API_KEY"

# Option B: Direct remote with static x-api-key header
# [mcp_servers.favoriot]
# url = "https://mcp.favoriot.com/mcp"
# http_headers = { "x-api-key" = "YOUR_FAVORIOT_API_KEY" }

# Option C: Direct remote with OAuth
# [mcp_servers.favoriot]
# url = "https://mcp.favoriot.com/mcp"

# Option D: Direct remote with bearer token from env var (only when OAuth is disabled)
# [mcp_servers.favoriot]
# url = "https://mcp.favoriot.com/mcp"
# bearer_token_env_var = "FAVORIOT_API_KEY"
```

Or via CLI:
```bash
codex mcp add favoriot --url https://mcp.favoriot.com/mcp
# or with proxy binary:
codex mcp add favoriot --env FAVORIOT_API_KEY=YOUR_FAVORIOT_API_KEY -- /absolute/path/to/favoriot-mcp-proxy
```

### Antigravity (`mcp_config.json`)
- **Config File**: `<app-data-dir>/mcp_config.json` (Windows default: `C:\Users\<user>\.gemini\config\mcp_config.json`, or use *Customizations → MCP Servers → Copy Config File Path*).

**Via Proxy Binary:**
```json
{
  "mcpServers": {
    "favoriot": {
      "command": "/absolute/path/to/favoriot-mcp-proxy",
      "args": [],
      "env": {
        "FAVORIOT_API_KEY": "YOUR_FAVORIOT_API_KEY"
      }
    }
  }
}
```

**Native Remote Streamable HTTP (no proxy needed):**
```json
{
  "mcpServers": {
    "favoriot": {
      "serverUrl": "https://mcp.favoriot.com/mcp",
      "headers": {
        "x-api-key": "YOUR_FAVORIOT_API_KEY"
      }
    }
  }
}
```
*(Omit `"headers"` to use OAuth with PKCE automatically when `MCP_OAUTH_ENABLED=true` on the server.)*

### Cursor (`.cursor/mcp.json` or `~/.cursor/mcp.json`)

**Via Proxy Binary:**
```json
{
  "mcpServers": {
    "favoriot": {
      "command": "/absolute/path/to/favoriot-mcp-proxy",
      "args": [],
      "env": {
        "FAVORIOT_API_KEY": "YOUR_FAVORIOT_API_KEY"
      }
    }
  }
}
```

**Direct Remote HTTP:**
```json
{
  "mcpServers": {
    "favoriot": {
      "type": "http",
      "url": "https://mcp.favoriot.com/mcp",
      "headers": {
        "x-api-key": "YOUR_FAVORIOT_API_KEY"
      }
    }
  }
}
```

### VS Code (Copilot — `.vscode/mcp.json`) & Windsurf (`~/.codeium/windsurf/mcp_config.json`)
Use either the **Proxy Binary** or **Direct Remote HTTP** JSON block shown under **Cursor** above in `.vscode/mcp.json` (VS Code) or `~/.codeium/windsurf/mcp_config.json` (Windsurf).

### opencode (`<project-root>/opencode.json`)
opencode uses `"mcp"`, requires `command` as an **array of strings**, uses `environment` (not `env`), and substitutes `{env:VAR}` (not `${VAR}`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "favoriot": {
      "type": "local",
      "command": ["/absolute/path/to/favoriot-mcp-proxy"],
      "enabled": true,
      "environment": {
        "FAVORIOT_API_KEY": "{env:FAVORIOT_API_KEY}"
      }
    }
  }
}
```
*(Export `FAVORIOT_API_KEY` in your shell before launching opencode, or paste the key directly. Restart opencode after editing `opencode.json`.)*

### GitHub Copilot CLI (`~/.copilot/mcp-config.json`)
```bash
# Direct remote HTTP with x-api-key header
copilot mcp add --transport http --header "x-api-key: YOUR_FAVORIOT_API_KEY" \
  favoriot https://mcp.favoriot.com/mcp
```
Or configure the proxy binary inside `~/.copilot/mcp-config.json` using the standard `mcpServers` block.

### Cline (`~/.cline/data/settings/cline_mcp_settings.json`)
Use `cline mcp add` (or the Remote Server tab with `x-api-key` header), or place the standard `mcpServers` proxy block in `~/.cline/data/settings/cline_mcp_settings.json`.

### Factory Droid (`~/.factory/mcp.json`)
```bash
# Direct remote HTTP with x-api-key header (--no-oauth skips OAuth discovery)
droid mcp add favoriot https://mcp.favoriot.com/mcp --type http \
  --header "x-api-key: YOUR_FAVORIOT_API_KEY" --no-oauth
```
Or place the standard `mcpServers` proxy block in `~/.factory/mcp.json`.

### OpenClaw, Continue, Goose & Other `mcpServers` Clients
Use the standard `mcpServers` proxy JSON block in your client's config file (e.g., `~/.openclaw/mcp.json` for OpenClaw, or `goose configure` → Extensions for Goose):

```json
{
  "mcpServers": {
    "favoriot": {
      "command": "/absolute/path/to/favoriot-mcp-proxy",
      "args": [],
      "env": {
        "FAVORIOT_API_KEY": "YOUR_FAVORIOT_API_KEY"
      }
    }
  }
}
```

---

## 6. Ollama-Run Agents (Any CLI)

**Ollama is a model runtime, not an MCP client.** Running `ollama launch <agent>` points an MCP-capable agent at your local Ollama endpoint (`http://localhost:11434/v1`) — the Favoriot MCP configuration and `FAVORIOT_API_KEY` remain identical to Section 5.

| `ollama launch …` | Agent | Favoriot MCP configured in |
|---|---|---|
| `claude` | Claude Code | `.mcp.json` / `claude mcp add` |
| `codex` | Codex CLI | `~/.codex/config.toml` |
| `opencode` | opencode | `<project-root>/opencode.json` |
| `cline` | Cline CLI | `cline mcp add` / `~/.cline/data/settings/cline_mcp_settings.json` |
| `copilot` | GitHub Copilot CLI | `copilot mcp add` / `~/.copilot/mcp-config.json` |
| `droid` | Factory Droid | `droid mcp add` / `~/.factory/mcp.json` |
| `goose` | Goose CLI | `goose configure` → Extensions |
| `openclaw` | OpenClaw | `~/.openclaw/mcp.json` |

### Model Requirements for Ollama
- **Tool calling is mandatory** (`ollama.com/search?c=tools`).
- **≥ 64k context window** is recommended because 46 tool schemas plus catalog context are large — raise the context with `OLLAMA_CONTEXT_LENGTH=65536`.
- A missing `FAVORIOT_API_KEY` does not block stdio startup; the agent will still list all 46 tools and receive `401 Missing Favoriot API key` per tool call.
