The rules of the language, one page per topic. Each rule ends with numbered references to the public video, post or code it comes from; the list at the end of a page names each.

## Indexes

- [Keyword index](Specification-Keyword-index): Every keyword of the language and the section that defines it.
- [Directive index](Specification-Directive-index): Every compiler directive, written with a `#`, and the section that defines it.
- [Operator index](Specification-Operator-index): Every operator and the section that defines it.
- [Symbol index](Specification-Symbol-index): Punctuation and other symbols that are not operators, and the section that defines each.

## Basic concepts

- [Lexical structure](Specification-Lexical-structure): Tokens, literals, comments, identifiers, keywords and statement terminators.
- [Variable declarations](Specification-Variable-declarations): Variable declarations, compound declarations, order and globals.
- [Constants](Specification-Constants): Constant declarations, compile-time constants and `is_constant`.
- [Initialization](Specification-Initialization): Default initialization, initializers, `---` and zero values.
- [Scopes and identifiers](Specification-Scopes-and-identifiers): Scopes, file and global scope, identifier lookup, shadowing and export.
- [Scope export and visibility](Specification-Scope-export-and-visibility): Exporting declarations from a scope and what is visible where.
- [using](Specification-using): The `using` keyword on declarations, parameters, struct members and imports.
- [Errors and diagnostics](Specification-Errors-and-diagnostics): What the compiler reports as an error, how programs report errors, and the error-return idiom.

## Types

- [Types](Specification-Types): Built-in and user-defined types: integers, floats, bool, `any`, optional, aliases and `size_of`.
- [Pointers](Specification-Pointers): Pointers, dereferencing, relative pointers and null.
- [Arrays and slices](Specification-Arrays-and-slices): Fixed, resizable and dynamic arrays, slices, bucket arrays and bounds checking.
- [Strings](Specification-Strings): The `string` type: data, comparison and conversion.
- [Enums](Specification-Enums): Enum declarations, values, flags and `is_set`.
- [Unions and tagged unions](Specification-Unions-and-tagged-unions): Union and tagged-union declarations and use.
- [Casts and conversions](Specification-Casts-and-conversions): Explicit casts, `xx`, implicit conversions and numeric conversions.
- [Type inference](Specification-Type-inference): How the compiler infers the type of a declaration or expression.
- [Type information and reflection](Specification-Type-information-and-reflection): `Type_Info`, `type_of`, runtime type information and reflection.

## Structs

- [Structs](Specification-Structs): Struct declarations, members, nesting, pointers to structs and comparison.
- [Struct members and access](Specification-Struct-members-and-access): Members, fields, member access and dereferencing struct pointers.
- [Struct literals and initialization](Specification-Struct-literals-and-initialization): Struct and array literals, initializers and default values.
- [Struct layout and data layout](Specification-Struct-layout-and-data-layout): Alignment, padding, packing, size, placement, SOA and bitfields.
- [Constructors and destructors](Specification-Constructors-and-destructors): Struct constructors and destructors and when they run.

## Expressions and operators

- [Operators and expressions](Specification-Operators-and-expressions): Operators, precedence and the conditional expression `ifx`.
- [Operator precedence](Specification-Operator-precedence): Which binary operator takes its operands before which, for each pair that public code shows.
- [Comparison and assignment](Specification-Comparison-and-assignment): Comparison, equality and assignment operators.
- [Bitwise operators and shifts](Specification-Bitwise-operators-and-shifts): Bitwise operators, shifts and swizzling.
- [Operator overloading](Specification-Operator-overloading): Defining operators for your own types.
- [or_else and or_return](Specification-or_else-and-or_return): The `or_else` and `or_return` macros for handling failure values.

## Statements and control flow

- [Control flow](Specification-Control-flow): `if`, `ifx`, `switch`, `while`, `goto`, `break`, `continue` and `assert`.
- [for loops and for_expansion](Specification-for-loops-and-for_expansion): The `for` statement over ranges, arrays and custom iterators, and the `for_expansion` macros that define how a type is iterated.
- [for_expansion and iterator macros](Specification-for_expansion-and-iterator-macros): `for_expansion` macros, iterator names and loop controls.
- [defer](Specification-defer): The `defer` statement and when deferred code runs.

## Procedures

- [Procedures](Specification-Procedures): Procedure declarations, types, calls, inlining and notes.
- [Procedure declarations and bodies](Specification-Procedure-declarations-and-bodies): Declaring procedures: headers, bodies, signatures and notes.
- [Procedure calls](Specification-Procedure-calls): Calling procedures: call syntax, resolution and evaluation.
- [Procedure types and values](Specification-Procedure-types-and-values): Procedure types, pointers and values.
- [Parameters and arguments](Specification-Parameters-and-arguments): Parameters, default and named arguments, varargs and how arguments are passed.
- [Default, named and optional arguments](Specification-Default-named-and-optional-arguments): Default values, named arguments and optional arguments.
- [Variadic arguments](Specification-Variadic-arguments): Variadic parameters, spreading arrays into arguments and `..`.
- [Return values](Specification-Return-values): Return values, multiple returns, named returns and `#must`.
- [Lambdas and nested procedures](Specification-Lambdas-and-nested-procedures): Anonymous procedures, quick lambdas, nested and local procedures and captures.
- [Inlining](Specification-Inlining): `inline` procedures and calls.
- [Procedure overloading](Specification-Procedure-overloading): Overloaded procedures, overload sets and how a call picks one.
- [The program entry point](Specification-The-program-entry-point): `main` and how the compiler picks the entry point.

