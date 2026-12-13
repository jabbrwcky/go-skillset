# Error handling patterns

Source: Go 1.27.2 standard library. Paths are relative to `GOROOT/src`.

## Sentinel errors

- Name: `ErrXxx`. Create with `errors.New`. 97 exist in public packages (`io.EOF` is a deliberate exception).
- Document when each one is returned (`http.ErrServerClosed`, `fs.ErrNotExist`).
- A sentinel that callers compare with `==` must be returned unwrapped. `io.EOF` is the case: functions "should return EOF only to signal a graceful end of input", and an unexpected end is `io.ErrUnexpectedEOF` or an error with more detail (`io/io.go`). Document this rule when you define such a sentinel.
- Message style across 1728 `errors.New` calls: 63% start with a lowercase `pkg: ` prefix (`"http: Server closed"`, `"sync: negative WaitGroup counter"`). None end with a period.
- A function that cannot support an operation returns an error that wraps `errors.ErrUnsupported`. Callers test with `errors.Is(err, errors.ErrUnsupported)`. The doc says to add context and not return the bare value (`errors/errors.go`).

## Design the error surface

Source: go.dev `blog/go1.13-errors`, `blog/errors-are-values`.

- Wrapping makes the wrapped error part of your API. "Wrap an error to expose it to callers. Do not wrap an error when doing so would expose implementation details." Wrapping changes what programs can inspect and does not change the text.
- Hide a cause on purpose with `fmt.Errorf("...: %v", err)`. Keep it with `%w`.
- Document which error properties callers can rely on. To expose a sentinel, return an error that wraps it (`fmt.Errorf("%q: %w", name, ErrNotFound)`) and document "returns an error wrapping ErrNotFound". Do not return the sentinel bare, so you can add context later. The exception is a sentinel that callers compare with `==`, such as `io.EOF`.
- Prefer `errors.Is` and `errors.As` (or `AsType`) over `errors.Unwrap`.
- Do not use `fmt.Errorf` for an error whose type callers must inspect. Define a type.
- Errors are values and can be programmed. To avoid an `if err != nil` after every call, record the first error and turn later calls into no-ops (`bufio.Scanner.Err`, an `errWriter` that stores `err`). The cost is that the caller cannot tell how far the work got. Always read the stored error.
- Return `(value, ok)` or `(value, err)`, never an in-band sentinel (`-1`, `""`).
- Never discard an error with `_`.
- Error strings start lowercase and do not end with punctuation, unless they start with a proper noun or acronym. This does not apply to log messages. The `pkg: ` prefix is a standard library habit and not a go.dev rule.

## Typed errors

Use a struct type when callers need fields.

- `*fs.PathError{Op, Path, Err}` (`io/fs/fs.go`). `os.PathError` is a type alias.
- `*net.OpError`, `*strconv.NumError`, `*json.SyntaxError`.
- Give the type an `Unwrap() error` method when it holds a cause. The standard library has 33 `Unwrap() error` methods and 10 `Is(error) bool` methods. `*json.SyntaxError` has no `Unwrap` because it has no cause.
- Add `Timeout() bool` when callers need to retry (`*fs.PathError`, `*net.OpError`).

## Wrapping and matching

- `fmt.Errorf("...: %w", err)` wraps one error. Several `%w` verbs wrap several (`fmt/errors.go`: no `%w`, one `%w` giving `Unwrap() error`, many `%w` giving `Unwrap() []error`).
- `errors.Join` drops nils, joins messages with newlines, and exposes `Unwrap() []error`.
- Match with `errors.Is(err, fs.ErrNotExist)`. `os.IsNotExist` is legacy: "New code should use errors.Is" (`os/error.go`).
- Extract a type with `errors.AsType[*fs.PathError](err)`, new in Go 1.26. It is generic, needs no pointer variable, and the `errors.As` doc now says "For most uses, prefer AsType" (`errors/wrap.go`). The type argument of `AsType[E error]` must implement `error`. Use `errors.As` when the target is an interface without an `Error` method (for example `interface{ Timeout() bool }`) or when `go.mod` is below 1.26.
- Make platform errors match portable sentinels with an `Is` method. `syscall.Errno.Is` maps `ENOENT` to `ErrNotExist` and `EACCES` and `EPERM` to `ErrPermission` (`syscall/syscall_unix.go`).

## Breaking an import cycle for shared sentinels

`io/fs` and `syscall` both need `ErrNotExist`, but `syscall` cannot import `io/fs`. The real values live in `internal/oserror/errors.go`. `io/fs` and `syscall` import it. `os/error.go` re-exports them: `ErrNotExist = fs.ErrNotExist`. Copy this when two layers must share an error value.

## Panics

Panic for programmer errors and broken invariants, return an error for runtime conditions.

- Programmer errors: `"sync: negative WaitGroup counter"`, `"cannot create context from nil parent"`, `Must*` functions.
- Internal control flow with a recover boundary. The recover site handles its own panic type and re-panics everything else:
  - `encoding/json/encode.go`: wraps errors as `jsonError{err}`, top-level `recover()` unwraps its own type, else `panic(r)`.
  - `text/template/exec.go`: `errRecover` re-panics `runtime.Error` and unknown types. `walkBreak` and `walkContinue` are sentinel panics.
  - `text/template/parse/parse.go`: `(*Tree).recover`.
- Only about 55 `recover()` calls exist outside `runtime`. Keep recovery local and rare. Never let a panic cross a public API boundary as an error unless the package documents it.
