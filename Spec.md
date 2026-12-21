The rules of the language, one page per topic. Each rule ends with numbered references that open the public video, post or code it comes from.

## Indexes

- [Keyword index](Spec-Keyword-index): Every keyword of the language and the section that defines it.
- [Directive index](Spec-Directive-index): Every compiler directive, written with a `#`, and the section that defines it.
- [Operator index](Spec-Operator-index): Every operator and the section that defines it.
- [Symbol index](Spec-Symbol-index): Punctuation and other symbols that are not operators, and the section that defines each.

## Basic concepts

- [Lexical structure](Spec-Lexical-structure): Tokens, literals, comments, identifiers, keywords and statement terminators.
- [Variable declarations](Spec-Variable-declarations): Variable declarations, compound declarations, order and globals.
- [Constants](Spec-Constants): Constant declarations, compile-time constants and `is_constant`.
- [Initialization](Spec-Initialization): Default initialization, initializers, `---` and zero values.
- [Scopes and identifiers](Spec-Scopes-and-identifiers): Scopes, file and global scope, identifier lookup, shadowing and export.
- [Scope export and visibility](Spec-Scope-export-and-visibility): Exporting declarations from a scope and what is visible where.
- [using](Spec-using): The `using` keyword on declarations, parameters, struct members and imports.
- [Errors and diagnostics](Spec-Errors-and-diagnostics): What the compiler reports as an error, how programs report errors, and the error-return idiom.

## Types

- [Types](Spec-Types): Built-in and user-defined types: integers, floats, bool, `any`, optional, aliases and `size_of`.
- [Pointers](Spec-Pointers): Pointers, dereferencing, relative pointers and null.
- [Arrays and slices](Spec-Arrays-and-slices): Fixed, resizable and dynamic arrays, slices, bucket arrays and bounds checking.
- [Strings](Spec-Strings): The `string` type: data, comparison and conversion.
- [Enums](Spec-Enums): Enum declarations, values, flags and `is_set`.
- [Unions and tagged unions](Spec-Unions-and-tagged-unions): Union and tagged-union declarations and use.
- [Casts and conversions](Spec-Casts-and-conversions): Explicit casts, `xx`, implicit conversions and numeric conversions.
- [Type inference](Spec-Type-inference): How the compiler infers the type of a declaration or expression.
- [Type information and reflection](Spec-Type-information-and-reflection): `Type_Info`, `type_of`, runtime type information and reflection.

## Structs

- [Structs](Spec-Structs): Struct declarations, members, nesting, pointers to structs and comparison.
- [Struct members and access](Spec-Struct-members-and-access): Members, fields, member access and dereferencing struct pointers.
- [Struct literals and initialization](Spec-Struct-literals-and-initialization): Struct and array literals, initializers and default values.
- [Struct layout and data layout](Spec-Struct-layout-and-data-layout): Alignment, padding, packing, size, placement, SOA and bitfields.
- [Constructors and destructors](Spec-Constructors-and-destructors): Struct constructors and destructors and when they run.

## Expressions and operators

- [Operators and expressions](Spec-Operators-and-expressions): Operators, precedence and the conditional expression `ifx`.
- [Comparison and assignment](Spec-Comparison-and-assignment): Comparison, equality and assignment operators.
- [Bitwise operators and shifts](Spec-Bitwise-operators-and-shifts): Bitwise operators, shifts and swizzling.
- [Operator overloading](Spec-Operator-overloading): Defining operators for your own types.
- [or_else and or_return](Spec-or_else-and-or_return): The `or_else` and `or_return` macros for handling failure values.

## Statements and control flow

- [Control flow](Spec-Control-flow): `if`, `ifx`, `switch`, `while`, `goto`, `break`, `continue` and `assert`.
- [for loops and for_expansion](Spec-for-loops-and-for_expansion): The `for` statement over ranges, arrays and custom iterators, and the `for_expansion` macros that define how a type is iterated.
- [for_expansion and iterator macros](Spec-for_expansion-and-iterator-macros): `for_expansion` macros, iterator names and loop controls.
- [defer](Spec-defer): The `defer` statement and when deferred code runs.

## Procedures

- [Procedures](Spec-Procedures): Procedure declarations, types, calls, inlining and notes.
- [Procedure declarations and bodies](Spec-Procedure-declarations-and-bodies): Declaring procedures: headers, bodies, signatures and notes.
- [Procedure calls](Spec-Procedure-calls): Calling procedures: call syntax, resolution and evaluation.
- [Procedure types and values](Spec-Procedure-types-and-values): Procedure types, pointers and values.
- [Parameters and arguments](Spec-Parameters-and-arguments): Parameters, default and named arguments, varargs and how arguments are passed.
- [Default, named and optional arguments](Spec-Default-named-and-optional-arguments): Default values, named arguments and optional arguments.
- [Variadic arguments](Spec-Variadic-arguments): Variadic parameters, spreading arrays into arguments and `..`.
- [Return values](Spec-Return-values): Return values, multiple returns, named returns and `#must`.
- [Lambdas and nested procedures](Spec-Lambdas-and-nested-procedures): Anonymous procedures, quick lambdas, nested and local procedures and captures.
- [Inlining](Spec-Inlining): `inline` procedures and calls.
- [Procedure overloading](Spec-Procedure-overloading): Overloaded procedures, overload sets and how a call picks one.
- [The program entry point](Spec-The-program-entry-point): `main` and how the compiler picks the entry point.

