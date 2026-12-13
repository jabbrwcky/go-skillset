---
name: go-coding
description: Implementation and code-organization patterns for Go, extracted from the Go 1.27.2 standard library source and cross-checked against go.dev documentation. Covers package and file layout, naming and style, platform build tags, generated files, API design (config structs, zero values, small interfaces, iterators, generics), error handling, concurrency, allocation and performance, testing (table tests, export_test.go, examples, golden files, synctest), doc comments, and compatibility rules. Always apply this whenever writing, structuring, reviewing, or refactoring Go code, designing a Go package API, laying out a Go repository, or writing Go tests and doc comments.
---

# Go Coding Patterns

These patterns come from reading the Go 1.27.2 standard library. Each rule has a source path and a count in the reference files. Paths are relative to `GOROOT/src`. Dependency policy lives in `go-conventions`. This skill covers how to write and organize the code.

## How to use this skill

1. Read the `go` line in the project's `go.mod`. Use no feature that is newer than that version. The `go` line gates language features (per-iteration loop variables at 1.22, range-over-func at 1.23, `new(expr)` at 1.26, generic methods at 1.27). It does not gate library symbols. A newer symbol such as `errors.AsType` (1.26), `wg.Go` (1.25), or `b.Loop` (1.24) compiles on a new toolchain, but `go vet` (`stdversion`) flags it, and the project then breaks on its stated minimum version. `go mod init` writes a `go` line one release behind the toolchain, so raise it first if you need a newer feature. `references/versions.md` has the release of each feature.
2. Find the topic in the table below.
3. Read that reference file before you write the code.

| Topic | Read |
|---|---|
| Packages, files, internal/, build tags, generated code, cmd/ | `references/layout.md` |
| Config structs, zero values, interfaces, constructors, context, iterators, generics, compatibility | `references/api-design.md` |
| Sentinels, typed errors, wrapping, panics | `references/errors.md` |
| Mutexes, goroutines, channels, pools, atomics, allocation, synctest | `references/concurrency-performance.md` |
| Test files, table tests, examples, golden files, helpers | `references/testing.md` |
| Doc comment syntax, directives, package docs | `references/doc-comments.md` |
| Package and identifier names, receivers, imports, control flow, interfaces | `references/style.md` |
| Module layout, releases, GODEBUG, memory model, race detector, GC tuning, security, slog | `references/modules-and-tooling.md` |
| Features and traps by Go release (1.22 to 1.27) | `references/versions.md` |

## Rules that apply to nearly all Go code

Layout
- Split a large package into files by concern. Name each file after its main type or noun.
- Put the package comment on the main file. Use `doc.go` only for long prose.
- Put helpers that must not be public API in `internal/`.
- Keep the shared API in one file and the OS-specific part in small `_linux.go` or `//go:build` files. Add a stub file for platforms that lack the feature.
- Keep `main` thin. Wire an `internal` package.

API
- Configure with a struct whose zero value works. Document each field's zero value.
- Return concrete types. The consumer defines the small interface it needs, in its own package. Do not define an interface "for mocking" on the implementer side. Return an interface only when the concrete type varies or is a detail.
- Keep interfaces small. Add fast paths as optional interfaces that callers detect with a type assertion.
- Take `context.Context` as the first parameter. Never store it in a struct.
- Use `OnceValue` for lazy initialization. Use typed atomics, not function-style atomics.
- Follow the iterator names `All`, `Values`, `Backward`, and `Seq` suffixes.
- Add behavior changes behind a documented switch. Mark old API with a `Deprecated:` paragraph that names the replacement.

Errors
- Decide what the error surface is. Wrapping with `%w` makes the cause part of your API. Use `%v` to hide it. Document which errors callers can rely on.
- Name sentinels `ErrXxx`. Start messages with a lowercase `pkg: ` prefix and do not end them with a period.
- Wrap with `%w`. Match with `errors.Is`. Extract a concrete type with `errors.AsType` (Go 1.26). Use `errors.As` for an interface target or when `go.mod` is below 1.26.
- Give a typed error an `Unwrap` method when it holds a cause.
- Panic only for programmer errors. Keep every `recover` local, and re-panic values you do not own.

Concurrency and performance
- Comment every mutex with what it protects. Name lock-held helpers `xxxLocked`.
- Give every goroutine a guaranteed exit path and a clear lifetime. The owner waits for it when results or shared state depend on it.
- Use `wg.Go(f)` (Go 1.25) for simple fan-out. `f` must not panic.
- Preallocate with `make([]T, 0, n)`. Use `strings.Builder` and `strings.Cut`. Reset pooled buffers and drop large ones.
- Prove an allocation claim with `testing.AllocsPerRun`. Do not use `//go:noinline`, `linkname`, or assembly in application code.

Style
- Handle the error and return early. Keep the normal path unindented. Never discard an error with `_`.
- Name packages by content, not `util`, `common`, or `api`. Do not repeat the package name in exported names. Use short, consistent receiver names and pointer receivers when unsure.

Testing
- Use `package foo_test` for black-box tests and examples. Expose internals to them through `export_test.go`.
- Write table tests with a slice of structs. Do not copy the loop variable (Go 1.22 or later).
- Report failures as `t.Errorf("F(%q) = %v, want %v", in, got, want)`. Use no assertion library.
- Use `b.Loop()` (Go 1.24), `t.Context()`, `t.TempDir()`, and `t.Cleanup()`.
- Test timers and timeouts with `testing/synctest` (stable in Go 1.25).
- Keep golden files in `testdata/` and rewrite them with an `-update` flag.

Docs
- Start a symbol comment with the symbol name. State the zero value, concurrency safety, and copy rules.
- Use `# Heading`, `[Name]` links, tab-indented code, and `Deprecated:` paragraphs. Put `//go:` directives last.
- Run `gofmt`. It rewrites doc comments.

## New since Go 1.21

| Go | Feature |
|---|---|
| 1.22 | Per-iteration loop variables |
| 1.23 | `iter`, `slices` and `maps` iterators, `unique`, `structs.HostLayout`, synchronous channel timers |
| 1.24 | `weak`, `runtime.AddCleanup`, `strings.SplitSeq` and `Lines`, `testing.B.Loop`, `T.Context`, `T.Chdir` |
| 1.25 | `sync.WaitGroup.Go`, `testing/synctest` stable |
| 1.26 | `errors.AsType`, `slog.NewMultiHandler`, `testing.T.ArtifactDir`, `reflect` iterators |
| 1.27 | Generic methods, `uuid`, `strings.CutLast`, `synctest.Sleep`, `httptest.NewTestServer`, `encoding/json/v2` (generally available) |

`references/versions.md` has the full list, the behavior changes, and the traps for older habits.

## Limits of this extraction

- The counts come from `grep` and `find`, so they are approximate. Rules from go.dev (CodeReviewComments, TestComments, the doc comment guide, the release notes, the memory model) are cross-checked with the source and are marked by their source in the references.
- Effective Go says it is "not actively updated" and omits generics, modules, and newer libraries. It is a source for core idioms only.
- The go.dev GC guide describes Go 1.19. Green Tea is the default collector since Go 1.26. Treat them as direction, not exact figures.
- The standard library sets its own limits. It avoids third-party code, so it has no CLI or configuration-file library to copy. Use the other skills in this set for those.
- Runtime and compiler tricks (`go:linkname`, `go:nosplit`, assembly) are not guidance for application code.
