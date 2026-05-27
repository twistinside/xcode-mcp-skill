# Xcode MCP Skill

A Codex skill for using Xcode's built-in MCP server through `xcrun mcpbridge`.

Use this skill when an agent needs to build, test, inspect, edit, diagnose, or
document an Xcode project through Xcode's IDE-aware MCP tools instead of
defaulting to raw `xcodebuild` commands.

## What It Covers

- Xcode MCP setup for Codex, Claude Code, Cursor, VS Code, and Gemini CLI.
- Window and tab targeting with `XcodeListWindows`.
- Project-aware file reads, searches, writes, moves, and directory operations.
- Build, diagnostics, test, preview, and documentation-search workflows.
- Safety guidance for project navigator edits and destructive Xcode operations.

## Requirements

- Xcode 26.3 or newer with MCP support.
- macOS with Xcode installed and running.
- Xcode's Model Context Protocol support enabled in Settings > Intelligence.
- At least one Xcode project or workspace open when using the tools.

## Install

Copy or symlink this directory into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
ln -s /path/to/xcode-mcp-skill ~/.codex/skills/xcode-mcp-skill
```

Then configure the Xcode MCP server for Codex:

```bash
codex mcp add xcode -- xcrun mcpbridge
```

Restart Codex if it was already running.

## Usage

Ask Codex to use the skill explicitly:

```text
Use $xcode-mcp-skill to build and fix this Xcode project.
```

The skill is also designed for implicit use when a task involves Xcode builds,
tests, SwiftUI previews, Xcode diagnostics, `mcpbridge`, or Xcode MCP tool calls.

## Workflow Defaults

The skill prefers Xcode MCP for ordinary Xcode app validation:

1. Call `XcodeListWindows` to select the correct workspace tab.
2. Build with `BuildProject`.
3. Inspect failures with `GetBuildLog` and `XcodeListNavigatorIssues`.
4. Patch project files through Xcode-aware file tools when project membership
   matters.
5. Rebuild, rerun targeted tests, or render previews before claiming the change
   is verified.

Use CLI tools only when the user explicitly asks for them, when no MCP-backed
Xcode window is available, or when diagnosing environment problems outside the
IDE's MCP surface.

## Package Layout

```text
SKILL.md
agents/openai.yaml
references/setup.md
references/workflows.md
references/tool-reference.md
LICENSE
```

`SKILL.md` contains the routing rules. The `references/` files provide setup,
workflow, and tool-schema guidance that agents can load only when relevant.

## Attribution

Portions of this skill were adapted from Charles Wiltgen's Axiom Xcode MCP
documentation. See `LICENSE` for details.

## License

MIT
