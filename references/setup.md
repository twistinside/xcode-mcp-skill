# Xcode MCP Setup

Use this reference for first-time setup, MCP client configuration, connection failures, permission prompts, multiple Xcode processes, and strict-client response issues.

## Prerequisites

- Xcode 26.3 or newer with MCP support.
- macOS with Xcode installed and running.
- At least one project or workspace open in Xcode.

## Enable MCP In Xcode

1. Open Xcode Settings with `Cmd+,`.
2. Go to the Intelligence tab.
3. Enable Model Context Protocol.
4. Ensure the Xcode Tools toggle is on.

If the Xcode Tools toggle is off, `xcrun mcpbridge` may connect but expose no useful tools.

## Configure MCP Clients

### Codex

```bash
codex mcp add xcode -- xcrun mcpbridge
```

### Claude Code

```bash
claude mcp add --transport stdio xcode -- xcrun mcpbridge
```

Verify with:

```bash
claude mcp list
```

### Cursor

Create or edit `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "xcode": {
      "command": "xcrun",
      "args": ["mcpbridge"]
    }
  }
}
```

Cursor is a strict MCP client. Some Xcode MCP responses may omit `structuredContent` even when a tool declares `outputSchema`. If Cursor rejects responses, use an Xcode MCP wrapper or proxy that normalizes responses.

### VS Code With GitHub Copilot

Create or edit `.vscode/mcp.json`:

```json
{
  "servers": {
    "xcode": {
      "type": "stdio",
      "command": "xcrun",
      "args": ["mcpbridge"]
    }
  }
}
```

### Gemini CLI

```bash
gemini mcp add xcode -- xcrun mcpbridge
```

## Verify Connection

After configuration, call `XcodeListWindows`. A healthy setup with an open project should return workspace information and tab identifiers.

If the window list is empty, make sure Xcode is running, the MCP toggle is enabled, permission was granted in Xcode, and a project or workspace is open.

## Permission Dialog

When a client first connects, Xcode can show a permission dialog in Xcode's UI. It identifies the connecting process by PID and must be approved in Xcode, not in the terminal.

Permission is PID-based. If the MCP client restarts, it may reconnect with a new PID and trigger another prompt. That is expected.

## Multiple Xcode Processes

By default, `mcpbridge` selects an Xcode process automatically:

1. If exactly one Xcode process is running, use it.
2. If multiple are running, use the one matching `xcode-select` behavior.
3. If none are running, exit with an error.

To target a specific Xcode process, set `MCP_XCODE_PID`:

```bash
pgrep -x Xcode
env MCP_XCODE_PID=12345 xcrun mcpbridge
```

Client configuration can wrap the command with `env MCP_XCODE_PID=12345` when stable targeting is needed.

`MCP_XCODE_SESSION_ID` may be used as a stable UUID for tracking sessions across reconnections when a client or wrapper supports that workflow.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `Connection refused` or timeout | Xcode not running, MCP disabled, or wrong Xcode version | Launch Xcode, enable MCP in Settings > Intelligence, update Xcode if needed |
| `tools/list` empty | No project open, permission not granted, or Xcode Tools toggle off | Open a project, approve the Xcode dialog, check the toggle |
| Tools target the wrong project | Multiple windows or stale tab identifier | Call `XcodeListWindows`, select the correct workspace tab |
| Repeated permission prompts | Client restarts with a new PID | Approve the new PID in Xcode |
| Strict client rejects responses | Response schema mismatch such as missing `structuredContent` | Use a wrapper/proxy that normalizes Xcode MCP responses |
| `No such command: mcpbridge` | Xcode too old or wrong developer directory | Update Xcode and check `xcode-select -p` |
| Tool calls are slow or hang | Indexing, package resolution, or large build activity | Wait for Xcode indexing/package resolution to finish |

## Xcode Built-In Assistant Config

Xcode also supports MCP server configuration for its built-in assistants. These paths are separate from external client setup:

```text
~/Library/Developer/Xcode/CodingAssistant/codex
~/Library/Developer/Xcode/CodingAssistant/ClaudeAgentConfig
```
