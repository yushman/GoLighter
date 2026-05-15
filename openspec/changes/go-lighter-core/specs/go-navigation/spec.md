## ADDED Requirements

### Requirement: Cmd+Click navigates to definition

The plugin SHALL implement `ReferenceContributor` to intercept Cmd+Click (macOS) / Ctrl+Click (Linux/Windows) actions on identifiers in Go files. The contributor SHALL send `textDocument/definition` requests to gopls and navigate to the returned location.

#### Scenario: Navigate to function definition in same file
- **WHEN** the user Cmd+Click on a function call
- **THEN** the editor SHALL navigate to the function definition within the same file

#### Scenario: Navigate to function in imported package
- **WHEN** the user Cmd+Click on a function from an imported package (e.g., `fmt.Println`)
- **THEN** the editor SHALL navigate to the function definition in the imported package source

#### Scenario: Navigate to type definition
- **WHEN** the user Cmd+Click on a type name
- **THEN** the editor SHALL navigate to the type definition

### Requirement: Goto Declaration action works

The plugin SHALL register a "Goto Declaration" action (accessible via navigate menu or shortcut) that triggers the same definition lookup as Cmd+Click.

#### Scenario: Goto Declaration from menu
- **WHEN** the user selects "Navigate > Declaration" on a Go identifier
- **THEN** the editor SHALL navigate to the definition of that identifier