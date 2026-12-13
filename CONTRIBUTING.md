# Contributing to Thane

Thank you for your interest in contributing to Thane!

## Ways to Contribute

### Ideas & Discussion

- Open an issue to discuss features or architecture
- Share your Home Assistant use cases that could benefit from an autonomous agent
- Provide feedback on the design in the [Architecture docs](docs/understanding/architecture.md)

### Code

- Follow the existing code style
- Write tests for new functionality
- Use conventional commits (see below)
- Keep PRs focused — one feature or fix per PR

### Documentation

- Improve README, docs/, or code comments
- Add examples and use cases
- Fix typos and clarify confusing sections

## Development Setup

### Prerequisites

- [Go](https://go.dev/) 1.27+
- [just](https://just.systems/) (command runner)
- [lychee](https://github.com/lycheeverse/lychee) — optional; only the
  markdown link check needs it. `just ci` skips link-check locally when
  it's absent (CI always installs a pinned build and enforces it).

`golangci-lint`, `go-check-sumtype`, and `vacuum` are **not** host
prerequisites — they're pinned in [`tools/go.mod`](tools/go.mod) and
[`tools/gochecksumtype/go.mod`](tools/gochecksumtype/go.mod), then run via
`go run`, so `just ci` builds and caches them automatically. Dependabot tracks
their versions through those modules.

### Workflow

```bash
# Clone and build
git clone https://github.com/nugget/thane-ai-agent.git
cd thane-ai-agent
just build

# Run the full CI gate before pushing
just ci    # Full gate: format, module + generate checks, lint, tests with -race

# Individual steps
just test        # Tests only
just lint        # Linter only
just fmt-check   # Format check only
```

The justfile is the interface: it pins `GOTOOLCHAIN` and runs `go generate` before building or testing, so call `just` rather than `gofmt` or `go vet`. For a tight loop on one package, `go test -race ./internal/foo -run TestBar` is fine after `just generate`; the gate always goes through `just ci`.

## Commit Messages

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add home assistant websocket client
fix: handle reconnection on connection loss
docs: clarify model routing configuration
refactor: extract tool executor into separate package
test: add integration tests for HA client
chore: update dependencies
```

## Testing

```bash
just test    # Always runs with -race detector
just ci      # Full gate (see AGENTS.md)
```

## Questions?

Open an issue or start a discussion. We're happy to help!

## License

By contributing, you agree that your contributions will be licensed under the Apache 2.0 license.
