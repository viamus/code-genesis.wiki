# Testing

## Test Project

The `CodeGenesis.Engine.Tests` project contains unit tests for the engine, using:

- **[xUnit](https://xunit.net/)** — test framework
- **[NSubstitute](https://nsubstitute.github.io/)** — mocking library
- **[FluentAssertions](https://fluentassertions.com/)** — assertion library

## Running Tests

```bash
# Run all tests
dotnet test

# Run with verbose output
dotnet test --verbosity normal

# Run a specific test class
dotnet test --filter "FullyQualifiedName~CollectionParserTests"
```

## Test Coverage

| Test Class | Target | Tests |
|------------|--------|-------|
| `ClaudeResponseTests` | `ClaudeResponse` — JSON parsing, `FailureKind` classification, `Failure` factory | 17 |
| `PipelineConfigLoaderTests` | `PipelineConfigLoader` — template resolution, YAML loading, validation | 15 |
| `CollectionParserTests` | `CollectionParser` — JSON array, comma-separated, newline-separated, fallbacks | 12 |
| `StepEntryTests` | `StepEntry` — discriminators, `ToStepConfig` mapping | 8 |
| `DynamicStepTests` | `DynamicStep` — success/failure execution, retry, rate limit, fail_if, clone | 17 |
| `PipelineContextTests` | `PipelineContext` — initialization, metrics, step outputs | 6 |
| `StepResultTests` | `StepResult` — record equality, outcome values | 6 |
| `McpServerConfigTests` | `McpServerConfig` — template resolution, immutability | 5 |
| `RetryPolicyTests` | `RetryPolicy` — cascading resolution (step > global > defaults) | 4 |
| **Total** | | **96** |

## CI

Tests run automatically via GitHub Actions on every push to `main` and on pull requests. See the [CI workflow](https://github.com/viamus/code-genesis/actions/workflows/ci.yml).

## Writing New Tests

Follow the existing patterns:

1. Mirror the source project's namespace structure (`Claude/`, `Config/`, `Pipeline/`, `Steps/`)
2. Use `NSubstitute` to mock interfaces like `IClaudeRunner` and `IStepExecutor`
3. Use `FluentAssertions` for readable assertions (`result.Should().Be(...)`)
4. Name tests using the pattern `MethodName_Scenario_ExpectedResult`
