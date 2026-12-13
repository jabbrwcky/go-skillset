# Testing patterns

Source: Go 1.27.2 standard library. Paths are relative to `GOROOT/src`. Counts cover `*_test.go` files, include `cmd/` and `internal/`, and are heuristic. This is the one place for test counts. Other files point here.

## Test files

- 1812 test files: about 960 use the package under test (internal), about 850 use `package foo_test` (external).
- Use `foo_test` for black-box tests and for examples. Reach internals through `export_test.go`.
- `export_test.go` (44 files, all in-package): only test builds see it, so nothing leaks into the public API. Example from `net/http/export_test.go`: `ExportServerNewConn = (*Server).newConn`. Its header says "Bridge package to expose http internals to tests in the http_test package".
- `example_test.go`: 154 `example*_test.go` files, 1009 `Example` functions. Almost all are `package foo_test`. Name them `ExampleFoo`, `ExampleFoo_method`, `ExampleFoo_suffix` (lowercase suffix). A `// Output:` comment (793 uses) makes `go test` check the result. `// Unordered output:` exists for map and goroutine order. An example without an output comment compiles but does not run. Large packages split examples by topic (`sort/example_search_test.go`).
- Platform tests use the same suffixes as code (`signal_unix_test.go`). 356 test files carry `//go:build`.
- 53 packages define `TestMain`. 60 `Fuzz` functions exist, with corpora in `testdata/fuzz/`.

## Table-driven tests

- Shape: a slice of structs and `for _, tt := range tests`. Common field names: `name` 510, `want` 407, `in` 299, `err` 172, `wantErr` 88.
- `t.Run(` appears 1904 times. Many tables skip `t.Run` and report with `t.Errorf` inside the loop. Use `t.Run` when cases need isolation, filtering, or `t.Parallel`.
- Do not copy the loop variable. Go 1.22 made loop variables per-iteration. Only 24 leftover `tt := tt` lines remain in the tree.
- `t.Parallel()` is not universal: 835 uses, mostly in `cmd/go` and `net/http`. `strings`, `strconv`, and `net/url` use none. Add it for slow or I/O-bound tests.

## Rules from go.dev TestComments

- Keep going after a failure: use `t.Error`, not `t.Fatal`, so one run reports all problems. Use `t.Fatal` for setup failures and inside `t.Run` subtests, where it ends only that subtest. Without `t.Run`, use `t.Error` and `continue`.
- Compare whole structures. Build the expected value and compare once, not field by field.
- Compare stable results only. Do not compare exact `json.Marshal` bytes or other output you do not control.
- Say which function and input failed. Do not identify a case by its table index. Name the case or print the input.
- State the order: `YourFunc(%v) = %v, want %v`. Put got before want and say so in the message. For diffs write `diff -want +got` and print a newline before the diff.
- Choose subtest names that stay readable after escaping. The runner replaces spaces with underscores.
- Do not string-compare error messages to test the kind of error. Test with `errors.Is` or `errors.As`, or test for non-nil. Checking that a message contains a parameter name is fine.
- Use a table when the check logic is shared. Use separate functions when it differs (for example one table for success and one for errors).
- Call `t.Helper()` in helpers, but do not build assertion libraries. go.dev recommends `github.com/google/go-cmp/cmp` (`cmp.Equal`, `cmp.Diff`) over `reflect.DeepEqual` for complex structs. The standard library itself uses neither a diff library nor `cmp.Diff` (0 uses). Add `go-cmp` only when you compare large nested structures.
- A new package ships with a runnable `Example` or a test that shows a full call sequence.

## Failure messages

- No assertion library: `testify` appears 0 times. Comparison uses `reflect.DeepEqual` (515) and `slices.Equal` (323), then `t.Errorf`.
- The dominant form is `t.Errorf("F(%q) = %v, want %v", in, got, want)`: the call with its inputs, then got, then want (about 906 uses). `got %v, want %v` has 862, `want %v, got %v` has 144.
- Quote strings with `%q` (4950 uses). Use `%#v` when the type matters (606).
- `Errorf` 18302 times, `Fatalf` 7018. Use `Errorf` and keep going. Use `Fatalf` only when later steps need the value.

## Helpers in package testing

