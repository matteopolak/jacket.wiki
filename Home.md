# Jacket

Jacket is a toolchain for the Jai language: the compiler `jaic`, the build tool `jacket`, the language server `jailsp`, the formatter `jaifmt`, the linter `jailint`, and a standard library written in Jai. The API reference is at https://jacket.matteopolak.com.

## [Learn](Learn)

Most chapters are made of small programs you can edit and run on the page. The ones that need a real machine (files, threads, a native linker) show what they printed when the docs were built. A warning marked Speculative sits under the heading of a feature that few public projects use, so what the page says rests on little code and may change. The [reference pages](https://github.com/matteopolak/jacket/blob/main/docs/README.md) list everything; the book links to them instead of repeating them.

## [Specification](Specification)

The rules of the language, one page per topic. Each rule ends with numbered references to the public video, post or code it comes from; the list at the end of a page names each.

## [Tools](Tools)

`jacket` is the one command for the toolchain: it fronts the compiler (`jaic`), the linter (`jailint`), the formatter (`jaifmt`) and the language server (`jailsp`), and adds projects, tests, benchmarks and documentation. Each page lists a command's flags from its own `--help`.

## [Standard library](Standard-library)

API documentation for the Jai standard library that ships with Jacket. The full reference is on the [docs site](https://jacket.matteopolak.com).

## Reports

- [Benchmarks](Benchmarks)
- [Scheduled checks](Scheduled-checks)
