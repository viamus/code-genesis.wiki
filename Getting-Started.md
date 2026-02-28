# Getting Started

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) (preview)
- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code/getting-started) installed and authenticated
- An [Anthropic API key](https://console.anthropic.com/) configured for Claude Code

### Installing Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

After installing, authenticate:

```bash
claude login
```

Verify that it works:

```bash
claude --version
```

> For detailed setup instructions, see the [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/getting-started).

## 1. Clone the repository

```bash
git clone https://github.com/viamus/code-genesis.git
cd code-genesis
```

## 2. Build the project

```bash
dotnet build
```

## 3. Run the hello-world pipeline

```bash
dotnet run --project CodeGenesis.Engine -- run-pipeline examples/hello-world.yml
```

Override input variables from the command line:

```bash
dotnet run --project CodeGenesis.Engine -- run-pipeline examples/hello-world.yml \
  --input task="Create a Python calculator" \
  --input language="python"
```

## 4. Run a quick ad-hoc task (hardcoded pipeline)

```bash
dotnet run --project CodeGenesis.Engine -- run "Add retry logic to the HttpClient service"
```