Counts of uses in tests: `t.Helper()` 3056, `t.TempDir()` 528, `t.Setenv` 238, `t.Cleanup` 162, `testing.AllocsPerRun` 166, `testing.Short()` 472.

By release:

- Go 1.24: `b.Loop()` (273 uses against 1414 `for i := 0; i < b.N` loops, so the old form still dominates), `T.Context()` (cancelled just before `Cleanup` callbacks run), `T.Chdir`.
- Go 1.25: `T.Attr(key, value)`, `T.Output() io.Writer`, `testing/synctest` stable (`synctest.Test`, `synctest.Wait`).
- Go 1.26: `T.ArtifactDir()`.
- Go 1.27: `synctest.Sleep(d)`, `httptest.NewTestServer(t, handler)`.

Use `b.Loop()` and `t.Context()` in new code.

`b.Loop()` rules (go.dev `blog/testing-b-loop`): it keeps compiler optimizations from deleting the loop body, runs setup and cleanup outside the timing, and runs the benchmark function once per `-count`. Use exactly one loop per benchmark and do not mix it with a `b.N` loop. Manage the timer yourself for per-iteration setup (`b.StopTimer`, `b.StartTimer`). A sub-nanosecond result usually means the call was optimized away. Go 1.26 no longer blocks inlining in the loop body.

Other packages: `testing/fstest` (a `MapFS`, and `TestFS` to test any `fs.FS` implementation), `testing/iotest` (readers and writers that misbehave on purpose), `testing/quick`, `testing/slogtest`, `net/http/httptest` (`NewServer` 86 uses, `NewRecorder` 46).

## testing/synctest

`synctest.Test(t, func(t *testing.T) {...})` runs the function in a bubble with a fake clock. The clock starts at midnight UTC on 2000-01-01. Time advances only when every goroutine in the bubble is durably blocked. `synctest.Wait()` waits until they are. About 542 call sites in 39 files, mostly `net/http`, `net/http/internal/http2`, and `database/sql`. Use it for timeouts, retries, and tickers so tests run fast and never flake.

More rules (go.dev `blog/testing-time`): `Wait` gives synchronization, but the passage of time does not, so sleeping and then reading a variable still races without a `Wait`. The race detector understands `Wait`. Mutexes are not durably blocking, so the fake clock does not advance while a goroutine waits on one. A pending `time.AfterFunc` never runs after the root function returns. Clean up background goroutines before the test function returns, or the test panics with "main bubble goroutine has exited but blocked goroutines remain". Timers that fire at the same instant fire in random order. Read the Go 1.25 API from `blog/testing-time`. The older `blog/synctest` page describes the removed `synctest.Run`.

## Golden files and testdata

- 112 `testdata/` directories. 134 `.golden` files.
- An `-update` flag rewrites golden files: `flag.Bool("update", false, "update golden files")` (`go/printer/printer_test.go`, `go/doc/doc_test.go`, `cmd/gofmt/gofmt_test.go`). 15 packages do this.
- `internal/txtar` is a plain-text archive format (`-- name --` file markers). `go/doc/comment/testdata/*.txt` hold input and expected output sections in one file (`-- input --`, `-- gofmt --`, `-- text --`, `-- html --`), run by `go/doc/comment/testdata_test.go`.
- `cmd/go/testdata/script/` has 933 txtar scripts run by `cmd/go/script_test.go` and the engine in `cmd/internal/script`. Run one with `go test cmd/go -run=Script/^name$`. The `golang.org/x/tools/txtar` package gives the same format outside the standard library, and `github.com/rogpeppe/go-internal/testscript` gives the script engine.

## Skipping and environment

- `if testing.Short() { t.Skip("...") }` is the standard way to skip slow tests.
- `internal/testenv` (not importable) shows the helper categories worth copying: `MustHaveExec`, `MustHaveGoBuild`, `MustHaveExternalNetwork`, `SkipFlaky`, `SkipIfShortAndSlow`. 733 call sites of `MustHave*`. Wrap each such check in a small helper that skips with a clear reason.
- `internal/race.Enabled` (114 uses) lets a test or code path adapt under the race detector. Race-only test files use `//go:build race`.

## Benchmarks

- `Benchmark<Func>[<Variant>]` names. 1060 `b.Run` sub-benchmarks. `b.ReportAllocs()` 335 uses.
- Tests that assert zero allocations use `testing.AllocsPerRun` (166 uses).
