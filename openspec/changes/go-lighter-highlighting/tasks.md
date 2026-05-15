## 1. Semantic Token Infrastructure

- [ ] 1.1 Create `GoSemanticTokensHandler.kt` implementing LSP semantic token handling
- [ ] 1.2 Register semantic token handler in LSP client configuration
- [ ] 1.3 Map gopls semantic token types to IntelliJ `TextAttributesKey`
- [ ] 1.4 Create `GoSemanticHighlightVisitor.kt` extending `SemanticHighlightVisitor`
- [ ] 1.5 Implement token mapping (function → entity.name.function, variable → variable, etc.)

## 2. Semantic Highlighting Layer

- [ ] 2.1 Integrate semantic tokens with existing grammar-based highlighter
- [ ] 2.2 Ensure semantic tokens override grammar for overlapping ranges
- [ ] 2.3 Handle incremental semantic token updates
- [ ] 2.4 Implement graceful fallback when semantic tokens unavailable
- [ ] 2.5 Test function name highlighting
- [ ] 2.6 Test variable and parameter highlighting
- [ ] 2.7 Test type highlighting
- [ ] 2.8 Test constant highlighting

## 3. Color Scheme Integration

- [ ] 3.1 Register Go-specific color settings in "Colors and Fonts" page
- [ ] 3.2 Add color keys for: function names, types, variables, parameters, constants
- [ ] 3.3 Ensure colors work in Light theme
- [ ] 3.4 Ensure colors work in Darcula/dark theme
- [ ] 3.5 Test user can customize function color
- [ ] 3.6 Verify highlighting respects editor background

## 4. Progressive Enhancement

- [ ] 4.1 Detect gopls semantic token capability on startup
- [ ] 4.2 Add optional setting for users to enable semantic tokens
- [ ] 4.3 Show notification prompt when semantic tokens disabled in gopls
- [ ] 4.4 Document how to enable semantic tokens in gopls config
- [ ] 4.5 Test fallback behavior when gopls unavailable

## 5. Integration

- [ ] 5.1 Verify semantic highlighting works with `go-lighter-core` LSP connection
- [ ] 5.2 Test with gopls semantic tokens enabled vs disabled
- [ ] 5.3 Performance testing on large Go files
- [ ] 5.4 Run full plugin verification