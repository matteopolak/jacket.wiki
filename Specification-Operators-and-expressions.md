[Specification](Specification) › [Expressions and operators](Specification#expressions-and-operators) › Operators and expressions

Operators, precedence and the conditional expression [`ifx`](Specification-Control-flow#ifx).

## Increment and decrement

The language provides no increment operator spelled `++`, and no decrement operator spelled `--`.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

## Arithmetic

Integer division truncates the result, so eight divided by three is 2 with no fractional part. When one operand is a float, the integer operand is promoted to float, so `8.0 / 3` gives 2.666667. The `%` operator yields the remainder of integer division, so `8 % 3` is 2.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

When a `U8` operand is divided by an `S64` operand, the `U8` operand is widened to `S64` first. The `-` operator checks the signedness of its operands strictly. Applying `*` to two numbers returns their product, and a prefix `-` produces the negative of its operand. Jai has no `round` operation.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

### Arithmetic overflow

Runtime arithmetic operations are unchecked by default. The compiler can instrument binary `+`, `-`, and `*` with overflow checks, which stay off unless enabled.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

Overflow detection covers every type, every back end, and every supported operation. When a result does not fit its type, the emitted runtime check can call the overflow handler. Adding one to the largest `U8` value overflows. Setting `options.arithmetic_overflow_check` to `.FATAL` makes an arithmetic overflow panic at runtime.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

```jai
options.arithmetic_overflow_check = .FATAL;
```

## Strings

The `+` operator is defined for numbers, not for strings. Jai has no string concatenation operator.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

## Bitwise rotation

The language includes operators for bitwise rotation. A rotation by an amount exceeding the word width is valid.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

## Binary operators

The operands of a binary operator are type-checked as peers against one another, so the literal in `mask = 1` is checked against `mask`. The compiler can choose an operator's type from the types of its operands.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

## Comparison

The compiler reports an error when the left operand of `==` has type `float64` and the right operand has type `int`. The language does not generate `==` for structs automatically. For struct and array operands, the compiler never invokes an overloaded `==`.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup>

## Logical operators

Boolean operators use short-circuit evaluation. The `||=` operator can short-circuit, so its right side runs only when needed.<sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

```jai
dragging ||= maybe_drag_ghost(*red_ghost);
```

Applying `not` requires a cast of its operand to `bool`. An overload of `!` that converts a value to a boolean must return `bool`.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

## Precedence and associativity

Almost all operators are left-associative, and no operator is right-associative. Parentheses override the default grouping, since the enclosed expression is evaluated first. Code does not need parentheses around every subexpression.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup>

Division groups before subtraction, so `count/2 - 1` has the same value as `(count/2) - 1`. Parentheses change the grouping, so `count/(2 - 1)` evaluates the subtraction first.<sup>[\[36\]](#ref-36)</sup>

```jai
count := 10;
print("%\n", count/2 - 1);   // => 4
print("%\n", (count/2) - 1); // => 4
print("%\n", count/(2 - 1)); // => 10
```

In `position.x - sprite.anchor.x * sprite.width * abs(sprite.scale.x)`, the multiplications take place before the subtraction. In an expression that mixes `&&` and `||`, each `&&` pair groups first, and then the `||` combines those groups.<sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup>

## Addresses and pointers

The address of a value is taken by attaching a star to the expression, and a declaration does not carry that star. Reading a pointer declaration follows the same rules as reading an expression. The unary star is also a type operator, as well as an operator on values.<sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup>

The address of a field inside a global struct, or inside a struct literal, is a compile-time constant pointer. For certain values whose address is taken, the compiler allocates storage itself.<sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup>

Numeric operations apply to pointers. A pointer placed as the right operand of a binary `+` is reported as invalid pointer arithmetic. The older pointer dereference operator is an error.<sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup>

## Constant expressions

Constant expressions are evaluated at compile time. A unary or binary operation on constants produces a constant, so `3 + 5` is equivalent to `8`. Pointer addition or subtraction with a constant is itself constant. Code inside an expression scope runs at compile time.<sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup>

## Member access and subscripts

The `.` operator is binary and has precedence 10, and it accesses struct members. Member access through a pointer uses the same operator, since Jai has no separate arrow operator. The dot operator can be applied to namespaces. In `lhs.rhs`, the identifier `rhs` names a struct field, and this alone does not make the expression a dereference. Subscripting an array accepts an enum as the index.<sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup>

## Casts

A `Bar` pointer may be converted to a `Foo` pointer if every field of `Foo` sits first in `Bar`. A cast expression binds more loosely than a bit shift and more loosely than `&`.<sup>[\[57\]](#ref-57)</sup><sup>[\[58\]](#ref-58)</sup><sup>[\[59\]](#ref-59)</sup>

## Comma operator

Inside an argument list, the comma operator changes the active context until the call returns, as if the context were pushed by hand. Operators cannot be given user-defined comma modifiers. No variable can be declared within a comma operator. The left side of a comma-separated assignment may be any expression, such as an array element.<sup>[\[60\]](#ref-60)</sup><sup>[\[61\]](#ref-61)</sup><sup>[\[62\]](#ref-62)</sup><sup>[\[63\]](#ref-63)</sup>

## Operator overloading

Programs can declare their own operators. The parser resolves each operator token as either prefix or infix and chooses the operator to match. Each operator is lowered to a call of a procedure.<sup>[\[64\]](#ref-64)</sup><sup>[\[65\]](#ref-65)</sup><sup>[\[66\]](#ref-66)</sup>

When no `operator *=` exists, the compiler applies `operator *` and then an implicit assignment. Using `operator *` on a type that lacks such a definition is a compile error.<sup>[\[67\]](#ref-67)</sup><sup>[\[68\]](#ref-68)</sup>

`#symmetric` may appear after the parameter list of an operator declaration, and the `*` operator overload mechanism is symmetric. A binary `+` for a struct can be defined through an operator declaration. Mismatched argument types for `operator +` are reported as an error.<sup>[\[69\]](#ref-69)</sup><sup>[\[70\]](#ref-70)</sup><sup>[\[71\]](#ref-71)</sup><sup>[\[72\]](#ref-72)</sup>

An operator name enclosed in single quotes may be placed between two operands as an infix operator, and named infix operators are written with a single tick. The assignment operator `=` cannot be overloaded. The compiler rejects overloading `operator .`.<sup>[\[73\]](#ref-73)</sup><sup>[\[74\]](#ref-74)</sup><sup>[\[75\]](#ref-75)</sup><sup>[\[76\]](#ref-76)</sup>

An `operator+` for `Quantity` values accepts two operands of the same `$Q1` type and returns that type. An `operator*` over `Quantity` values yields a `Quantity` whose unit is fixed at compile time as [`#run Q1.UNIT+Q2.UNIT`](Specification-run#form).<sup>[\[77\]](#ref-77)</sup>

```jai
operator* :: (a: $Q1/Quantity, b: $Q2/Quantity) -> Quantity(#run Q1.UNIT+Q2.UNIT)
```

## Errors

An unsupported binary operator is reported by the compiler as an error. A declaration placed as the right operand of a binary operator is a parse error.<sup>[\[78\]](#ref-78)</sup><sup>[\[79\]](#ref-79)</sup>

Top-level expressions that are neither declarations nor certain directives are illegal. Imperative expressions placed in a data scope produce a compile error.<sup>[\[80\]](#ref-80)</sup><sup>[\[81\]](#ref-81)</sup>

## See also

- [Operator precedence](Specification-Operator-precedence)
- [Comparison and assignment](Specification-Comparison-and-assignment)
- [Bitwise operators and shifts](Specification-Bitwise-operators-and-shifts)
- [Operator overloading](Specification-Operator-overloading)
- [or_else and or_return](Specification-or_else-and-or_return)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[We have been kicking compiler butt; let's do a little more ... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:46:33](https://www.youtube.com/watch?v=aD9gdTr98YU&t=2793s)
2. <a id="ref-2"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:29:13](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1753s)
3. <a id="ref-3"></a>[Compiler Work (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:13:08](https://www.youtube.com/watch?v=yP3Me4LzEik&t=7988s)
4. <a id="ref-4"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:29:05](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1745s)
5. <a id="ref-5"></a>[ivo-balbaert/the\_way\_to\_jai, examples/06/6.3\_numbers.jai:10](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/06/6.3_numbers.jai#L10)
6. <a id="ref-6"></a>[ivo-balbaert/the\_way\_to\_jai, examples/06/6.3\_numbers.jai:11](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/06/6.3_numbers.jai#L11)
7. <a id="ref-7"></a>[ivo-balbaert/the\_way\_to\_jai, examples/06/6.3\_numbers.jai:12](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/06/6.3_numbers.jai#L12)
8. <a id="ref-8"></a>[Compiler Programming: Polymorphisthmus (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:46:06](https://www.youtube.com/watch?v=cuQ2Ity88Ag&t=2766s)
9. <a id="ref-9"></a>[Metaprogramming stuff. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:10:15](https://www.youtube.com/watch?v=c0y6oym1U_Y&t=7815s)
10. <a id="ref-10"></a>[ivo-balbaert/the\_way\_to\_jai, examples/35/raylib/raymath.jai:63](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/35/raylib/raymath.jai#L63)
11. <a id="ref-11"></a>[ivo-balbaert/the\_way\_to\_jai, examples/52/52.2\_jai\_raylib\_pong.jai:112](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/52/52.2_jai_raylib_pong.jai#L112)
12. <a id="ref-12"></a>[Making Adaptable Music Player (Tsoding Daily, 2026), at 2:16:25](https://www.youtube.com/watch?v=S7FvdaMUTdc&t=8185s)
13. <a id="ref-13"></a>[Morning Compiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:44:45](https://www.youtube.com/watch?v=K5874b09sVY&t=2685s)
14. <a id="ref-14"></a>[I \*hate\* the x86 instruction encoding... (UNOFFICIAL Jonathan Blow stream archive, 2023), at 3:14:48](https://www.youtube.com/watch?v=1J29gpd8lP4&t=11688s)
15. <a id="ref-15"></a>[Going over Sokoban looking at arithmetic overflows... (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:07:15](https://www.youtube.com/watch?v=t0ZewyXHmmw&t=4035s)
16. <a id="ref-16"></a>[Creating Tests, Patriotically (tired late night) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:20:55](https://www.youtube.com/watch?v=5Z4tsESuURo&t=1255s)
17. <a id="ref-17"></a>[Morning Compiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:32:46](https://www.youtube.com/watch?v=K5874b09sVY&t=9166s)
18. <a id="ref-18"></a>[Creating Tests, Patriotically (tired late night) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:31:14](https://www.youtube.com/watch?v=5Z4tsESuURo&t=1874s)
19. <a id="ref-19"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:29:44](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1784s)
20. <a id="ref-20"></a>[Super Stream Sunday: Launcher Box (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:47:12](https://www.youtube.com/watch?v=FduMy4UB9yA&t=6432s)
21. <a id="ref-21"></a>[Programming: Night-Time Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:37:21](https://www.youtube.com/watch?v=XmmAYPxT3vo&t=9441s)
22. <a id="ref-22"></a>[Compiler Pro Gramming: Various Operator Stuff (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:30:50](https://www.youtube.com/watch?v=DnzHZHzRJq8&t=1850s)
23. <a id="ref-23"></a>[r/Jai threads (DustinGadal, 2023), line 98](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/)
24. <a id="ref-24"></a>[Hammering on Font Code - 1 / 2 (Jonathan Blow, 2015), at 0:36:19](https://www.youtube.com/watch?v=f1Ljrpee6IU&t=2179s)
25. <a id="ref-25"></a>[Game Engine Programming: Animation Playback (part 1) (Jonathan Blow, 2017), at 1:11:49](https://www.youtube.com/watch?v=wys4hGQTFvo&t=4309s)
26. <a id="ref-26"></a>[Treemap Viewer, part 5 (Jonathan Blow, 2023), at 0:01:25](https://www.youtube.com/watch?v=xNZr6wqm3Ik&t=85s)
27. <a id="ref-27"></a>[Late Night Compiler Fixprovements (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:07:57](https://www.youtube.com/watch?v=nnEyR5DleQs&t=7677s)
28. <a id="ref-28"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:05:22](https://www.youtube.com/watch?v=BFSemTDX9Go&t=322s)
29. <a id="ref-29"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:34:54](https://www.youtube.com/watch?v=yO6vyTKXBoE&t=12894s)
30. <a id="ref-30"></a>[Harvey Dent, can we trust him? (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:55:12](https://www.youtube.com/watch?v=T45_0H727_4&t=10512s)
31. <a id="ref-31"></a>[Making GAINS. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:01:10](https://www.youtube.com/watch?v=xAadhTR8P7g&t=7270s)
32. <a id="ref-32"></a>[AI, jai, and the Future of Programming (Valentin Ignatev, 2026), at 0:36:31](https://www.youtube.com/watch?v=oa5hJ4bTCoc&t=2191s)
33. <a id="ref-33"></a>[r/Jai threads (dunkelziffer42, 2024)](https://www.reddit.com/r/Jai/comments/1ac8mym/leftassociative_exponentiation/)
34. <a id="ref-34"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:38:33](https://www.youtube.com/watch?v=BFSemTDX9Go&t=2313s)
35. <a id="ref-35"></a>[Advent of Code 2021 - Day 5 (Jai) - Arrays are better than Hashmaps! (onelivesleft, 2021), at 0:46:31](https://www.youtube.com/watch?v=nxU9ihdxC-8&t=2791s)
36. <a id="ref-36"></a>[ivo-balbaert/the\_way\_to\_jai, examples/06/6.3\_numbers.jai:84](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/06/6.3_numbers.jai#L84)
37. <a id="ref-37"></a>[ivo-balbaert/the\_way\_to\_jai, examples/35/raylib/extras/sprite.jai:34](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/35/raylib/extras/sprite.jai#L34)
38. <a id="ref-38"></a>[52gearsent-svg/focus, src/langs/common.jai:60](https://github.com/52gearsent-svg/focus/blob/05db964d1e1ab0e5f6a41a5bd285b6ef5d83becc/src/langs/common.jai#L60)
39. <a id="ref-39"></a>[Jonathan Blow on Why C's Declaration Syntax Is a Mess (Jonathan Blow Clips, 2026), at 0:13:35](https://www.youtube.com/watch?v=RIJtKO8Bywc&t=815s)
40. <a id="ref-40"></a>[Jonathan Blow on Why C's Declaration Syntax Is a Mess (Jonathan Blow Clips, 2026), at 0:15:17](https://www.youtube.com/watch?v=RIJtKO8Bywc&t=917s)
41. <a id="ref-41"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 5:36:43](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=20203s)
42. <a id="ref-42"></a>[Programming: Compiler stuff, on not enough sleep. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:36:01](https://www.youtube.com/watch?v=gwwHZflJ13o&t=2161s)
43. <a id="ref-43"></a>[Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:59:55](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=3595s)
44. <a id="ref-44"></a>[r/Jai threads (yanchith, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38sf7/)
45. <a id="ref-45"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:50:34](https://www.youtube.com/watch?v=Hc54pB7IXak&t=6634s)
46. <a id="ref-46"></a>[Jonathan Blow on Metaprogramming (Jonathan Blow Clips, 2026), at 0:04:15](https://www.youtube.com/watch?v=0lGSTBqJ2nM&t=255s)
47. <a id="ref-47"></a>[Late Night Compiler Tweaks (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:58:21](https://www.youtube.com/watch?v=-U76rEVymZE&t=3501s)
48. <a id="ref-48"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:37:34](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27454s)
49. <a id="ref-49"></a>[Compiler Work. (sorry for fake news, marathon is Sunday, not today). (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:10:36](https://www.youtube.com/watch?v=juXdhS_erNQ&t=7836s)
50. <a id="ref-50"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:01:19](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=25279s)
51. <a id="ref-51"></a>[Demo: Bounds check, here strings, overloading. (Jonathan Blow, 2015), at 1:21:21](https://www.youtube.com/watch?v=4h-0Sc2jK88&t=4881s)
52. <a id="ref-52"></a>[#char directive, starting on ? operator (Jonathan Blow, 2015), at 1:08:48](https://www.youtube.com/watch?v=XJsgTjxSCcc&t=4128s)
53. <a id="ref-53"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 9:12:09](https://www.youtube.com/watch?v=RWQhXr24vr8&t=33129s)
54. <a id="ref-54"></a>[#char directive, starting on ? operator (Jonathan Blow, 2015), at 1:09:59](https://www.youtube.com/watch?v=XJsgTjxSCcc&t=4199s)
55. <a id="ref-55"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 0:55:50](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=3350s)
56. <a id="ref-56"></a>[Compiler Q\&A, September 2024 (Jonathan Blow, 2024), at 2:05:27](https://www.youtube.com/watch?v=LPdMNsL5MgI&t=7527s)
57. <a id="ref-57"></a>[The power and simplicity of Jai (Valigo, 2026), at 0:32:43](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=1963s)
58. <a id="ref-58"></a>[Improve Compiler Libraries (UNOFFICIAL Jonathan Blow stream archive, 2020), at 5:50:26](https://www.youtube.com/watch?v=LwXqaiSI-1Y&t=21026s)
59. <a id="ref-59"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:06:40](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=400s)
60. <a id="ref-60"></a>[Documentholio (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:56:42](https://www.youtube.com/watch?v=f9VZpoRsq_Q&t=10602s)
61. <a id="ref-61"></a>[Game Programming: Bard Situation (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:09:32](https://www.youtube.com/watch?v=IKhtfalenr4&t=572s)
62. <a id="ref-62"></a>[Programming: Ocean Antics (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:50:05](https://www.youtube.com/watch?v=0lzLYyagy20&t=13805s)
63. <a id="ref-63"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:35:20](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2120s)
64. <a id="ref-64"></a>[Livestream: Hotloaded Variable-Tweak File (Jonathan Blow, 2017), at 2:36:04](https://www.youtube.com/watch?v=Fl3CV7L6faQ&t=9364s)
65. <a id="ref-65"></a>[The Bugsnax is a little old place where (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:18:13](https://www.youtube.com/watch?v=T-zZoQMHNQc&t=1093s)
66. <a id="ref-66"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:06:03](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=363s)
67. <a id="ref-67"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:11:39](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=699s)
68. <a id="ref-68"></a>[Animation Blending Improvement 1 (Jonathan Blow, 2017), at 0:19:26](https://www.youtube.com/watch?v=DKL-8EmqoIU&t=1166s)
69. <a id="ref-69"></a>[Blast Processing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:02:02](https://www.youtube.com/watch?v=ok-4_Ybu150&t=122s)
70. <a id="ref-70"></a>[Game Engine Programming Animation Stuff (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:27:16](https://www.youtube.com/watch?v=LPN1uQoyNFU&t=1636s)
71. <a id="ref-71"></a>[This is better than TempleOS (Tsoding Daily, 2024), at 1:34:00](https://www.youtube.com/watch?v=1PMf3FrFGD4&t=5640s)
72. <a id="ref-72"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 6:24:09](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=23049s)
73. <a id="ref-73"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:21:20](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=1280s)
74. <a id="ref-74"></a>[Super Stream Sunday: Compiler Debugging (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:50:44](https://www.youtube.com/watch?v=dKqujbVGvFM&t=3044s)
75. <a id="ref-75"></a>[AI, jai, and the Future of Programming (Valentin Ignatev, 2026), at 0:36:54](https://www.youtube.com/watch?v=oa5hJ4bTCoc&t=2214s)
76. <a id="ref-76"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:52:39](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=3159s)
77. <a id="ref-77"></a>[Overtime Contingency Protocol (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:17:10](https://www.youtube.com/watch?v=2wBWC1FsueQ&t=4630s)
78. <a id="ref-78"></a>[Even Amazon can't lay me off and prevent me from working on native Linux applications in Jai (Valigo, 2025), at 1:53:43](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=6823s)
79. <a id="ref-79"></a>[Night Time Compiler Crash Fixes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:42:00](https://www.youtube.com/watch?v=2DoZXOuuTXw&t=6120s)
80. <a id="ref-80"></a>[Compiler Debugging and Simplification (nov 27 b) (Jonathan Blow, 2017), at 0:29:30](https://www.youtube.com/watch?v=3XyeMB_FE6g&t=1770s)
81. <a id="ref-81"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:56:13](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=10573s)

---

Source: [`docs/spec/expressions/operators.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/expressions/operators.md), published with its references linked.
