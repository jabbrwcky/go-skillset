# Code layout patterns

Source: Go 1.27.2 standard library. Paths are relative to `GOROOT/src`. Counts come from `find` and `grep` and exclude `testdata/` and `vendor/` unless noted.

## One concern per file

Large packages split by concern. The file takes the name of the main type or noun. One topical file holds the shared API.

- `net/http`: `client.go`, `server.go`, `transport.go`, `request.go`, `response.go`, `header.go`, `cookie.go`, `fs.go`, `pattern.go`, `status.go`, `method.go`.
- `encoding/json`: `decode.go`, `encode.go`, `scanner.go`, `stream.go`, `tags.go`, `indent.go`.
- `text/template`: `exec.go`, `funcs.go`, `helper.go`, `option.go`, `template.go`.
- `go/types`: about one file per type or concern (`array.go`, `named.go`, `interface.go`, `lookup.go`).

A package does not stay small. `cmd/go/internal/work/exec.go` has 3738 lines. Split by concern, not by line count.

## Package documentation

- 142 of 189 public packages put the `// Package x ...` comment on the main file (`os/file.go`, `database/sql/sql.go`).
- 22 of 189 have a `doc.go`. Use `doc.go` only when the documentation is long prose with headings and code samples (`net/http/doc.go`, `fmt/doc.go`, `text/template/doc.go`, `log/slog/doc.go`).
- The first sentence reads `Package x provides ...` or `Package x implements ...`.

## internal/ directories

- `internal/` at the top has 62 packages. They are shared helpers that must not become public API (`internal/poll`, `internal/bytealg`, `internal/singleflight`, `internal/txtar`).
- A package-local `<pkg>/internal` holds helpers for one subtree: `net/http/internal`, `crypto/internal`, `database/sql/internal`, `log/slog/internal`, `encoding/json/internal`.
- A small helper is fine as a single file: `log/internal/internal.go`.
- The Go command enforces the boundary. Code outside the parent of `internal/` cannot import it.

## Platform-specific files

The shared API lives in one file. The OS-specific part is small and sits beside it.

- `os/stat.go` (30 lines) has `Stat` and `Lstat`. `stat_linux.go` (48 lines), `stat_unix.go`, `stat_windows.go` hold the OS part.
- `internal/poll`: `fd.go`, `fd_mutex.go`, `fd_posix.go` are shared. `fd_unix.go`, `fd_windows.go`, `fd_plan9.go` are per OS.
- `time/zoneinfo.go` is shared. `zoneinfo_unix.go`, `zoneinfo_windows.go`, `zoneinfo_js.go` are per OS.

Rules:

- A file suffix works for one `GOOS` or one `GOARCH` only (`_linux.go`, `_arm64.go`). Anything else needs a `//go:build` line. Of 41 `_linux.go` files outside `runtime`, `syscall` and `cmd`, 29 use the suffix alone and 12 add a `//go:build` line.
- Use the `unix` build tag as the umbrella (`os/exec_posix.go`: `unix || (js && wasm) || wasip1 || windows`). The suffixes `_unix` and `_posix` mean nothing to the toolchain. The `//go:build` line does the work.
- Use a negation for the fallback (`os/pidfd_other.go`: `(unix && !linux) || ... || windows`).
- Give each unsupported platform a stub file that keeps callers compiling and reports "not handled": `net/sendfile_stub.go` returns `false`, `os/zero_copy_stub.go` returns `0, false, nil`. Common stub suffixes: `_stub` (22 files), `_other` (23), `_generic` (21), `_unsupported`.
- Put test hooks in the platform file (`net/hook_unix.go`).

## Generated files

- 519 files carry `// Code generated ... DO NOT EDIT.` on a line of its own. Tools recognize that exact marker.
- Name generated platform files `z<kind>_<os>_<arch>.go` (`syscall/zsyscall_linux_amd64.go`). The `z` sorts them to the end of a listing. `sort/zsortfunc.go` is another example. Not every `z*.go` is generated (`zoneinfo.go`, `zero_copy_*.go` are not).
- The generator is a `package main` file in the same directory with `//go:build ignore`, for example `sort/gen_sort_variants.go`, `crypto/md5/gen.go`, `net/url/gen_encoding_table.go`. The `//go:generate` line sits in the package file (`sort/sort.go`) or in the generator (`hash/crc32/gen.go`). There is no space after `//`.
- Heavy generators with their own dependencies live in an underscore directory with its own `go.mod`: `crypto/md5/_asm`, `cmd/compile/internal/ssa/_gen`. The Go command ignores directories that start with `_`.
- A test can keep generated output in sync. `cmd/go/main.go` regenerates `alldocs.go` through a test (`TestDocsUpToDate` with `-fixdocs`). `go/types/generate.go` exists only to drive `go test -run=Generate -write=all`.

## Command layout (cmd/)

- `main` stays thin. `cmd/vet/main.go` has 22 lines, `cmd/compile/main.go` 59, `cmd/link/main.go` 73. They wire an `internal` package.
- `cmd/go/main.go` lists every subcommand in one slice: `base.Go.Commands = []*base.Command{bug.CmdBug, work.CmdBuild, clean.CmdClean, ...}`.
- `cmd/go/internal/` has one directory per subcommand (`clean`, `run`, `test`, `list`, `vet`) or subsystem (`cfg`, `load`, `modload`, `modfetch`, `web`). `base` and `cfg` are imported by every subcommand.
- Each subcommand exports one `var CmdXxx = &base.Command{UsageLine: ..., Run: ...}` and registers its flags in `init()`.
- Code shared by several commands lives in `cmd/internal/` (29 packages).

## Vendoring and modules

- `src/go.mod` is `module std`. Vendored code sits in `vendor/golang.org/x/...` with a `vendor/` import path prefix. This lets a binary hold two copies at different versions. `README.vendor` documents the refresh steps (`go mod vendor`).
- 18 `go.mod` files exist outside `testdata`. Most belong to nested tool modules in underscore directories.

## testdata

- 112 `testdata/` directories. The Go command ignores them, so they can hold files that do not compile.
- Test files are described in `testing.md`.
