## ADDED Requirements

### Requirement: Hover displays type signature

The plugin SHALL send `textDocument/hover` requests to gopls when the user hovers over a Go expression. The response SHALL display the type signature of the expression in a tooltip.

#### Scenario: Hover on function call shows signature
- **WHEN** the user hovers over `fmt.Printf`
- **THEN** the plugin SHALL display `func Printf(format string, a ...any) (n int, err error)`

#### Scenario: Hover on variable shows type
- **WHEN** the user hovers over a variable
- **THEN** the plugin SHALL display the type of the variable (e.g., `string`, `int`, `*os.File`)

### Requirement: Hover displays documentation

The plugin SHALL display Go doc comments retrieved from gopls alongside the type signature.

#### Scenario: Hover on standard library function shows docs
- **WHEN** the user hovers over `fmt.Println`
- **THEN** the plugin SHALL display both the signature and the Go doc for `Println`

### Requirement: Hover handles errors gracefully

The plugin SHALL handle cases where gopls cannot provide hover information (e.g., syntax errors in the hovered region) without displaying error popups.