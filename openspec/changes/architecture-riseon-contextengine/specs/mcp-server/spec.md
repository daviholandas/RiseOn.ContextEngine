## ADDED Requirements

### Requirement: MCP daemon execution
The solution SHALL support launching as an MCP JSON-RPC server over stdio.

#### Scenario: Launch server daemon
- **WHEN** user executes `riseon run-mcp`
- **THEN** system initializes standard input/output daemon without emitting diagnostic logs to stdout.

### Requirement: Load Specializations
The server SHALL expose a `load_specialization` MCP tool to return domain-specific context.

#### Scenario: Requesting C# context
- **WHEN** an AI tool requests `load_specialization` with `domain=csharp`
- **THEN** the server retrieves the relevant C# rules and responds with a JSON-RPC standard MCP payload.

### Requirement: Register Lessons
The server SHALL expose a `register_lesson` MCP tool to save preference updates.

#### Scenario: Recording a user preference
- **WHEN** an AI tool requests `register_lesson` with `new_lesson`
- **THEN** the server appends the lesson to the workspace configurations.
