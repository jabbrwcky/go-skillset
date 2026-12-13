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
- URL links: use a definition paragraph, usually at the end: `[the Go memory model]: https://go.dev/ref/mem`. Then write `[the Go memory model]` in the text. Every line of the paragraph must have the form `[Text]: URL`. Definitions apply only inside their own comment. gofmt moves them to the end. A bracket with no definition stays plain text. Bare URLs link automatically.
- A doc link needs punctuation, whitespace, or a line edge on both sides. `pkg` is a full import path or the name of an import in the file. It is read as a full path only if it starts with a domain or is a standard library package. `[os/sys.File]` is not a link.
- Lists have no nesting. List items hold paragraphs only, no code blocks. gofmt flattens a nested list. Mix marker kinds or rewrite the text instead. Accepted markers: `*`, `+`, `-`, `•`, `N.` and `N)`. gofmt writes bullets as `//   - item` and numbers as `//  1. item`, adds a blank line after the list, and never renumbers.
- Any indented or blank-bounded span that is not a list is a code block. The most common mistake is indenting a wrapped line of ordinary text. Unindent it.
- gofmt does not rewrap paragraphs. A single-line paragraph with no end punctuation can become a heading by accident. End it with a period.
- Doubled backticks become a left quote and doubled single quotes a right quote.
- Code block: lines indented by a tab after `//`. gofmt normalizes to a tab. A block comment `/* ... */` is also valid and `net/http/doc.go` and `log/slog/doc.go` use it.
- `Deprecated:` starts its own paragraph (`// Deprecated: use X instead.`). It need not be the last paragraph. State what to use instead. go.dev says "some tools will warn when deprecated identifiers are used" and pkg.go.dev hides their docs by default. 503 uses in the tree.
- Notes have the form `MARKER(uid): text`. `MARKER` is two or more capital letters (`BUG`, `TODO`). pkg.go.dev collects them into their own section (`cmd/gofmt/doc.go`).

## Rules by declaration kind (go.dev/doc/comment)

- A doc comment sits directly before a top-level `package`, `const`, `func`, `type`, or `var`, with no blank line between. Every exported name has one. A package has one package comment, in one file. Several are concatenated.
- Type: say what an instance represents. Say whether it is safe for concurrent use, since single-goroutine use is the default assumption. Document a useful zero value. Explain exported fields.
- Function: say what it returns or what side effect it has. Name parameters in plain text, without backquotes. Say "reports whether" for a bool. Top-level functions are assumed safe for concurrent use, so document methods that are. Document special cases. Do not explain the algorithm. Complexity bounds are fine when callers care.
- Const and var: a group comment plus short end-of-line comments, or a sentence per ungrouped name.

## Directives

- Directive comments have no space after `//`: `//go:generate`, `//go:build`, `//go:embed`. 105 `//go:generate` lines, none written with a space.
- gofmt moves directives to the end of a doc comment, after a blank `//` line, so they stay out of the rendered text. Write them last (`go/printer/comment.go`).
- `//go:build` goes at the top of the file, before the package clause, followed by a blank line. The go.dev doc comment guide does not cover this rule. It is in the `go help buildconstraint` text. `//go:debug` lines also precede the `package` clause and work only in `main` packages and tests.

## Tooling

- gofmt reformats doc comments (`go/printer/comment.go` parses and prints with `comment.Parser` and `comment.Printer`). Run `gofmt` and accept its output.
- `go doc` and pkg.go.dev render the same syntax.
- Go 1.26 adds `go/ast.ParseDirective` for tools that read directive comments.
