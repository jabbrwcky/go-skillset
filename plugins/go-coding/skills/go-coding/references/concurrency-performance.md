# Concurrency and performance patterns

Source: Go 1.27.2 standard library. Paths are relative to `GOROOT/src`. Counts cover non-test files outside `cmd/`, `vendor/`, and `runtime/`, and are approximate.

## Mutexes

- `sync.Mutex` has 134 uses and `sync.RWMutex` 23. Default to `Mutex`. `RWMutex` blocks new readers while a writer waits, so recursive read-locking is not allowed, and there is no upgrade or downgrade (`sync/rwmutex.go`).
- Comment each mutex with what it protects. Put the protected fields directly below it:
  `mu sync.Mutex // protects following fields` (`database/sql/sql.go`), `idleMu sync.Mutex` followed by the idle-connection fields (`net/http/transport.go`).
- Name helpers that need the lock `xxxLocked` (52 in the tree, 13 in `database/sql/sql.go`) and say "t.idleMu must be held." in their doc.
- `defer mu.Unlock()` appears 409 times. A plain `Unlock` appears 270 times, for short sections or an early unlock.
- `TryLock` has 2 uses. Its doc calls it "often a sign of a deeper problem".
- `sync.Cond` has 9 uses. Prefer channels. "Broadcast corresponds to closing a channel, and Signal corresponds to sending."
- `sync.Map` has 33 uses. Its doc says most code is better with a plain map and a lock. Use it for write-once, read-many entries, or when goroutines use disjoint keys. In Go 1.24 it moved onto `internal/sync.HashTrieMap`. `expvar.Map` pairs a `sync.Map` with a sorted key slice behind an `RWMutex`.
- Fast path and slow path: write the fast path so the compiler can inline it, and move the rest into an outlined method. `internal/sync/mutex.go`: `if CAS(...) { return }; m.lockSlow()`. `sync/once.go`: `if !o.done.Load() { o.doSlow(f) }` with the comment "Outlined slow-path to allow inlining of the fast-path."

## Once

- `sync.OnceValue(f)` and `OnceFunc(f)` (about 50 uses together) replace a `sync.Once` plus a variable. They drop the reference to `f` after the call and replay a panic on every later call.
- `Once.Do` cannot be a bare compare-and-swap, because a second caller must wait until `f` finishes (`sync/once.go`).

## WaitGroup

- Go 1.25 added `wg.Go(f)` (`sync/waitgroup.go`). It replaces `wg.Add(1); go func(){ defer wg.Done(); ... }()`. The function `f` must not panic. If it does, `Done` is skipped on purpose so that `Wait` cannot race a crashing process. The library code does not use it yet. A few tests do.
- The standard library has no `errgroup`. `golang.org/x/sync/errgroup` and `semaphore` exist only in vendored `cmd` code.

## sync.Pool

65 uses (`fmt/print.go`, `encoding/json`, `log/slog/internal/buffer`, `net/http`, `regexp`, `math/big`).

- Rules from the doc (`sync/pool.go`): the pool can drop items at any time. It is for temporary items shared among independent clients. A free list inside a short-lived object is not a good use. A `Pool` must not be copied.
- Reset the buffer, and do not return a large one:
  - `fmt/print.go`: drop `p.buf` when `cap > 64*1024`, else `p.buf[:0]`. Then `ppFree.Put(p)`.
  - `log/slog/internal/buffer/buffer.go`: put back only if `cap <= 16<<10`. The pool holds pointers.
  - `encoding/json/encode.go`: reset on `Get`, not on `Put`.
  - `encoding/json/jsontext/pools.go`: recycle a buffer over 4 KiB only when 25% of it was used, and drop one over 64 KiB.
- Pool pointers (`*bytes.Buffer`), not slice values, to avoid an allocation on `Put`.
- `sync/pool.go` pads `poolLocal` to a multiple of 128 bytes to prevent false sharing.

## Atomics

