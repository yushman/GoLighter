## ADDED Requirements

### Requirement: Go lexer tokenizes source files

The plugin SHALL provide a Flex-based lexer that tokenizes Go source files into the following token types:
- Keywords: `func`, `package`, `import`, `type`, `struct`, `interface`, `var`, `const`, `return`, `if`, `else`, `for`, `switch`, `case`, `default`, `break`, `continue`, `go`, `defer`, `select`, `fallthrough`, `range`, `map`, `chan`, `make`, `new`
- Identifiers: variable names, function names, type names
- Strings: double-quoted strings, raw strings with backticks, single-quoted characters
- Comments: single-line (`//`) and multi-line (`/* */`) comments
- Numbers: integers (decimal, hex, octal), floats, complex numbers
- Operators: `:=`, `+`, `-`, `*`, `/`, `%`, `&&`, `||`, `<-`, `<<`, `>>`, `&`, `|`, `^`, `!`, `==`, `!=`, `<`, `>`, `<=`, `>=`
- Delimiters: parentheses, brackets, braces, commas, semicolons, colons
- Preprocessor: `//go:`, `//line`

### Requirement: Syntax highlighter applies colors

The plugin SHALL register a syntax highlighter that maps lexer tokens to editor colors using IntelliJ's `SyntaxHighlighter` interface and `TextAttributesKey` definitions.

#### Scenario: Keyword highlighting
- **WHEN** the user opens a Go file
- **THEN** keywords like `func`, `package`, `import` SHALL be highlighted with the keyword color

#### Scenario: String highlighting
- **WHEN** the user opens a Go file
- **THEN** string literals SHALL be highlighted with the string color

#### Scenario: Comment highlighting
- **WHEN** the user opens a Go file
- **THEN** comments (`//` and `/* */`) SHALL be highlighted with the comment color

### Requirement: Highlighting works for `.go` files

The plugin SHALL register file type detection for Go files with `.go` extension. Go files SHALL be highlighted using the Go syntax highlighter.

#### Scenario: Go file detection
- **WHEN** the user opens a file named `main.go`
- **THEN** the file SHALL be recognized as a Go file and use Go syntax highlighting