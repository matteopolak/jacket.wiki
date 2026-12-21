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
| [`==`](Specification-Comparison-and-assignment#results-and-equality) | Comparison operators produce a boolean result. | [Comparison and assignment: Results and equality](Specification-Comparison-and-assignment#results-and-equality) |
| [`!=`](Specification-Comparison-and-assignment#results-and-equality) | Comparison operators produce a boolean result. | [Comparison and assignment: Results and equality](Specification-Comparison-and-assignment#results-and-equality) |
| [`<`](Specification-Comparison-and-assignment#ordering) | The `<` operator gives true when its left operand is below its right operand, and `>` gives true when the left operand is above the right. | [Comparison and assignment: Ordering](Specification-Comparison-and-assignment#ordering) |
| [`>`](Specification-Comparison-and-assignment#ordering) | The `<` operator gives true when its left operand is below its right operand, and `>` gives true when the left operand is above the right. | [Comparison and assignment: Ordering](Specification-Comparison-and-assignment#ordering) |
| [`<=`](Specification-Comparison-and-assignment#ordering) | The `<` operator gives true when its left operand is below its right operand, and `>` gives true when the left operand is above the right. | [Comparison and assignment: Ordering](Specification-Comparison-and-assignment#ordering) |
| [`>=`](Specification-Comparison-and-assignment#ordering) | The `<` operator gives true when its left operand is below its right operand, and `>` gives true when the left operand is above the right. | [Comparison and assignment: Ordering](Specification-Comparison-and-assignment#ordering) |

## Logical

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`&&`](Specification-Operators-and-expressions#precedence-and-associativity) | Almost all operators are left-associative, and no operator is right-associative. | [Operators and expressions: Precedence and associativity](Specification-Operators-and-expressions#precedence-and-associativity) |
| [`||`](Specification-Operators-and-expressions#precedence-and-associativity) | Almost all operators are left-associative, and no operator is right-associative. | [Operators and expressions: Precedence and associativity](Specification-Operators-and-expressions#precedence-and-associativity) |
| [`!`](Specification-Operators-and-expressions#logical-operators) | Boolean operators use short-circuit evaluation. | [Operators and expressions: Logical operators](Specification-Operators-and-expressions#logical-operators) |
| [`!!`](Specification-Casts-and-conversions#boolean-conversions) | Applying `!!` to an integer yields a `bool`: nonzero inputs produce true, and zero produces false. | [Casts and conversions: Boolean conversions](Specification-Casts-and-conversions#boolean-conversions) |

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
| [`+=`](Specification-Comparison-and-assignment#compound-assignment-operators) | Each compound assignment operator is the compound form of a binary operator. | [Comparison and assignment: Compound assignment operators](Specification-Comparison-and-assignment#compound-assignment-operators) |
| [`-=`](Specification-Comparison-and-assignment#compound-assignment-operators) | Each compound assignment operator is the compound form of a binary operator. | [Comparison and assignment: Compound assignment operators](Specification-Comparison-and-assignment#compound-assignment-operators) |
| [`*=`](Specification-Comparison-and-assignment#compound-assignment-operators) | Each compound assignment operator is the compound form of a binary operator. | [Comparison and assignment: Compound assignment operators](Specification-Comparison-and-assignment#compound-assignment-operators) |
| [`/=`](Specification-Comparison-and-assignment#compound-assignment-operators) | Each compound assignment operator is the compound form of a binary operator. | [Comparison and assignment: Compound assignment operators](Specification-Comparison-and-assignment#compound-assignment-operators) |
| [`%=`](Specification-Comparison-and-assignment#compound-assignment-operators) | Each compound assignment operator is the compound form of a binary operator. | [Comparison and assignment: Compound assignment operators](Specification-Comparison-and-assignment#compound-assignment-operators) |
| [`&=`](Specification-Comparison-and-assignment#compound-assignment-operators) | Each compound assignment operator is the compound form of a binary operator. | [Comparison and assignment: Compound assignment operators](Specification-Comparison-and-assignment#compound-assignment-operators) |
| [`|=`](Specification-Comparison-and-assignment#compound-assignment-operators) | Each compound assignment operator is the compound form of a binary operator. | [Comparison and assignment: Compound assignment operators](Specification-Comparison-and-assignment#compound-assignment-operators) |
| [`^=`](Specification-Comparison-and-assignment#compound-assignment-operators) | Each compound assignment operator is the compound form of a binary operator. | [Comparison and assignment: Compound assignment operators](Specification-Comparison-and-assignment#compound-assignment-operators) |
| [`<<=`](Specification-Comparison-and-assignment#compound-assignment-operators) | Each compound assignment operator is the compound form of a binary operator. | [Comparison and assignment: Compound assignment operators](Specification-Comparison-and-assignment#compound-assignment-operators) |
| [`>>=`](Specification-Bitwise-operators-and-shifts#shift-operators) | In infix position the left shift operator is spelled `<<`, and `>>` is the right shift. | [Bitwise operators and shifts: Shift operators](Specification-Bitwise-operators-and-shifts#shift-operators) |
| [`||=`](Specification-Comparison-and-assignment#compound-assignment-operators) | Each compound assignment operator is the compound form of a binary operator. | [Comparison and assignment: Compound assignment operators](Specification-Comparison-and-assignment#compound-assignment-operators) |

## Pointers, members and subscripts

| Operator | Summary | Defined in |
| --- | --- | --- |
| [`.*`](Specification-Pointers#dereference) | A pointer is dereferenced by prefixing it with the `*` operator, and an explicit pointer dereference is a unary operator. | [Pointers: Dereference](Specification-Pointers#dereference) |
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
