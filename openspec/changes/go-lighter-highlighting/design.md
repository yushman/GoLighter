## Context

Phase 3 of Go-lighter, enhancing the syntax highlighting established in Phase 1 (`go-lighter-core`). Phase 3 adds semantic token highlighting via gopls, layering language-aware highlighting (function names, variables, types) on top of the grammar-based approach.

## Goals / Non-Goals

**Goals:**
- Add semantic highlighting for function names, variables, parameters, types, constants
- Ensure highlighting works across all IntelliJ themes
- Provide user-customizable color settings for Go constructs
- Graceful fallback when gopls semantic tokens are unavailable

**Non-Goals:**
- Real-time highlighting updates (semantic tokens on every keystroke) — too expensive
- Custom color schemes beyond IntelliJ's built-in theming
- Highlighting for Go-specific literals (like rune literals vs strings)

## Decisions

### Decision 1: Semantic highlighting via LSP semantic tokens

**Choice:** Use IntelliJ's LSP semantic token API to receive `textDocument/semanticTokens` from gopls.

**Rationale:** This is the standard LSP approach for semantic highlighting:
- gopls has `textDocument/semanticTokens/full` support
- IntelliJ's LSP client processes semantic token responses natively
- Token types map to IntelliJ's `SemanticHighlightVisitor`

### Decision 2: Layer semantic over grammar, not replace

**Choice:** Combine grammar-based highlighting with semantic overlays.

**Rationale:**
```
Layer 1: Grammar (keywords, strings, comments, numbers) — always available
Layer 2: Semantic (function names, variables) — from gopls, when available
```

This ensures something useful is always shown, even when gopls is unavailable.

**Alternative:** Pure semantic highlighting only.
- **Rejected:** No fallback means no highlighting when gopls fails.

### Decision 3: Progressive enhancement strategy

**Choice:** Start with grammar-based highlighting, then layer semantic tokens if gopls supports them.

**Rationale:** gopls semantic tokens are:
- Disabled by default (performance issues)
- Incomplete (missing some tokens)
- May cause visual inconsistency

By layering, we get best-of-both-worlds: reliable grammar + enhanced semantic.

### Decision 4: Enable semantic tokens via gopls configuration

**Choice:** The plugin SHOULD NOT force-enable gopls semantic tokens by default.

**Rationale:** Semantic tokens are disabled in gopls by default because they can be slow. We should:
- Detect if semantic tokens are available
- Optionally prompt user to enable them if they want enhanced highlighting
- Respect gopls default behavior

## Risks / Trade-offs

[Risk: gopls semantic tokens remain incomplete] → [Mitigation: Fall back to grammar-only, user may need to configure gopls to enable]

[Risk: Performance impact of semantic tokens on large files] → [Mitigation: Only request semantic tokens when file is stable (not during active editing)]

[Risk: Theme colors may conflict] → [Mitigation: Use standard IntelliJ highlight types that respect theme colors automatically]

## Open Questions

1. **User prompt:** Should we ask users if they want to enable semantic tokens, or just silently enable when available?
2. **Performance:** Should we cache semantic token results per-file to avoid repeated requests?
3. **Token mapping:** Should we map all gopls token types, or just the most useful ones (function, type, variable)?