- Prefer typed values. About 104 typed uses (`atomic.Pointer[T]` 39, `atomic.Bool` 27, `atomic.Uint64` 10) against 44 function-style calls, which sit in low-level code (`internal/poll/fd_mutex.go`, `sync/pool.go`).
- Typed `Int64` and `Uint64` align themselves on 32-bit platforms (`sync/atomic/doc.go`).
- All atomics are sequentially consistent. There are no weaker orderings. Go 1.23 added `And` and `Or`.

## Goroutine lifecycle

Every goroutine has a guaranteed exit path, and its lifetime is clear to the reader. go.dev (CodeReviewComments, "Goroutine Lifetimes"): "When you spawn goroutines, make it clear when, or whether, they exit." Goroutines are never collected, so a leaked goroutine keeps its heap references alive. The owner waits for a goroutine when results or shared state depend on it. Sometimes the right fix is a buffer so the sender can always finish, with no waiting owner.

- `database/sql/sql.go`: `OpenDB` creates `ctx, cancel := context.WithCancel(...)`, stores `stop: cancel`, and starts `go db.connectionOpener(ctx)`. The loop is `for { select { case <-ctx.Done(): return; case <-db.openerCh: ... } }`. `Close` calls `db.stop()`.
- `net/http/transport.go`: each connection starts `readLoop` and `writeLoop`. `closech chan struct{}` ("closed when conn closed") ends them. `writeLoopDone` is closed with `defer close(...)`, so waiting on it is safe.
- `os/exec`: `Start` spawns `watchCtx`, and `Wait` joins it. `Cmd.Cancel` and `WaitDelay` control how a cancelled command ends. `WaitDelay` bounds the wait for output copying and makes `Wait` return `ErrWaitDelay`.
- Timers (Go 1.23): channel timers are unbuffered and unreferenced timers are collected. `Reset` and `Stop` leave no stale value, so manual draining is gone (`time/sleep.go`). For `AfterFunc`, `Reset` does not wait for an earlier `f`, so runs can overlap.
- `context.AfterFunc` returns `stop() bool` that does not wait for `f`.

## Pipelines and leaks (go.dev blog/pipelines)

- A stage closes its outbound channels when all sends are done. It keeps receiving until its inbound channels close or its senders are unblocked.
- A send on a closed channel panics, so finish all sends before `close`. With several senders use a `WaitGroup` and one goroutine that runs `wg.Wait(); close(out)`, started after the `Add` calls.
- Cancel with a done channel or `ctx.Done()`. Every send becomes `select { case out <- v: case <-done: return }`. Closing the channel broadcasts to all senders.
- Do not size a buffer to make the program happen to work. That is fragile. A buffer sized to the sender count is a valid leak fix.
- Bound parallelism with a fixed worker pool. One goroutine per item can exhaust memory.
- Call `wg.Add` before the `go` statement. Do not call `wg.Wait()` inside the loop that starts the goroutines. It deadlocks. Misplaced `Add` calls are flagged by the `waitgroup` vet analyzer (Go 1.25).
- A goroutine counts as leaked "if it is blocked, but the conditions needed to unblock it can never be met". Common causes: an early return with an unbuffered result channel, a `range` over a channel that is never closed, a missing unlock, `Start` without `Stop`. Go 1.27 adds a `goroutineleak` profile in `runtime/pprof` and at `/debug/pprof/goroutineleak`. It ignores goroutines blocked in file or network I/O.
- Push concurrency up the call stack. Prefer a synchronous function and let the caller write `go f()`.

## Channel patterns

- `chan struct{}` 307 uses. 121 are `make(chan struct{})` for done signals. 81 `close(ch)` calls.
- Capacity 1 as a latch or mailbox (66 channels): result channels in `net/http/transport.go`, `database/sql` `openerCh`, `internal/gate`.
- Non-blocking send: `select { case cs.on100 <- struct{}{}: default: }` (`net/http/internal/http2/transport.go`). About 46 of 153 `select` statements have a `default`.
- `ctx.Done()` appears 278 times.
- `internal/gate/gate.go` is a copyable, context-aware condition variable built from two capacity-1 channels. Copy the idea when `sync.Cond` cannot take a context.

