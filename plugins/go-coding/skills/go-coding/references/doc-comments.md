# Doc comment patterns

Source: Go 1.27.2 `go/doc/comment` (parser and printer), `go/printer/comment.go` (gofmt), and the standard library docs. The syntax guide is https://go.dev/doc/comment. The tree only points to it. Rules below come from `parse.go`, `print.go`, and the golden tests in `go/doc/comment/testdata/`.

## Structure

- Package comment: `// Package x provides ...`. 346 packages follow this. Put it on the main file, or in `doc.go` for long prose (see `layout.md`).
- Symbol comment: starts with the symbol name, or an article and the name: `A Mutex is a mutual exclusion lock.` The first sentence is the summary in listings.
- State three facts where they hold: the zero value ("The zero value for a Mutex is an unlocked mutex."), concurrency ("safe for concurrent use by multiple goroutines", 52 uses), and copying ("must not be copied after first use").
- Good package docs share one shape: summary sentence, short concept overview with `[Links]`, a tab-indented usage snippet, then rules and caveats. See `context/context.go` (numbered usage rules), `errors/errors.go` (preferred versus discouraged form), `log/slog/doc.go`, `sync/mutex.go` (6 lines), `testing/synctest/synctest.go`.

## Syntax

- Heading: `# Heading` on its own paragraph, with a space after `#`. `## x` is not a heading. gofmt rewrites old-style headings (a short unpunctuated line between blank lines) to `# ...`. Example: `# Time` in `testing/synctest/synctest.go`.
- Links: `[Name]` for a symbol in the same package (`[Mutex.Unlock]`, `[WithCancel]`), `[pkg.Name]` for another package (`[io/fs.ErrExist]`), `[*pkg.Name]` for a pointer type (`[*io/fs.PathError]`).
- URL links: use a definition paragraph, usually at the end: `[the Go memory model]: https://go.dev/ref/mem`. Then write `[the Go memory model]` in the text.
- Lists have no nesting. Bullets: `//   - item` (three spaces, dash). Numbers: `//  1. item`. gofmt normalizes the indent.
- Code block: lines indented by a tab after `//`. gofmt normalizes to a tab. A block comment `/* ... */` is also valid and `net/http/doc.go` and `log/slog/doc.go` use it.
- `Deprecated:` starts its own paragraph (`// Deprecated: use X instead.`). Tools such as gopls and staticcheck flag uses. 503 uses in the tree.
- `BUG(who): text` is collected into a "Bugs" section by `go/doc` (`cmd/gofmt/doc.go`).

## Directives

- Directive comments have no space after `//`: `//go:generate`, `//go:build`, `//go:embed`. 105 `//go:generate` lines, none written with a space.
- gofmt moves directives to the end of a doc comment, after a blank `//` line, so they stay out of the rendered text. Write them last (`go/printer/comment.go`).
- `//go:build` goes at the top of the file, before the package clause, followed by a blank line.

## Tooling

- gofmt reformats doc comments (`go/printer/comment.go` parses and prints with `comment.Parser` and `comment.Printer`). Run `gofmt` and accept its output.
- `go doc` and pkg.go.dev render the same syntax.
- Go 1.26 adds `go/ast.ParseDirective` for tools that read directive comments.
