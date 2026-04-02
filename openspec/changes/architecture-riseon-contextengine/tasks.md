## 1. Project Setup & Dependency Configuration

- [ ] 1.1 Scaffold basic .NET 10 project for RiseOn.ContextEngine optimized for Native AOT.
- [ ] 1.2 Add NuGet dependencies `Spectre.Console`, `Microsoft.SemanticKernel`, and `Microsoft.ML.OnnxRuntime`.
- [ ] 1.3 Configure .NET Aspire orchestration wrapper.

## 2. CLI Interactive Scaffolding

- [ ] 2.1 Implement `riseon init` CLI command using `Spectre.Console` to scaffold `.riseon` directories.
- [ ] 2.2 Implement `riseon add-skill <domain>` to bootstrap markdown templates for domain skills.
- [ ] 2.3 Wire up CLI parsing logic to resolve commands.

## 3. MCP Daemon & Logging Limits

- [ ] 3.1 Implement `riseon run-mcp` daemon initialization over `stdio`.
- [ ] 3.2 Strip all internal loggers from emitting diagnostics to `stdout` ensuring JSON-RPC consistency.
- [ ] 3.3 Bootstrap JSON-RPC stream read/write pipeline.

## 4. RAG Implementation (Semantic + ONNX)

- [ ] 4.1 Implement `LocalEmbeddingService` using ONNX CPU inference logic.
- [ ] 4.2 Inject `VolatileMemoryStore` for transient embeddings per-session.
- [ ] 4.3 Develop `load_specialization` tool to execute semantic string match based on `focus_targets` against memory.
- [ ] 4.4 Develop `register_lesson` tool to persist new lessons into local workspace configs.

## 5. Verification & Native AOT Tuning

- [ ] 5.1 Implement JSON source generators to safely pass Native AOT reflection checks for tool schemas.
- [ ] 5.2 Perform standalone testing to ensure Docker/Postgres environments are entirely unnecessary.
- [ ] 5.3 Create standard verification unit tests for vector similarity pruning capabilities.
