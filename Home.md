# Jacket

Jacket is a toolchain for the Jai language. `jaic` is the compiler (lexer, parser, type checker, interpreter, LLVM backend for native code and WebAssembly, metaprogramming API). `jailsp`, `jaifmt` and `jailint` share its front end, and `jacket` runs them all from one `jacket.toml`. The standard library in `stdlib/` is written in Jai. The API reference is at https://jacket.matteopolak.com.

## [Learn](Learn)

Most chapters are made of small programs you can edit and run on the page. The ones that need a real machine (files, threads, a native linker) show what they printed when the docs were built. A warning marked Speculative sits under the heading of a feature that few public projects use, so what the page says rests on little code and may change. The [reference pages](https://github.com/matteopolak/jacket/blob/main/docs/README.md) list everything; the book links to them instead of repeating them.

## [Language reference](Language-reference)

What the Jai language and its compiler do, one page per topic. Every paragraph ends with the public sources it comes from.

## [Tools](Tools)

`jacket` is the one command for the toolchain: it fronts the compiler (`jaic`), the linter (`jailint`), the formatter (`jaifmt`) and the language server (`jailsp`), and adds projects, tests, benchmarks and documentation. Each page lists a command's flags from its own `--help`.

## [Standard library](Standard-library)

API documentation for the Jai standard library that ships with Jacket. The full reference is on the [docs site](https://jacket.matteopolak.com).

## Reports

- [Benchmarks](Benchmarks)
- [Scheduled checks](Scheduled-checks)
