# gqlcli — GraphQL Client CLI & Library

A GraphQL client CLI for querying any GraphQL API, plus a library for building GraphQL-backed CLI applications in Go.

## Two Tools in One

**`gqlcli` CLI** — Query any GraphQL API from the command line. Discover operations, execute queries and mutations, explore schemas — without leaving the terminal.

**`gqlcli` library** — Build GraphQL-native CLI applications in Go. Use GraphQL as the interface language instead of subcommands and flags. Ideal for AI agents that can introspect schemas and construct queries dynamically.

## Quick Start

```bash
go install github.com/wricardo/gqlcli/cmd/gqlcli@latest
```

```bash
# Discover what queries are available
gqlcli queries

# Execute a query
gqlcli query --query "{ users { id name } }"

# Find mutations by name
gqlcli mutations --filter user

# Explore a type
gqlcli describe User --args
```

For full installation options, see [[Installation]].

## Documentation

### Using the CLI
- [[Installation]] — Install the binary or add the library to your project
- [[CLI-Usage]] — Queries, mutations, schema exploration, and common patterns
- [[Command-Reference]] — Complete flag reference for every command
- [[Configuration]] — `.gqlcli.json` environments, auth headers, URL precedence
- [[Output-Formats]] — `toon`, `json`, `table`, `llm`, `compact`
- [[Batch-Operations]] — Execute multiple operations in one request with jq filtering

### Using as a Library
- [[Library-HTTP-Mode]] — Build a CLI that queries external GraphQL APIs over HTTP
- [[Library-Inline-Mode]] — Build a GraphQL-native CLI that runs in-process (no HTTP server)
- [[Example-Application]] — Complete working example: book management CLI with gqlgen

### Reference
- [[Architecture]] — Package structure and core components
- [[Error-Handling]] — Rich error messages and schema hints

## Why gqlcli?

### For CLI Users

- Discover available operations without reading docs — `gqlcli queries`, `gqlcli mutations`
- Multiple output formats for humans, scripts, and LLMs
- Per-directory `.gqlcli.json` config with named environments
- Token-optimized TOON format reduces output size by 40–60%

### For Library Users

GraphQL as a CLI interface language has practical advantages:

| Traditional CLI | GraphQL-Native CLI |
|---|---|
| Custom flags per command | One universal query syntax |
| AI must learn your CLI | AI already knows GraphQL |
| Hard to combine operations | Multi-query in one call |
| Schema is implicit | Schema is explicit and queryable |

The `describe` and `types` commands let AI agents explore schema structure before constructing queries — no external documentation needed.

## License

MIT — see [LICENSE](https://github.com/wricardo/gqlcli/blob/main/LICENSE).
