Punctuation and other symbols that are not operators, and the section that defines each.

[Spec](Spec) › Symbol index

| Symbol | Summary | Defined in |
| --- | --- | --- |
| [`$`](Spec-Polymorphic-types-and-variables#polymorph-variables) | A name prefixed by `$` introduces a polymorph variable, and the `$` marker is accepted only inside a procedure's argument list. | [Polymorphic types and variables: Polymorph variables](Spec-Polymorphic-types-and-variables#polymorph-variables) |
| [`$$`](Spec-Polymorphic-parameters#compile-time-parameters) | A `$` before a parameter name makes that parameter compile-time: the procedure bakes it in at compile time, and inside the body its value is a constant within the compile-time scope. | [Polymorphic parameters: Compile-time parameters](Spec-Polymorphic-parameters#compile-time-parameters) |
| [`::`](Spec-Constants#declaration-syntax) | A declaration written with `::` defines a named constant, and it stays constant when its value refers to other declarations. | [Constants: Declaration syntax](Spec-Constants#declaration-syntax) |
| [`:=`](Spec-Variable-declarations#type-inference) | The `:=` form declares a variable and initializes it, and the variable's type is inferred from the initializer. | [Variable declarations: Type inference](Spec-Variable-declarations#type-inference) |
| [`->`](Spec-Procedure-declarations-and-bodies#declaration-syntax) | A procedure declaration begins with the procedure name, followed by `::` and a parameter list in parentheses. | [Procedure declarations and bodies: Declaration syntax](Spec-Procedure-declarations-and-bodies#declaration-syntax) |
| [`---`](Spec-Initialization#uninitialized-declarations) | A declaration whose initializer is `---` is explicitly uninitialized. | [Initialization: Uninitialized declarations](Spec-Initialization#uninitialized-declarations) |
| [`@`](Spec-Directives-and-notes#syntax) | A note is written as `@` followed by text, which is parsed as a string. | [Directives and notes: Syntax](Spec-Directives-and-notes#syntax) |
| [`?`](Spec-Intrinsics-atomics-and-assembly#operand-sizes) | Inside `#asm`, the `?` symbol refers to a higher-level identifier, and that identifier sets the size of an operand or operation. | [Intrinsics, atomics and assembly: Operand sizes](Spec-Intrinsics-atomics-and-assembly#operand-sizes) |

---

Generated from the pages of [`docs/language/`](https://github.com/matteopolak/jacket/tree/main/docs/language) and `tools/spec/index.toml`.
