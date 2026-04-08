# Architecture

## Core Components

| Component | Purpose |
|-----------|---------|
| **Config** | Configuration holder (URL, format, timeout) |
| **CLIBuilder** | HTTP-based CLI command generator |
| **InlineExecutor** | In-process executor for gqlgen schemas |
| **InlineCommandSet** | CLI commands backed by an InlineExecutor |
| **TokenStore** | JWT persistence at `~/.{appName}/token` |
| **Describer** | Introspects a schema and returns SDL for a type |
| **Formatter** | Output format converter (JSON, table, TOON, etc.) |
| **FormatterRegistry** | Manages available formatters |

## Package Structure

```
pkg/
├── cli.go              # HTTP-based CLI command builders (CLIBuilder)
├── client.go           # HTTP GraphQL client
├── batch.go            # Batch/NDJSON execution + jq filtering
├── inline.go           # InlineExecutor — in-process execution
├── inline_commands.go  # InlineCommandSet — query/mutation/describe/types commands
├── projectconfig.go    # .gqlcli.json loader and environment resolution
├── token.go            # TokenStore — JWT persistence and parsing
├── describe.go         # Describer — schema introspection and SDL formatting
├── formatter.go        # Output formatters
└── types.go            # Type definitions and interfaces
```

## Extending

### Custom Formatter

```go
type CSVFormatter struct{}

func (f *CSVFormatter) Format(data map[string]interface{}) (string, error) {
	return csvOutput, nil
}

func (f *CSVFormatter) Name() string { return "csv" }

registry := gqlcli.NewFormatterRegistry()
registry.Register("csv", &CSVFormatter{})
```

### Custom Client

```go
type CachedClient struct {
	cache map[string]interface{}
}

func (c *CachedClient) Execute(ctx context.Context, mode gqlcli.ExecutionMode, opts gqlcli.QueryOptions) (map[string]interface{}, error) {
	// Check cache first, fall back to HTTP
	return result, nil
}
```
