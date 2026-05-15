## ADDED Requirements

### Requirement: Implementation lookup finds interface implementations

The plugin SHALL send `textDocument/implementation` requests to gopls to find all types that implement a given interface. This works in both directions: interface to concrete types, and concrete type to interfaces.

#### Scenario: Find implementations of interface
- **WHEN** the user selects "Find Implementations" on `io.Reader`
- **THEN** gopls SHALL return all types implementing `io.Reader` (e.g., `*os.File`, `*bytes.Buffer`)

#### Scenario: Find interfaces for concrete type
- **WHEN** the user selects "Find Implementations" on `*os.File`
- **THEN** gopls SHALL return all interfaces implemented by `*os.File` (e.g., `io.Reader`, `io.Writer`, `io.Closer`)

#### Scenario: Find interface methods
- **WHEN** the user selects "Find Implementations" on an interface method signature
- **THEN** gopls SHALL return all concrete implementations of that method

### Requirement: Implementation results include cross-package types

The implementation lookup SHALL include exported types from other packages in the project.