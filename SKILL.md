---
name: xcode-mcp-skill
description: "Use for any Xcode project or app build, test build, compile check, build verification, Xcode validation, or request that would otherwise run xcodebuild. Also use for any Xcode MCP interaction: setting up or troubleshooting Xcode's built-in MCP server with xcrun mcpbridge; configuring clients such as Codex, Claude Code, Cursor, VS Code, or Gemini CLI; choosing Xcode windows and tab identifiers; using Xcode MCP tools such as XcodeRead, XcodeUpdate, BuildProject, RunAllTests, RunSomeTests, RenderPreview, ExecuteSnippet, DocumentationSearch, build logs, diagnostics, file operations, previews, snippets, tests, and workflow loops."
---

# Xcode MCP

Use this skill for Xcode MCP setup, tool usage, workflow patterns, and troubleshooting. Xcode's built-in MCP server is exposed by `xcrun mcpbridge` and gives external AI clients programmatic IDE access to windows, project navigator files, diagnostics, builds, tests, SwiftUI previews, snippets, and Apple documentation search.

## Route The Request

Read only the reference needed for the current task:

- Setup, client configuration, connection failures, permission prompts, multiple Xcode processes, or strict-client schema issues: read `references/setup.md`.
- Building, testing, previewing, editing workflows, tool choice, tab targeting strategy, MCP-vs-CLI decisions, or destructive operation safety: read `references/workflows.md`.
- Exact tool parameters, schemas, return shapes, output quirks, or a category listing of all tools: read `references/tool-reference.md`.

## Core Rules

For any Xcode project or app build, use Xcode MCP first. Do not default to `xcodebuild`, including commands like `xcodebuild -project ... -scheme ... build 2>&1`, when `BuildProject` is available. Use `BuildProject`, then inspect failures with `GetBuildLog` and `XcodeListNavigatorIssues`.

Call `XcodeListWindows` first unless the user already supplied a current `tabIdentifier`. Most Xcode MCP tools require a tab identifier, and stale or wrong identifiers are a common failure mode.

Treat Xcode project paths as distinct from filesystem paths. Prefer Xcode MCP file tools for files in the project navigator because they see Xcode's project view, generated files, and resolved packages. Use normal filesystem tools for files outside the Xcode project.

Use workflow loops instead of isolated calls. For code changes, build or refresh diagnostics after edits. For tests, iterate with `RunSomeTests` and finish with `RunAllTests` when appropriate. For SwiftUI changes, render previews before and after meaningful UI edits.

Prefer `XcodeUpdate` for existing-file edits and `XcodeWrite` for new files or intentional full overwrites. Confirm with the user before `XcodeRM` and before risky `XcodeMV` operations that may delete files, move project items, or break imports.

Use `XcodeListNavigatorIssues` as the canonical source for current Xcode diagnostics when available; it is structured and deduplicated compared with raw build logs.

After making changes, report which Xcode validation actually ran and what remains unverified.

## Conflict Resolution

- MCP-specific interaction, `mcpbridge`, MCP tool calls, tab identifiers, and `DocumentationSearch` tool invocation belong here.
- Xcode environment problems such as stale Derived Data, simulator state, signing environment, zombie processes, or build failures diagnosed via CLI belong to a build/debugging skill if one is available. Still attempt ordinary Xcode app builds through MCP first unless the user explicitly requests CLI behavior or MCP is unavailable.
- Apple's bundled for-LLM guides and non-MCP documentation workflows belong to an Apple documentation skill if one is available.
