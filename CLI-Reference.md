# CLI Reference

## `run <task>`

Runs a built-in **Plan > Execute > Validate** pipeline for a given task description.

| Option              | Description                              |
|---------------------|------------------------------------------|
| `-d, --directory`   | Working directory (default: current)     |
| `-m, --model`       | Claude model (e.g. `claude-sonnet-4-6`)  |
| `--max-turns`       | Max agentic turns per step (default: 5, 0 = unlimited) |
| `--skip-validate`   | Skip the validation step                 |

### Example

```bash
dotnet run --project CodeGenesis.Engine -- run "Add retry logic to the HttpClient service"
dotnet run --project CodeGenesis.Engine -- run "Build a full REST API" --max-turns 0
```

## `run-pipeline <file>`

Runs a pipeline defined in a YAML configuration file.

| Option              | Description                                     |
|---------------------|-------------------------------------------------|
| `-i, --input`       | Input override as `key=value` (repeatable)       |
| `-d, --directory`   | Working directory (default: current)             |
| `-m, --model`       | Model override for all steps                     |

### Example

```bash
dotnet run --project CodeGenesis.Engine -- run-pipeline examples/hello-world.yml
dotnet run --project CodeGenesis.Engine -- run-pipeline examples/hello-world.yml \
  --input task="Create a Python calculator" \
  --input language="python"
```
