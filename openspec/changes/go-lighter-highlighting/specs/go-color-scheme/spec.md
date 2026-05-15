## ADDED Requirements

### Requirement: Go highlighting works in Light theme

The plugin SHALL ensure Go syntax highlighting is visible and correct when the user selects IntelliJ's Light theme.

#### Scenario: Keywords in Light theme
- **WHEN** the user opens a Go file with Light theme active
- **THEN** keywords SHALL be visible with appropriate contrast

### Requirement: Go highlighting works in Darcula theme

The plugin SHALL ensure Go syntax highlighting is visible and correct when the user selects IntelliJ's Darcula (dark) theme.

#### Scenario: Keywords in Darcula theme
- **WHEN** the user opens a Go file with Darcula theme active
- **THEN** keywords SHALL be visible with appropriate contrast

### Requirement: User can customize Go colors

The plugin SHALL register Go-specific color settings in IntelliJ's "Colors and Fonts" preferences page, allowing users to customize highlighting colors for Go-specific constructs.

#### Scenario: Customize function color
- **WHEN** the user navigates to Settings > Editor > Color Scheme > Go
- **THEN** the user SHALL be able to customize the color for function names

### Requirement: Highlighting respects editor background

The plugin SHALL ensure highlighting colors blend naturally with the editor background regardless of theme selection.