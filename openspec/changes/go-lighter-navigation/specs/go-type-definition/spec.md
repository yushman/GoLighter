## ADDED Requirements

### Requirement: Type definition navigates to expression type

The plugin SHALL send `textDocument/typeDefinition` requests to gopls when the user requests "Go to Type Definition". The response SHALL navigate to the type declaration of the selected expression.

#### Scenario: Navigate to type of variable
- **WHEN** the user Cmd+Click (or menu) on a variable `var f *os.File`
- **THEN** the editor SHALL navigate to `type File struct {...}` in `os.File`

#### Scenario: Navigate to type of function return
- **WHEN** the user requests type definition on a function call that returns a type
- **THEN** the editor SHALL navigate to the return type definition

### Requirement: Type definition strips pointers and arrays

The type definition lookup SHALL strip pointer (`*`), array (`[]`), and other indirections to find the underlying type.