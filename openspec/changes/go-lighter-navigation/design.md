## Context

Phase 2 of the Go-lighter plugin, extending the navigation foundation established in `go-lighter-core`. Building on the `ReferenceContributor` implementation, this phase adds Find References, Type Definition, Implementation Lookup, and Hover Documentation — all powered by gopls LSP requests.

## Goals / Non-Goals

**Goals:**
- Enable "Find References" for Go symbols
- Enable "Go to Type Definition" navigation
- Enable "Find Implementations" for interfaces and types
- Display hover tooltips with type signatures and documentation

**Non-Goals:**
- Any changes to syntax highlighting (handled in Phase 3)
- Diagnostics display (handled in Phase 4)
- Code actions and refactoring
- Debugger integration

## Decisions

### Decision 1: Use IntelliJ's xref framework for Find References

**Choice:** Integrate with IntelliJ's built-in xref (cross-reference) framework.

**Rationale:** IntelliJ has a standard framework for "Find Usages":
- `XRefManager` for initiating reference searches
- `XrefItem` for displaying results
- Built-in "Find Usages" tool window

This is more integrated than creating a custom results panel.

**Alternative:** Build custom UI for reference results.
- **Rejected:** More work, less consistent with IntelliJ UX.

### Decision 2: Hover via IntelliJ Documentation Manager

**Choice:** Use IntelliJ's `DocumentationManager` and `DocumentationProvider` extension point.

**Rationale:** The `DocumentationProvider` interface is designed exactly for this:
- Return documentation text as HTML/Markdown
- Register per language
- Integrates with F1/hover shortcuts automatically

**Alternative:** Custom tooltip implementation.
- **Rejected:** Reinventing the wheel, less consistent UX.

### Decision 3: One request per action, no batching

**Choice:** Send LSP requests individually per user action.

**Rationale:** These are user-initiated actions (click, hover, menu), not background operations. No need for complex batching or caching.

**Trade-off:** Each hover sends a new `textDocument/hover` request. This is acceptable because:
- Hover is a deliberate user action
- gopls is fast for single-file lookups
- IntelliJ can debounce rapid hovers

## Risks / Trade-offs

[Risk: gopls performance on large workspaces] → [Mitigation: Show progress indicator for long-running requests]

[Risk: References across many files slow] → [Mitigation: Let gopls handle its own indexing; user can cancel long searches]

[Risk: Implementation lookup returns too many results] → [Mitigation: Filter to only exported types, show count before expanding]

## Open Questions

1. **Keyboard shortcuts:** Should we bind shortcuts for these actions? Standard IntelliJ uses Shift+F1 for docs, Ctrl+F1 for errors. We should follow conventions.
2. **Result limiting:** If references return thousands of results, should we limit display? gopls itself may limit for builtins.