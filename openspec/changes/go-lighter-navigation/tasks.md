## 1. Find References

- [ ] 1.1 Create `GoFindUsagesHandler.kt` extending `XrefManager.XrefUsageHandler`
- [ ] 1.2 Create `GoFindUsagesHandlerFactory.kt` extending `XrefHandlerFactory`
- [ ] 1.3 Register handler factory in `plugin.xml`
- [ ] 1.4 Implement `computeUsages()` to send `textDocument/references` to gopls
- [ ] 1.5 Map gopls response locations to `XrefItem` list
- [ ] 1.6 Handle special case for built-in symbols (return friendly message)
- [ ] 1.7 Test Find References on function call
- [ ] 1.8 Test Find References on type

## 2. Type Definition

- [ ] 2.1 Create `GoTypeDefinitionHandler.kt` implementing navigation
- [ ] 2.2 Send `textDocument/typeDefinition` request to gopls
- [ ] 2.3 Map response to `PsiElement` navigation target
- [ ] 2.4 Register in `plugin.xml` as `TypeProvider`
- [ ] 2.5 Test navigation from pointer variable to type
- [ ] 2.6 Test navigation from array/slice to element type

## 3. Implementation Lookup

- [ ] 3.1 Create `GoImplementationHandler.kt` for finding implementations
- [ ] 3.2 Send `textDocument/implementation` request to gopls
- [ ] 3.3 Handle bidirectional lookup (interface→impls, type→interfaces)
- [ ] 3.4 Register in `plugin.xml` as `ImplementationProvider`
- [ ] 3.5 Test Find Implementations on `io.Reader`
- [ ] 3.6 Test Find Implementations on `*os.File`

## 4. Hover Documentation

- [ ] 4.1 Create `GoDocumentationProvider.kt` implementing `DocumentationProvider`
- [ ] 4.2 Send `textDocument/hover` request to gopls on documentation lookup
- [ ] 4.3 Parse gopls hover response (markdown with signature + docs)
- [ ] 4.4 Register provider in `plugin.xml`
- [ ] 4.5 Test hover on standard library function
- [ ] 4.6 Test hover on user-defined function
- [ ] 4.7 Test hover on variable (shows type)
- [ ] 4.8 Test graceful handling when hover fails

## 5. Integration

- [ ] 5.1 Verify all features work together with `go-lighter-core`
- [ ] 5.2 Test keyboard shortcuts (Shift+F1 for docs)
- [ ] 5.3 Add progress indicators for long-running requests
- [ ] 5.4 Run full plugin verification