## Context and memory

- [The context](Spec-The-context): The implicit `context`, `push_context` and `#add_context`.
- [Allocators and temporary storage](Spec-Allocators-and-temporary-storage): Allocators, `new`, `alloc`, heap and temporary storage.

## Polymorphism

- [Polymorphic procedures](Spec-Polymorphic-procedures): Polymorphic procedures: `$` parameters, polymorphic types and values, return types.
- [Polymorphic types and variables](Spec-Polymorphic-types-and-variables): Polymorphic type parameters, `$` variables, autopoly and size polymorphism.
- [Polymorphic parameters](Spec-Polymorphic-parameters): `$` parameters, polymorphic arguments and return types of polymorphic procedures.
- [Polymorphic functions](Spec-Polymorphic-functions): Declaring and calling polymorphic functions and routines.
- [Polymorphic structs](Spec-Polymorphic-structs): Structs with `$` parameters and how they are instantiated.
- [How polymorphic calls are matched](Spec-How-polymorphic-calls-are-matched): How a polymorphic call is matched, instantiated, shared and reused.
- [#modify](Spec-modify): The `#modify` directive on procedures and structs.
- [Baking arguments](Spec-Baking-arguments): `#bake_arguments`, `#bake_constants` and baked constants.

## Macros and code

- [Macros](Spec-Macros): Macros and `#expand`: declarations, parameters, arguments and return.
- [Macro declarations, parameters and calls](Spec-Macro-declarations-parameters-and-calls): Declaring a macro, its parameters and arguments, calls and return.
- [Macro expansion and scope](Spec-Macro-expansion-and-scope): How a macro call is expanded, where its names resolve and what it can see or export.
- [Scope values and #scope_* directives](Spec-Scope-values-and-scope_-directives): The `Scope` type, `#scope_caller`, `#scope_bind`, `#scope_make`, `#insert,scope` and member lookup on a scope value.
- [Backticks](Spec-Backticks): The backtick in macros, which names or acts in the caller's scope.
- [Code values and #code](Spec-Code-values-and-code): `#code` values, code parameters, `code_of` and inserting code into a macro.
- [Syntax trees and code nodes](Spec-Syntax-trees-and-code-nodes): The `Code_*` node types, getting nodes and modifying syntax trees.

## Compile-time execution and metaprogramming

- [Compile-time execution](Spec-Compile-time-execution): Running code at compile time: what can run, what it can touch and what it returns.
- [Compile-time procedures](Spec-Compile-time-procedures): Procedures that run at compile time and compiler-provided procedures.
- [Directives and notes](Spec-Directives-and-notes): Other `#` directives and `@` notes.
- [#run](Spec-run): The `#run` directive and `#run_and_insert`.
- [#insert and body text](Spec-insert-and-body-text): `#insert`, `#body_text` and here strings.
- [Static if](Spec-Static-if): Compile-time `#if`.
- [The metaprogram](Spec-The-metaprogram): Metaprograms, plugins, the `Compiler` module interface and test runners.
- [Compilation model and the default metaprogram](Spec-Compilation-model-and-the-default-metaprogram): Compilation order, units, phases and the default metaprogram.
- [The Compiler module interface](Spec-The-Compiler-module-interface): Procedures and types of the `Compiler` module available to a metaprogram.
- [Plugins and test runners](Spec-Plugins-and-test-runners): Metaprogram plugins and test runners.
- [The compiler message loop](Spec-The-compiler-message-loop): `compiler_wait_for_message`, message kinds and intercepting a build.
- [Workspaces](Spec-Workspaces): Creating, configuring and compiling workspaces.

## Modules and building

- [Imports, loads and file scopes](Spec-Imports-loads-and-file-scopes): `#import`, `#load`, module lookup and the file, module and export scopes.
- [The build system](Spec-The-build-system): Build options, targets, cross-compilation, linking, output files and compiler command-line options.
- [Targets and platforms](Spec-Targets-and-platforms): Targets, cross-compilation and platform selection.
- [Linking and libraries](Spec-Linking-and-libraries): Linking, static and dynamic libraries and the C runtime.

## Foreign code and low-level

- [Foreign procedures and C calls](Spec-Foreign-procedures-and-C-calls): `#foreign` procedures, `#c_call` and calling conventions.
- [Intrinsics, atomics and assembly](Spec-Intrinsics-atomics-and-assembly): Compiler intrinsics, atomic operations, SIMD and inline `#asm`.

---

Generated from [`docs/language/`](https://github.com/matteopolak/jacket/tree/main/docs/language) and `tools/spec/index.toml`.
