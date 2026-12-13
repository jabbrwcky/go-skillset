# Naming and style rules

Source: go.dev `wiki/CodeReviewComments` (CRC), `wiki/TestComments`, `blog/package-names`, and `doc/effective_go`. Effective Go says it "is not actively updated" and does not cover generics, modules, or newer libraries. Use it for core idioms only. These rules agree with what the standard library does, unless a note says otherwise.

## Packages and names

- Package names are short, lower case, and carry no underscores or mixedCaps. The name is the last element of the import path.
- Do not name a package `util`, `common`, `misc`, `api`, `types`, or `interfaces`. Such packages "accumulate dependencies" and tell the reader nothing. Split by content: `util.NewStringSet` becomes `stringset.New`.
- Do not repeat the package name in an exported name. Use `bufio.Reader`, not `BufReader`. A package with one main type names its constructor `New` (`list.New`). With several types, name the type (`NewTicker`, `ParseDuration`).
- Do not take a good variable name for a package. The package is `bufio`, not `buf`.
- If no short name fits the contents, the package boundary is probably wrong.
- Keep the exported surface small. "If in doubt, leave it out!" Every exported name is a promise.
- Getters have no `Get` prefix: `Owner()` and `SetOwner()`.
- A one-method interface takes the method name plus `-er` (`Reader`). Keep the canonical names `Read`, `Write`, `Close`, `Flush`, and `String`.
- Initialisms keep one case: `ServeHTTP`, `appID`.
- Constants use MixedCaps: `maxLength`, not `MAX_LENGTH`.
- A name that lives far from its declaration needs more detail. Short names (`i`, `c`) fit small scopes.

## Imports

- Group imports with blank lines, standard library first. Run `gofmt` or `goimports`.
- Rename an import only to avoid a collision. Rename the most local one.
- Use a blank import (`_`) only in `main` packages and in tests.
- Use a dot import (`.`) only in an external test that has an import cycle without it.

## Receivers and values

- Use a short, consistent receiver name from the type (`c` for `Client`). Never `this`, `self`, or `me`.
- If unsure, use a pointer receiver. A pointer receiver is required when the method changes the receiver or the struct holds a `sync.Mutex`. Do not mix receiver kinds on one type. Small immutable types such as `time.Time` use value receivers.
- Do not copy a value of type `T` if its methods use `*T`. Take care with structs from other packages such as `bytes.Buffer`.
- Do not pass `*string` or `*io.Reader` to save bytes. This does not apply to large structs.
- Name results only when the names document meaning (`(lat, long float64, err error)`) or when a deferred closure must change them. Naked returns are fine only in short functions.
- Prefer `var t []string` over `t := []string{}`. Do not make an API depend on nil versus empty. JSON output that needs `[]` is the exception.
- Use labeled fields in composite literals (`field: value`).
- Use slices, not arrays, unless the size is part of the type.

## Control flow

- Handle the error first and return. Keep the normal path at minimum indentation. Do not write `else` after a `return`. Put `x, err := f()` on its own line, not in the `if` header, when `x` is used later.
- Never discard an error with `_`. A panic is for a truly exceptional case.
- Return `(value, ok)` or `(value, err)`, not an in-band sentinel such as `""` or `-1`. The extra value comes last.
- Put `defer f.Close()` directly after the successful open.
- A function that does not need to be async is synchronous. "Callers can add concurrency easily, but cannot easily remove it."

## Interfaces

- An interface belongs in the package that uses it. "Do not define interfaces before they are used."
- Do not define an interface on the implementer side "for mocking". Return a concrete type. The consumer defines the small interface it needs and fakes it in its own `_test.go`.
- A compile-time check is idiomatic: `var _ json.Marshaler = (*RawMessage)(nil)`.
- The phrase "accept interfaces, return structs" is shorthand. The go.dev rule is the consumer-side rule above, plus "return concrete types". Constructors may return an interface when the concrete type varies (`hash.Hash32`, `cipher.Stream`).

## Randomness

Never use `math/rand` or `math/rand/v2` for keys or tokens. Use `crypto/rand`. `crypto/rand.Text` (Go 1.24) returns random text.

## Comments

- Every exported name has a doc comment. So does every non-trivial unexported type or function.
- A comment is a full sentence that starts with the name of the thing and ends with a period. `package main` comments start with the command name, capitalized (`Gofmt formats Go programs.`).
