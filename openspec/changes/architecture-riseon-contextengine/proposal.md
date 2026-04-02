## Why

We need a lightweight, low-friction toolkit for semantic pruning and on-demand context injection for AI Coding Assistants. Existing headless architectures or heavy dependencies (Docker, Postgres) pose adoption friction. RiseOn.ContextEngine diverges by bundling its developer experience (via a Spectre.Console interactive CLI) right inside the same Native AOT binary that hosts the MCP server. This minimizes installation friction, requires no external dependencies (local ONNX Embeddings), and operates entirely via CPU inference to ensure privacy and low operational cost.

## What Changes

- Create a new .NET 10 (Native AOT) project containing both the CLI and the MCP server.
- Implement an interactive CLI using `Spectre.Console` for project scaffolding (`riseon init`, `riseon add-skill`).
- Implement an MCP ServerDaemon running over `stdio` to field localized context requests (`load_specialization`, `register_lesson`).
- Integrate `Microsoft.SemanticKernel` with `Microsoft.ML.OnnxRuntime` for completely local, CPU-based embeddings and transient `VolatileMemoryStore` for RAG without external databases.
- Ensure strict logging constraints so `stdout` is not polluted for MCP compatibility.
- Ensure no requirement for Docker or Postgres.

## Capabilities

### New Capabilities
- `cli-scaffolding`: A command-line interface to scaffold `.riseon` configurations and domains directly into the user's workspace natively.
- `mcp-server`: An MCP standard implementation over `stdio` for context injection (`load_specialization` and `register_lesson`).
- `local-rag`: CPU-based semantic similarity and indexing using ONNX runtime and Semantic Kernel's `VolatileMemoryStore`.

### Modified Capabilities
- (None) Let this stand as greenfield logic for RiseOn.ContextEngine.

## Impact

This introduces the core Native AOT executable for RiseOn.ContextEngine. It does not negatively impact existing APIs, but serves as the foundational binary for all local MCP and CLI context engineering. Dependencies are tightly constrained (SemanticKernel, OnnxRuntime, Spectre.Console).
