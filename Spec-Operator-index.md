Every operator and the section that defines it.

[Spec](Spec) › Operator index

## Arithmetic

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`+`](Spec-Operators-and-expressions#arithmetic) | Runtime arithmetic is unchecked by default, and overflow checks for binary `+`, `-` and `*` are disabled by default and can be enabled in the compiler. | [Operators and expressions: Arithmetic](Spec-Operators-and-expressions#arithmetic) |
| [`-`](Spec-Operators-and-expressions#arithmetic) | Runtime arithmetic is unchecked by default, and overflow checks for binary `+`, `-` and `*` are disabled by default and can be enabled in the compiler. | [Operators and expressions: Arithmetic](Spec-Operators-and-expressions#arithmetic) |
| [`*`](Spec-Operators-and-expressions#arithmetic) | Runtime arithmetic is unchecked by default, and overflow checks for binary `+`, `-` and `*` are disabled by default and can be enabled in the compiler. | [Operators and expressions: Arithmetic](Spec-Operators-and-expressions#arithmetic) |
| [`/`](Spec-Casts-and-conversions#precedence) | A prefix `cast(T)` or `xx` binds looser than the bitwise and shift operators and tighter than arithmetic. | [Casts and conversions: Precedence](Spec-Casts-and-conversions#precedence) |
| [`%`](Spec-Casts-and-conversions#precedence) | A prefix `cast(T)` or `xx` binds looser than the bitwise and shift operators and tighter than arithmetic. | [Casts and conversions: Precedence](Spec-Casts-and-conversions#precedence) |

## Comparison

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`==`](Spec-Comparison-and-assignment#mixed-type-comparison) | Comparing values of different types is a type mismatch error, except between number types. | [Comparison and assignment: Mixed-type comparison](Spec-Comparison-and-assignment#mixed-type-comparison) |
| [`!=`](Spec-Comparison-and-assignment#strings) | Strings support the `==` and `!=` operators. | [Comparison and assignment: Strings](Spec-Comparison-and-assignment#strings) |

## Logical

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`&&`](Spec-Operator-overloading#evaluation) | Procedure-call rules govern an overloaded operator, because overloads are implemented as procedure calls. | [Operator overloading: Evaluation](Spec-Operator-overloading#evaluation) |
| [`||`](Spec-Static-if#conditions) | Two comparisons may be joined with `\|\|`, and the condition holds when either one holds. | [Static if: Conditions](Spec-Static-if#conditions) |
| [`!`](Spec-Operators-and-expressions#boolean-and-logical-operators) | Boolean operators use short-circuit evaluation. | [Operators and expressions: Boolean and logical operators](Spec-Operators-and-expressions#boolean-and-logical-operators) |

## Bitwise

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`&`](Spec-Operators-and-expressions#precedence-and-associativity) | Almost all operators are left-associative, and the parser has no right-associative operators. | [Operators and expressions: Precedence and associativity](Spec-Operators-and-expressions#precedence-and-associativity) |
| [`|`](Spec-Enums#flag-declaration) | An enum declared with `enum_flags` is a flags enum, and its members can be joined with the bitwise OR operator. | [Enums: Flag declaration](Spec-Enums#flag-declaration) |
| [`^`](Spec-Casts-and-conversions#precedence) | A prefix `cast(T)` or `xx` binds looser than the bitwise and shift operators and tighter than arithmetic. | [Casts and conversions: Precedence](Spec-Casts-and-conversions#precedence) |
| [`~`](Spec-Strings#relative-pointer-strings) | jaic does not implement relative pointers yet: `~` is rejected by the parser, so the rule below describes Jai but is not checked by the spec tests. | [Strings: Relative-pointer strings](Spec-Strings#relative-pointer-strings) |
| [`<<`](Spec-Bitwise-operators-and-shifts#shift-and-rotate-operators) | The shift operators are `<<` and `>>`. | [Bitwise operators and shifts: Shift and rotate operators](Spec-Bitwise-operators-and-shifts#shift-and-rotate-operators) |
| [`>>`](Spec-Bitwise-operators-and-shifts#shift-and-rotate-operators) | The shift operators are `<<` and `>>`. | [Bitwise operators and shifts: Shift and rotate operators](Spec-Bitwise-operators-and-shifts#shift-and-rotate-operators) |
| [`<<<`](Spec-Bitwise-operators-and-shifts#shift-and-rotate-operators) | The shift operators are `<<` and `>>`. | [Bitwise operators and shifts: Shift and rotate operators](Spec-Bitwise-operators-and-shifts#shift-and-rotate-operators) |
| [`>>>`](Spec-Bitwise-operators-and-shifts#shift-and-rotate-operators) | The shift operators are `<<` and `>>`. | [Bitwise operators and shifts: Shift and rotate operators](Spec-Bitwise-operators-and-shifts#shift-and-rotate-operators) |

## Assignment

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`=`](Spec-Variable-declarations#declaration-forms) | Each declaration ties an identifier to a value. | [Variable declarations: Declaration forms](Spec-Variable-declarations#declaration-forms) |
| [`+=`](Spec-Comparison-and-assignment#assignment-operators) | Jai supports `:=` for assignment. | [Comparison and assignment: Assignment operators](Spec-Comparison-and-assignment#assignment-operators) |
| [`-=`](Spec-for_expansion-and-iterator-macros#loop-controls) | Code in a `for_expansion` that contains no loop and does not map the loop controls can cause an infinite loop. | [for_expansion and iterator macros: Loop controls](Spec-for_expansion-and-iterator-macros#loop-controls) |
| [`||=`](Spec-Operators-and-expressions#assignment-operators) | Without a user definition of `operator *=`, the compiler falls back to `operator *` and then an implicit assignment. | [Operators and expressions: Assignment operators](Spec-Operators-and-expressions#assignment-operators) |
| [`<<=`](Spec-Comparison-and-assignment#statement-form) | An assignment is a statement. | [Comparison and assignment: Statement form](Spec-Comparison-and-assignment#statement-form) |

## Pointers, members and subscripts

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`.*`](Spec-Operators-and-expressions#addresses-and-pointers) | Taking an address uses a star attached to the operand, not one attached to the declaration. | [Operators and expressions: Addresses and pointers](Spec-Operators-and-expressions#addresses-and-pointers) |
| [`.`](Spec-Operators-and-expressions#precedence-and-associativity) | Almost all operators are left-associative, and the parser has no right-associative operators. | [Operators and expressions: Precedence and associativity](Spec-Operators-and-expressions#precedence-and-associativity) |
| [`[]`](Spec-Arrays-and-slices#subscripting) | Square brackets subscript an array, and the result of a subscript has the element type of the array. | [Arrays and slices: Subscripting](Spec-Arrays-and-slices#subscripting) |
| [`[..]`](Spec-Arrays-and-slices#dynamically-sized-and-unsized-arrays) | Writing `[..]` before an element type produces a dynamically sized array, and writing `[]` produces an array type whose size is unknown. | [Arrays and slices: Dynamically sized and unsized arrays](Spec-Arrays-and-slices#dynamically-sized-and-unsized-arrays) |
| [`..`](Spec-for-loops-and-for_expansion#range-form) | A range is written as `start..end` with integer bounds, and the loop iterates over the indices the range spans. | [for loops and for_expansion: Range form](Spec-for-loops-and-for_expansion#range-form) |
| [`=>`](Spec-Lambdas-and-nested-procedures#quick-lambdas) | A quick lambda is written with the `=>` operator, with the parameters on its left and the body expression (or a block) on its right. | [Lambdas and nested procedures: Quick lambdas](Spec-Lambdas-and-nested-procedures#quick-lambdas) |

## Precedence

- [Casts and conversions: Precedence](Spec-Casts-and-conversions#precedence): A prefix `cast(T)` or `xx` binds looser than the bitwise and shift operators and tighter than arithmetic. The bit operators `&`, `|`, `^`, `<<` and `>>` that follow its operand belong to the value being converted, and `+`, `-`, `*`, `/`, `%`, comparisons and the logical operators apply to the converted result. Postfix operators (`.`, `[]` and calls) bind before the cast. In `cast(u64) hi << 32` with a `u32` `hi`, the shift happens in `u32` and the high word is lost, so a conversion that must come first is parenthesized: `(cast(u64) hi) << 32`.
- [Operators and expressions: Precedence and associativity](Spec-Operators-and-expressions#precedence-and-associativity): Almost all operators are left-associative, and the parser has no right-associative operators. Parentheses override the evaluation order, so the enclosed expressions are evaluated first. Parentheses are not required around every subexpression. A cast binds more loosely than a bit shift, and more loosely than `&`. Precedence 10 belongs to the dot operator in its binary form.

---

Generated from the pages of [`docs/language/`](https://github.com/matteopolak/jacket/tree/main/docs/language) and `tools/spec/index.toml`.
