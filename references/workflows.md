# Xcode MCP Tool Workflows

Core principle: Xcode MCP gives programmatic IDE access. Use workflow loops, not isolated tool calls.

## Build Default

Use Xcode MCP for any Xcode project or app build by default. If the next step would be an `xcodebuild ... build`, `xcodebuild ... test`, or shell command that captures build output, stop and use the MCP workflow instead.

Default build sequence:

1. `XcodeListWindows` to get the correct `tabIdentifier`.
2. `BuildProject(tabIdentifier)` to build the active Xcode scheme and destination.
3. `GetBuildLog(tabIdentifier, severity: "error")` for structured build failures.
4. `XcodeListNavigatorIssues(tabIdentifier, severity: "error")` for canonical IDE diagnostics.

Use CLI build commands only when the user explicitly asks for CLI output, when no usable Xcode MCP connection or open workspace exists, or when diagnosing environment-level problems outside MCP's scope after the MCP build path has been considered.

## Window Targeting

Always call `XcodeListWindows` first unless the user provided a fresh `tabIdentifier`.

1. Call `XcodeListWindows`.
2. Match the returned workspace path or active context to the user's project.
3. Use that `tabIdentifier` for subsequent tool calls.

Cache the mapping during the session. Re-fetch if a tool reports an invalid tab, Xcode windows are opened or closed, the project is reopened, or Xcode restarts.

If `XcodeListWindows` returns no relevant window, ask the user to open the project or workspace in Xcode.

## BuildFix Loop

Iteratively build, diagnose, and fix until the active scheme compiles.

1. `BuildProject(tabIdentifier)`.
2. If the build succeeds, stop.
3. `GetBuildLog(tabIdentifier, severity: "error")`.
4. `XcodeListNavigatorIssues(tabIdentifier, severity: "error")`.
5. Use `XcodeRead`, `XcodeGrep`, and `XcodeUpdate` to patch code-level diagnostics.
6. Repeat, keeping changes scoped.

Prefer `XcodeListNavigatorIssues` over raw log parsing for current diagnostics because it is structured and deduplicated.

If the same error persists after several code-level attempts, reconsider the diagnosis. Environment problems such as stale Derived Data, simulator state, signing, package resolution, or zombie processes may need CLI/build-environment debugging outside this skill.

## TestFix Loop

Iterate quickly on failing tests.

1. `GetTestList(tabIdentifier)`.
2. Construct exact `RunSomeTests` specifiers from target names and XCTest identifiers.
3. `RunSomeTests(tabIdentifier, tests: [...])`.
4. Inspect failed results, messages, file paths, and line numbers.
5. Patch code with `XcodeUpdate`.
6. Re-run targeted tests.
7. Run `RunAllTests` for final verification when the targeted failure is fixed or the change is broad.

Prefer `RunSomeTests` for iteration because running all tests every time can waste minutes.

## PreviewVerify Loop

Use previews for SwiftUI layout and visual changes.

1. `RenderPreview(tabIdentifier, sourceFilePath, previewDefinitionIndexInFile: 0)`.
2. Inspect the returned snapshot artifact.
3. Edit with `XcodeUpdate` or `XcodeWrite`.
4. Render the preview again.
5. Compare before and after for layout regressions and expected appearance.

Use this for layout changes, component states, dark mode variants, platform variants, and visual effects.

## IssueTriage Loop

Use Xcode's live diagnostics as the canonical issue source.

1. `XcodeListNavigatorIssues(tabIdentifier)`.
2. For file-specific work, call `XcodeRefreshCodeIssuesInFile(tabIdentifier, filePath)`.
3. Prioritize errors, then warnings, then remarks or notes.
4. Fix errors first, rebuild, and re-check.

## DocumentationSearch Workflow

Use `DocumentationSearch` for MCP-based Apple Developer Documentation lookup.

1. Call `DocumentationSearch(query, frameworks: [...])` when the framework is known.
2. Use returned titles, URIs, contents, and scores to answer or guide implementation.
3. Cross-check with other Apple documentation resources when the user asks for bundled Xcode guides rather than MCP tool invocation.

## File Operations

