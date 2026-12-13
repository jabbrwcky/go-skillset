# API design patterns

Source: Go 1.27.2 standard library. Paths are relative to `GOROOT/src`.

## Config structs with useful zero values

The standard library configures behavior with a struct, not with functional options.

- `net/http/server.go`: "The zero value for Server is a valid configuration."
- `net/dial.go`: "The zero value for each field is equivalent to dialing without that option."
- `log/slog/handler.go`: "A zero HandlerOptions consists entirely of default values."
- `net/http/transport.go`: fields say "Zero means no limit" or "Zero means no timeout".
- About 20 exported `Config` or `Options` structs exist outside `cmd/` and `internal/`: `net/http/cookiejar.Options`, `crypto/x509.VerifyOptions`, `database/sql.TxOptions`, `net.ListenConfig`, `net.KeepAliveConfig`.
- There is no public `func(*T)` option type in the standard library proper. The only two are in vendored `x/net/idna` and `x/text/unicode/bidi`.
- `crypto/tls.Config` documents "must not be modified after it is passed to a TLS function" and offers `Clone()`.

Exception: `encoding/json/v2` (generally available in Go 1.27, no experiment needed; `GOEXPERIMENT=nojsonv2` opts out) takes variadic `...jsonopts.Options`. Each option is a constructor such as `json.Deterministic(true)`. Combine with `JoinOptions`, read with `GetOption`. This is a value style, not `func(*T)`. Use it when one call site needs many independent switches that compose.

Default for new code: a config struct whose zero value works. Document the zero value of each field.

## Useful zero values and no-copy types

- Docs state it: "The zero value for a Mutex is an unlocked mutex." (`sync/mutex.go`), `bytes.Buffer` is "ready to use" (`bytes/buffer.go`).
- "Must not be copied after first use" appears about 19 times, all in `sync` and `sync/atomic`. The mechanism is a `_ noCopy` first field. `noCopy` has no-op `Lock` and `Unlock` methods so `go vet` (copylocks) flags copies. It must not be embedded.
- `strings.Builder` cannot use `noCopy`. It stores a pointer to itself and `copyCheck()` panics on a copied non-zero value.
- `http.Server`, `http.Transport`, `net.Dialer` have no copy marker. Their docs state reuse and concurrency instead ("Transports should be reused", "safe for concurrent use").

## Lazy initialization

- `sync.OnceFunc`, `OnceValue[T]`, `OnceValues[T1,T2]` (`sync/oncefunc.go`): about 50 call sites (`OnceValue` and `OnceFunc` together). Example: `var checkPidfdOnce = sync.OnceValue(checkPidfd)` in `os/pidfd_linux.go`. If `f` panics, every later call panics with the same value.
- Counts for comparison: `sync.Once` 76, `atomic.Pointer[` 58, `atomic.Bool` 48, `atomic.Int64` 37.
- Prefer `OnceValue` over a `sync.Once` plus a package variable.

## Small interfaces and optional upgrades

- One-method interfaces are common: `http.Handler`, `io.Reader`, `io.Writer`. A func type adapts a function: `http.HandlerFunc`.
- `io/fs.FS` has one method (`Open`). Six optional interfaces extend it: `ReadFileFS`, `ReadDirFS`, `StatFS`, `GlobFS`, `SubFS`, `ReadLinkFS`. A helper function asserts the upgrade and falls back to `Open`:
  `if fsys, ok := fsys.(ReadFileFS); ok { return fsys.ReadFile(name) }` (`io/fs/readfile.go`). The doc names the upgrade: "If fsys implements ReadFileFS, ReadFile calls fsys.ReadFile."
- `io.Copy` (`io/io.go`) tries `src.(WriterTo)`, then `dst.(ReaderFrom)`, then a pooled buffer.
- Define a small interface, then add fast paths as optional interfaces. Do not grow the base interface.

## Accept interfaces, return structs

The go.dev rule (CodeReviewComments) is narrower than the slogan. The consumer defines the interface, "do not define interfaces before they are used", and the implementing package returns concrete types. See `style.md`.

- Return structs: `os.Open` (`*os.File`), `bufio.NewReader`, `json.NewDecoder`, `http.NewRequestWithContext`, `NewServeMux`.
- Return interfaces when the concrete type is an implementation detail or varies by platform or algorithm: `net.Dial` (`Conn`), `sha256.New` (`hash.Hash`), `aes.NewCipher` (`cipher.Block`), `io.LimitReader`, `errors.New`.

## Constructors and names

