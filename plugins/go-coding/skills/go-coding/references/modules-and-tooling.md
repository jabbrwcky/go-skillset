# Modules, release, and tooling

Sources: go.dev `doc/modules/layout`, `doc/modules/release-workflow`, `doc/modules/major-version`, `doc/godebug`, `ref/mem`, `doc/articles/race_detector`, `doc/gc-guide`, `doc/security/best-practices`.

## Module layout (doc/modules/layout)

- Small module: all code in the root directory. One module, one package. The package name matches the last element of the module path. Split into several files freely.
- A command: files declare `package main`. `main.go` holding `func main` is a convention. Install with `go install example.com/mod@latest`.
- Supporting code: "it's recommended placing such packages into a directory named `internal`". Other modules cannot import it, so you can refactor its API. "Keep packages in `internal` as much as possible."
- Several packages: one directory per package, nested where useful.
- Several commands: `cmd/prog1`, `cmd/prog2`, shared code in a top-level `internal/`. `cmd/` is "very useful in a mixed repository".
- Server project: "Server projects typically won't have packages for export", so keep logic in `internal/`. Put all commands in `cmd/`. Split code that other projects want into a separate module.
- The go.dev pages give no guidance on a `pkg/` directory. Do not add one by habit.

## Versions and releases

- Publish by tagging. v0 gives no compatibility promise. v1 promises no breaking API change: no changed signatures, no removed exported types.
- New struct fields and functions go in minor releases. Bug fixes go in patch releases. A patch release does not change the public API.
- Pre-releases (`v1.2.3-alpha`) are not selected by the `go` command unless requested.
- Avoid a breaking change if possible. If you need one, add `/v2` to the module path, update every import (including inside the module), and tag `v2.0.0`. "A new major version is a new module from a dependency management perspective."
- Deprecate with a `Deprecated:` paragraph (see `doc-comments.md`). Module-level `retract` and deprecation comments are not covered by the pages above.

## GODEBUG (doc/godebug)

- A GODEBUG setting keeps old behavior for compatibility. Settings stay for at least two years (four releases). Some, such as `http2client`, stay much longer. Removed settings are only accepted at their final default value.
- Precedence, lowest to highest: toolchain defaults, the `go` line of the main module, `godebug` lines in go.mod or go.work (Go 1.23), `//go:debug` lines in `main` package files (Go 1.21). Dependency modules' directives are ignored.
- `go list -f '{{.DefaultGODEBUG}}' ./cmd/x` shows the compiled-in defaults.
- When `GOMAXPROCS`, timers, or HTTP behavior differs from a guide, read the GODEBUG history first.

## Memory model (ref/mem)

- "If you must read the rest of this document to understand the behavior of your program, you are being too clever." Serialize access with a lock or channel.
- A data race is a write concurrent with another read or write of the same location, unless all accesses are atomic. Race-free programs behave as if goroutines interleave in a sequential order.
- Races on single words have limited outcomes, but a race on a multiword value (interface, map, slice, string) can corrupt memory. Treat every race as a bug.
- Edges that synchronize: `go` statement before the goroutine runs. Channel send before the matching receive completes. Close before a receive that sees the zero value. Receive on an unbuffered channel before the send completes. The k-th receive on a channel of capacity C before the (k+C)-th send completes (a semaphore). `Unlock` n before `Lock` m returns. `once.Do(f)` completion before any `Do` returns. Atomics are sequentially consistent.
- Not guaranteed: goroutine exit does not synchronize with anything. Double-checked locking and `for !done {}` busy-waiting are wrong.

## Race detector (doc/articles/race_detector)

- `go test -race`, `go run -race`, `go build -race`. It needs cgo. It costs about 5 to 10 times the memory and 2 to 20 times the CPU.
- It finds only races that happen during the run. Run `-race` binaries under realistic load when tests are thin.
- `GORACE` options: `halt_on_error`, `exitcode`, `history_size`, `log_path`. A test too slow or racy by design uses the `race` build tag.
- Typical races: a shared `err` captured by a goroutine (use `:=` inside), an unprotected global map, an "innocent" counter (use `sync/atomic`), send and close on one channel.

## Garbage collector (doc/gc-guide)

The guide describes Go 1.19. Green Tea became the default collector in Go 1.26, so treat tuning numbers as direction.

- `GOGC` sets the heap target (`live heap + (live heap + roots) * GOGC/100`). Doubling it roughly doubles heap overhead and halves GC CPU cost.
- `GOMEMLIMIT` is a soft cap on total runtime memory. Use it in an environment you control, such as a container, and leave 5 to 10 percent headroom. Do not set it in a tool that runs on other people's machines. Do not combine `GOGC=off` with a limit when the memory is shared with other programs.
- Profile before tuning. Use CPU and `alloc_space` profiles and `go build -gcflags=-m` for escape analysis.
- Finalizers, cleanups, and weak pointers: "Avoid using these features directly in typical Go code." There is no guarantee they run. Clean up non-memory resources with `Close` and `defer`. Keep any such code inside one package.

## Security and static checks (doc/security/best-practices)

- Run `govulncheck ./...` regularly (it reports only reachable vulnerabilities, supports `-json` for CI).
- Update to the latest minor Go release for security fixes. Review dependency updates.
- Fuzz parsers and decoders. Run `go test -race`. Run `go vet ./...`.
- Useful analyzers by release: `copylock` on loop variables (1.24), `tests` (1.24), `printf` non-constant format (1.24), `waitgroup` and `hostport` (1.25), `stdversion` (1.23, default in `go test` in 1.27). `go fix` applies modernizers (1.26).

## Logging with log/slog

Source: go.dev `blog/slog`.

- Use `slog.Info("msg", "key", val)` for ordinary calls. In hot paths use `LogAttrs(ctx, level, msg, slog.Attr...)` to avoid allocation. `go vet` flags mismatched key and value pairs.
- Levels are integers (`Info` is 0, `Warn` is 4), so custom levels fit between the named ones.
- `logger.With(...)` adds attributes to every later record. Handlers pre-format them once. Groups (`WithGroup`, `slog.Group`, `GroupAttrs` in 1.25) separate keys that would otherwise collide.
- Give a type a `LogValue() slog.Value` method (`LogValuer`) to control how it appears, for example to redact a secret or to log a struct as a group.
- A handler implements `Enabled`, `Handle`, `WithAttrs`, `WithGroup`. Test it with `testing/slogtest`. `slog.NewMultiHandler` (1.26) fans out to several handlers.
- Pass a logger explicitly or keep it in a field. The `slog` authors dropped logger-in-context as an implicit dependency. Canceling a context does not stop a log entry from being written.
