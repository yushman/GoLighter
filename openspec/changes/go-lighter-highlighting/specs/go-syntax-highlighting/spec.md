## MODIFIED Requirements

### Requirement: Syntax highlighter applies colors

The plugin SHALL register a syntax highlighter that maps lexer tokens to editor colors using IntelliJ's `SyntaxHighlighter` interface and `TextAttributesKey` definitions. The highlighter SHALL also layer semantic token highlighting from gopls on top of grammar-based highlighting.

#### Scenario: Keyword highlighting
- **WHEN** the user opens a Go file
- **THEN** keywords like `func`, `package`, `import` SHALL be highlighted with the keyword color

#### Scenario: String highlighting
- **WHEN** the user opens a Go file
- **THEN** string literals SHALL be highlighted with the string color

#### Scenario: Comment highlighting
- **WHEN** the user opens a Go file
- **THEN** comments (`//` and `/* */`) SHALL be highlighted with the comment color

#### Scenario: Semantic overlay on grammar
- **WHEN** gopls provides semantic tokens for a Go file
- **THEN** semantic highlighting SHALL be layered on top of grammar highlighting, with semantic taking precedence for tokens gopls specifies