| Operation | Tool | Notes |
| --- | --- | --- |
| Read file contents | `XcodeRead` | Sees Xcode's project view |
| Read active editor | `XcodeGetCurrentFile` | Best for "this file" or current selection |
| Create new file | `XcodeWrite` | Auto-adds new files to project structure |
| Edit existing file | `XcodeUpdate` | Safer than full rewrites |
| Search filenames | `XcodeGlob` | Project wildcard matching |
| Search contents | `XcodeGrep` | Regex search with context and line numbers |
| List directories | `XcodeLS` | Project navigator listing |
| Create directories | `XcodeMakeDir` | Creates groups/directories |

## Destructive Operations

Confirm with the user before these operations:

| Operation | Tool | Risk |
| --- | --- | --- |
| Delete file or directory | `XcodeRM` | Can move underlying files to Trash by default |
| Move or rename project item | `XcodeMV` | Can break imports, references, and build phases |

Use `XcodeMV` without confirmation only for clearly requested, low-risk copy operations when overwrite is false and no existing item is replaced.

## MCP Tools Vs Standard Tools

| Scenario | Prefer MCP | Prefer standard filesystem tools |
| --- | --- | --- |
| Files in Xcode project view | Yes | Only for simple local inspection |
| Generated or resolved package files visible to Xcode | Yes | May miss Xcode-only context |
| Files outside the Xcode project | No | Yes |
| Need diagnostics after edits | Yes | No |
| Need project membership for new files | Yes | No |
| Simple repository-wide non-Xcode search | Maybe | Often faster |

## Prefer MCP Over Common CLI Commands

Use Xcode MCP counterparts when the task depends on Xcode's active IDE state, selected scheme, destination, test plan, Issue Navigator, previews, project navigator membership, or any ordinary Xcode project/app build.

| Avoid as the default | Prefer | Why |
| --- | --- | --- |
| `xcodebuild -project Engine2.xcodeproj -scheme Engine2 -destination 'platform=macOS' build 2>&1` | `BuildProject`, then `GetBuildLog` and `XcodeListNavigatorIssues` | Uses Xcode's active workspace state and returns structured diagnostics instead of raw log text. |
| `xcodebuild test ...` | `GetTestList`, `RunSomeTests`, then `RunAllTests` | Respects the active scheme's active test plan and supports fast targeted iteration. |
| `grep` or `rg` over project files when Xcode project membership matters | `XcodeGrep` | Searches Xcode's project organization and can include files visible through Xcode context. |
| `find` or shell globbing for project files | `XcodeGlob` or `XcodeLS` | Uses project navigator paths instead of assuming filesystem layout. |
| Shell redirection and ad hoc parsing of build logs | `GetBuildLog` | Returns structured build tasks and emitted issues with severity filtering. |
| Parsing compiler output for current diagnostics | `XcodeListNavigatorIssues` or `XcodeRefreshCodeIssuesInFile` | Uses Xcode's live, deduplicated diagnostics. |
| Creating files with shell writes when the file must join the project | `XcodeWrite` | Adds new files to Xcode's project structure. |
| Moving, renaming, or deleting project files with shell commands | `XcodeMV` or `XcodeRM` after confirmation | Keeps Xcode's project structure aware of the operation. |

Do not frame these commands as universally forbidden, but for app build validation they are not the default. Use CLI commands when the user explicitly asks for CLI output, when debugging environment issues outside MCP's scope, when operating on files outside the Xcode project, or when no Xcode MCP connection/window/project is available.

## Execute Snippets

Use `ExecuteSnippet` for temporary Swift runtime exploration in the context of a specific source file:

```text
ExecuteSnippet(
  tabIdentifier,
  sourceFilePath: "Sources/MyModel.swift",
  codeSnippet: "print(MyModel.self)",
  purpose: "Inspect model type information"
)
```

Do not treat it as a generic REPL. It is Swift-only and runs in a target/file context.

## Gotchas And Anti-Patterns

| Thought | Reality |
| --- | --- |
| "I'll just use xcodebuild." | MCP gives IDE state, navigator diagnostics, previews, and project-view file access. |
| "Skip the tab identifier because there is only one project." | Most tools require `tabIdentifier`; stale identifiers fail. |
| "Run all tests every time." | Use `RunSomeTests` for iteration and `RunAllTests` for verification. |
| "Parse build logs first." | Start with `XcodeListNavigatorIssues` for structured diagnostics. |
| "Use XcodeWrite to update a file." | Use `XcodeUpdate` for edits; `XcodeWrite` can overwrite entire files. |
| "One tool call is enough." | Build, test, and preview work usually needs a loop. |

After `XcodeUpdate`, build or refresh diagnostics before claiming correctness.
