## 1. Project Setup

- [ ] 1.1 Create directory structure: `src/main/kotlin/com/golighter/{lsp,grammar,navigation}`
- [ ] 1.2 Update `plugin.xml` to remove dependency on `org.jetbrains.plugins.go` (paid plugin)
- [ ] 1.3 Add plugin.xml dependency on `com.intellij.modules.lsp` (LSP API)
- [ ] 1.4 Verify plugin compiles and runs in test harness

## 2. Go Grammar and Syntax Highlighting

- [ ] 2.1 Create `GoLexer.flex` with token definitions for keywords, strings, comments, numbers, operators
- [ ] 2.2 Generate lexer using JFlex
- [ ] 2.3 Create `GoTokenTypes.kt` with token type constants
- [ ] 2.4 Create `GoSyntaxHighlighter.kt` implementing `SyntaxHighlighter`
- [ ] 2.5 Create `GoColorSettingsPage.kt` for editor color customization
- [ ] 2.6 Register file type and highlighter in `plugin.xml`
- [ ] 2.7 Test highlighting with sample Go files

## 3. LSP Client Integration

- [ ] 3.1 Create `GoLspServerDescriptor.kt` extending `LspServerDescriptorBase`
- [ ] 3.2 Create `GoLspStreamConnectionHolder.kt` for stdio connection
- [ ] 3.3 Create `GoLspClientListener.kt` implementing `LspServerNotificationHandler`
- [ ] 3.4 Implement gopls availability check (verify gopls in PATH)
- [ ] 3.5 Implement notification display for missing gopls case
- [ ] 3.6 Register LSP extension in `plugin.xml`
- [ ] 3.7 Test LSP connection startup with real gopls

## 4. Navigation (Cmd+Click)

- [ ] 4.1 Create `GoReferenceContributor.kt` extending `ReferenceContributor`
- [ ] 4.2 Implement `getReferencesByResolve()` to query gopls via `textDocument/definition`
- [ ] 4.3 Map gopls response to IntelliJ `PsiElement` navigation
- [ ] 4.4 Register reference contributor in `plugin.xml`
- [ ] 4.5 Test Cmd+Click on local function calls
- [ ] 4.6 Test Cmd+Click on imported package functions
- [ ] 4.7 Test Cmd+Click on type definitions

## 5. Integration and Polish

- [ ] 5.1 Test plugin installation in IntelliJ 2025.3.5
- [ ] 5.2 Add progress indicator during LSP initialization
- [ ] 5.3 Add error recovery / gopls restart logic
- [ ] 5.4 Write basic integration tests for grammar
- [ ] 5.5 Verify plugin passes `verifyPlugin` Gradle task