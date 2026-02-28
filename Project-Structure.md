# Project Structure

```
code-genesis/
  Solution.slnx
  .github/
    workflows/
      ci.yml                           # GitHub Actions CI pipeline
  examples/
    hello-world.yml                    # Sample pipeline
    foreach-parallel.yml               # Foreach + parallel demo
    parallel-foreach.yml               # Parallel foreach demo
    contexts/
      planner/                         # Sample context bundle
        CONTEXT.md
        agents/architect.md
        skills/plan-format/SKILL.md
  CodeGenesis.Engine/
    Program.cs                         # Entry point, DI, Serilog, Spectre CLI
    Claude/
      ClaudeCliRunner.cs               # Spawns `claude --print` processes
      ClaudeCliOptions.cs              # Configuration POCO
      ClaudeRequest.cs                 # Request model
      ClaudeResponse.cs                # Response model
      IClaudeRunner.cs                 # Abstraction for testability
    Cli/
      RunCommand.cs                    # `run` command (hardcoded pipeline)
      RunPipelineCommand.cs            # `run-pipeline` command (YAML-driven)
    Config/
      PipelineConfig.cs                # YAML deserialization models
      PipelineConfigLoader.cs          # YAML loader + template resolver
      ContextBundleLoader.cs           # Loads context bundles from directories
      AgentDefinition.cs               # Agent config model
      McpServerConfig.cs               # MCP stdio server config model
      MarkdownFrontmatterParser.cs     # Parses YAML frontmatter from .md files
    Pipeline/
      PipelineExecutor.cs              # Runs steps sequentially (implements IStepExecutor)
      PipelineContext.cs               # Shared state between steps
      IPipelineStep.cs                 # Step interface
      IStepExecutor.cs                 # Interface for recursive sub-execution
      CollectionParser.cs              # Parses JSON/CSV/newline collections
      StepResult.cs                    # Step output model
      RetryPolicy.cs                   # Retry configuration resolution
    Steps/
      PlanStep.cs                      # Built-in planning step
      ExecuteStep.cs                   # Built-in execution step
      ValidateStep.cs                  # Built-in validation step
      DynamicStep.cs                   # YAML-driven dynamic step
      ForeachStep.cs                   # Iterates over a collection
      ParallelStep.cs                  # Runs branches concurrently
      ParallelForeachStep.cs           # Iterates over a collection concurrently
      ApprovalStep.cs                  # Interactive approval prompt
      StepBuilder.cs                   # Builds step trees from YAML model
    UI/
      PipelineRenderer.cs              # Spectre.Console output
      ConsoleTheme.cs                  # Theme constants
  CodeGenesis.Engine.Tests/
    Claude/
      ClaudeResponseTests.cs           # ClaudeResponse parsing & failure kind tests
    Config/
      McpServerConfigTests.cs          # MCP server template resolution tests
      PipelineConfigLoaderTests.cs     # YAML loading & template tests
      StepEntryTests.cs                # Step discriminator & mapping tests
    Pipeline/
      CollectionParserTests.cs         # Collection parsing tests
      PipelineContextTests.cs          # Context state management tests
      RetryPolicyTests.cs              # Retry policy resolution tests
      StepResultTests.cs               # Step result model tests
    Steps/
      DynamicStepTests.cs              # DynamicStep execution & retry tests
```
