# Context Bundles

Context bundles let you package agent instructions as reusable Markdown directories instead of inlining everything in YAML. A step references a bundle via the `context` field:

```yaml
steps:
  - name: "Plan"
    context: "contexts/planner"
```

## Directory Structure

```
contexts/planner/
  CONTEXT.md                  # General instructions (loaded first)
  agents/
    architect.md              # Agent definition with frontmatter
  skills/
    plan-format/
      SKILL.md                # Additional skill instructions
```

## Agent Frontmatter

Agent `.md` files support YAML frontmatter for configuration:

```markdown
---
model: claude-opus-4-6
tools: Read, Grep, Glob
maxTurns: 1
prompt: "Analyze and plan the following task:\nTask: {{task}}"
---

# Software Architect

You are a senior software architect...
```

The Markdown body becomes the system prompt. Frontmatter fields (`model`, `tools`, `maxTurns`, `prompt`) override pipeline-level settings.

## Loading Priority

When a context bundle is loaded, values are resolved in this order (first defined wins):

1. Agent frontmatter (`agents/*.md`)
2. Pipeline YAML step config
3. Pipeline YAML global settings
