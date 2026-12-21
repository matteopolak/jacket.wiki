[Specification](Specification) › Symbol index

Punctuation and other symbols that are not operators, and the section that defines each.

| Symbol | Summary | Defined in |
| --- | --- | --- |
| [`[`](Specification-Directives-and-notes#syntax) | A note is written as `@` followed by text, which is parsed as a string. | [Directives and notes: Syntax](Specification-Directives-and-notes#syntax) |
| [`]`](Specification-Directives-and-notes#syntax) | A note is written as `@` followed by text, which is parsed as a string. | [Directives and notes: Syntax](Specification-Directives-and-notes#syntax) |
| [`*~`](Specification-Pointers#declaration-and-storage) | A relative pointer holds a signed integer that measures the distance from its own storage location to its target, so the target can lie before or after the pointer. | [Pointers: Declaration and storage](Specification-Pointers#declaration-and-storage) |
| [`%%`](Specification-Strings#format-strings-and-interpolation) | Format strings mark each value position with a bare `%`, and the C `%s` convention is not used. | [Strings: Format strings and interpolation](Specification-Strings#format-strings-and-interpolation) |
| [`$`](Specification-Polymorphic-types-and-variables#polymorph-variables) | A name prefixed by `$` introduces a polymorph variable, and the `$` marker is accepted only inside a procedure's argument list. | [Polymorphic types and variables: Polymorph variables](Specification-Polymorphic-types-and-variables#polymorph-variables) |
| [`$$`](Specification-Polymorphic-parameters#compile-time-parameters) | A `$` before a parameter name makes that parameter compile-time: the procedure bakes it in at compile time, and inside the body its value is a constant within the compile-time scope. | [Polymorphic parameters: Compile-time parameters](Specification-Polymorphic-parameters#compile-time-parameters) |
| [`::`](Specification-Constants#declaration-syntax) | A declaration written with `::` defines a named constant, and it stays constant when its value refers to other declarations. | [Constants: Declaration syntax](Specification-Constants#declaration-syntax) |
| [`:=`](Specification-Variable-declarations#type-inference) | The `:=` form declares a variable and initializes it, and the variable's type is inferred from the initializer. | [Variable declarations: Type inference](Specification-Variable-declarations#type-inference) |
| [`->`](Specification-Procedure-declarations-and-bodies#declaration-syntax) | A procedure declaration begins with the procedure name, followed by `::` and a parameter list in parentheses. | [Procedure declarations and bodies: Declaration syntax](Specification-Procedure-declarations-and-bodies#declaration-syntax) |
| [`---`](Specification-Initialization#uninitialized-declarations) | A declaration whose initializer is `---` is explicitly uninitialized. | [Initialization: Uninitialized declarations](Specification-Initialization#uninitialized-declarations) |
| [`@`](Specification-Directives-and-notes#syntax) | A note is written as `@` followed by text, which is parsed as a string. | [Directives and notes: Syntax](Specification-Directives-and-notes#syntax) |
| [`?`](Specification-Intrinsics-atomics-and-assembly#operand-sizes) | Inside `#asm`, the `?` symbol refers to a higher-level identifier, and that identifier sets the size of an operand or operation. | [Intrinsics, atomics and assembly: Operand sizes](Specification-Intrinsics-atomics-and-assembly#operand-sizes) |

---

Generated from the pages of [`docs/spec/`](https://github.com/matteopolak/jacket/tree/main/docs/spec) and `tools/spec/index.toml`.
