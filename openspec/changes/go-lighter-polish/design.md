## Context

Phase 4 of Go-lighter, completing the plugin with diagnostics, code actions, and workspace symbol search. These features complete the user experience by providing real-time feedback and navigation across the entire project.

## Goals / Non-Goals

**Goals:**
- Display gopls diagnostics (errors, warnings) in editor and Problems tool window
- Support code actions / quick-fixes via Alt+Enter
- Enable workspace-wide symbol search

**Non-Goals:**
- Debugger integration
- Refactoring features (beyond code actions)
- Go module workspace management beyond what gopls supports

## Decisions

### Decision 1: Diagnostics via IntelliJ AnnotationUtil

**Choice:** Register Go diagnostics with IntelliJ's annotation system.

**Rationale:** IntelliJ has a built-in system for displaying annotations (errors, warnings) in the editor:
- `AnnotationHolder` for creating inline markers
- `Problem` interface for the Problems tool window
- Integration with IntelliJ's "Inspections" framework

This ensures Go diagnostics look and behave like other IntelliJ language diagnostics.

### Decision 2: Code Actions via IntentionAction

**Choice:** Register code actions as IntelliJ `IntentionAction` instances.

**Rationale:** The standard IntelliJ mechanism for Alt+Enter quick-fixes:
- `IntentionAction` appears in Alt+Enter menu
- Delegates to gopls `textDocument/codeAction` request
- Handles edit application through IntelliJ's document modification API

### Decision 3: Symbol search via GoSymbolsHandler

**Choice:** Implement workspace symbol search using IntelliJ's `SymbolsSearcher` extension point.

**Rationale:** IntelliJ's "Navigate > Symbol" uses `SymbolsSearcher`:
- Queries gopls via `workspace/symbol`
- Results displayed in IntelliJ's "Search Results" popup
- Integrates with existing navigation shortcuts

## Risks / Trade-offs

[Risk: Diagnostics flood the Problems tool window] → [Mitigation: Filter to only errors and warnings, ignore informational diagnostics]

[Risk: Code actions may be slow] → [Mitigation: Lazy-load available actions only when Alt+Enter is pressed]

[Risk: Symbol search on large workspaces] → [Mitigation: Debounce search queries, show progress indicator]

## Open Questions

1. **Diagnostics severity mapping:** How to map gopls diagnostic severity (error, warning, info, hint) to IntelliJ levels?
2. **Code action grouping:** Should we group Go-specific code actions under a submenu?
3. **Testing diagnostics:** How to test diagnostics without real gopls in test environment?