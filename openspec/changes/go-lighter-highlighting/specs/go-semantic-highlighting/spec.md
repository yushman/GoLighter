## ADDED Requirements

### Requirement: Semantic tokens highlight function names

The plugin SHALL register a semantic token provider that handles LSP `textDocument/semanticTokens` responses from gopls. Function name tokens SHALL be highlighted with the identifier color distinct from other identifiers.

#### Scenario: Function declaration highlighting
- **WHEN** gopls returns semantic tokens for a file with `func main()`
- **THEN** `main` SHALL be highlighted as a function (entity.name.function)

#### Scenario: Method highlighting
- **WHEN** gopls returns semantic tokens for a file with `func (t *T) Method()`
- **THEN** `Method` SHALL be highlighted as a function

### Requirement: Semantic tokens highlight variables and parameters

The plugin SHALL highlight variables and parameters distinctly from other identifiers using semantic token information from gopls.

#### Scenario: Variable highlighting
- **WHEN** gopls returns semantic tokens for a file with `var x int`
- **THEN** `x` SHALL be highlighted as a variable

#### Scenario: Parameter highlighting
- **WHEN** gopls returns semantic tokens for `func foo(param string)`
- **THEN** `param` SHALL be highlighted as a parameter

### Requirement: Semantic tokens highlight types

The plugin SHALL highlight type names using semantic tokens from gopls.

#### Scenario: Type highlighting
- **WHEN** gopls returns semantic tokens for `type MyStruct struct`
- **THEN** `MyStruct` SHALL be highlighted as a type (entity.name.type)

#### Scenario: Struct field type highlighting
- **WHEN** gopls returns semantic tokens for a struct field `Field int`
- **THEN** `Field` SHALL be highlighted appropriately

### Requirement: Semantic tokens highlight constants

The plugin SHALL highlight constant declarations using semantic tokens from gopls.

#### Scenario: Const highlighting
- **WHEN** gopls returns semantic tokens for `const Pi = 3.14`
- **THEN** `Pi` SHALL be highlighted as a constant

### Requirement: Graceful fallback when gopls semantic tokens unavailable

The plugin SHALL fall back to grammar-based highlighting when gopls semantic tokens are not available, are incomplete, or when gopls returns an error.

#### Scenario: gopls not running
- **WHEN** gopls is not available or not responding
- **THEN** the plugin SHALL continue to provide grammar-based highlighting without error

#### Scenario: gopls semantic tokens disabled
- **WHEN** gopls has semantic tokens disabled (default due to performance)
- **THEN** the plugin SHALL fall back to grammar-based highlighting