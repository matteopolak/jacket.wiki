# Learn Jai with Jacket

> Run the programs on [the docs site](https://jacket.matteopolak.com/learn).

Most chapters are made of small programs you can edit and run on the page. The ones that need a real machine (files, threads, a native linker) show what they printed when the docs were built. A warning marked Speculative sits under the heading of a feature that few public projects use, so what the page says rests on little code and may change. The [reference pages](https://github.com/matteopolak/jacket/blob/main/docs/README.md) list everything; the book links to them instead of repeating them.

## Getting started

1. [Installation and a first program](Learn-Installation-and-a-first-program): install Jacket, make a project with `jacket new`, build it and run it.

## The language

2. [Basics](Learn-Basics): declarations, constants, numbers and casts, loops and printing, in a first calculator that adds and subtracts.
3. [Procedures and multiple results](Learn-Procedures-and-multiple-results): a parser for precedence and parentheses that returns several results; named and default arguments, `..` arguments, overloads, procedures as values.
4. [Switches, loops and `defer`](Learn-Switches-loops-and-defer): operators as an enum, `if ==` as a switch, `#complete` catching a missed operator, `remove`, and `defer`.
5. [Structs, enums and unions](Learn-Structs-enums-and-unions): tokens and a tree of nodes with `using` and `#as`, unions, flags and distinct types.
6. [Arrays and strings](Learn-Arrays-and-strings): tokens in a resizable array, text as views into the source, error messages built with a `String_Builder`, and a history of results.
7. [The context and allocators](Learn-The-context-and-allocators): the calculator's leak, the implicit context, `#add_context`, allocators and temporary storage.
8. [Polymorphism](Learn-Polymorphism): one lookup for every table, `$T` parameters, polymorphic structs, `#modify`, `$T/Base`, `$$` and `#bake_arguments`.
9. [Files and modules](Learn-Files-and-modules): the calculator as a module, `#load`, `#import`, scopes and module parameters.

## Compile-time code

10. [Running code while compiling](Learn-Running-code-while-compiling): checking the calculator's answers with `#run` and `#assert`, `#if`, and a table written by `#insert`.
11. [Macros and custom iteration](Learn-Macros-and-custom-iteration): error checks as macros, the caller's scope, `Code` and `#code`, and `for_expansion` over a node's operands.
12. [Type info and generated code](Learn-Type-info-and-generated-code): `Type` values, `type_info`, notes, `Any`, and a tree printer generated from the node types.
13. [Metaprograms](Learn-Metaprograms): workspaces, compiler messages, a function table built from `@builtin` notes, a check over the calculator's code, and plugins.
14. [Build programs](Learn-Build-programs): a `build.jai` that reads its own arguments, adds constants to the program, applies the build profile and handles the compiler's messages with hooks.

## Working with Jacket

15. [Projects](Learn-Projects): `jacket.toml`, a library and a program that imports it, `jacket fmt`, `jacket lint` and the editor.
16. [Dependencies](Learn-Dependencies): `jacket dep`, versions, the wait before taking a new release, and publishing a library.
17. [Testing](Learn-Testing): `@test` procedures, leak checks, golden files, snapshots and doc tests.
18. [Benchmarking](Learn-Benchmarking): `@bench` procedures, comparing runs and baselines.
19. [Documenting a library](Learn-Documenting-a-library): doc comments, examples that run, and a docs site.
20. [Memory safety and the linter](Learn-Memory-safety-and-the-linter): what `jacket lint` finds about freed, reset and moved memory.
21. [Build profiles and the output folder](Learn-Build-profiles): `--release`, `[profile.*]`, `target/out` and `jacket clean`.
22. [Build recipes](Learn-Build-recipes): one short `build.jai` for each common job, from a macOS app bundle to running the tests before a build.

## Other machines

23. [Other targets](Learn-Other-targets): WebAssembly, 32-bit Linux, boards with no operating system, and the toolchains cross builds use.

---

Generated from [`docs/book/README.md`](https://github.com/matteopolak/jacket/blob/main/docs/book/README.md).
