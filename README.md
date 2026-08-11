# Favoriot MCP Server Installation & Configuration Guide

This guide explains how to install and configure the **Favoriot MCP Server**
using the standalone proxy binaries. The proxy lets AI clients that only
support `stdio` connections seamlessly connect to a remote Favoriot MCP server
running over HTTP/SSE. It covers setup for opencode, Antigravity, Claude
Desktop, Codex, Cursor, OpenClaw, and Hermes.

---

## 1. Download the Proxy Binary

Download the correct pre-compiled proxy binary for your operating system from
the [GitHub Releases](https://github.com/favoriot/favoriot-mcp/releases) page.

- **Windows**: `favoriot-mcp-proxy-windows.exe`
- **Linux**: `favoriot-mcp-proxy-linux`
- **macOS (Intel/x64)**: `favoriot-mcp-proxy-macos-x64`
- **macOS (Apple Silicon/M-series)**: `favoriot-mcp-proxy-macos-arm64`

Save the binary to a permanent location on your machine (e.g.
`C:\mcp\favoriot-mcp-proxy-windows.exe` or
`~/.local/bin/favoriot-mcp-proxy-linux`). Ensure the binary is executable on
Linux (`chmod +x favoriot-mcp-proxy-linux`).

### macOS Specific Setup

If you are on a Mac, you must grant the file execution permissions and remove
Apple's Gatekeeper quarantine (which might falsely flag the file as "damaged"
when opening). Open your Terminal and run these two commands (replace
`/path/to/` with your actual file path):

1. **Make it executable** (fixes "Permission denied" error):
   ```bash
   chmod +x /path/to/favoriot-mcp-proxy-macos
   ```

2. **Remove quarantine flag** (fixes "damaged" error):
   ```bash
   xattr -cr /path/to/favoriot-mcp-proxy-macos
   ```

---

## 2. Get a Favoriot API Key

Before configuring your AI client, you need a Favoriot API Key:

1. Log in to or sign up at the [Favoriot Platform](https://platform.favoriot.com).
2. Copy your **API Key** (see the
   [Security Tutorial](https://platform.favoriot.com/tutorial/v2/#security)
   for detailed instructions).

The key is a JWT that looks like:
`eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Ii4uLiJ9....`

---

## 3. Configuration by AI Agent Platform

Below are the configuration formats for the most popular AI agent platforms.
Replace `/absolute/path/to/favoriot-mcp-proxy` with the actual path to the
downloaded binary, and insert your `FAVORIOT_API_KEY`.

### opencode

**Config File**: project `./opencode.json` (or `./opencode.jsonc` /
`.opencode/opencode.json`), or global `~/.config/opencode/opencode.json`.
opencode walks up from the current working directory to the worktree root.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "favoriot": {
      "type": "local",
      "command": ["C:/absolute/path/to/favoriot-mcp-proxy-windows.exe"],
      "enabled": true,
      "environment": {
        "FAVORIOT_API_KEY": "YOUR_FAVORIOT_API_KEY"
      }
    }
  }
}
```

**Setup notes for opencode**:

- `type` is **required** — use `"local"` for the proxy binary (or
  `"remote"` with a `url` if connecting directly to a hosted server).
- `command` must be an **array of strings**, never a single string.
- `environment` sets env vars passed to the local server process.
- To avoid committing the API key, interpolate from your shell:
  `"FAVORIOT_API_KEY": "{env:FAVORIOT_API_KEY}"` (opencode substitutes
  `{env:VAR}` and `{file:path}`, **not** shell-style `${VAR}`). Export the
  variable before launching opencode, e.g. in PowerShell:
  `$env:FAVORIOT_API_KEY = "YOUR_FAVORIOT_API_KEY"`.
- opencode reads config **once at startup** — after saving, **quit and
  restart opencode** for the change to take effect.
- Verify by asking opencode to list your projects (e.g. `favoriot_list_projects`).
- Config is validated strictly; confirm the shape against
  `https://opencode.ai/config.json` if unsure.

### Antigravity

**Config File**: `C:\Users\<user>\.gemini\config\mcp_config.json`

*(Note: Antigravity natively supports remote SSE, so you do not technically
need the proxy if the server is remote. However, if you wish to use the proxy
binary directly, use the config below.)*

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

### Claude Desktop

**Config File (macOS)**: `~/Library/Application Support/Claude/claude_desktop_config.json`
**Config File (Windows)**: `%APPDATA%\Claude\claude_desktop_config.json`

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

**Config File**: Workspace `.codex/mcp.json` or global `~/.codex/mcp.json`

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

### Cursor

**Config File**: Workspace `.cursor/mcp.json` or global `~/.cursor/mcp.json`

*(Alternatively, configure this directly via Cursor's settings UI under
"Features" -> "MCP".)*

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

### OpenClaw

**Config File**: `~/.openclaw/mcp.json`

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

### Hermes

**Config File**: `~/.hermes/mcp.json`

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

## 4. Verify It Works

After configuring and restarting your client, check that the Favoriot MCP
tools are available (e.g. `favoriot_list_projects`,
`favoriot_provision_device_pipeline`, etc.) and that you can list / manage
your IoT resources. If tools are missing, check:

- The `command` points to an existing executable (verify with `Test-Path`).
- The `FAVORIOT_API_KEY` is correct and not expired.
- The config file is valid JSON for your platform.
