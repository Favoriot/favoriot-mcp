# Favoriot MCP Proxy Installation Guide

This guide explains how to install and configure the Favoriot MCP Server using the standalone proxy binaries (`src/proxy.ts`). The proxy allows AI clients that only support `stdio` connections to connect to a remote Favoriot MCP server running over **Streamable HTTP** (`https://mcp.favoriot.com/mcp` by default, configurable via `FAVORIOT_SERVER_URL`).

The proxy authenticates using **only** the `x-api-key` header (never an `Authorization: Bearer` header), so it works seamlessly whether or not the remote server has OAuth enabled. It also handles IDE re-`initialize` events by tearing down the previous remote session and opening a fresh one.

> [!NOTE]
> `favoriot-mcp` is **not** published to npm, so `npx favoriot-mcp-proxy` will fail. Download the release binary below (or run `node /absolute/path/to/favoriot-mcp/dist/proxy.js` from a local clone).

---

## 1. Download the Proxy Binary

Download the pre-compiled proxy binary for your operating system from the [GitHub Releases](https://github.com/favoriot/favoriot-mcp/releases) page:

- **Windows**: `favoriot-mcp-proxy-windows.exe`
- **Linux**: `favoriot-mcp-proxy-linux`
- **macOS (Intel / x64)**: `favoriot-mcp-proxy-macos-x64`
- **macOS (Apple Silicon / M-series)**: `favoriot-mcp-proxy-macos-arm64`

Save the binary to a permanent location on your machine (for example, `C:\mcp\favoriot-mcp-proxy-windows.exe` or `~/.local/bin/favoriot-mcp-proxy-linux`). On Linux, make it executable:

```bash
chmod +x ~/.local/bin/favoriot-mcp-proxy-linux
```

### macOS Specific Setup

If you are on macOS, grant execution permissions and clear Apple's Gatekeeper quarantine flag (which can otherwise report the binary as "damaged"):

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

*(Agents authenticate with the account API key and target hardware by `device_developer_id`; device firmware `accesstoken` values are never needed or returned by the MCP server.)*

---

## 3. What the Proxy Gives Your Client

The proxy is a **transparent** `stdio ↔ Streamable HTTP` bridge: it forwards `initialize`, `tools/list`, `tools/call`, `resources/*`, and `prompts/*` to the remote server without filtering anything. Your client therefore sees the full server surface — **46 tools**, **6 resources**, and **6 prompts**:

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
  - `favoriot://platform/overview` *(what Favoriot IoT/M2M middleware is, architecture, 5-tier hierarchy, capability map)*
  - `favoriot://projects`
  - `favoriot://projects/{project_developer_id}/hierarchy`
  - `favoriot://rule-chain/node-catalog`
  - `favoriot://ml/config-catalog`
  - `favoriot://ml/use-case-playbook`
- **Prompts (6):** `troubleshoot_device`, `generate_daily_report`, `audit_inactive_devices`, `onboard_new_customer`, `generate_rule_chain`, `solve_iot_ml_use_case`

> [!IMPORTANT]
> **You do not need a new proxy binary when the server gains tools.** Tools, `SERVER_INSTRUCTIONS`, resources (including `favoriot://platform/overview`), and prompts come from the remote server at connect time — restart your MCP client (or re-run `/mcp`) to pick up server updates immediately. Re-download the proxy binary only when `src/proxy.ts` itself changes (transport, auth headers, reconnect handling).
>
> **Safety & credential rules apply automatically through the proxy:** `upload_stream_data`, `send_rpc`, rule-chain writes/duplications/deploys, and ML model writes/builds require explicit human approval (`confirm: true`); hierarchy/stream/ML deletes and `active: false` deactivations support `dry_run: true` impact previews; and `accesstoken` fields are stripped server-side before responses cross the bridge.

### Optional Environment Variables

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `FAVORIOT_API_KEY` | Yes | — | Account API key sent as `x-api-key` to the remote MCP server |
| `FAVORIOT_SERVER_URL` | No | `https://mcp.favoriot.com/mcp` | Override to point the proxy at a self-hosted Favoriot MCP URL (for example, `https://mcp.example.com/mcp`) |

---

## 4. Configuration by AI Agent Platform

Replace `/absolute/path/to/favoriot-mcp-proxy` with the actual path to your downloaded binary (use forward slashes `D:/...` on Windows JSON) and insert your `FAVORIOT_API_KEY`. Add `"FAVORIOT_SERVER_URL": "https://your-host/mcp"` inside `env` only if you are connecting to a self-hosted server instead of `https://mcp.favoriot.com/mcp`.

### Claude Desktop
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

### Antigravity
- **Config File (Windows)**: `C:\Users\<user>\.gemini\config\mcp_config.json` *(or `~/.gemini/config/mcp_config.json` on macOS/Linux)*
*(Note: Antigravity natively supports remote Streamable HTTP via `serverUrl` + `headers` or OAuth, so you only need the proxy if you prefer a local stdio wrapper.)*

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

### Codex
- **Config File**: `~/.codex/config.toml` (or `.codex/config.toml` per project) — Codex reads **TOML**, not JSON (`.codex/mcp.json` is ignored).

```toml
[mcp_servers.favoriot]
command = "/absolute/path/to/favoriot-mcp-proxy"
args = []

[mcp_servers.favoriot.env]
FAVORIOT_API_KEY = "YOUR_FAVORIOT_API_KEY"
```

### Cursor
- **Config File**: Workspace `.cursor/mcp.json` or global `~/.cursor/mcp.json`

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

### opencode
- **Config File**: `<project-root>/opencode.json` (`command` must be an array of strings and `environment` replaces `env`)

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

### Other `mcpServers` Clients (Windsurf, Cline, Continue, OpenClaw, Goose)
Use the standard `mcpServers` JSON block above in your client's MCP configuration file (for example `~/.openclaw/mcp.json` for OpenClaw or `.vscode/mcp.json` / client settings for IDE extensions). See the main [README Client Setup Guide](./README.md#config-file-locations) for exact paths and CLI one-liners (`claude mcp add`, `copilot mcp add`, `cline mcp add`, `droid mcp add`).
