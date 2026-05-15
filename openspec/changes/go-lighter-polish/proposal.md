## Why

Phases 1-3 established core syntax highlighting, navigation, and semantic highlighting. Phase 4 polishes the plugin with diagnostics display (errors/warnings from gopls), code actions, and workspace symbol search — rounding out the user experience to be a production-quality free Go plugin.

## What Changes

- **Diagnostics integration** — Display Go compiler errors, warnings, and lint messages from gopls in the editor and Problems tool window
- **Code actions / quick-fixes** — Enable "Alt+Enter" quick-fix menu with gopls-supported code actions (imports, fixes)
- **Workspace symbol search** — Enable "Navigate > Symbol" to search across all symbols in the workspace via `workspace/symbol`

## Capabilities

### New Capabilities

- `go-diagnostics`: Display errors, warnings, and lint issues from gopls in editor
- `go-code-actions`: Support for code actions and quick-fixes via LSP
- `go-workspace-symbols`: Search for symbols across the entire workspace

## Impact

- Completes the navigation features with symbol search
- Adds real-time feedback via diagnostics
- Code actions enable quick fixes without leaving the editor