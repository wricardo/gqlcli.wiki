# gqlcli

A command-line client for any GraphQL API. Discover operations, run queries and mutations, and explore schemas — all from the terminal.

```bash
go install github.com/wricardo/gqlcli/cmd/gqlcli@latest
```

## What you can do

```bash
# See what queries are available
gqlcli queries

# Run a query
gqlcli query '{ users { id name email } }'

# Run a mutation
gqlcli mutation \
  --mutation 'mutation CreateUser($input: CreateUserInput!) { createUser(input: $input) { id } }' \
  --input '{"name":"Alice","email":"alice@example.com"}'

# Explore a type
gqlcli describe User --args

# Point at any server
gqlcli queries --url https://api.example.com/graphql
```

## Documentation

- [[Installation]] — Install via `go install` or build from source
- [[CLI-Usage]] — Queries, mutations, schema exploration, batch operations
- [[Configuration]] — Set your endpoint, manage environments, add auth headers
- [[Output-Formats]] — `toon` (default), `json`, `table`, `llm`, `compact`
- [[Batch-Operations]] — Run multiple operations at once, pipe with jq
- [[Command-Reference]] — Full flag reference for every command

## Using gqlcli as a Go library

If you're building a Go CLI tool and want to use gqlcli as a library:

- [[Library-HTTP-Mode]] — Wrap an external GraphQL API
- [[Library-Inline-Mode]] — Embed a gqlgen schema directly in your binary
- [[Example-Application]] — Complete working example
