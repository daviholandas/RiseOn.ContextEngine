---
title: RiseOn.ContextEngine Core Architecture & Context Engine
version: 1.1.0
date_created: 2026-04-01
owner: Davi
tags: [architecture, mcp, cli, context-engineering]
---

# Introduction

This specification outlines the functional and technical architecture for the RiseOn.ContextEngine project. The goal of this product is to provide an efficient, local toolkit comprising a command-line interface (CLI) for project setup and a Model Context Protocol (MCP) server for semantic pruning and on-demand context injection for AI Coding Assistants.

## 1. Purpose & Scope

The purpose of this specification is to define the boundaries, requirements, and constraints for the Phase 1 MVP. It covers:
1. The **Interactive CLI** component used to scaffold specializations directly into the target project via `Spectre.Console`.
2. The **MCP Server Daemon** execution, handling requests over stdio.
3. The local in-memory vector indexing mechanism.
4. Orchestration of the development environment via .NET Aspire.

## 2. Definitions

- **MCP**: Model Context Protocol, standardizing how AI tools communicate with external context sources.
- **RAG**: Retrieval-Augmented Generation.
- **Context Pack**: A collection of markdown rules, identity prompts, and patterns for a domain.
- **CLI**: Command Line Interface, powered by Spectre.Console.

## 3. Requirements, Constraints & Guidelines

- **REQ-001**: The application must provide a CLI interface (e.g., `riseon init`, `riseon add-skill`) to configure user workspaces.
- **REQ-002**: A specific CLI command (`riseon run-mcp`) must start the standard executable accepting MCP JSON-RPC protocol over `stdio`.
- **REQ-003**: Embeddings must be calculated purely locally traversing CPU inference (no external API calls to OpenAI or remote platforms for vector generation).
- **REQ-004**: Vector distance filtering must happen via a local transient store (Semantic Kernel `VolatileMemoryStore`).
- **CON-001**: Log pollution from .NET default loggers must not be emitted to `stdout` during `run-mcp` mode, as `stdout` is strictly reserved for JSON-RPC communication.
- **CON-002**: The project must NOT require end users to install Docker or Postgres to function.
- **GUD-001**: Context output must be enclosed in XML tags (e.g., `<strict_guardrails>`) for semantic LLM bounding.

## 4. Interfaces & Data Contracts

### CLI Commands Interface
| Command | Arguments | Description |
|-----------|------------|-------------|
| `init` | none | Scaffolds the `.riseon` configuration folder in the current developer workspace. |
| `add-skill` | `domain` (str) | Creates a markdown skill defining instructions for AI assistants to invoke the MCP for the specific domain. |
| `run-mcp` | none | Boots the stdio JSON-RPC MCP server daemon. |

### MCP Tools Interface (Exposed during `run-mcp`)
| Tool Name | Parameters | Description |
|-----------|------------|-------------|
| `load_specialization` | `domain` (str), `target_focus` (str[]) | Retrieves semantically pruned rules for a specific domain. |
| `register_lesson` | `domain` (str), `new_lesson` (str) | Inserts a new user preference into the local persistent workspace configuration. |

## 5. Acceptance Criteria

- **AC-001**: Given a project, When a user runs `riseon init`, Then the system initializes a `.riseon` configuration folder cleanly with prompts natively rendered via Spectre.Console.
- **AC-002**: Given an active instance (`riseon run-mcp`), When an AI requests `load_specialization` with `domain="csharp"`, Then the server responds containing localized C# rules without breaking JSON-RPC protocols.

## 6. Test Automation Strategy

- **Test Levels**: Unit for the RAG parsing, Integration for the MCP protocol and CLI routing.
- **Frameworks**: `xUnit`, `FluentAssertions`.

## 7. Rationale & Context

RiseOn.ContextEngine diverges from purely headless architectures by bundling its developer experience (via a Spectre.Console interactive CLI) right inside the same Native AOT binary that hosts the MCP server. This minimizes installation friction.

## 8. Dependencies & External Integrations

- **PLT-001**: .NET SDK 10.0 (Native AOT target).
- **LIB-001**: `Microsoft.SemanticKernel` - Semantic processing and memory store handling.
- **LIB-002**: `Microsoft.ML.OnnxRuntime` - Local CPU execution of embedding models.
- **LIB-003**: `Spectre.Console` & `Spectre.Console.Cli` - Terminal UI and CLI argument routing.

## 9. Related Specifications / Further Reading

- [Model Context Protocol Specification](https://modelcontextprotocol.io)
- [PRD.md](../PRD.md)
