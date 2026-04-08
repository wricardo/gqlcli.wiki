# Installation

## CLI Tool

### From Go (recommended)

```bash
go install github.com/wricardo/gqlcli/cmd/gqlcli@latest
```

Requires Go 1.20+. The binary is installed to `$GOPATH/bin` or `$HOME/go/bin`.

### From Source

```bash
git clone https://github.com/wricardo/gqlcli.git
cd gqlcli
make install
```

The `install` target builds and copies the binary to `$GOPATH/bin`.

### Verify Installation

```bash
gqlcli --help
```

## As a Go Library

```bash
go get github.com/wricardo/gqlcli
```

Then import in your code:

```go
import gqlcli "github.com/wricardo/gqlcli/pkg"
```

## Requirements

- Go 1.20 or later
- For the CLI: a running GraphQL endpoint (default: `http://localhost:8080/graphql`)
- For inline mode: a [gqlgen](https://gqlgen.com) schema in your project

## Building from Source

```bash
git clone https://github.com/wricardo/gqlcli.git
cd gqlcli

# Build binary to ./bin/gqlcli
make build

# Build and run tests
make dev

# View all Makefile targets
make help
```

## Updating

```bash
# Re-run install to get the latest version
go install github.com/wricardo/gqlcli/cmd/gqlcli@latest

# Or from source
cd gqlcli && git pull && make install
```
