# Xcode MCP Tool Reference

Reference for the Xcode MCP tools exposed by Xcode's built-in MCP server (`xcrun mcpbridge`). Tool schemas can evolve, so prefer the active tool schema when the client exposes one.

Critical rule: call `XcodeListWindows` first. Most tools require `tabIdentifier`; `XcodeListWindows` and `DocumentationSearch` do not.

## Discovery

### XcodeListWindows

List current Xcode windows and workspace tabs.

Parameters: none.

Use: get `tabIdentifier` values and match each tab to the intended workspace before other calls.

## File Reading And Search

### XcodeRead

Read file contents in `cat -n` style.

Parameters:
- `tabIdentifier` string, required.
- `filePath` string, required. Use a path in Xcode's project organization.
- `limit` integer, optional.
- `offset` integer, optional.

Notes: output includes line numbers and may be JSON-encoded by clients. Do not include line numbers in replacement strings.

### XcodeGetCurrentFile

Get the active editor file, optional content, and optional selection.

Parameters:
- `tabIdentifier` string, required.
- `includeContent` boolean, optional.
- `includeSelection` boolean, optional.
- `limit` integer, optional.
- `offset` integer, optional.

Use: handle references like "this file" or "the selected code."

### XcodeGlob

Find project files by wildcard pattern.

Parameters:
- `tabIdentifier` string, required.
- `pattern` string, optional, default commonly behaves like `**/*`.
- `path` string, optional.

Examples: `**/*.swift`, `**/*.json`, `src/**/*.{swift,m}`.

### XcodeGrep

Search project files with regex.

Parameters:
- `tabIdentifier` string, required.
- `pattern` string, required.
- `glob`, `path`, `type`, optional filters.
- `ignoreCase`, `multiline`, optional booleans.
- `outputMode` optional: `content`, `filesWithMatches`, or `count`.
- `linesContext`, `linesBefore`, `linesAfter`, `headLimit`, `showLineNumbers`, optional.

Notes: mirrors ripgrep-style search. Use `outputMode: "content"` and `showLineNumbers: true` for exact edit context.

### XcodeLS

List files and directories in Xcode's project structure.

Parameters:
- `tabIdentifier` string, required.
- `path` string, required.
- `recursive` boolean, optional.
- `ignore` array of strings, optional.

Notes: recursive output can be truncated; narrow the path or use `XcodeGlob`.

## File Writing And Project Structure

### XcodeWrite

Create or overwrite a file and add new files to the project structure.

Parameters:
- `tabIdentifier` string, required.
- `filePath` string, required.
- `content` string, required.

Use for new files or intentional full-file replacement. Avoid for small edits to existing files.

### XcodeUpdate

Replace text in an existing file.

Parameters:
- `tabIdentifier` string, required.
- `filePath` string, required.
- `oldString` string, required.
- `newString` string, required.
- `replaceAll` boolean, optional, default false.

Notes: one replacement by default. Ensure `oldString` is unique unless using `replaceAll`.

### XcodeMakeDir

Create a directory or group in the Xcode project structure.

Parameters:
- `tabIdentifier` string, required.
- `directoryPath` string, required.

### XcodeMV

Move, rename, or copy files and directories in the project navigator.

Parameters:
- `tabIdentifier` string, required.
- `sourcePath` string, required.
- `destinationPath` string, required.
- `operation` optional: `move` or `copy`.
- `overwriteExisting` boolean, optional.

Safety: confirm before risky moves or renames because imports, references, and build phases can break.

### XcodeRM

Remove files or directories from the project structure.

Parameters:
- `tabIdentifier` string, required.
- `path` string, required.
- `deleteFiles` boolean, optional. Defaults to deleting underlying files by moving them to Trash in typical Xcode MCP behavior.
- `recursive` boolean, optional.

Safety: always confirm with the user before calling this tool.

## Build And Diagnostics

### BuildProject

Build the active scheme and wait for completion.

Parameters:
- `tabIdentifier` string, required.

Use: compile validation after code changes. Follow with `GetBuildLog` and `XcodeListNavigatorIssues` on failure.

