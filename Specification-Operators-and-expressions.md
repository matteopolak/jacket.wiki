[Specification](Specification) › [Expressions and operators](Specification#expressions-and-operators) › Operators and expressions

Operators, precedence and the conditional expression [`ifx`](Specification-Control-flow#ifx).

## Available operators

Increment and decrement operators are absent from the language, so `++` and `--` are not defined. The `+` operator applies to numeric operands and not to strings, and no string concatenation operator exists. The `?` operator is not implemented.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Declaring and overloading operators

Programmers can declare their own operators, and each operator use is rewritten as a call to a procedure. The compiler can select an operator based on the types of its operands. The compiler does not allow overloading `operator .`.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

A binary infix operator can be written as an operator name in single quotes placed between its two operands. Arbitrary identifiers can occupy the same infix position when quoted in that way.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

Operator `*` overloads are symmetric, and an `operator +` declaration may place `#symmetric` after its parameter list. The example shows where `#symmetric` appears in such a declaration.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

```jai
operator + :: (a: Velocity3, b: Position3) #symmetric (
```

## Unary and binary operators

An operator is classed as unary or binary by the parser, which then picks the matching operator. Unary operators do not apply to operations.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

## Precedence, associativity and grouping

Almost all operators are left-associative, and no operator is right-associative. Casts bind less tightly than bit shifts and less tightly than `&`. The unary `-` operator has a precedence chosen to avoid unintuitive, error-prone grouping.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

Parentheses change evaluation order by forcing the enclosed expression to be evaluated first. Code does not need parentheses around every expression.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

## Member access and subscripts

Written as `x.y`, the dot is a binary operator whose precedence is 10. It also accesses members through a pointer, and the language has no separate arrow operator. It can be applied to a namespace, and the array subscript operator accepts enum values as indices.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

## Casts

A type is recognized in an expression position as well as in a type-expression position. A pointer to `Bar` converts to a pointer to `Foo` if `Bar` begins with every field `Foo` has.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup>

## Arithmetic

Integer division truncates its quotient. In a division whose operands are `U8` and `S64`, the `U8` operand is converted to `S64` before the division takes place. For the minus operator, the compiler applies a strict signedness check to its operands.<sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

Binary operators are type-checked peer-to-peer, so a literal can be checked against `mask` when assigning `mask = 1`. Numeric operations apply to pointers. The compiler treats adding a constant to a pointer, or subtracting one, as a constant. A pointer appearing as the right operand of `+` causes the compiler to flag incorrect pointer arithmetic.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup>

Bitwise rotation operators exist in Jai. A rotation whose amount exceeds the word size is valid.<sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup>

## Equality and comparison

No overloaded `==` is invoked for struct or array operands. Jai does not generate `==` for struct types automatically. Comparing a `float64` left operand with an `int` right operand is an error.<sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup>

## Boolean and logical operators

Boolean operators short-circuit, so the right operand is evaluated only when the left operand does not determine the result. The compound form `||=` follows the same rule. The example shows a `||=` assignment in which the right-hand call runs only when it is needed.<sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup>

```jai
dragging ||= maybe_drag_ghost(*red_ghost);
```

Logical operators test each operand independently for truth. Using `not` on a value needs a cast to `bool`. When `!` is overloaded to turn a value into a boolean, the result type is required to be `bool`.<sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup>

## Assignment and the comma operator

Overloading `=` is not permitted. If `*=` has no definition for a type, the compiler falls back to `*` and then performs an implicit assignment.<sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup>

Procedure calls accept the `,,` operator. Inside an argument list, the comma operator changes the context for the call's duration, equivalent to pushing a context manually. A variable declaration is not permitted within the comma operator. Users cannot create additional comma modifiers for operators. On the left of a comma-separated assignment, expressions of any complexity are allowed, including array elements.<sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup>

## Constant expressions

Constant expressions are evaluated at compile time, and the language guarantees this. The sum `3 + 5` is evaluated at compile time, so it stands for the same constant as `8`. An operation on constants, whether unary or binary, yields a constant. Rotate operators are not usable in constant expressions.<sup>[\[57\]](#ref-57)</sup><sup>[\[58\]](#ref-58)</sup><sup>[\[59\]](#ref-59)</sup><sup>[\[60\]](#ref-60)</sup>

During type checking, the compiler evaluates constant expressions and reduces them, so no code is generated for those that reduce at compile time. Code placed in an expression scope executes during compilation.<sup>[\[61\]](#ref-61)</sup><sup>[\[62\]](#ref-62)</sup>

## Addresses and pointers

A star applied to an expression yields that expression's address, and a star in a declaration does not. A unary star also serves as a type operator, in addition to acting on values. Storage is created automatically by the compiler for certain values when their address is taken.<sup>[\[63\]](#ref-63)</sup><sup>[\[64\]](#ref-64)</sup><sup>[\[65\]](#ref-65)</sup>

The earlier unary dereference operator for pointers is an error. A pointer to a global struct's member, or to a struct literal, is a compile-time constant.<sup>[\[66\]](#ref-66)</sup><sup>[\[67\]](#ref-67)</sup>

## Arithmetic overflow

Runtime arithmetic operations are not checked by default. Overflow checking can be turned on, and when it is, the compiler instruments binary `+`, `-` and `*`. The emitted check may call the overflow handler whenever a result cannot be represented in the type. Overflow detection applies to every type, every back end, and every supported operation.<sup>[\[68\]](#ref-68)</sup><sup>[\[69\]](#ref-69)</sup><sup>[\[70\]](#ref-70)</sup><sup>[\[71\]](#ref-71)</sup><sup>[\[72\]](#ref-72)</sup>

Assigning `.FATAL` to `arithmetic_overflow_check` makes an overflow panic during program execution. The example shows the assignment that enables this.<sup>[\[73\]](#ref-73)</sup>

```jai
options.arithmetic_overflow_check = .FATAL;
```

An unsigned 8-bit value at its highest overflows when one is added to it. The example shows the addition that produces this overflow.<sup>[\[73\]](#ref-73)</sup>

```jai
x := highest + 1;
```

## Errors

A declaration used as the right operand of a binary operator is a parse error. A code declaration is classed as an expression rather than a root expression. Except for declarations and certain directives, a top-level expression is rejected as illegal.<sup>[\[74\]](#ref-74)</sup><sup>[\[75\]](#ref-75)</sup><sup>[\[76\]](#ref-76)</sup>

An imperative expression placed in a data scope is an error. A binary operator that the compiler does not support is an error. Passing mismatched argument types to `+` is an error. An `operator *` overload used on a type where none is defined is an error.<sup>[\[77\]](#ref-77)</sup><sup>[\[78\]](#ref-78)</sup><sup>[\[79\]](#ref-79)</sup><sup>[\[80\]](#ref-80)</sup>

## See also

- [Comparison and assignment](Specification-Comparison-and-assignment)
- [Bitwise operators and shifts](Specification-Bitwise-operators-and-shifts)
- [Operator overloading](Specification-Operator-overloading)
- [or_else and or_return](Specification-or_else-and-or_return)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:29:13](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1753s)
2. <a id="ref-2"></a>[Compiler Work (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:13:08](https://www.youtube.com/watch?v=yP3Me4LzEik&t=7988s)
3. <a id="ref-3"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:29:44](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1784s)
4. <a id="ref-4"></a>[Super Stream Sunday: Launcher Box (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:47:12](https://www.youtube.com/watch?v=FduMy4UB9yA&t=6432s)
5. <a id="ref-5"></a>[Dank Compiler Improvement Memes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:18:21](https://www.youtube.com/watch?v=A3qFlth_Y8I&t=15501s)
6. <a id="ref-6"></a>[Happy Fun Compiler Bug Time (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:18:30](https://www.youtube.com/watch?v=dzhmIyyZ7XE&t=4710s)
7. <a id="ref-7"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:06:03](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=363s)
8. <a id="ref-8"></a>[Hammering on Font Code - 1 / 2 (Jonathan Blow, 2015), at 0:36:19](https://www.youtube.com/watch?v=f1Ljrpee6IU&t=2179s)
9. <a id="ref-9"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:52:39](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=3159s)
10. <a id="ref-10"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:21:20](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=1280s)
11. <a id="ref-11"></a>[Big Compiler Refactor (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:11:28](https://www.youtube.com/watch?v=eQouWcMqEoE&t=7888s)
12. <a id="ref-12"></a>[This is better than TempleOS (Tsoding Daily, 2024), at 1:34:00](https://www.youtube.com/watch?v=1PMf3FrFGD4&t=5640s)
13. <a id="ref-13"></a>[Game Engine Programming Animation Stuff (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:27:16](https://www.youtube.com/watch?v=LPN1uQoyNFU&t=1636s)
14. <a id="ref-14"></a>[Blast Processing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:02:02](https://www.youtube.com/watch?v=ok-4_Ybu150&t=122s)
15. <a id="ref-15"></a>[The Bugsnax is a little old place where (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:18:13](https://www.youtube.com/watch?v=T-zZoQMHNQc&t=1093s)
16. <a id="ref-16"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:29:49](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=1789s)
17. <a id="ref-17"></a>[Harvey Dent, can we trust him? (11) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:59:47](https://www.youtube.com/watch?v=lg0PA2vOlUI&t=3587s)
18. <a id="ref-18"></a>[r/Jai threads (dunkelziffer42, 2024)](https://www.reddit.com/r/Jai/comments/1ac8mym/leftassociative_exponentiation/)
19. <a id="ref-19"></a>[Discussion with Casey Muratori about how easy precedence is... (Jonathan Blow, 2024), at 1:01:56](https://www.youtube.com/watch?v=fIPO4G42wYE&t=3716s)
20. <a id="ref-20"></a>[Improve Compiler Libraries (UNOFFICIAL Jonathan Blow stream archive, 2020), at 5:50:26](https://www.youtube.com/watch?v=LwXqaiSI-1Y&t=21026s)
21. <a id="ref-21"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:06:40](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=400s)
22. <a id="ref-22"></a>[Rescuing Sidney Coleman from Purgatory (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:47:12](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=10032s)
23. <a id="ref-23"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:38:33](https://www.youtube.com/watch?v=BFSemTDX9Go&t=2313s)
24. <a id="ref-24"></a>[Advent of Code 2021 - Day 5 (Jai) - Arrays are better than Hashmaps! (onelivesleft, 2021), at 0:46:31](https://www.youtube.com/watch?v=nxU9ihdxC-8&t=2791s)
25. <a id="ref-25"></a>[#char directive, starting on ? operator (Jonathan Blow, 2015), at 1:08:48](https://www.youtube.com/watch?v=XJsgTjxSCcc&t=4128s)
26. <a id="ref-26"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 9:12:09](https://www.youtube.com/watch?v=RWQhXr24vr8&t=33129s)
27. <a id="ref-27"></a>[#char directive, starting on ? operator (Jonathan Blow, 2015), at 1:09:59](https://www.youtube.com/watch?v=XJsgTjxSCcc&t=4199s)
28. <a id="ref-28"></a>[Compiler Q\&A, September 2024 (Jonathan Blow, 2024), at 2:05:27](https://www.youtube.com/watch?v=LPdMNsL5MgI&t=7527s)
29. <a id="ref-29"></a>[Rewriting the Dependency System (Jonathan Blow, 2015), at 0:40:35](https://www.youtube.com/watch?v=4q0cgjXhhTo&t=2435s)
30. <a id="ref-30"></a>[The power and simplicity of Jai (Valigo, 2026), at 0:32:43](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=1963s)
31. <a id="ref-31"></a>[Systems programming On Linux with Jai, test runner edition (Valigo, 2025), at 1:01:31](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=3691s)
32. <a id="ref-32"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:29:05](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1745s)
33. <a id="ref-33"></a>[Compiler Programming: Polymorphisthmus (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:46:06](https://www.youtube.com/watch?v=cuQ2Ity88Ag&t=2766s)
34. <a id="ref-34"></a>[Metaprogramming stuff. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:10:15](https://www.youtube.com/watch?v=c0y6oym1U_Y&t=7815s)
35. <a id="ref-35"></a>[r/Jai threads (DustinGadal, 2023), line 98](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/)
36. <a id="ref-36"></a>[r/Jai threads (yanchith, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38sf7/)
37. <a id="ref-37"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:01:19](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=25279s)
38. <a id="ref-38"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:50:34](https://www.youtube.com/watch?v=Hc54pB7IXak&t=6634s)
39. <a id="ref-39"></a>[Programming: Night-Time Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:37:21](https://www.youtube.com/watch?v=XmmAYPxT3vo&t=9441s)
40. <a id="ref-40"></a>[Compiler Pro Gramming: Various Operator Stuff (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:30:50](https://www.youtube.com/watch?v=DnzHZHzRJq8&t=1850s)
41. <a id="ref-41"></a>[Late Night Compiler Fixprovements (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:07:57](https://www.youtube.com/watch?v=nnEyR5DleQs&t=7677s)
42. <a id="ref-42"></a>[Treemap Viewer, part 5 (Jonathan Blow, 2023), at 0:01:25](https://www.youtube.com/watch?v=xNZr6wqm3Ik&t=85s)
43. <a id="ref-43"></a>[Game Engine Programming: Animation Playback (part 1) (Jonathan Blow, 2017), at 1:11:49](https://www.youtube.com/watch?v=wys4hGQTFvo&t=4309s)
44. <a id="ref-44"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:05:22](https://www.youtube.com/watch?v=BFSemTDX9Go&t=322s)
45. <a id="ref-45"></a>[Harvey Dent, can we trust him? (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:55:12](https://www.youtube.com/watch?v=T45_0H727_4&t=10512s)
46. <a id="ref-46"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:34:54](https://www.youtube.com/watch?v=yO6vyTKXBoE&t=12894s)
47. <a id="ref-47"></a>[Making GAINS. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:01:10](https://www.youtube.com/watch?v=xAadhTR8P7g&t=7270s)
48. <a id="ref-48"></a>[AI, jai, and the Future of Programming (Valentin Ignatev, 2026), at 0:36:31](https://www.youtube.com/watch?v=oa5hJ4bTCoc&t=2191s)
49. <a id="ref-49"></a>[AI, jai, and the Future of Programming (Valentin Ignatev, 2026), at 0:36:54](https://www.youtube.com/watch?v=oa5hJ4bTCoc&t=2214s)
50. <a id="ref-50"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:36:40](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=2200s)
51. <a id="ref-51"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:11:39](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=699s)
52. <a id="ref-52"></a>[Macrodata Refinement (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:08:06](https://www.youtube.com/watch?v=0CU_f43ETD8&t=7686s)
53. <a id="ref-53"></a>[Documentholio (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:56:42](https://www.youtube.com/watch?v=f9VZpoRsq_Q&t=10602s)
54. <a id="ref-54"></a>[Programming: Ocean Antics (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:50:05](https://www.youtube.com/watch?v=0lzLYyagy20&t=13805s)
55. <a id="ref-55"></a>[Game Programming: Bard Situation (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:09:32](https://www.youtube.com/watch?v=IKhtfalenr4&t=572s)
56. <a id="ref-56"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:35:20](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2120s)
57. <a id="ref-57"></a>[Late Night Compiler Tweaks (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:58:21](https://www.youtube.com/watch?v=-U76rEVymZE&t=3501s)
58. <a id="ref-58"></a>[Compiler Work. (sorry for fake news, marathon is Sunday, not today). (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:10:36](https://www.youtube.com/watch?v=juXdhS_erNQ&t=7836s)
59. <a id="ref-59"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:37:34](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27454s)
60. <a id="ref-60"></a>[Programming: Night-Time Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:37:01](https://www.youtube.com/watch?v=XmmAYPxT3vo&t=9421s)
61. <a id="ref-61"></a>[Programming: Compiler stuff, on not enough sleep. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:43:29](https://www.youtube.com/watch?v=gwwHZflJ13o&t=2609s)
62. <a id="ref-62"></a>[Demo: Bounds check, here strings, overloading. (Jonathan Blow, 2015), at 1:21:21](https://www.youtube.com/watch?v=4h-0Sc2jK88&t=4881s)
63. <a id="ref-63"></a>[Jonathan Blow on Why C's Declaration Syntax Is a Mess (Jonathan Blow Clips, 2026), at 0:13:35](https://www.youtube.com/watch?v=RIJtKO8Bywc&t=815s)
64. <a id="ref-64"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 5:36:43](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=20203s)
65. <a id="ref-65"></a>[Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:59:55](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=3595s)
66. <a id="ref-66"></a>[Jonathan Blow on Metaprogramming (Jonathan Blow Clips, 2026), at 0:04:15](https://www.youtube.com/watch?v=0lGSTBqJ2nM&t=255s)
67. <a id="ref-67"></a>[Programming: Compiler stuff, on not enough sleep. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:36:01](https://www.youtube.com/watch?v=gwwHZflJ13o&t=2161s)
68. <a id="ref-68"></a>[Morning Compiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:44:45](https://www.youtube.com/watch?v=K5874b09sVY&t=2685s)
69. <a id="ref-69"></a>[Going over Sokoban looking at arithmetic overflows... (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:07:15](https://www.youtube.com/watch?v=t0ZewyXHmmw&t=4035s)
70. <a id="ref-70"></a>[I \*hate\* the x86 instruction encoding... (UNOFFICIAL Jonathan Blow stream archive, 2023), at 3:14:48](https://www.youtube.com/watch?v=1J29gpd8lP4&t=11688s)
71. <a id="ref-71"></a>[Morning Compiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:32:46](https://www.youtube.com/watch?v=K5874b09sVY&t=9166s)
72. <a id="ref-72"></a>[Creating Tests, Patriotically (tired late night) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:20:55](https://www.youtube.com/watch?v=5Z4tsESuURo&t=1255s)
73. <a id="ref-73"></a>[Creating Tests, Patriotically (tired late night) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:31:14](https://www.youtube.com/watch?v=5Z4tsESuURo&t=1874s)
74. <a id="ref-74"></a>[Night Time Compiler Crash Fixes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:42:00](https://www.youtube.com/watch?v=2DoZXOuuTXw&t=6120s)
75. <a id="ref-75"></a>[Delivering Value to the People, by shipping beta 0.0.084 (kinda short stream, marathon tomorrow). (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:14:25](https://www.youtube.com/watch?v=NQcQptsMYw8&t=4465s)
76. <a id="ref-76"></a>[Compiler Debugging and Simplification (nov 27 b) (Jonathan Blow, 2017), at 0:29:30](https://www.youtube.com/watch?v=3XyeMB_FE6g&t=1770s)
77. <a id="ref-77"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:56:13](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=10573s)
78. <a id="ref-78"></a>[Even Amazon can't lay me off and prevent me from working on native Linux applications in Jai (Valigo, 2025), at 1:53:43](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=6823s)
79. <a id="ref-79"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 6:24:09](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=23049s)
80. <a id="ref-80"></a>[Animation Blending Improvement 1 (Jonathan Blow, 2017), at 0:19:26](https://www.youtube.com/watch?v=DKL-8EmqoIU&t=1166s)

---

Source: [`docs/spec/expressions/operators.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/expressions/operators.md), published with its references linked.
