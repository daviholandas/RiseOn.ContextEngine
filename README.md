<div align="center">
  <h1>RiseOn.ContextEngine</h1>
  <p><strong>Transforming Generalist LLMs into Specialists On-Demand via Context Engineering</strong></p>

  <p>
    <img src="https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet" alt=".NET 10" />
    <img src="https://img.shields.io/badge/Architecture-Native_AOT-success" alt="Native AOT" />
    <img src="https://img.shields.io/badge/Protocol-MCP-blue.svg" alt="Model Context Protocol" />
    <img src="https://img.shields.io/badge/AI-Semantic_Kernel-blueviolet" alt="Semantic Kernel" />
    <img src="https://img.shields.io/badge/Inference-ONNX_CPU-orange" alt="ONNX CPU" />
  </p>
</div>

## ✨ Overview

**RiseOn.ContextEngine** is a high-performance Dynamic Context Provider combining a rich interactive developer CLI and a Model Context Protocol (MCP) server. It is designed to run locally, providing lean, surgical, and structured domain-specific context (Context Packs) to AI coding assistants precisely when they need it.

Instead of orchestrating complex multi-agent workflows with heavy state management, RiseOn.ContextEngine acts as an external **"Brain"**. By using the built-in CLI to scaffold configurations onto your project, your LLMs become experts without hallucinating standard setups or polluting their context windows.


## 🏗 Architecture

RiseOn.ContextEngine connects your AI Assistant straight to semantic local knowledge, completely off-cloud.

```mermaid
graph TD
    Client["AI Assistant IDE<br/>Cursor / VS Code / OpenCode"] -- "MCP Protocol<br/>(stdio)" --> Engine["RiseOn.ContextEngine<br/>Native AOT Binary"]
    
    subgraph ContextEngine Features
        CLI(("CLI Mode<br/>Spectre.Console")) -. "scaffolds" .-> ConfigDirs["/.riseon Workspace Configurations"]
        MCP(("Daemon Mode<br/>MCP Server")) -- "reads" --> ConfigDirs
        
        MCP -- "Target Focus" --> RAG["Semantic distance filtering"]
        RAG -- "all-MiniLM-L6-v2" --> ONNX("Microsoft.ML.OnnxRuntime<br/>CPU Inference")
        ONNX --> Mem["VolatileMemoryStore"]
    end
```


## 🚀 Key Features

* 🛠️ **Interactive Scaffold CLI**: Beautiful and intuitive terminal commands (powered by `Spectre.Console`) to easily initialize rules (`riseon init`) and configure LLM skills (`riseon add-skill`) on your existing codebases.
* 🎯 **Semantic Pruning (Surgical RAG)**: Fast in-memory embeddings via CPU return *only* the specific guidelines relevant to the current coding task, ignoring irrelevant instructions.
* ⚡ **Ultra-Fast & Lightweight**: Built with .NET 10 (Native AOT). Ships as a completely self-contained tiny executable that starts in milliseconds without requiring Docker or Postgres!
* 🧠 **Learn & Evolve**: Automatically save preferences and AI corrections locally via the `register_lesson` MCP tool.
* 🧪 **Developer First Orchestration**: Leverages .NET Aspire to orchestrate development testing, providing OpenTelemetry and log streaming.


## 💻 Tech Stack

| Component | Technology | Description |
|-----------|------------|-------------|
| **Core Runtime** | [.NET 10 (Native AOT)](https://dotnet.microsoft.com/) | Provides near-instant startup times and minimal memory footprint. |
| **Terminal UI** | [Spectre.Console](https://spectreconsole.net/) | Rich GUI-like interactions for scaffolding domains directly from the terminal. |
| **Agent Protocol** | [Model Context Protocol (MCP)](https://modelcontextprotocol.io) | The open standard establishing communication flows for AI context injection. |
| **AI RAG Pipeline** | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | Orchestrates chunks, text partitioning, and similarity mapping. |
| **Local Inference** | [ONNX Runtime](https://onnxruntime.ai/) | Generates vectors on CPU locally to guarantee 100% data privacy. |


## 🏁 Quickstart

### 1. Initialize a workspace
```bash
# Initialize a workspace configuration inside the current directory
$ riseon init
```

### 2. Scaffold Skills
```bash
# Scaffold a specific instruction skill for your AI to use
$ riseon add-skill dotnet-backend
```

### 3. Mount the MCP Server
```bash
# Launch the MCP server over stdio for Cursor/Opencode integration
$ riseon run-mcp
```


## 🔧 Agent Interaction Flow

A typical interaction between an AI Assistant and the running `riseon run-mcp` daemon looks like this:

**1. AI Assistant calls `load_specialization`**
```json
{
  "method": "tools/call",
  "params": {
    "name": "load_specialization",
    "arguments": {
      "domain": "csharp",
      "target_focus": ["dependency-injection", "unit-testing"]
    }
  }
}
```

**2. RiseOn.ContextEngine processes the request**
* Engine hashes and computes exact semantic similarities based on your `.riseon/csharp.md` instructions using ONNX CPU.
* Matches strictly to pieces of text regarding `dependency-injection` and `unit-testing`.

**3. The LLM receives optimized context back to ground its generation process!**

---
<div align="center">
Built with ❤️ towards local, transparent, and private Context Engineering.
</div>
