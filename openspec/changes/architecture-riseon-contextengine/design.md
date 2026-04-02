## Context

RiseOn.ContextEngine must be delivered as a zero-friction toolkit for developers. Currently, managing MCPs or RAG toolkits often requires setting up Postgres (pgvector) or Docker, which inherently reduces the speed of local workflow adoption. We aim to overcome this by producing a unified `.NET 10` application, compiled ahead-of-time (Native AOT), which encompasses an interactive CLI and an MCP standard server daemon executing entirely on the CPU.

## Goals / Non-Goals

**Goals:**
- Deliver a single executable (Native AOT) that functions as both a CLI tool (`riseon init`) and an MCP server (`riseon run-mcp`).
- Execute all embeddings mapping via CPU strictly (local `all-MiniLM-L6-v2` or similar small ONNX model) without external HTTP requests.
- Parse domain `Context Packs` and perform vector distance filtering in Volatile Memory.

**Non-Goals:**
- Hosting vector databases externally (e.g., Qdrant, Postgres).
- Cloud LLM fallback for embeddings.
- Non-standard JSON-RPC execution.

## Decisions

- **Framework**: .NET 10 + Aspire for orchestration and dependency injection.
- **CLI Framework**: `Spectre.Console` chosen for its rich interaction capabilities and deterministic CLI routing.
- **RAG + Embeddings Engine**: `Microsoft.SemanticKernel` + `Microsoft.ML.OnnxRuntime.DirectML` (or CPU default) specifically to enable offline generation of embeddings.
- **Memory Store**: `Microsoft.SemanticKernel.Memory.VolatileMemoryStore` to ensure no disk persistence is required for temporary RAG context filtering, dropping state on exit.
- **Native AOT compilation**: To ensure zero runtime latency when starting the MCP process and minimizing user installations.

## Risks / Trade-offs

- **Risk**: Native AOT restricts runtime reflection. 
  - **Mitigation**: We will enforce source generation (e.g., `System.Text.Json` source generators) for all MCP JSON protocols and SemanticKernel extensions.
- **Risk**: Large ONNX model binary distribution size.
  - **Mitigation**: Exclude the model from the binary itself; CLI will automatically download a minimal ONNX model into appdata if missing on first `run-mcp` execution.
