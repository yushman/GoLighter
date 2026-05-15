## Why

Phase 1 established grammar-based syntax highlighting for Go, but grammar can only highlight syntactic constructs (keywords, strings, comments). Phase 3 enhances highlighting with semantic tokens from gopls, enabling highlighting of function names, variables, types, and constants with distinct colors — providing a richer, more informative editing experience.

## What Changes

- **Semantic token highlighting** — Use gopls `textDocument/semanticTokens` to highlight function names, variables, types, and constants with distinct colors
- **Color scheme integration** — Ensure Go highlighting respects IntelliJ's color scheme preferences and the user's selected theme (Darcula, Light, etc.)
- **Fallback strategy** — When gopls semantic tokens are unavailable or incomplete, fall back to grammar-based highlighting

## Capabilities

### New Capabilities

- `go-semantic-highlighting`: Semantic token highlighting via gopls for function names, variables, types, constants
- `go-color-scheme`: Color scheme integration ensuring Go highlighting works across IntelliJ themes

### Modified Capabilities

- `go-syntax-highlighting`: Extended to include semantic token overlays on top of grammar-based highlighting

## Impact

- Extends the highlighting layer from Phase 1
- Relies on gopls semantic token support (may be incomplete in some gopls versions)
- No new external dependencies