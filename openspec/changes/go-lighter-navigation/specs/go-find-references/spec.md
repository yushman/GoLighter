## ADDED Requirements

### Requirement: Find references returns all symbol usages

The plugin SHALL send `textDocument/references` requests to gopls when the user requests "Find References". The response SHALL include locations of all references to the selected symbol across the project.

#### Scenario: Find references for function call
- **WHEN** the user selects "Find References" on a function call `fmt.Println`
- **THEN** gopls SHALL return all locations where `fmt.Println` is called

#### Scenario: Find references for type
- **WHEN** the user selects "Find References" on a type name `io.Reader`
- **THEN** gopls SHALL return all places where `io.Reader` is used as a type

#### Scenario: Find references excludes out-of-scope files
- **WHEN** references are in build-constrained files (e.g., `foo_windows.go`)
- **THEN** gopls SHALL return only references matching the current file's build configuration

### Requirement: References are displayed in tool window

The plugin SHALL display reference results in IntelliJ's "Find Usages" tool window, allowing the user to navigate to each reference location.

### Requirement: References include documentation for built-in symbols

The plugin SHALL handle the case where gopls returns an error for built-in symbols (e.g., `int`, `append`), displaying a message that references cannot be shown for language built-ins.