## Context and memory

- [The context](Specification-The-context): The implicit `context`, `push_context` and `#add_context`.
- [Allocators and temporary storage](Specification-Allocators-and-temporary-storage): Allocators, `new`, `alloc`, heap and temporary storage.

## Polymorphism

- [Polymorphic procedures](Specification-Polymorphic-procedures): Polymorphic procedures: `$` parameters, polymorphic types and values, return types.
- [Polymorphic types and variables](Specification-Polymorphic-types-and-variables): Polymorphic type parameters, `$` variables, autopoly and size polymorphism.
- [Polymorphic parameters](Specification-Polymorphic-parameters): `$` parameters, polymorphic arguments and return types of polymorphic procedures.
- [Polymorphic functions](Specification-Polymorphic-functions): Declaring and calling polymorphic functions and routines.
- [Polymorphic structs](Specification-Polymorphic-structs): Structs with `$` parameters and how they are instantiated.
- [How polymorphic calls are matched](Specification-How-polymorphic-calls-are-matched): How a polymorphic call is matched, instantiated, shared and reused.
- [#modify](Specification-modify): The `#modify` directive on procedures and structs.
- [Baking arguments](Specification-Baking-arguments): `#bake_arguments`, `#bake_constants` and baked constants.

## Macros and code

- [Macros](Specification-Macros): Macros and `#expand`: declarations, parameters, arguments and return.
- [Macro declarations, parameters and calls](Specification-Macro-declarations-parameters-and-calls): Declaring a macro, its parameters and arguments, calls and return.
- [Macro expansion and scope](Specification-Macro-expansion-and-scope): How a macro call is expanded, where its names resolve and what it can see or export.
- [Scope values and #scope_* directives](Specification-Scope-values-and-scope_-directives): The `Scope` type, `#scope_caller`, `#scope_bind`, `#scope_make`, `#insert,scope` and member lookup on a scope value.
- [Backticks](Specification-Backticks): The backtick in macros, which names or acts in the caller's scope.
- [Code values and #code](Specification-Code-values-and-code): `#code` values, code parameters, `code_of` and inserting code into a macro.
- [Syntax trees and code nodes](Specification-Syntax-trees-and-code-nodes): The `Code_*` node types, getting nodes and modifying syntax trees.

## Compile-time execution and metaprogramming

- [Compile-time execution](Specification-Compile-time-execution): Running code at compile time: what can run, what it can touch and what it returns.
- [Compile-time procedures](Specification-Compile-time-procedures): Procedures that run at compile time and compiler-provided procedures.
- [Directives and notes](Specification-Directives-and-notes): Other `#` directives and `@` notes.
- [#run](Specification-run): The `#run` directive and `#run_and_insert`.
- [#insert and body text](Specification-insert-and-body-text): `#insert`, `#body_text` and here strings.
- [Static if](Specification-Static-if): Compile-time `#if`.
- [The metaprogram](Specification-The-metaprogram): Metaprograms, plugins, the `Compiler` module interface and test runners.
- [Compilation model and the default metaprogram](Specification-Compilation-model-and-the-default-metaprogram): Compilation order, units, phases and the default metaprogram.
- [The Compiler module interface](Specification-The-Compiler-module-interface): Procedures and types of the `Compiler` module available to a metaprogram.
- [Plugins and test runners](Specification-Plugins-and-test-runners): Metaprogram plugins and test runners.
- [The compiler message loop](Specification-The-compiler-message-loop): `compiler_wait_for_message`, message kinds and intercepting a build.
- [Workspaces](Specification-Workspaces): Creating, configuring and compiling workspaces.

## Modules and building

- [Imports, loads and file scopes](Specification-Imports-loads-and-file-scopes): `#import`, `#load`, module lookup and the file, module and export scopes.
- [The build system](Specification-The-build-system): Build options, targets, cross-compilation, linking, output files and compiler command-line options.
- [Targets and platforms](Specification-Targets-and-platforms): Targets, cross-compilation and platform selection.
- [Linking and libraries](Specification-Linking-and-libraries): Linking, static and dynamic libraries and the C runtime.

## Foreign code and low-level

- [Foreign procedures and C calls](Specification-Foreign-procedures-and-C-calls): `#foreign` procedures, `#c_call` and calling conventions.
- [Intrinsics, atomics and assembly](Specification-Intrinsics-atomics-and-assembly): Compiler intrinsics, atomic operations, SIMD and inline `#asm`.

---

Generated from [`docs/spec/`](https://github.com/matteopolak/jacket/tree/main/docs/spec) and `tools/spec/index.toml`.