### GetBuildLog

Retrieve structured entries from the current or most recent build log.

Parameters:
- `tabIdentifier` string, required.
- `severity` optional: `error`, `warning`, or `remark`.
- `pattern` regex string, optional.
- `glob` string, optional.

Notes: returns structured entries, not just raw text. Start with `severity: "error"` for failures.

### XcodeListNavigatorIssues

List issues currently visible in Xcode's Issue Navigator.

Parameters:
- `tabIdentifier` string, required.
- `severity` string, optional.
- `pattern` regex string, optional.
- `glob` string, optional.

Use: canonical diagnostics for build, package resolution, and workspace configuration issues.

### XcodeRefreshCodeIssuesInFile

Refresh compiler diagnostics for a specific file.

Parameters:
- `tabIdentifier` string, required.
- `filePath` string, required.

Use: file-scoped validation after an edit.

## Tests

### GetTestList

List tests from the active scheme's active test plan.

Parameters:
- `tabIdentifier` string, required.

Notes: results include target names and XCTest identifiers. Some clients also provide a `fullTestListPath` for a complete grep-friendly list when the response is truncated.

### RunSomeTests

Run specific tests from the active scheme's active test plan.

Parameters:
- `tabIdentifier` string, required.
- `tests` array, required. Each item has `targetName` and `testIdentifier`.

Use: fast iteration on failing or relevant tests. Construct specifiers from `GetTestList` exactly.

### RunAllTests

Run all tests from the active scheme's active test plan.

Parameters:
- `tabIdentifier` string, required.

Use: broad final verification after targeted tests pass or when the change is broad.

## Execution, Preview, And Documentation

### ExecuteSnippet

Build and run Swift code in the context of a specific source file.

Parameters:
- `tabIdentifier` string, required.
- `sourceFilePath` string, required.
- `codeSnippet` string, required.
- `purpose` string, required. Do not use the word "test" in this field.
- `timeout` integer seconds, optional.

Notes: Swift only, not a generic REPL. The snippet can access context from the selected source file, including `fileprivate` declarations. Use `print` to emit output.

### RenderPreview

Build and render a SwiftUI preview snapshot.

Parameters:
- `tabIdentifier` string, required.
- `sourceFilePath` string, required.
- `previewDefinitionIndexInFile` integer, optional, zero-based.
- `previewVariantOverrides` object, optional.
- `timeout` integer seconds, optional.

Notes: previews are index-based, not name-based. The first `#Preview` or `PreviewProvider` is index `0`.

### DocumentationSearch

Search Apple Developer Documentation semantically.

Parameters:
- `query` string, required.
- `frameworks` array of strings, optional.

Notes: use this for MCP-based Apple documentation lookup. Restrict `frameworks` for targeted API questions.

## Quick Categories

| Category | Tools |
| --- | --- |
| Discovery | `XcodeListWindows` |
| File read/search | `XcodeRead`, `XcodeGetCurrentFile`, `XcodeGlob`, `XcodeGrep`, `XcodeLS` |
| File write | `XcodeWrite`, `XcodeUpdate`, `XcodeMakeDir` |
| File destructive/risky | `XcodeRM`, `XcodeMV` |
| Build | `BuildProject`, `GetBuildLog` |
| Test | `GetTestList`, `RunSomeTests`, `RunAllTests` |
| Diagnostics | `XcodeListNavigatorIssues`, `XcodeRefreshCodeIssuesInFile` |
| Execution | `ExecuteSnippet` |
| Preview | `RenderPreview` |
| Search | `DocumentationSearch` |

## Common Parameter Names

- `tabIdentifier`: required by most tools. Get it from `XcodeListWindows`.
- `filePath`: file path in Xcode project organization for read, write, update, or file diagnostics.
- `path`: directory or project item path for list, search scope, glob, or removal.
- `directoryPath`: directory/group path for `XcodeMakeDir`.
- `sourceFilePath`: Swift source file for `ExecuteSnippet` and `RenderPreview`.