- `New`, `NewX`, and `NewXSize` for a size variant (`bufio.NewReaderSize`).
- `Must*` wraps a constructor for package-level variables and panics on error: `regexp.MustCompile`, `template.Must`, `netip.MustParseAddr`, `uuid.MustParse`. The `regexp` doc says it "simplifies safe initialization of global variables".
- `Parse*`, `Format*`, `Append*` form a triple (`strconv.ParseInt`, `FormatInt`, `AppendInt`). The `Append*` form lets callers reuse a buffer. About 112 exported funcs follow this naming.
- New in Go 1.27: package `uuid` (`uuid/uuid.go`). `type UUID [16]byte` with `Parse`, `MustParse`, `New`, `NewV4`, `NewV7`, `Compare`, `AppendText`. It shows the current style: a comparable value type, an `Append*` variant, no options.

## context.Context

- First parameter, named `ctx`. 83 exported functions follow this. Never store a Context in a struct (`context/context.go`).
- The one accepted exception is backward compatibility. `net/http.Request` keeps an unexported `ctx` field for "the lifetime of the Request" (`net/http/request.go`, "unexported to prevent people from using Context wrong"). go.dev (`blog/context-and-structs`) prefers a duplicate `XxxContext` function over a struct field. A method whose signature must match an existing interface can also lack a `ctx` parameter (CodeReviewComments).
- Do not create custom Context types or use other interfaces in place of `Context` in signatures. Passing one `ctx` to several calls is fine because contexts are immutable.
- Add a `...Context` sibling instead of changing a signature: `NewRequestWithContext`, `Dialer.DialContext`, 18 `...Context` methods in `database/sql/sql.go`.
- Keys: an unexported type (`type key int`) plus `NewContext` and `FromContext` helpers.
- `CancelFunc` does not wait for work, is safe to call from many goroutines, and is idempotent.
- `WithCancelCause` returns a `CancelCauseFunc(cause)`. `Cause(ctx)` reads it. `ctx.Err()` still returns `Canceled`. Also `WithTimeoutCause`, `WithDeadlineCause`.
- `AfterFunc(ctx, f)` runs `f` in its own goroutine and returns `stop() bool`. `WithoutCancel` detaches values from cancellation.

## Iterators

- Types: `iter.Seq[V]` and `iter.Seq2[K,V]`. `iter.Pull` converts to next/stop.
- Naming (from the `iter` package doc): `All` for the default sequence, `Backward` for reverse order, noun names such as `Cities()` for several sequences, configuration as arguments (`Split(s, sep)`).
- `slices`: `All`, `Backward`, `Values`, `Collect`, `Sorted`, `SortedFunc`, `Chunk`, `AppendSeq`. `maps`: `All`, `Keys`, `Values`, `Insert`, `Collect`.
- `strings` and `bytes`: `Lines`, `SplitSeq`, `FieldsSeq`. The `Seq` suffix marks the iterator form when a slice-returning name already exists.
- Newer users: `reflect.Type.Fields`, `Methods`, `Ins`, and `reflect.Value.Fields` (1.26); `go/ast.Preorder`.
- Older callback APIs stay: `sync.Map.Range`.

## Generics

Used where the element type matters: `slices`, `maps`, `cmp`, `iter`, `atomic.Pointer[T]`, `sync.OnceValue[T]`, `unique.Handle[T]`, `weak.Pointer[T]`, `sql.Null[T]`, `rand.N`, `errors.AsType[E error]`.

Left non-generic on purpose: `sync.Map`, `sync.Pool`, `container/*`, `sort.Slice`, `errors.As`, `atomic.Value`. These predate generics. The generic form was added beside them. `sort.Slice` docs now point to `slices.SortFunc`.

## Lifecycle

- `http.Server.Close()` closes at once. `Shutdown(ctx)` closes listeners, then idle connections, then waits. Both make `Serve` return `http.ErrServerClosed`. Neither touches hijacked connections. Use `RegisterOnShutdown` for those. A server cannot be reused after `Shutdown`.
- Closing twice returns `fs.ErrClosed` (`io/fs/fs.go`).

## Compatibility

- `// Deprecated:` starts its own paragraph. About 200 uses outside `simd/archsimd` (`syscall` 54, `crypto/elliptic` 13, `net/http` 12, `io/ioutil` whole package). Name the replacement in the same paragraph: "As of Go 1.17, this function simply calls [os.CreateTemp]."
- `api/go1.N.txt` lists every public symbol added in each release as `pkg <pkg>, <kind> <signature> #<issue>`. Released files are frozen. `api/except.txt` lists allowed removals. A new public symbol needs a proposal issue number.
- Behavior changes go behind a GODEBUG setting (`internal/godebugs/table.go`, 61 entries). Each entry names the release that changed the default and the old value that restores prior behavior (`{Name: "httpmuxgo121", Package: "net/http", Changed: 22, Old: "1"}`). The code reads the setting with `godebug.New`, reads it once at init, and calls `IncNonDefault()` when the old behavior runs. Settings stay at least two years (`doc/godebug.md`).
- The `go` line in `go.mod` selects the default GODEBUG set. `//go:debug` lines override it.
