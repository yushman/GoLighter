## ADDED Requirements

### Requirement: gopls diagnostics appear in editor

The plugin SHALL display diagnostics (errors, warnings, informational messages) returned from gopls via LSP `textDocument/publishDiagnostics` notifications. Diagnostics SHALL appear as inline markers in the editor gutter and underline.

#### Scenario: Syntax error highlighted
- **WHEN** gopls detects a syntax error in a Go file
- **THEN** the error SHALL be highlighted in the editor with a red underline and gutter icon

#### Scenario: Compiler warning displayed
- **WHEN** gopls detects a warning (e.g., unused variable)
- **THEN** the warning SHALL be highlighted in the editor with a yellow underline

### Requirement: Diagnostics appear in Problems tool window

The plugin SHALL register Go diagnostics with IntelliJ's Problems tool window, listing all errors and warnings for the current file or project.

#### Scenario: Problems tool window lists errors
- **WHEN** the user opens the Problems tool window
- **THEN** Go-related errors and warnings from gopls SHALL be listed

### Requirement: Click on diagnostic navigates to location

The plugin SHALL allow users to click on a diagnostic in the Problems tool window to navigate to the corresponding location in the editor.

### Requirement: Diagnostics update on file changes

The plugin SHALL update diagnostics in real-time as the user edits Go files, via gopls `textDocument/publishDiagnostics` notifications.

#### Scenario: Error clears after fix
- **WHEN** the user fixes an error in a Go file
- **THEN** gopls SHALL send an updated diagnostic notification, and the error highlight SHALL be removed