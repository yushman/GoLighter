## Context

The Go-lighter plugin is a new IntelliJ plugin that provides Go language support for IntelliJ IDEA Community Edition users at no cost. The plugin combines:
- Native IntelliJ lexer-based syntax highlighting for Go
- gopls (official Go language server) for navigation features via LSP

**Current State:** The project skeleton exists with a basic plugin.xml configuration. The plugin already depends on `org.jetbrains.plugins.go` and `org.jetbrains.kotlin`, but we will replace the dependency on the paid Go plugin with our own implementation using gopls.

**Constraints:**
- Target IntelliJ IDEA 2025.3.5+ (unified IntelliJ with free LSP API)
- Must use gopls via stdio (no network socket)
- Syntax highlighting via native IntelliJ grammar (gopls semantic tokens are incomplete)
- No external dependencies beyond IntelliJ Platform SDK

## Goals / Non-Goals

**Goals:**
- Provide free Go syntax highlighting for IntelliJ CE users
- Enable Cmd+Click navigation to Go symbol definitions via gopls
- Graceful degradation when gopls is not installed
- Clean integration with IntelliJ's LSP client framework

**Non-Goals:**
- Full replacement of JetBrains Go plugin (no debugger, no full IDE features)
- Writing a custom Go parser (use gopls/go-outline instead)
- Supporting very old IntelliJ versions (< 2025.3)
- LSP semantic token highlighting in Phase 1 (deferred to later phase)

## Decisions

### Decision 1: Use IntelliJ's built-in LSP client instead of writing custom gopls integration

**Choice:** Use IntelliJ's native LSP client API (`com.intellij.platform.lsp`).

**Rationale:** IntelliJ IDEA 2025.3+ has a built-in LSP client that handles all LSP protocol communication. We just need to provide the server descriptor and connection. This is:
- Less code to maintain
- Native integration with IntelliJ's LSP console/debugging
- Proper lifecycle management
- Future-proof as JetBrains improves LSP support

**Alternative:** Write a custom stdio wrapper and send LSP messages manually.
- **Rejected:** Significantly more code, reinventing the wheel, harder to debug.

### Decision 2: Grammar-based syntax highlighting over LSP semantic tokens

**Choice:** Implement a native Flex lexer for Go syntax highlighting.

**Rationale:** gopls semantic token support is:
- Disabled by default due to performance issues
- Incomplete (missing constants, packages)
- Slow on large files

A grammar-based approach is:
- Fast (native IntelliJ lexing)
- Complete (all keywords, operators, delimiters)
- No performance overhead
- Color scheme consistent with other IntelliJ languages

**Alternative:** Wait for gopls to improve semantic token support.
- **Rejected:** We need highlighting now, and the grammar approach is reliable.

### Decision 3: gopls process management via stdio

**Choice:** Spawn gopls as a subprocess communicating via stdio.

**Rationale:** gopls communicates exclusively via stdio (not TCP sockets). IntelliJ's LSP client supports subprocess stdio connections natively.

**Connection Flow:**
```
IntelliJ LSP Client
       │
       │ stdio (pipe)
       ▼
   gopls process
       │
       │ reads/writes JSON messages
       ▼
   stdin/stdout
```

**Alternative:** Use TCP socket connection to gopls.
- **Rejected:** gopls does not support TCP by default and it adds network complexity.

### Decision 4: ReferenceContributor for Cmd+Click over custom action

**Choice:** Implement IntelliJ's `ReferenceContributor` extension point.

**Rationale:** `ReferenceContributor` is the standard IntelliJ mechanism for:
- Cmd+Click navigation
- Alt+Enter quick-fix menus
- Goto Declaration menu

This integrates with IntelliJ's existing navigation infrastructure.

**Alternative:** Create a custom mouse listener.
- **Rejected:** Less integration with IntelliJ, doesn't work with keyboard navigation.

## Risks / Trade-offs

[Risk: gopls startup time] → [Mitigation: Show progress indicator during initialization, allow user to continue editing while gopls loads]

[Risk: gopls crashes] → [Mitigation: Implement server restart logic, show notification with retry option]

[Risk: gopls version incompatibilities] → [Mitigation: Pin to known-good gopls version in configuration, test with gopls releases before publishing]

[Risk: Grammar doesn't cover all Go syntax] → [Mitigation: Start with core lexer, add edge cases iteratively, use gopls diagnostics to identify missing tokens]

[Risk: IntelliJ LSP client limitations] → [Mitigation: If LSP approach fails for certain features, fallback to native PSI approach]

## Open Questions

1. **gopls configuration:** Should we allow users to configure gopls arguments? If so, via plugin settings or `.vscode` compat file?
2. **Multiple Go modules:** How should we handle workspaces with multiple `go.mod` files? Does gopls handle this automatically?
3. **Diagnostics display:** Should errors/warnings from gopls appear in the editor? This is Phase 4 material but needs awareness now.
4. **Testing:** What test infrastructure do we need? Integration tests with LSP require mocking gopls or using real gopls in tests?