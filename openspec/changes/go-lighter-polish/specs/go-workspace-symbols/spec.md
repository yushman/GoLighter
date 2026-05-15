## ADDED Requirements

### Requirement: Symbol search queries workspace

The plugin SHALL support `workspace/symbol` LSP requests to search for symbols across the entire workspace. This enables "Navigate > Symbol" functionality in IntelliJ.

#### Scenario: Search for function by name
- **WHEN** the user presses Cmd+Shift+T (or Navigate > Symbol) and types a function name
- **THEN** the plugin SHALL query gopls via `workspace/symbol`
- **AND** display matching symbols from across the workspace

#### Scenario: Fuzzy symbol search
- **WHEN** the user types a partial name
- **THEN** gopls SHALL return symbols matching via fuzzy matching

### Requirement: Symbol search results are navigable

The plugin SHALL display symbol search results in IntelliJ's navigation popup, allowing the user to select a result and navigate to its definition.

#### Scenario: Navigate to selected symbol
- **WHEN** the user selects a symbol from search results
- **THEN** the editor SHALL navigate to the file and line where the symbol is defined

### Requirement: Symbol kinds are displayed correctly

The plugin SHALL display the symbol kind (function, method, type, variable, constant) in the search results to help users identify the correct symbol.

#### Scenario: Function vs Type distinction
- **WHEN** search results include both `Read` function and `Read` type
- **THEN** each result SHALL show its kind (e.g., "Read (function)" vs "Read (type)")

### Requirement: Symbol search handles large workspaces

The plugin SHALL handle workspaces with many packages and symbols without blocking the UI, using gopls's built-in async handling.