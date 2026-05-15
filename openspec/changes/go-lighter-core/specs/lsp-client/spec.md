## ADDED Requirements

### Requirement: LSP client connects to gopls server

The plugin SHALL establish an LSP connection to the gopls language server via stdio. The connection SHALL be initialized using the LSP `initialize` request with the appropriate server capabilities.

### Requirement: LSP client handles server lifecycle

The plugin SHALL manage the gopls server lifecycle including:
- Starting the gopls process
- Sending `initialize` request with client capabilities
- Handling `initialized` notification from server
- Sending `shutdown` request on project close
- Sending `exit` notification to terminate server

### Requirement: LSP client tracks active text documents

The plugin SHALL track open Go files as LSP text documents, sending `textDocument/didOpen` and `textDocument/didClose` notifications as files are opened and closed in the IDE.

### Requirement: Plugin detects gopls availability on startup

The plugin SHALL detect whether gopls is installed and available in the user's PATH. If gopls is not available, the plugin SHALL display a notification with instructions for installation.

#### Scenario: gopls is installed
- **WHEN** the plugin starts and gopls is found in PATH
- **THEN** the plugin initializes the LSP connection to gopls

#### Scenario: gopls is not installed
- **WHEN** the plugin starts and gopls is NOT found in PATH
- **THEN** the plugin shows a notification: "Go language server (gopls) is not installed. Please run: go install golang.org/x/tools/gopls@latest"