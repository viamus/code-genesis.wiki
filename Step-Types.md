# Step Types

CodeGenesis supports several step types that can be composed together to build complex pipelines.

## Simple Step

The basic unit of a pipeline. Each step sends a prompt to Claude and collects the response.

```yaml
steps:
  - name: "Analyze code"
    description: "Review the codebase"
    prompt: "Analyze the project structure"
    output_key: "analysis"
    optional: false
```

## Foreach (Sequential Iteration)

Loop over a collection and run sub-steps for each item sequentially:

```yaml
steps:
  - name: "List modules"
    prompt: "Return a JSON array of module names"
    output_key: "modules"

  - foreach:
      collection: "{{steps.modules}}"    # JSON array or comma-separated string
      item_var: "module"                  # variable name for current item (default: "item")
      output_key: "module_results"        # aggregated results stored as JSON array
      steps:
        - name: "Analyze {{module}}"
          prompt: "Analyze module: {{module}}"
          output_key: "analysis"
```

**Collection formats** — JSON array (`["a","b","c"]`), comma-separated (`a,b,c`), or newline-separated.

**Loop variables:**
- `{{<item_var>}}` (e.g. `{{module}}`) — the current item value
- `{{loop.item}}` — alias for the current item
- `{{loop.index}}` — zero-based index of the current iteration

**Scoping** — Each iteration gets its own context. Sub-step outputs from one iteration don't leak into the next.

## Parallel (Concurrent Branches)

Run multiple independent branches concurrently:

```yaml
steps:
  - parallel:
      max_concurrency: 5               # optional, default = unlimited
      fail_fast: true                   # optional, cancel siblings on first failure
      branches:
        - name: "Security Review"
          output_key: "security"
          steps:
            - name: "Check vulnerabilities"
              prompt: "Review for security issues"
              output_key: "security"

        - name: "Performance Review"
          output_key: "performance"
          steps:
            - name: "Check performance"
              prompt: "Review for performance"
              output_key: "performance"
```

| Option | Default | Description |
|--------|---------|-------------|
| `max_concurrency` | unlimited | Maximum branches running at the same time |
| `fail_fast` | `false` | If `true`, cancel remaining branches when one fails |

Each branch runs in an isolated context. After all branches complete, their outputs are merged back into the parent context.

## Parallel Foreach (Concurrent Iteration)

Iterate over a collection **concurrently** — combines foreach's collection parsing with parallel's concurrency model:

```yaml
steps:
  - parallel_foreach:
      collection: "{{steps.modules}}"
      item_var: "module"
      max_concurrency: 3
      fail_fast: false
      output_key: "results"
      steps:
        - name: "Analyze {{module}}"
          prompt: "Analyze module: {{module}}"
          output_key: "analysis"
```

| Option | Default | Description |
|--------|---------|-------------|
| `collection` | *(required)* | JSON array, comma-separated, or newline-separated string |
| `item_var` | `"item"` | Variable name for the current item |
| `max_concurrency` | unlimited | Maximum items processing at the same time |
| `fail_fast` | `false` | If `true`, cancel remaining items when one fails |
| `output_key` | `null` | Store all iteration results as a JSON array |

## Approval Step

Pauses pipeline execution and prompts the user for confirmation:

```yaml
steps:
  - name: Generate plan
    prompt: "Create a deployment plan for the project"
    output_key: deployment_plan

  - approval:
      name: "Approve deployment plan"
      message: "Review the plan above and confirm you want to proceed."
      display_key: deployment_plan

  - name: Execute deployment
    prompt: "Execute the deployment plan"
```

| Field | Required | Description |
|-------|----------|-------------|
| `name` | No | Label shown in the pipeline progress (default: `"Approval"`) |
| `description` | No | Sub-label shown under the step name |
| `message` | No | Message displayed inside the approval panel |
| `display_key` | No | `output_key` of a previous step whose output is shown as a preview |

**Behavior:**
- Renders a panel with `⚠ APPROVAL REQUIRED` and your message
- Accepted inputs: `y`, `yes`, `ok` to approve; `n`, `no`, or Enter to reject
- On rejection the pipeline stops immediately

## Composing Steps

Foreach and parallel can be nested. For example, "for each module, run lint and test in parallel":

```yaml
steps:
  - foreach:
      collection: "{{steps.modules}}"
      item_var: "module"
      steps:
        - parallel:
            branches:
              - name: "Lint"
                steps:
                  - name: "Lint {{module}}"
                    prompt: "Lint module {{module}}"
              - name: "Test"
                steps:
                  - name: "Test {{module}}"
                    prompt: "Test module {{module}}"
```
