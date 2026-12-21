[Specification](Specification) › Operator index

Every operator and the section that defines it.

## Arithmetic

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`+`](Specification-Operators-and-expressions#arithmetic) | Integer division truncates the result, so eight divided by three is 2 with no fractional part. | [Operators and expressions: Arithmetic](Specification-Operators-and-expressions#arithmetic) |
| [`-`](Specification-Operators-and-expressions#arithmetic) | Integer division truncates the result, so eight divided by three is 2 with no fractional part. | [Operators and expressions: Arithmetic](Specification-Operators-and-expressions#arithmetic) |
| [`*`](Specification-Operators-and-expressions#arithmetic) | Integer division truncates the result, so eight divided by three is 2 with no fractional part. | [Operators and expressions: Arithmetic](Specification-Operators-and-expressions#arithmetic) |
| [`/`](Specification-Operators-and-expressions#arithmetic) | Integer division truncates the result, so eight divided by three is 2 with no fractional part. | [Operators and expressions: Arithmetic](Specification-Operators-and-expressions#arithmetic) |
| [`%`](Specification-Operators-and-expressions#arithmetic) | Integer division truncates the result, so eight divided by three is 2 with no fractional part. | [Operators and expressions: Arithmetic](Specification-Operators-and-expressions#arithmetic) |

## Comparison

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`==`](Specification-Comparison-and-assignment#form) | `=` is valid only as a statement and cannot be nested inside an expression. | [Comparison and assignment: Form](Specification-Comparison-and-assignment#form) |
| [`!=`](Specification-Comparison-and-assignment#equality) | Comparing values of different types produces a type mismatch error, except that number types may be compared with each other. | [Comparison and assignment: Equality](Specification-Comparison-and-assignment#equality) |
| [`<`](Specification-Comparison-and-assignment#comparison-operators) | A comparison such as `>=` produces a `boolean` result. | [Comparison and assignment: Comparison operators](Specification-Comparison-and-assignment#comparison-operators) |
| [`>`](Specification-Comparison-and-assignment#comparison-operators) | A comparison such as `>=` produces a `boolean` result. | [Comparison and assignment: Comparison operators](Specification-Comparison-and-assignment#comparison-operators) |
| [`<=`](Specification-Comparison-and-assignment#comparison-operators) | A comparison such as `>=` produces a `boolean` result. | [Comparison and assignment: Comparison operators](Specification-Comparison-and-assignment#comparison-operators) |
| [`>=`](Specification-Comparison-and-assignment#comparison-operators) | A comparison such as `>=` produces a `boolean` result. | [Comparison and assignment: Comparison operators](Specification-Comparison-and-assignment#comparison-operators) |

## Logical

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`&&`](Specification-Operators-and-expressions#precedence-and-associativity) | Almost all operators are left-associative, and no operator is right-associative. | [Operators and expressions: Precedence and associativity](Specification-Operators-and-expressions#precedence-and-associativity) |
| [`||`](Specification-Operators-and-expressions#precedence-and-associativity) | Almost all operators are left-associative, and no operator is right-associative. | [Operators and expressions: Precedence and associativity](Specification-Operators-and-expressions#precedence-and-associativity) |
| [`!`](Specification-Operators-and-expressions#logical-operators) | Boolean operators use short-circuit evaluation. | [Operators and expressions: Logical operators](Specification-Operators-and-expressions#logical-operators) |
| [`!!`](Specification-Casts-and-conversions#casts-to-bool) | Applied to the literals 1 and 0, `xx` produces a `bool`. | [Casts and conversions: Casts to bool](Specification-Casts-and-conversions#casts-to-bool) |

## Bitwise

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`&`](Specification-Bitwise-operators-and-shifts#bitwise-operators) | The operators `&`, `\|` and `^` are bitwise AND, OR and XOR, and they also apply to booleans. | [Bitwise operators and shifts: Bitwise operators](Specification-Bitwise-operators-and-shifts#bitwise-operators) |
| [`|`](Specification-Bitwise-operators-and-shifts#bitwise-operators) | The operators `&`, `\|` and `^` are bitwise AND, OR and XOR, and they also apply to booleans. | [Bitwise operators and shifts: Bitwise operators](Specification-Bitwise-operators-and-shifts#bitwise-operators) |
| [`^`](Specification-Bitwise-operators-and-shifts#bitwise-operators) | The operators `&`, `\|` and `^` are bitwise AND, OR and XOR, and they also apply to booleans. | [Bitwise operators and shifts: Bitwise operators](Specification-Bitwise-operators-and-shifts#bitwise-operators) |
| [`~`](Specification-Bitwise-operators-and-shifts#bitwise-operators) | The operators `&`, `\|` and `^` are bitwise AND, OR and XOR, and they also apply to booleans. | [Bitwise operators and shifts: Bitwise operators](Specification-Bitwise-operators-and-shifts#bitwise-operators) |
| [`<<`](Specification-Bitwise-operators-and-shifts#shift-operators) | In infix position the left shift operator is spelled `<<`, and `>>` is the right shift. | [Bitwise operators and shifts: Shift operators](Specification-Bitwise-operators-and-shifts#shift-operators) |
| [`>>`](Specification-Bitwise-operators-and-shifts#shift-operators) | In infix position the left shift operator is spelled `<<`, and `>>` is the right shift. | [Bitwise operators and shifts: Shift operators](Specification-Bitwise-operators-and-shifts#shift-operators) |
| [`<<<`](Specification-Bitwise-operators-and-shifts#rotate-operators) | Jai has bitwise integer rotate operators, written `<<<` and `>>>`. | [Bitwise operators and shifts: Rotate operators](Specification-Bitwise-operators-and-shifts#rotate-operators) |
| [`>>>`](Specification-Bitwise-operators-and-shifts#rotate-operators) | Jai has bitwise integer rotate operators, written `<<<` and `>>>`. | [Bitwise operators and shifts: Rotate operators](Specification-Bitwise-operators-and-shifts#rotate-operators) |

## Assignment

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`=`](Specification-Variable-declarations#declaration-forms) | Each declaration ties an identifier to a value. | [Variable declarations: Declaration forms](Specification-Variable-declarations#declaration-forms) |
| [`+=`](Specification-Comparison-and-assignment#compound-assignment) | Compound assignment operators combine the current value of the variable on their left with the right operand and store the result back in that variable. | [Comparison and assignment: Compound assignment](Specification-Comparison-and-assignment#compound-assignment) |
| [`-=`](Specification-for_expansion-and-iterator-macros#loop-controls) | Code in a `for_expansion` that contains no loop and does not map the loop controls can cause an infinite loop. | [for_expansion and iterator macros: Loop controls](Specification-for_expansion-and-iterator-macros#loop-controls) |
| [`*=`](Specification-Comparison-and-assignment#compound-assignment) | Compound assignment operators combine the current value of the variable on their left with the right operand and store the result back in that variable. | [Comparison and assignment: Compound assignment](Specification-Comparison-and-assignment#compound-assignment) |
| [`>>=`](Specification-Bitwise-operators-and-shifts#shift-operators) | In infix position the left shift operator is spelled `<<`, and `>>` is the right shift. | [Bitwise operators and shifts: Shift operators](Specification-Bitwise-operators-and-shifts#shift-operators) |
| [`||=`](Specification-Operators-and-expressions#logical-operators) | Boolean operators use short-circuit evaluation. | [Operators and expressions: Logical operators](Specification-Operators-and-expressions#logical-operators) |

## Pointers, members and subscripts

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`.*`](Specification-for-loops-and-for_expansion#iterating-by-pointer) | Writing `*` before the element name binds a pointer to each element, and the element is changed by dereferencing that pointer. | [for loops and for_expansion: Iterating by pointer](Specification-for-loops-and-for_expansion#iterating-by-pointer) |
| [`.`](Specification-Operators-and-expressions#member-access-and-subscripts) | The `.` operator is binary and has precedence 10, and it accesses struct members. | [Operators and expressions: Member access and subscripts](Specification-Operators-and-expressions#member-access-and-subscripts) |
| [`[]`](Specification-Arrays-and-slices#subscripting) | Square brackets subscript an array, and the result of a subscript has the element type of the array. | [Arrays and slices: Subscripting](Specification-Arrays-and-slices#subscripting) |
| [`[..]`](Specification-Arrays-and-slices#dynamically-sized-and-unsized-arrays) | Writing `[..]` before an element type produces a dynamically sized array, and writing `[]` produces an array type whose size is unknown. | [Arrays and slices: Dynamically sized and unsized arrays](Specification-Arrays-and-slices#dynamically-sized-and-unsized-arrays) |
| [`..`](Specification-for-loops-and-for_expansion#range-form) | A range is written as `start..end` with integer bounds, and the loop iterates over the indices the range spans. | [for loops and for_expansion: Range form](Specification-for-loops-and-for_expansion#range-form) |
| [`=>`](Specification-Lambdas-and-nested-procedures#quick-lambdas) | A quick lambda is written with the `=>` operator, with the parameters on its left and the body expression (or a block) on its right. | [Lambdas and nested procedures: Quick lambdas](Specification-Lambdas-and-nested-procedures#quick-lambdas) |

## Precedence

- [Operators and expressions: Precedence and associativity](Specification-Operators-and-expressions#precedence-and-associativity): Almost all operators are left-associative, and no operator is right-associative. Parentheses override the default grouping, since the enclosed expression is evaluated first. Code does not need parentheses around every subexpression.
- [Operator precedence: Operator precedence](Specification-Operator-precedence#operator-precedence): Which binary operator takes its operands before which, for each pair that public code shows.
- [Bitwise operators and shifts: Operator precedence](Specification-Bitwise-operators-and-shifts#operator-precedence): Unary bitwise operators share their precedence with unary minus. The `~` operator is one of them.

---

Generated from the pages of [`docs/spec/`](https://github.com/matteopolak/jacket/tree/main/docs/spec) and `tools/spec/index.toml`.
