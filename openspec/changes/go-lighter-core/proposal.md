## Why

The JetBrains Go plugin requires a paid subscription, leaving IntelliJ IDEA Community Edition users without free access to Go language support. While IntelliJ IDEA 2025.3+ includes the LSP API in the free tier, users still lack a way to get Go syntax highlighting and navigation (Cmd+Click/goto definition). This plugin bridges that gap using gopls—the official Go language server—combined with native IntelliJ grammar-based syntax highlighting.

## What Changes

- **New plugin: Go-lighter** — A free IntelliJ plugin providing Go syntax highlighting and navigation
- **LSP client integration** — Connect to gopls via stdio for Go language features
- **Grammar-based syntax highlighting** — Native IntelliJ lexer for Go keywords, strings, comments, numbers, operators
- **Cmd+Click navigation** — Goto definition within files and across imported packages via gopls `textDocument/definition`
- **gopls availability detection** — Graceful error message if gopls is not installed

## Capabilities

### New Capabilities

- `lsp-client`: LSP client integration with gopls language server via IntelliJ's built-in LSP API
- `go-syntax-highlighting`: Grammar-based syntax highlighting for Go source files using IntelliJ's lexer framework
- `go-navigation`: Goto definition and declaration lookup via LSP `textDocument/definition` requests

## Impact

- New plugin `go-lighter` targeting IntelliJ IDEA 2025.3.5+
- Runtime dependency on `gopls` (user must have Go installed)
- Plugin dependency on `com.intellij.modules.lsp` (LSP API, built into IntelliJ CE 2025.3+)
- Build requires Kotlin, IntelliJ Platform Gradle Plugin