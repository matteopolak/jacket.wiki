[Specification](Specification) › Operator index

Every operator and the section that defines it.

## Arithmetic

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`+`](Specification-Operators-and-expressions#arithmetic) | Integer division truncates its quotient. | [Operators and expressions: Arithmetic](Specification-Operators-and-expressions#arithmetic) |

## Comparison

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`==`](Specification-Comparison-and-assignment#mixed-type-comparison) | Comparing values of different types is a type mismatch error, except between number types. | [Comparison and assignment: Mixed-type comparison](Specification-Comparison-and-assignment#mixed-type-comparison) |
| [`!=`](Specification-Comparison-and-assignment#strings) | Strings support the `==` and `!=` operators. | [Comparison and assignment: Strings](Specification-Comparison-and-assignment#strings) |

## Logical

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`&&`](Specification-Operator-overloading#evaluation) | Procedure-call rules govern an overloaded operator, because overloads are implemented as procedure calls. | [Operator overloading: Evaluation](Specification-Operator-overloading#evaluation) |
| [`||`](Specification-Static-if#conditions) | A condition can compare `OS` with an operating-system enum member, such as `.WINDOWS`, and the code is included only when the comparison holds. | [Static if: Conditions](Specification-Static-if#conditions) |
| [`!`](Specification-Operators-and-expressions#boolean-and-logical-operators) | Boolean operators short-circuit, so the right operand is evaluated only when the left operand does not determine the result. | [Operators and expressions: Boolean and logical operators](Specification-Operators-and-expressions#boolean-and-logical-operators) |

## Bitwise

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`<<`](Specification-Bitwise-operators-and-shifts#shift-operators) | The `<<` and `>>` operators have defined semantics and do not follow C's rules. | [Bitwise operators and shifts: Shift operators](Specification-Bitwise-operators-and-shifts#shift-operators) |
| [`>>`](Specification-Bitwise-operators-and-shifts#shift-operators) | The `<<` and `>>` operators have defined semantics and do not follow C's rules. | [Bitwise operators and shifts: Shift operators](Specification-Bitwise-operators-and-shifts#shift-operators) |
| [`<<<`](Specification-Bitwise-operators-and-shifts#rotate-operators) | The rotate operators are `<<<` and `>>>`, and both are bitwise integer rotate operators. | [Bitwise operators and shifts: Rotate operators](Specification-Bitwise-operators-and-shifts#rotate-operators) |
| [`>>>`](Specification-Bitwise-operators-and-shifts#rotate-operators) | The rotate operators are `<<<` and `>>>`, and both are bitwise integer rotate operators. | [Bitwise operators and shifts: Rotate operators](Specification-Bitwise-operators-and-shifts#rotate-operators) |

## Assignment

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`=`](Specification-Variable-declarations#declaration-forms) | Each declaration ties an identifier to a value. | [Variable declarations: Declaration forms](Specification-Variable-declarations#declaration-forms) |
| [`+=`](Specification-Comparison-and-assignment#assignment-operators) | Jai supports `:=` for assignment. | [Comparison and assignment: Assignment operators](Specification-Comparison-and-assignment#assignment-operators) |
| [`-=`](Specification-for_expansion-and-iterator-macros#loop-controls) | Code in a `for_expansion` that contains no loop and does not map the loop controls can cause an infinite loop. | [for_expansion and iterator macros: Loop controls](Specification-for_expansion-and-iterator-macros#loop-controls) |
| [`||=`](Specification-Operators-and-expressions#boolean-and-logical-operators) | Boolean operators short-circuit, so the right operand is evaluated only when the left operand does not determine the result. | [Operators and expressions: Boolean and logical operators](Specification-Operators-and-expressions#boolean-and-logical-operators) |
| [`<<=`](Specification-Comparison-and-assignment#statement-form) | An assignment is a statement. | [Comparison and assignment: Statement form](Specification-Comparison-and-assignment#statement-form) |

## Pointers, members and subscripts

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`.*`](Specification-Pointers#dereferencing) | The postfix `.*` operator dereferences a pointer (`*x` takes an address, and `<<p` is a deprecated older spelling of `p.*`). | [Pointers: Dereferencing](Specification-Pointers#dereferencing) |
| [`.`](Specification-Operators-and-expressions#member-access-and-subscripts) | Written as `x.y`, the dot is a binary operator whose precedence is 10. | [Operators and expressions: Member access and subscripts](Specification-Operators-and-expressions#member-access-and-subscripts) |
| [`[]`](Specification-Arrays-and-slices#subscripting) | Square brackets subscript an array, and the result of a subscript has the element type of the array. | [Arrays and slices: Subscripting](Specification-Arrays-and-slices#subscripting) |
| [`[..]`](Specification-Arrays-and-slices#dynamically-sized-and-unsized-arrays) | Writing `[..]` before an element type produces a dynamically sized array, and writing `[]` produces an array type whose size is unknown. | [Arrays and slices: Dynamically sized and unsized arrays](Specification-Arrays-and-slices#dynamically-sized-and-unsized-arrays) |
| [`..`](Specification-for-loops-and-for_expansion#range-form) | A range is written as `start..end` with integer bounds, and the loop iterates over the indices the range spans. | [for loops and for_expansion: Range form](Specification-for-loops-and-for_expansion#range-form) |
| [`=>`](Specification-Lambdas-and-nested-procedures#quick-lambdas) | A quick lambda is written with the `=>` operator, with the parameters on its left and the body expression (or a block) on its right. | [Lambdas and nested procedures: Quick lambdas](Specification-Lambdas-and-nested-procedures#quick-lambdas) |

## Precedence

- [Casts and conversions: Precedence](Specification-Casts-and-conversions#precedence): A prefix `cast(T)` or `xx` binds looser than the bitwise and shift operators and tighter than arithmetic. The bit operators `&`, `|`, `^`, `<<` and `>>` that follow its operand belong to the value being converted, and `+`, `-`, `*`, `/`, `%`, comparisons and the logical operators apply to the converted result. Postfix operators (`.`, `[]` and calls) bind before the cast. In `cast(u64) hi << 32` with a `u32` `hi`, the shift happens in `u32` and the high word is lost, so a conversion that must come first is parenthesized: `(cast(u64) hi) << 32`.
- [Operators and expressions: Precedence, associativity and grouping](Specification-Operators-and-expressions#precedence-associativity-and-grouping): Almost all operators are left-associative, and no operator is right-associative. Casts bind less tightly than bit shifts and less tightly than `&`. The unary `-` operator has a precedence chosen to avoid unintuitive, error-prone grouping.

---

Generated from the pages of [`docs/spec/`](https://github.com/matteopolak/jacket/tree/main/docs/spec) and `tools/spec/index.toml`.
