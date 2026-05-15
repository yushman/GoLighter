## ADDED Requirements

### Requirement: Alt+Enter shows Go quick-fixes

The plugin SHALL register code action support so that pressing Alt+Enter (or the equivalent "Show Intention Actions") on a Go problem shows available quick-fixes from gopls.

#### Scenario: Missing import quick-fix
- **WHEN** the user places the caret on an unresolved identifier (missing import)
- **AND** gopls offers an import quick-fix
- **THEN** pressing Alt+Enter SHALL show "Add import" as a suggestion

#### Scenario: Variable type quick-fix
- **WHEN** the user places the caret on a type error
- **AND** gopls offers a fix
- **THEN** pressing Alt+Enter SHALL show the available fix as a suggestion

### Requirement: Code actions apply changes

The plugin SHALL handle `textDocument/codeAction` requests to gopls and apply the returned edits to the workspace.

#### Scenario: Apply import fix
- **WHEN** the user selects "Add import" from the Alt+Enter menu
- **THEN** the import statement SHALL be added to the file

### Requirement: Code actions are limited to current file where appropriate

The plugin SHALL ensure code actions that only apply to the current file (like adding imports) do not trigger unnecessary file modifications elsewhere.

### Requirement: Unsupported code actions handled gracefully

The plugin SHALL handle cases where gopls returns code actions that cannot be applied (e.g., requiring user input) without crashing or showing errors.