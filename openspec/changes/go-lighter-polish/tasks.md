## 1. Diagnostics Integration

- [ ] 1.1 Create `GoDiagnosticAnnotationHolder.kt` handling gopls `textDocument/publishDiagnostics`
- [ ] 1.2 Map gopls diagnostic severity to IntelliJ highlight levels (error, warning)
- [ ] 1.3 Register annotation holder in `plugin.xml`
- [ ] 1.4 Implement Problems tool window integration
- [ ] 1.5 Make diagnostics clickable to navigate to source location
- [ ] 1.6 Test syntax error appears with red underline
- [ ] 1.7 Test warning appears with yellow underline
- [ ] 1.8 Test diagnostic clears after fix

## 2. Code Actions

- [ ] 2.1 Create `GoCodeActionIntentionAction.kt` extending `IntentionAction`
- [ ] 2.2 Implement `checkAvailable()` to verify context
- [ ] 2.3 Send `textDocument/codeAction` request to gopls
- [ ] 2.4 Display available actions in Alt+Enter menu
- [ ] 2.5 Implement `invoke()` to apply selected action edits
- [ ] 2.6 Register intention action in `plugin.xml`
- [ ] 2.7 Test missing import quick-fix
- [ ] 2.8 Test type error quick-fix
- [ ] 2.9 Test unsupported action handled gracefully

## 3. Workspace Symbol Search

- [ ] 3.1 Create `GoSymbolsSearcher.kt` implementing `SymbolsSearcher`
- [ ] 3.2 Send `workspace/symbol` request to gopls
- [ ] 3.3 Parse gopls symbol response (name, kind, location)
- [ ] 3.4 Map symbol kind to IntelliJ `SymbolItem.SymbolKind`
- [ ] 3.5 Display results in navigation popup
- [ ] 3.6 Implement navigation to selected symbol
- [ ] 3.7 Register symbols searcher in `plugin.xml`
- [ ] 3.8 Test symbol search for function
- [ ] 3.9 Test symbol search for type
- [ ] 3.10 Test fuzzy matching

## 4. Integration

- [ ] 4.1 Verify diagnostics update in real-time as user types
- [ ] 4.2 Test code actions work with LSP connection from `go-lighter-core`
- [ ] 4.3 Verify symbol search works across multiple packages
- [ ] 4.4 Performance testing on large workspace
- [ ] 4.5 Full plugin verification with all phases