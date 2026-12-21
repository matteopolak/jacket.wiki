Every keyword of the language and the section that defines it.

[Spec](Spec) › Keyword index

| Keyword | Summary | Defined in |
| --- | --- | --- |
| [`assert`](Spec-Control-flow#assert) | `assert` is declared by the `Basic` module as a macro (`#expand`), so it can take an optional message and format arguments, and it records the caller's location. | [Control flow: assert](Spec-Control-flow#assert) |
| [`break`](Spec-Control-flow#break-and-continue) | A `break` is valid only within a loop. | [Control flow: break and continue](Spec-Control-flow#break-and-continue) |
| [`case`](Spec-Control-flow#switch) | A `case` clause consists of the keyword `case` and a value. | [Control flow: switch](Spec-Control-flow#switch) |
| [`cast`](Spec-Casts-and-conversions#cast-syntax) | A cast takes the form `cast(DestinationType, expression)`, where the first argument names the destination type and the second is the value to convert. | [Casts and conversions: Cast syntax](Spec-Casts-and-conversions#cast-syntax) |
| [`code_of`](Spec-Code-values-and-code#compile-time-access) | After parsing and typechecking, the compiler makes code visible to the user, who may inspect or alter it during compilation. | [Code values and #code: Compile-time access](Spec-Code-values-and-code#compile-time-access) |
| [`context`](Spec-The-context#the-context-keyword) | `context` is a keyword that denotes the global data record and cannot be used as an ordinary identifier. | [The context: The context keyword](Spec-The-context#the-context-keyword) |
| [`continue`](Spec-Control-flow#break-and-continue) | A `break` is valid only within a loop. | [Control flow: break and continue](Spec-Control-flow#break-and-continue) |
| [`defer`](Spec-defer#syntax) | The `defer` keyword is followed by one statement, which does not run where it is written. | [defer: Syntax](Spec-defer#syntax) |
| [`else`](Spec-Control-flow#if-statements) | An `if` condition does not need parentheses. | [Control flow: if statements](Spec-Control-flow#if-statements) |
| [`enum`](Spec-Enums#form-and-members) | An enum takes the form of a name, `::`, the keyword `enum`, and a braced list of members. | [Enums: Form and members](Spec-Enums#form-and-members) |
| [`enum_flags`](Spec-Enums#flag-declaration) | An enum declared with `enum_flags` is a flags enum, and its members can be joined with the bitwise OR operator. | [Enums: Flag declaration](Spec-Enums#flag-declaration) |
| [`false`](Spec-Types#booleans) | Boolean AND yields true solely if both operands hold true. | [Types: Booleans](Spec-Types#booleans) |
| [`for`](Spec-for-loops-and-for_expansion#loop-form) | A `for` loop header may be written without parentheses. | [for loops and for_expansion: Loop form](Spec-for-loops-and-for_expansion#loop-form) |
| [`goto`](Spec-Control-flow#goto) | The language has no `goto` statement. | [Control flow: goto](Spec-Control-flow#goto) |
| [`if`](Spec-Control-flow#if-statements) | An `if` condition does not need parentheses. | [Control flow: if statements](Spec-Control-flow#if-statements) |
| [`ifx`](Spec-Control-flow#ifx) | `ifx` is the expression form of a conditional, and it works like a ternary operator. | [Control flow: ifx](Spec-Control-flow#ifx) |
| [`initializer_of`](Spec-Initialization#initializers) | `initializer_of` is a compiler query kind, and the compiler creates each such query on the fly instead of finding it declared in a source file. | [Initialization: Initializers](Spec-Initialization#initializers) |
| [`inline`](Spec-Inlining#declaration) | An inline procedure is declared by writing the `inline` keyword between `::` and the parameter list. | [Inlining: Declaration](Spec-Inlining#declaration) |
| [`is_constant`](Spec-Constants#is_constant) | The built-in `is_constant(expression)` yields true when an expression is a compile-time constant and false for a value that is not one. | [Constants: is_constant](Spec-Constants#is_constant) |
| [`it`](Spec-for-loops-and-for_expansion#names-and-direction) | The name `it` denotes the current iterator object within a loop. | [for loops and for_expansion: Names and direction](Spec-for-loops-and-for_expansion#names-and-direction) |
| [`it_index`](Spec-for_expansion-and-iterator-macros#named-iteration-variables) | A for expansion renames declarations named `it` or `it_index` so that they correspond to the loop variables. | [for_expansion and iterator macros: Named iteration variables](Spec-for_expansion-and-iterator-macros#named-iteration-variables) |
| [`new`](Spec-Allocators-and-temporary-storage) | Allocators, `new`, `alloc`, heap and temporary storage. | [Allocators and temporary storage](Spec-Allocators-and-temporary-storage) |
| [`null`](Spec-Pointers#null) | A relative pointer whose stored integer is zero points at null. | [Pointers: Null](Spec-Pointers#null) |
| [`operator`](Spec-Operator-overloading#declaring-an-overload) | An overload begins with `operator`, followed by the operator itself (`operator +`, `operator []`, `operator +=`); the rest is written like a procedure: a parameter list and a result type. | [Operator overloading: Declaring an overload](Spec-Operator-overloading#declaring-an-overload) |
| [`or_else`](Spec-or_else-and-or_return#or_else) | The `or_else` behaviour is implemented as a macro in user code. | [or_else and or_return: or_else](Spec-or_else-and-or_return#or_else) |
| [`or_return`](Spec-or_else-and-or_return#or_return) | `or_return` is a metaprogram that wraps procedure calls and processes the values they return. | [or_else and or_return: or_return](Spec-or_else-and-or_return#or_return) |
| [`push_context`](Spec-The-context#pushing-a-context) | `push_context` makes the given context current. | [The context: Pushing a context](Spec-The-context#pushing-a-context) |
| [`remove`](Spec-for_expansion-and-iterator-macros#loop-controls) | Code in a `for_expansion` that contains no loop and does not map the loop controls can cause an infinite loop. | [for_expansion and iterator macros: Loop controls](Spec-for_expansion-and-iterator-macros#loop-controls) |
| [`return`](Spec-Return-values#return-statements) | A `return` with no expression ends the enclosing procedure. | [Return values: Return statements](Spec-Return-values#return-statements) |
| [`size_of`](Spec-Types#size_of) | The operand of `size_of` must be a type. | [Types: size_of](Spec-Types#size_of) |
| [`struct`](Spec-Structs#declaration) | A struct type is introduced by a name, then `::`, then the keyword `struct`, followed by a braced body that holds the members. | [Structs: Declaration](Spec-Structs#declaration) |
| [`switch`](Spec-Control-flow#switch) | A `case` clause consists of the keyword `case` and a value. | [Control flow: switch](Spec-Control-flow#switch) |
| [`then`](Spec-Control-flow#if-statements) | An `if` condition does not need parentheses. | [Control flow: if statements](Spec-Control-flow#if-statements) |
| [`true`](Spec-Types#booleans) | Boolean AND yields true solely if both operands hold true. | [Types: Booleans](Spec-Types#booleans) |
| [`type_of`](Spec-Type-information-and-reflection#the-type_of-operator) | `type_of` yields the type of a value. | [Type information and reflection: The type_of operator](Spec-Type-information-and-reflection#the-type_of-operator) |
| [`union`](Spec-Unions-and-tagged-unions#declaration) | A union is declared with the keyword `union` where a struct declaration would use `struct`. | [Unions and tagged unions: Declaration](Spec-Unions-and-tagged-unions#declaration) |
| [`using`](Spec-using#statements) | Inside a procedure body, `using` can begin a statement. | [using: Statements](Spec-using#statements) |
| [`while`](Spec-Control-flow#while-loops) | A `while` condition may be a declaration, and the loop continues as long as the initializer yields a value, including integer results instead of booleans. | [Control flow: while loops](Spec-Control-flow#while-loops) |
| [`xx`](Spec-Casts-and-conversions#auto-cast) | The destination type of an auto cast, written `xx expression`, is inferred by the compiler. | [Casts and conversions: Auto cast](Spec-Casts-and-conversions#auto-cast) |

---

Generated from the pages of [`docs/language/`](https://github.com/matteopolak/jacket/tree/main/docs/language) and `tools/spec/index.toml`.
