# AGENTS.md

Welcome. Thane is an autonomous AI agent written in Go that connects
language models to Home Assistant, turning thousands of real-time sensor
readings into coherent environmental awareness. It runs on local models
optionally augmented by cloud models for complex reasoning.
Single binary, SQLite storage, no runtime dependencies.

If you're here to understand the project, start with
[docs/understanding/philosophy.md](docs/understanding/philosophy.md) and
[docs/understanding/architecture.md](docs/understanding/architecture.md).
For the full documentation suite, see [docs/](docs/).

Everything below is what you need to contribute code.

## Build & Test

The [justfile](justfile) is the interface to the toolchain. It pins
`GOTOOLCHAIN` so every machine formats and builds with the same Go, runs
`go generate` for the embedded inputs (talents, core loops, persona,
`config.example.yaml`) before building or testing, and injects version
metadata. Calling `go` or `gofmt` directly skips some of that: a bare
`gofmt` ignores the pin, and a stale generated input produces a binary or
test run that doesn't match the tree.

```bash
just build              # Build for current platform → dist/
just test               # go generate, then go test -race ./...
just ci                 # The full gate (see below)
just --list             # Everything else
```

For a tight edit-test loop on one package, `go test -race ./internal/foo
-run TestBar` is fine once `just generate` has run; the gate itself
always goes through `just`.

`just ci` is the definition of a green tree: format, module tidiness,
generated-config freshness, architecture baselines, markdown links, lint,
OpenAPI lint, and race-enabled tests. Run it before every push. GitHub
Actions runs the same gate, so anything it would catch you can catch
first, without a round trip through review. The one local gap: if
`lychee` is not on your `PATH`, link-check prints a notice and skips
rather than failing (CI always runs it), so install it
(`brew install lychee`) if you want a local pass to cover links.

## What Done Looks Like

A change is ready for review when:

- `just ci` passes locally.
- Documentation that describes the changed behavior is updated in the
  same PR — tool descriptions, config options, API surface, CLI flags,
  deployment, `docs/`, this file, and GoDoc. Docs that drift from code
  are worse than no docs.
- Every commit is signed. `main` is branch-protected and requires
  verified signatures; unsigned commits will not merge.

## Code Conventions

These are the project's load-bearing choices. Each one exists because
the obvious alternative caused a real bug or cost; the reason is given
so you can tell when a rule applies.

- **SQLite** is the pure-Go `modernc.org/sqlite` driver (CGO-free; FTS5
  built in). Open databases via `database.Open` / `database.OpenMemory`
  or the `database.DriverName` constant, not `sql.Open("sqlite", …)`, so
  every connection gets the forced `_time_format=sqlite` that keeps
  timestamp serialization byte-stable. A guard test enforces this.
- **Stored timestamps**: parse SQLite TEXT columns with
  `database.ParseTimestamp()`, not raw `time.Parse`, for the same
  serialization reason.
- **Outbound HTTP** goes through `httpkit.NewClient()` /
  `httpkit.NewTransport()`, which own retry, User-Agent injection, and
  connection pooling. Drain response bodies with `httpkit.DrainAndClose`
  and bound error-body reads with `httpkit.ReadErrorBody`.
- **HTTP handlers**: explicit timeouts at the server boundary, bounded
  responses, and a thin handler around package-level logic that can be
  unit-tested without standing up a server.
- **Context propagation**: pass the caller's `ctx` downstream. A
  `context.Background()` inside code that received a `ctx` silently
  breaks cancellation and deadlines; goroutines that outlive a request
  need their own timeout.
- **String truncation**: truncate by rune (`[]rune` or `truncateUTF8` in
  `internal/tools`), never by byte index, so multi-byte characters
  survive.
- **Bounded output**: anything returned to a model or an API caller is
  capped (search 16 KB, transcripts 32 KB). Entity lists and raw
  transcripts are the usual offenders.
- **Silent failures**: if something can fail, it reports — a log line at
  minimum, an in-band signal when a model is the consumer. Swallowed
  errors are where debugging time goes to die.
- **Contract structs**: exported structs that cross a package, model,
  API, or persistence boundary carry explicit serialization tags (`json`,
  `yaml` where config-facing, `snake_case` names, `-` for runtime-only
  fields).
- **Config defaults** live in `applyDefaults()`, not struct tags, so
  there is one place to read them.
