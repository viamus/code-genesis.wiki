# Pipeline YAML Reference

Pipelines are defined in YAML files with four sections:

```yaml
# ── Metadata ──────────────────────────────────────────
pipeline:
  name: "My Pipeline"
  description: "What this pipeline does"
  version: "1.0"

# ── Global settings ──────────────────────────────────
settings:
  model: "claude-sonnet-4-6"       # default model for all steps
  max_turns: 5                      # default max turns
  timeout_seconds: 300              # process timeout
  working_directory: "."            # working dir for Claude

# ── Input variables ──────────────────────────────────
inputs:
  task:
    description: "What to build"
    default: "Create a hello world page"
  language:
    description: "Target language"
    default: "html"

# ── Steps ─────────────────────────────────────────────
steps:
  - name: "Plan"
    agent: "architect"
    description: "Create implementation plan"
    model: "claude-opus-4-6"        # per-step model override
    context: "contexts/planner"     # load a context bundle
    output_key: "plan"              # store output for later steps

  - name: "Execute"
    agent: "engineer"
    description: "Implement the plan"
    system_prompt: "You are a senior engineer."
    prompt: |
      Implement this plan:
      {{steps.plan}}
      Original task: {{task}}
    max_turns: 10
    output_key: "result"
    allowed_tools:
      - "Read"
      - "Write"
      - "Edit"
      - "Bash"

  - name: "Validate"
    agent: "reviewer"
    description: "Review the implementation"
    prompt: |
      Review: {{steps.result}}
      Verdict: PASS or FAIL
    optional: true                  # pipeline continues if this fails

# ── Outputs ───────────────────────────────────────────
outputs:
  summary:
    source: "steps.result"
    description: "Final result"
```

## Template Variables

Use `{{variable}}` to reference inputs and `{{steps.<output_key>}}` to reference outputs from previous steps. Variables are resolved just before each step runs, so later steps always see the latest outputs.

## Understanding `max_turns`

A **turn** is one complete round-trip between CodeGenesis and Claude: the engine sends a prompt, Claude reasons about it, optionally calls tools (Read, Write, Edit, Bash, etc.), and returns a response.

| Value | Behavior |
|-------|----------|
| `0`   | **Unlimited**: Claude runs with no turn limit. Use for complex, open-ended tasks. |
| `1`   | Single-shot: Claude responds once with no tool use. Good for planning or review steps. |
| `3-5` | Light agentic work: enough for reading a few files and producing a response (default). |
| `10+` | Deep agentic work: Claude can explore the codebase, create/edit multiple files, run commands, and iterate. |

You can set it at three levels (most specific wins):

1. **Per step** — `max_turns: 10` in a YAML step
2. **Per pipeline** — `settings.max_turns: 5` in YAML global settings
3. **Global default** — `MaxTurnsDefault` in `appsettings.json` or via `--max-turns` CLI flag (default: `5`)

> **Warning:** Unlimited turns (`0`) can consume significant API credits and run for a long time. Make sure `timeout_seconds` is configured appropriately.
