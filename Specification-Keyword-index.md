[Specification](Specification) › Keyword index

Every keyword of the language and the section that defines it.

| Keyword | Summary | Defined in |
| --- | --- | --- |
| [`assert`](Specification-Control-flow#assert) | `assert` is declared by the `Basic` module as a macro (`#expand`), so it can take an optional message and format arguments, and it records the caller's location. | [Control flow: assert](Specification-Control-flow#assert) |
| [`break`](Specification-Control-flow#break-and-continue) | A `break` is valid only within a loop. | [Control flow: break and continue](Specification-Control-flow#break-and-continue) |
| [`case`](Specification-Control-flow#switch) | A `case` clause consists of the keyword `case` and a value. | [Control flow: switch](Specification-Control-flow#switch) |
| [`cast`](Specification-Casts-and-conversions#cast-syntax) | An expression is cast with the form `cast(DestinationType, expression)`. | [Casts and conversions: Cast syntax](Specification-Casts-and-conversions#cast-syntax) |
| [`code_of`](Specification-Code-values-and-code#compile-time-access) | After parsing and typechecking, the compiler makes code visible to the user, who may inspect or alter it during compilation. | [Code values and #code: Compile-time access](Specification-Code-values-and-code#compile-time-access) |
| [`context`](Specification-The-context#the-context-keyword) | `context` is a keyword that denotes the global data record and cannot be used as an ordinary identifier. | [The context: The context keyword](Specification-The-context#the-context-keyword) |
| [`continue`](Specification-Control-flow#break-and-continue) | A `break` is valid only within a loop. | [Control flow: break and continue](Specification-Control-flow#break-and-continue) |
| [`defer`](Specification-defer#syntax) | The `defer` keyword is followed by one statement, which does not run where it is written. | [defer: Syntax](Specification-defer#syntax) |
| [`delete`](Specification-Constructors-and-destructors#delete) | `delete` is polymorphic and can run on any type. | [Constructors and destructors: delete](Specification-Constructors-and-destructors#delete) |
| [`else`](Specification-Control-flow#if-statements) | An `if` condition does not need parentheses. | [Control flow: if statements](Specification-Control-flow#if-statements) |
| [`enum`](Specification-Enums#form-and-members) | An enum takes the form of a name, `::`, the keyword `enum`, and a braced list of members. | [Enums: Form and members](Specification-Enums#form-and-members) |
| [`enum_flags`](Specification-Enums#flag-declaration) | An enum declared with `enum_flags` is a flags enum, and its members can be joined with the bitwise OR operator. | [Enums: Flag declaration](Specification-Enums#flag-declaration) |
| [`false`](Specification-Types#booleans) | The compiler rejects `signed` combined with type `bool`. | [Types: Booleans](Specification-Types#booleans) |
| [`for`](Specification-for-loops-and-for_expansion#loop-form) | A `for` loop header may be written without parentheses. | [for loops and for_expansion: Loop form](Specification-for-loops-and-for_expansion#loop-form) |
| [`goto`](Specification-Control-flow#goto) | The language has no `goto` statement. | [Control flow: goto](Specification-Control-flow#goto) |
| [`if`](Specification-Control-flow#if-statements) | An `if` condition does not need parentheses. | [Control flow: if statements](Specification-Control-flow#if-statements) |
| [`ifx`](Specification-Control-flow#ifx) | `ifx` is the expression form of a conditional, and it works like a ternary operator. | [Control flow: ifx](Specification-Control-flow#ifx) |
| [`initializer_of`](Specification-Initialization#initializers) | `initializer_of` is a compiler query kind, and the compiler creates each such query on the fly instead of finding it declared in a source file. | [Initialization: Initializers](Specification-Initialization#initializers) |
| [`inline`](Specification-Inlining#declaring-inline-procedures) | A procedure is declared inline by writing `inline` after `::` in its declaration, so the keyword sits between the procedure name and its parameter list. | [Inlining: Declaring inline procedures](Specification-Inlining#declaring-inline-procedures) |
| [`is_constant`](Specification-Constants#is_constant) | The built-in `is_constant(expression)` yields true when an expression is a compile-time constant and false for a value that is not one. | [Constants: is_constant](Specification-Constants#is_constant) |
| [`it`](Specification-for-loops-and-for_expansion#names-and-direction) | The name `it` denotes the current iterator object within a loop. | [for loops and for_expansion: Names and direction](Specification-for-loops-and-for_expansion#names-and-direction) |
| [`it_index`](Specification-for_expansion-and-iterator-macros#named-iteration-variables) | A for expansion renames declarations named `it` or `it_index` so that they correspond to the loop variables. | [for_expansion and iterator macros: Named iteration variables](Specification-for_expansion-and-iterator-macros#named-iteration-variables) |
| [`new`](Specification-Allocators-and-temporary-storage) | Allocators, `new`, `alloc`, heap and temporary storage. | [Allocators and temporary storage](Specification-Allocators-and-temporary-storage) |
| [`no_inline`](Specification-Inlining#suppressing-inlining) | In a declaration, `no_inline` appears after `::` and before the parameter list, and the procedure it declares is not inlined. | [Inlining: Suppressing inlining](Specification-Inlining#suppressing-inlining) |
| [`null`](Specification-Pointers#null) | A struct declared without a value gives each of its pointer members the value null. | [Pointers: Null](Specification-Pointers#null) |
| [`operator`](Specification-Operator-overloading#declaring-an-overload) | An overload begins with `operator`, followed by the operator itself (`operator +`, `operator []`, `operator +=`); the rest is written like a procedure: a parameter list and a result type. | [Operator overloading: Declaring an overload](Specification-Operator-overloading#declaring-an-overload) |
| [`or_else`](Specification-or_else-and-or_return#or_else) | The `or_else` behaviour is implemented as a macro in user code. | [or_else and or_return: or_else](Specification-or_else-and-or_return#or_else) |
| [`or_return`](Specification-or_else-and-or_return#or_return) | `or_return` is a metaprogram that wraps procedure calls and processes the values they return. | [or_else and or_return: or_return](Specification-or_else-and-or_return#or_return) |
| [`push_context`](Specification-The-context#pushing-a-context) | `push_context` makes the given context current. | [The context: Pushing a context](Specification-The-context#pushing-a-context) |
| [`remove`](Specification-for_expansion-and-iterator-macros#loop-controls) | Code in a `for_expansion` that contains no loop and does not map the loop controls can cause an infinite loop. | [for_expansion and iterator macros: Loop controls](Specification-for_expansion-and-iterator-macros#loop-controls) |
| [`return`](Specification-Return-values#return-statements) | A `return` with no expression ends the enclosing procedure. | [Return values: Return statements](Specification-Return-values#return-statements) |
| [`size_of`](Specification-Types#built-in-types) | Structs are not the only kind of type, since integers, floating-point numbers, procedures, arrays and pointers are types too. | [Types: Built-in types](Specification-Types#built-in-types) |
| [`struct`](Specification-Structs#declaration) | A struct type is introduced by a name, then `::`, then the keyword `struct`, followed by a braced body that holds the members. | [Structs: Declaration](Specification-Structs#declaration) |
| [`switch`](Specification-Control-flow#switch) | A `case` clause consists of the keyword `case` and a value. | [Control flow: switch](Specification-Control-flow#switch) |
| [`then`](Specification-Control-flow#if-statements) | An `if` condition does not need parentheses. | [Control flow: if statements](Specification-Control-flow#if-statements) |
| [`true`](Specification-Types#booleans) | The compiler rejects `signed` combined with type `bool`. | [Types: Booleans](Specification-Types#booleans) |
| [`type_of`](Specification-Type-information-and-reflection#type_of) | `type_of` gives the type of a value. | [Type information and reflection: type_of](Specification-Type-information-and-reflection#type_of) |
| [`union`](Specification-Unions-and-tagged-unions#declaration) | A union is declared with the keyword `union` where a struct declaration would use `struct`. | [Unions and tagged unions: Declaration](Specification-Unions-and-tagged-unions#declaration) |
| [`using`](Specification-using#statements) | Inside a procedure body, `using` can begin a statement. | [using: Statements](Specification-using#statements) |
| [`while`](Specification-Control-flow#while-loops) | A `while` condition may be a declaration, and the loop continues as long as the initializer yields a value, including integer results instead of booleans. | [Control flow: while loops](Specification-Control-flow#while-loops) |
| [`xx`](Specification-Casts-and-conversions#auto-casts) | The auto cast is written `xx expression`, and the compiler infers its destination type. | [Casts and conversions: Auto casts](Specification-Casts-and-conversions#auto-casts) |

---

Generated from the pages of [`docs/spec/`](https://github.com/matteopolak/jacket/tree/main/docs/spec) and `tools/spec/index.toml`.