- **Logging** is structured `slog`. INFO tells the operator's story,
  DEBUG is deep troubleshooting, WARN is degraded, ERROR is broken.
  Include the context fields someone would need to act on the line.
- **Dependencies**: prefer the standard library. Third-party imports add
  supply-chain risk, version churn, and transitive deps; a new one needs
  a reason.
- **Package boundaries**: put helpers in the package that owns the type.
  A shared utility package waits until two real call sites prove the
  abstraction. New integrations implement a provider interface (see
  `search.Provider`).
- **Tests** are table-driven where the shape fits, and run with `-race`
  (the justfile does this for you).
- **Commits and PR titles** use conventional commits: `feat:`, `fix:`,
  `docs:`, `refactor:`, `test:`, `chore:`. Reference issues with
  `Refs #NNN` or `Closes #NNN` in commit bodies.

## Model-Facing Work

Tool implementations, tool results, schemas, descriptions, and any
context a model loop consumes are a product surface with their own
conventions. Read [docs/model-facing-context.md](docs/model-facing-context.md)
and [docs/model-facing-tools.md](docs/model-facing-tools.md) before
starting that work and apply them as you go; retrofitting them in review
costs a second pass.

One example of why: models are poor at timestamp arithmetic, so time
shown to a model is a delta (`-120s`, `-26h45m`, `+5d9h`) from the
helpers in `internal/model/promptfmt`, while storage, logs, and APIs keep
absolute timestamps.

## Documentation

GoDoc is a primary product surface, not commentary on the source. A
reader on pkg.go.dev (or running `go doc`) should be able to use any
package correctly without opening it.

**Exported symbols** carry that load: document the contract, not the Go
shape. Every exported symbol gets a doc comment starting with its name
that reads as a complete sentence. Every package gets
`// Package foo ...`. Use Go 1.19+ heading syntax for navigable
package-level docs, cross-reference related symbols with
`[Identifier]` doc links, and add runnable `Example*` tests for primary
usage patterns so the docs cannot bit-rot.

**Unexported symbols** answer a different question: *why is this here
in its current form?* The test for whether a comment is earning its
place:

> If a contributor deleted this symbol in a PR, would the surrounding
> code make clear why that's wrong?

If no, document the why. If yes, no comment needed. This bar prevents
two failure modes: undocumented decisions that look like accidents
("why is this field still here?") and reflexive doc comments that just
restate the signature. Fields that look like relics but aren't — kept
for internal callers, retained for backwards compatibility, deliberately
narrower than the surrounding type implies — are exactly where this
rationale earns its place.

## Gotchas

- **macOS Local Network Privacy**: launchd-launched binaries need explicit
  Local Network permission to reach LAN hosts like HA
  ([issue #53](https://github.com/nugget/thane-ai-agent/issues/53)).
- **Version injection**: build-time `ldflags` via the justfile, never
  hardcoded.
- **Config location**: there is no search. Config loads only from
  `<workspace>/core/config.yaml` (default workspace `~/Thane`), inside the
  signed trust boundary; the old search paths are probed only to print
  migration instructions. `-insecure-config <path>` is the escape hatch.
- **macOS code signing**: the justfile ad-hoc signs macOS builds, so
  there is no Gatekeeper quarantine during development.

## Security

- **Shell exec** is gated by config with denied patterns and allowed
  prefixes.
- **File tools** are sandboxed to the configured workspace directory.
- **Tokens and API keys** live in `core/config.yaml` — keep it `chmod 600`.
- **httpkit** never disables TLS verification by default.

## Issues and Review

Use the issue templates. A good issue says what's happening (or should),
why it matters, and what would count as done.

Keep PRs to one logical change; the PR template guides the description
and test plan. Leave PRs reflective of reality: an open review thread, a
stale description, or an unchecked test-plan item reads as unfinished
work. When addressing review feedback, fix it in a commit, reply to the
thread with the commit hash and a one-line explanation, then resolve the
conversation. If deferring, say why before resolving.

## Further Reading

- [docs/](docs/) — Full documentation index
- [docs/understanding/philosophy.md](docs/understanding/philosophy.md) — Why Thane exists
- [docs/understanding/architecture.md](docs/understanding/architecture.md) — System design
- [CONTRIBUTING.md](CONTRIBUTING.md) — Development setup and workflow
