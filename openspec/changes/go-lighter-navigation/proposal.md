## Why

Building on the `go-lighter-core` foundation, this phase adds rich navigation features: find references, type definition lookup, implementation lookup, and hover documentation. These features complete the core navigation experience that developers expect from a language plugin.

## What Changes

- **Find References** — Locate all usages of a symbol via `textDocument/references` from gopls
- **Type Definition** — Navigate to the type of an expression via `textDocument/typeDefinition`
- **Implementation Lookup** — Find all types implementing an interface via `textDocument/implementation`
- **Hover Documentation** — Show type signatures and doc comments on hover via `textDocument/hover`

## Capabilities

### New Capabilities

- `go-find-references`: Find all references to a Go symbol across the project
- `go-type-definition`: Navigate from an expression to its type definition
- `go-implementation-lookup`: Find all types that implement a given interface
- `go-hover-docs`: Display type signatures and documentation on hover

## Impact

- Extends the navigation layer added in `go-lighter-core`
- No new external dependencies
- Works with gopls capabilities already available in Phase 1