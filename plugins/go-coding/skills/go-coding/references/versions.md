# Version notes

Sources: go.dev release notes `doc/go1.22` to `doc/go1.27`, checked against `api/go1.N.txt` in the 1.27.2 source tree. Use this file to pick features for the Go version the project targets.

## How the `go` line in go.mod gates features

- Language features are gated by the `go` line: per-iteration loop variables and range-over-int (1.22), range-over-func (1.23), generic aliases (1.24), `new(expr)` (1.26), generic methods (1.27). A module below the release does not get the feature.
- Library symbols are not gated by the compiler. A toolchain that has the symbol compiles it. The `stdversion` vet check (Go 1.23) flags a symbol that is newer than the file's Go version, and `go test` runs it by default from Go 1.27. Treat a flagged symbol as an error.
- Some behavior depends on the `go` line through GODEBUG defaults (timers in 1.23, `printf` non-constant format in 1.24).
- `go mod init` writes a `go` line one release behind the toolchain since Go 1.26 (`go 1.25.0` from a 1.26 toolchain). A new module can lack the newest language feature until you raise the line with `go get go@version`.
- A change to the `go` line no longer adds a `toolchain` line (Go 1.25).

## By release

Go 1.22
- Language: per-iteration loop variables. `for i := range 10`.
- `math/rand/v2` (`IntN`, generic `N`). `math/rand.Read` is deprecated.
- `net/http.ServeMux` patterns: `"POST /items/create"`, `/items/{id}` with `r.PathValue("id")`, `{path...}`, `{$}`. The most specific pattern wins. `GODEBUG=httpmuxgo121=1` restores the old behavior.
- `cmp.Or`, `slices.Concat`, `reflect.TypeFor[T]`, `database/sql.Null[T]`, `slog.SetLogLoggerLevel`, `go/version`.
- `slices.Delete`, `Compact`, `Replace` zero the removed tail.
- vet: no more loop-variable capture warnings for 1.22 files. New checks for slog key/value pairs and `defer time.Since`.

Go 1.23
- Language: range-over-func. Packages `iter`, `unique`, `structs`. `slices` and `maps` iterators. `sync.Map.Clear`, `atomic.And` and `atomic.Or`.
- Timers: channels are unbuffered and unreferenced timers are collected. Applies when go.mod says `go 1.23` or later. `Reset` and `Stop` leave no stale value.
- go.mod and go.work gain the `godebug` directive. `go vet` gains `stdversion`.
- `net/http`: `Request.Pattern`, `ParseCookie`, `ParseSetCookie`.

Go 1.24
- Generic type aliases.
- `go.mod` `tool` directive and `go tool`, replacing `tools.go` blank imports. `go get -tool`.
- `os.Root` and `os.OpenRoot` confine file access to a directory.
- `testing`: `B.Loop`, `T.Context`, `T.Chdir`.
- `weak`, `runtime.AddCleanup` (prefer it over `SetFinalizer`), `strings.Lines`, `SplitSeq`, `FieldsSeq`.
- `encoding/json` tag option `omitzero` (uses `IsZero()`, omits a zero `time.Time`).
- vet: `tests` analyzer, `printf` flags `fmt.Printf(s)` with a non-constant format (go.mod 1.24 and later).
- `crypto/rand.Read` never returns an error. `crypto/rsa` rejects keys under 1024 bits. `math/rand.Seed` is a no-op. `crypto/rand.Text` is new.
- Swiss-table maps. `sync.Map` reimplemented.

Go 1.25
- `sync.WaitGroup.Go`. `testing/synctest` stable (`Test`, `Wait`). `T.Attr`, `T.Output`.
- go.mod `ignore` directive. vet: `waitgroup` and `hostport` analyzers.
- `net/http.CrossOriginProtection` (CSRF protection from Fetch metadata, no tokens).
- Container-aware `GOMAXPROCS`. It follows the cgroup CPU limit and updates at runtime, so `automaxprocs` is not needed.
- Nil-check fix: code that used `f.Name()` before checking the error from `os.Open` now panics. The old behavior was a bug.
- `AllocsPerRun` panics when parallel tests run.
- `slog.GroupAttrs`, `reflect.TypeAssert`, `os.Root` gains many methods.
- Unhandled panic output shows `[recovered, repanicked]`.

Go 1.26
- Language: `new(expr)` (for example `Age: new(yearsSince(born))`). A generic type can refer to itself in its type parameter list.
- `go fix` is now the home of modernizers (built on the vet framework). `//go:fix inline` marks functions for source-level inlining. The old fixers are gone.
- `errors.AsType`. `slog.NewMultiHandler`. `testing.T.ArtifactDir`. `bytes.Buffer.Peek`. `reflect` iterators.
- `B.Loop` no longer blocks inlining in the loop body.
- Green Tea GC is the default.
- `ServeMux` trailing-slash redirects use 307. `net/url.Parse` rejects hosts such as `http://::1/` and `localhost:80:80`.
- Crypto `random` parameters are ignored. Use `testing/cryptotest.SetGlobalRandom`.
- `httputil.ReverseProxy.Director` is deprecated. Use `Rewrite`.

Go 1.27
- Language: generic methods (methods can declare their own type parameters, interface methods cannot). Struct literal keys can be any valid field selector. More function type inference.
- `encoding/json/v2` and `jsontext` are generally available. `GOEXPERIMENT=nojsonv2` opts out. `encoding/json` v1 now runs on the v2 engine, so error text can differ. v2 rejects invalid UTF-8 and duplicate member names by default. Tag option `inline` became `embed`. The `format` and `unknown` options were removed.
- `uuid` package. `strings.CutLast`, `bytes.CutLast`. `synctest.Sleep`. `httptest.NewTestServer`. `net/url.URL.Clone`. `math/big.Int.Divide`.
- `go test` runs the `stdversion` vet check. `go doc -ex`. vet `printf` flags `%w` of a `*E` where `E` implements `error`.
- The `asynctimerchan` GODEBUG is gone, so timer channels are always unbuffered. The goroutine leak profile is generally available.
- HTTP/1 `Response.Body` drains unread data on `Close`, up to a limit.

## Traps for habits from Go 1.21 and earlier

- Do not write `v := v` in loops. Do not poll `len(timer.C)`.
- Use `for i := range n`, `for b.Loop()`, `wg.Go(f)`, `errors.AsType[T](err)`, `t.Context()`, `t.Chdir()`, and the `tool` directive, when the `go` line allows them.
- Use `any`, not `interface{}`. Use `os.ReadFile`, not `ioutil.ReadFile`. Use `PointerTo`, not `reflect.PtrTo`.
- Use `math/rand/v2` for non-crypto randomness. Do not call `rand.Seed`.
- Do not add `automaxprocs` on Go 1.25 or later.
- `go fix` no longer means the old fixers.
- Read `synctest` material from `blog/testing-time` and `doc/go1.25`. `blog/synctest` describes the removed Go 1.24 `synctest.Run` API.