## Strings, buffers, slices

- `strings.Builder` (141 uses) for string assembly. `Grow` when the size is known (55 uses). `String()` is zero-copy through `unsafe.String`.
- `make([]T, 0, n)` 323 uses. `slices.Grow` 16, `slices.Clip` 5. Clip a slice stored as shared state (`log/slog/handler.go`).
- `strings.Cut` 78, `CutPrefix` and `CutSuffix` 21, against `strings.Split` 38. Go 1.27 adds `strings.CutLast` and `bytes.CutLast`. Go 1.24 iterator forms `SplitSeq`, `FieldsSeq`, `Lines` avoid the intermediate slice.
- Stack buffer for small output: `var buf [64]byte; b := buf[:0]; b = append(b, ...)`. About 215 fixed-array declarations. `time/format.go` uses a 64-byte array when the layout is short, else `make`. `fmt/print.go` uses `var tmp [16]byte`. `make([]byte, n, 64)` with an explicit constant cap also stays on the stack (`crypto/md5/md5.go`).
- `strconv.NumError` clones the input with `stringslite.Clone`, so `ParseInt(string(b))` does not force a heap allocation of the caller's buffer.
- `slices.SortFunc` 75 uses and `slices.Sort` 40, against 37 for legacy `sort.Slice`, `Sort`, `Strings`, `Ints`. `slices` sorting is pattern-defeating quicksort, generated into `slices/zsortanyfunc.go` and `zsortordered.go`.
- Builtins: `min` (112), `max` (80), `clear` (81). `cmp.Compare` 64, `cmp.Or` 41.
- `unique.Make` interns comparable values into a `unique.Handle[T]` so equality is a pointer compare. `weak.Pointer[T]` suits caches and canonical maps. `runtime.AddCleanup` (12 uses) replaces `runtime.SetFinalizer` (27 uses) in new code.
- `iter.Pull`: call `defer stop()`, and never call `next` or `stop` from several goroutines.
- `structs.HostLayout`: use it as a blank field `_` first in a struct whose layout must match the host (cgo and syscalls).

## Escape analysis and layout

- About 121 comments mention escape or allocation. Example (`net/http/server.go`): a pointer is reused because "it prevents an allocation".
- `//go:noinline` appears 11 times in library code and 102 times in tests. It is a test tool, not a tuning tool. `//go:nosplit`, `//go:linkname`, and `//go:noescape` are runtime and assembly tools. Do not use them in application code.
- False sharing: `internal/cpu.CacheLinePad` (`struct{ _ [CacheLinePadSize]byte }`) has 33 references. It is internal. Copy the idea as `_ [64]byte` between hot atomic fields written by different goroutines.

## Proving it

- `testing.AllocsPerRun` asserts exact allocation counts (counts are in `testing.md`). `fmt/fmt_test.go` has a table test `mallocTest`. It skips under `-short` and under the race detector, because race builds allocate more.
- Use `b.Loop()` for new benchmarks, and `b.ReportAllocs()` to show allocations. Counts are in `testing.md`.

## testing/synctest

Use it for code with timers, timeouts, or goroutine coordination.

- `synctest.Test(t, func(t *testing.T){...})` runs `f` in a bubble with a fake clock that starts at 2000-01-01 00:00 UTC. Time advances only when every goroutine in the bubble is durably blocked. `Wait()` returns when all others are durably blocked. `Sleep(d)` (Go 1.27) is `time.Sleep(d); Wait()`.
- Durably blocking: channel operations on bubble-created channels, `sync.Cond.Wait`, `WaitGroup.Wait` (after an `Add` in the bubble), `time.Sleep`.
- Not durably blocking: mutex locks, network I/O, syscalls. Use `net.Pipe` or a fake network.
- Do not call `T.Run`, `T.Parallel`, or `T.Deadline` inside. Do not leak goroutines, because `Test` waits for all of them. Touching a bubble channel or timer from outside panics. A package-level `sync.WaitGroup` cannot join a bubble.
- `internal/synctest` is the runtime side. Use only `testing/synctest`.
