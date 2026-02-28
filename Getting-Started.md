# 🚀 Getting Started

## Prerequisites

| Requirement | Link |
|---|---|
| .NET 10 SDK (preview) | [Download](https://dotnet.microsoft.com/download/dotnet/10.0) |
| Claude Code CLI | [Getting Started](https://docs.anthropic.com/en/docs/claude-code/getting-started) |
| Anthropic API key | [Console](https://console.anthropic.com/) |

---

## 📥 Installing Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

After installing, authenticate and verify:

```bash
claude login
claude --version
```

> [!NOTE]
> For detailed setup instructions, see the [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/getting-started).

---

## 1️⃣ Clone the repository

```bash
git clone https://github.com/viamus/code-genesis.git
cd code-genesis
```

## 2️⃣ Build the project

```bash
dotnet build
```

## 3️⃣ Run the hello-world pipeline

```bash
dotnet run --project CodeGenesis.Engine -- run-pipeline examples/hello-world.yml
```

Override input variables from the command line:

```bash
dotnet run --project CodeGenesis.Engine -- run-pipeline examples/hello-world.yml \
  --input task="Create a Python calculator" \
  --input language="python"
```

## 4️⃣ Run a quick ad-hoc task

```bash
dotnet run --project CodeGenesis.Engine -- run "Add retry logic to the HttpClient service"
```

> [!TIP]
> Use `--max-turns 0` for unlimited agentic turns on complex tasks. See [CLI Reference](CLI-Reference) for all options.
