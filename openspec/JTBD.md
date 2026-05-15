# Go-lighter: Jobs To Be Done

## The Job

**As a** Go developer using IntelliJ IDEA (Community Edition)  
**Who wants** to write Go code with full IDE features  
**I need** a free plugin that provides syntax highlighting and navigation (Cmd+Click/goto definition)  
**So that** I don't have to pay for JetBrains Go plugin or use a different IDE.

---

## Context

### The Problem
- JetBrains Go plugin (`org.jetbrains.plugins.go`) is a paid plugin
- IntelliJ IDEA Community Edition users need free Go support
- The unified IntelliJ IDEA (2025.3+) has LSP API in free tier — but gopls has limitations

### Constraints
- IntelliJ IDEA 2025.3.5+ (targets CE with LSP support)
- Must use gopls (official Go language server) for navigation
- gopls semantic token highlighting is incomplete/disabled by default
- Need hybrid approach for syntax highlighting

### Technical Context
```
┌─────────────────────────────────────────────────────────────────┐
│  IntelliJ Platform (2025.3.5)                                   │
│  ├─ LSP Client (built-in, free)                                 │
│  ├─ Grammar/Lexer Framework (native highlighting)               │
│  └─ ReferenceContributor (goto navigation)                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  gopls (Go Language Server)                                      │
│  ├─ textDocument/definition       ← Cmd+Click target            │
│  ├─ textDocument/references       ← Find References             │
│  ├─ textDocument/semanticTokens   ← ⚠️ incomplete, slow          │
│  ├─ textDocument/completion       ← autocomplete                │
│  └─ go-outline parser             ← Go AST                       │
└─────────────────────────────────────────────────────────────────┘
```

---

## The Plan

### Phase 1: Foundation (Proposal: `go-lighter-core`)
- [ ] LSP client integration with gopls
- [ ] Basic goto definition via `textDocument/definition`
- [ ] Native Go grammar for syntax highlighting
- [ ] Plugin skeleton with test harness

### Phase 2: Navigation Features (Proposal: `go-lighter-navigation`)
- [ ] Find references (`textDocument/references`)
- [ ] Type definition (`textDocument/typeDefinition`)
- [ ] Implementation lookup (`textDocument/implementation`)
- [ ] Hover documentation

### Phase 3: Enhanced Highlighting (Proposal: `go-lighter-highlighting`)
- [ ] Semantic token highlighting via LSP (when gopls supports it well)
- [ ] Fallback: grammar-based highlighting for tokens gopls misses
- [ ] Color scheme integration

### Phase 4: Polish (Proposal: `go-lighter-polish`)
- [ ] Diagnostics integration (errors, warnings from gopls)
- [ ] Code actions / quick-fixes
- [ ] Symbol search / workspace symbols

---

## OpenSpec Proposal Mapping

| Phase | Proposal Name | Artifact |
|-------|--------------|----------|
| 1 | `go-lighter-core` | `openspec/changes/go-lighter-core/proposal.md` |
| 2 | `go-lighter-navigation` | `openspec/changes/go-lighter-navigation/proposal.md` |
| 3 | `go-lighter-highlighting` | `openspec/changes/go-lighter-highlighting/proposal.md` |
| 4 | `go-lighter-polish` | `openspec/changes/go-lighter-polish/proposal.md` |

Each proposal will contain:
- `proposal.md` — scope and motivation
- `design.md` — technical design
- `tasks.md` — implementation tasks
- `specs/` — capability specs if needed

---

## Technical Decisions

### 1. LSP Integration
- Use IntelliJ's built-in LSP client (available in 2025.3+ CE)
- Connect to `gopls` via stdio (gopls runs as subprocess)
- No additional dependencies — LSP client is native IntelliJ

### 2. Syntax Highlighting Strategy
```
┌───────────────────────────────────────────────────────────────┐
│  HIGHLIGHTING LAYERS                                          │
│                                                               │
│  Layer 1: Grammar-based (native IntelliJ)                     │
│  ├─ Keywords:       func, package, import, type, struct...    │
│  ├─ Comments:       // and /* */                             │
│  ├─ Strings:        "", '', ``                               │
│  ├─ Numbers:       42, 3.14                                  │
│  └─ Operators:      :=, +, -, *, /, <-                       │
│                                                               │
│  Layer 2: Semantic (gopls semanticTokens)                     │
│  ├─ Function names  (entity.name.function)                  │
│  ├─ Variables      (variable, parameter)                    │
│  ├─ Types          (entity.name.type, entity.name.class)    │
│  └─ Constants      (constant)                                │
│                                                               │
│  → Phase 1: Layer 1 only                                     │
│  → Phase 3: Layer 2 when gopls stabilizes                   │
└───────────────────────────────────────────────────────────────┘
```

### 3. Cmd+Click Implementation
- IntelliJ sends `textDocument/definition` to gopls
- gopls returns file URI + range
- IntelliJ navigates to that location

### 4. File Structure
```
src/main/kotlin/com/golighter/
├── GoLighterPlugin.kt              # Plugin entry point
├── lsp/
│   ├── GoLspServerDescriptor.kt   # gopls server descriptor
│   ├── GoLspStreamConnection.kt   # stdio connection
│   └── GoLspClientListener.kt     # LSP event handler
├── grammar/
│   ├── GoLexer.flex               # Lexer definition
│   ├── GoSyntaxHighlighter.kt     # Color scheme
│   └── GoTokenTypes.kt            # Token type constants
├── navigation/
│   └── GoReferenceContributor.kt # Cmd+Click handler
└── META-INF/
    └── plugin.xml                 # Plugin configuration
```

---

## Risks & Unknowns

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| gopls semantic tokens remain incomplete | Medium | Medium | Fall back to grammar-only highlighting |
| Performance issues with gopls on large files | Medium | High | Lazy loading, background indexing |
| IntelliJ LSP client limitations | Low | Medium | Use reference contributor as fallback |
| gopls compatibility breaking changes | Low | Medium | Pin gopls version, test with each gopls release |

---

## Success Criteria

### Must Have (MVP)
- [ ] Syntax highlighting for Go keywords, strings, comments, numbers
- [ ] Cmd+Click navigates to definition within same file
- [ ] Cmd+Click navigates to definitions in imported packages
- [ ] Plugin installs without errors on IntelliJ 2025.3+

### Should Have
- [ ] Find References works
- [ ] Hover shows doc comments
- [ ] Semantic highlighting for function names (via gopls or grammar)

### Nice to Have
- [ ] Call hierarchy
- [ ] Type hierarchy
- [ ] Code actions

---

## Dependencies

### Build Dependencies
- IntelliJ Platform Gradle Plugin
- Kotlin 1.9+
- IntelliJ SDK 2025.3+

### Runtime Dependencies
- gopls (user must have Go installed, gopls comes with it)

### Plugin Dependencies
- `com.intellij.modules.lsp` (LSP API, built-in since 2025.3 CE)
- No external dependencies — everything else is native IntelliJ

---

## Notes

- gopls is the official Go language server from golang.org/x/tools
- It comes with Go installation (`go install golang.org/x/tools/gopls@latest`)
- Users will need Go installed to use this plugin
- The plugin should detect if gopls is available and show helpful error if not