> Edit and run the programs of this chapter on [the docs site](https://jacket.matteopolak.com/learn/projects).

So far programs have been single files and a `modules` folder, each run by its path. Real code also has a name, tests and settings, and the tools need to agree on all of them. `jacket.toml` holds that in one place: `jacket build`, `jacket lint`, `jacket fmt`, `jacket test` and the editor all read it.

The examples here use `slugs`, a library small enough that each tool's output fits on the page. It turns a title such as "Hello, World!" into a URL slug, `hello-world`.

## A library project

`jacket new` made a program in [Getting started](Learn-Installation-and-a-first-program). With `--lib` it makes a library instead, a module other code imports:

```console
$ jacket new slugs --lib
> slugs  new library
  created    jacket.toml
  created    module.jai
  next       cd slugs && jacket check
+ created slugs
```

The `jacket.toml` it writes looks like this, apart from a `[toolchain]` table recording the Jacket version that made it:

```toml
[project]
entry = ["module.jai"]

[package]
name = "slugs"
version = "0.1.0"
```

`[project] entry` lists the files the tools start from. `[package]` gives the library its name for other projects that depend on it, covered in [Dependencies](Learn-Dependencies). A project without an `entry` uses the first of `build.jai`, `first.jai`, `main.jai`, `src/main.jai` and `module.jai` that exists.

Replace the generated `module.jai` with the library's one procedure:

```jai
// slugs/module.jai
#import "Basic";

// Turns a title into a URL slug: lowercase words joined by `-`.
//
// ```jai
// assert(slugify("Hello, World!") == "hello-world");
// ```
//
// - title: the text to convert.
slugify :: (title: string) -> string {
    builder: String_Builder;
    pending_dash := false;

    for title {
        c := it;
        if c >= #char "A" && c <= #char "Z" c += 32;

        if (c >= #char "a" && c <= #char "z") || (c >= #char "0" && c <= #char "9") {
            if pending_dash && builder_string_length(*builder) > 0 append(*builder, "-");
            pending_dash = false;
            append(*builder, string.{ 1, *c });
        } else {
            pending_dash = true;
        }
    }

    return builder_to_string(*builder);
}
```

The comment above `slugify` is its documentation, and the example inside it is a test. A library has no `main`, so `jacket check` type-checks it without building a program. It prints nothing when the code is fine.

```console
$ jacket check
> slugs  aarch64-apple-darwin . jaic 0.47.0
  toolchain          custom stdlib, development build
  front end            419 ms   99%
  compile-time code    3.0 ms    1%
+ checked in 0.42 s
```

## Where imports are found

`#import "slugs"` finds the library the way [Files and modules](Learn-Files-and-modules) describes: in a `modules` folder next to the importing file, then in the import path, then in the standard library. `[project] import-path` adds folders to the import path for every tool at once:

```toml
[project]
entry = ["main.jai"]
import-path = ["vendor", "../shared"]
```

Paths are relative to the `jacket.toml`. Libraries fetched from git are found without listing them here, as [Dependencies](Learn-Dependencies) shows.

## Formatting

`jacket fmt` rewrites files into one layout, so a review never argues about spacing. `--check` reports what it would change and exits with an error, which is the form to run in CI. Here a careless edit wrote `c+=32` without spaces:

```console
$ jacket fmt --check .
./module.jai:17
help: run again without --check to format them; each rule is described at https://jacket.matteopolak.com/format-rules
```

`jacket fmt .` fixes it. [jaifmt](Tools-jaifmt) has the settings.

## Linting

`jacket lint` reads the project for mistakes the compiler allows. The same edit left a variable behind:

```console
$ jacket lint
warning[unused_variable]: unused variable `count`
  --> module.jai:13:5
   |
13 |     count := 0;
   |     ^^^^^
   |
help: remove it
   |
13 -     count := 0;
   |
   = note: `unused_variable` is `warn` by default
   = note: see https://jacket.matteopolak.com/lint-rules/unused_variable

+ linted 1 file (1 program checked)  1 warning
```

The `help:` lines are a fix, and `jacket lint --fix` applies it. Each rule has a level, `allow`, `warn` or `deny`, and the `[lint]` table changes them for the project:

```toml
[lint.rules]
unused_variable = "deny"
```

A `deny` finding fails `jacket lint`, which makes it a gate in CI. The [lint rules](Tools-Lint-rules) page lists every rule. Some of them find memory bugs, which [Memory safety and the linter](Learn-Memory-safety-and-the-linter) covers.

## In the editor

The language server, `jacket lsp`, gives an editor completion, go to definition, hover documentation, the compiler's errors and the linter's findings as you type, all from the same `jacket.toml`. Install the [VS Code extension](Tools-VS-Code) the [Neovim plugin](Tools-Neovim) or the [Emacs package](Tools-Emacs); each starts it for you. The editor also checks `jacket.toml` itself, with hovers for every key ([`jacket.toml` in the editor](Tools-jacket.toml-in-the-editor)).

Every command `jacket` has, and every key of `jacket.toml`, is in the [jacket reference](Tools-jacket).

---

Generated from [`docs/book/projects.md`](https://github.com/matteopolak/jacket/blob/main/docs/book/projects.md).
