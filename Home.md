<div align="center">

# 🧬 CodeGenesis

[![CI](https://github.com/viamus/code-genesis/actions/workflows/ci.yml/badge.svg)](https://github.com/viamus/code-genesis/actions/workflows/ci.yml)
[![.NET](https://img.shields.io/badge/.NET-10.0-purple?logo=dotnet)](https://dotnet.microsoft.com/)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Backend-orange?logo=anthropic)](https://docs.anthropic.com/en/docs/claude-code)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/viamus/code-genesis/blob/main/LICENSE)

**A .NET CLI engine that orchestrates multi-step AI pipelines using Claude Code as the execution backend.**

Define pipelines in YAML · Compose agents with Markdown bundles · Let Claude handle the rest

</div>

---

## 📖 Wiki Navigation

| | Page | Description |
|---|---|---|
| 🚀 | **[Getting Started](Getting-Started)** | Prerequisites, installation and first pipeline |
| 💻 | **[CLI Reference](CLI-Reference)** | `run` and `run-pipeline` commands |
| 📋 | **[Pipeline YAML Reference](Pipeline-YAML-Reference)** | YAML structure, template variables, max_turns |
| 🔀 | **[Step Types](Step-Types)** | Simple, Foreach, Parallel, ParallelForeach, Approval, UsePipeline |
| 🔌 | **[MCP Servers](MCP-Servers)** | Custom tools via MCP stdio protocol |
| 📦 | **[Context Bundles](Context-Bundles)** | Reusable agent instruction packages |
| ⚙️ | **[Configuration](Configuration)** | Environment variables, appsettings.json, logs |
| 🏗️ | **[Project Structure](Project-Structure)** | Full source tree and architecture |
| 🧪 | **[Testing](Testing)** | Test project, coverage, CI pipeline |

---

## 🔄 How It Works

```mermaid
graph LR
    A[📄 YAML Pipeline] --> B[🧬 CodeGenesis Engine]
    B --> C[🤖 Claude Code CLI]
    C --> D[📝 Plan]
    C --> E[⚡ Execute]
    C --> F[✅ Validate]
    D --> G[📦 Output]
    E --> G
    F --> G
```

## ⚡ Quick Start

```bash
# Clone & build
git clone https://github.com/viamus/code-genesis.git && cd code-genesis
dotnet build

# Run a pipeline
dotnet run --project CodeGenesis.Engine -- run-pipeline examples/hello-world.yml

# Run an ad-hoc task
dotnet run --project CodeGenesis.Engine -- run "Add retry logic to the HttpClient service"
```

> [!TIP]
> Check the [Getting Started](Getting-Started) page for detailed setup instructions.
