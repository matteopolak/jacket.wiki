Operators, precedence and the conditional expression [`ifx`](Spec-Control-flow#ifx).

[Spec](Spec) › [Expressions and operators](Spec#expressions-and-operators) › Operators and expressions

## Operator declarations

Programmers may introduce operators of their own. The parser classifies each operator occurrence as unary or binary and selects the matching operator. Operators are lowered to procedure calls, and the compiler can choose an implementation based on the types of the operands.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Named infix operators

An arbitrary identifier can be used as an infix operator once it is quoted in the required way. A named infix operator takes a single tick in its syntax. A binary infix operator may also be written as an operator name in single quotes between its two operands.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

## Operand checks

Binary operators check their operands peer to peer, so the literal in `mask = 1` is checked against the type of `mask`. Division with a `U8` and an `S64` operand implicitly upcasts the `U8` operand to `S64` before dividing. For the minus operator, the compiler checks the signedness of the operands strictly. A binary operator that the compiler does not support is reported as an error, and a mismatch between the arguments of `operator +` is reported as an error. A declaration cannot be the right operand of a binary operator, and the parser reports an error when one appears.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

## Operator overloading

The compile-time `operator*` derives the unit of its returned `Quantity` from the types of both operands. An overloaded `operator +` declaration may take `#symmetric` after its parameter list. An overloaded operator may take a type parameter, and its return type may be that same parameter.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

```jai
operator+ :: (a: $Q1/Quantity, b: Q1) -> Q1 { return .{a.value+b.value}; }
```

Overloading the assignment operator `=` is not permitted, and the compiler does not allow overloading the dot operator. Overloading `operator ()` has no implementation at present. Code that uses an `operator *` overload for a type without one is reported as an error.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## Assignment operators

Without a user definition of `operator *=`, the compiler falls back to `operator *` and then an implicit assignment. The compound `||=` evaluates its right-hand expression only when the left side requires it.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

```jai
dragging ||= maybe_drag_ghost(*red_ghost);
```

## Arithmetic

Runtime arithmetic is unchecked by default, and overflow checks for binary `+`, `-` and `*` are disabled by default and can be enabled in the compiler. With checks on, generated code tests results at run time and invokes the overflow handler once a value exceeds its type. Overflow detection applies to all types, back ends and supported operations. Assigning `.FATAL` to `options.arithmetic_overflow_check` makes an arithmetic overflow panic at run time.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup>

```jai
options.arithmetic_overflow_check = .FATAL;
```

## Addition, concatenation and increment

The addition operator applies to numbers and does not apply to strings. Jai has no string concatenation operator. Jai has no increment operator and no decrement operator, so `++` and `--` are not part of the language.<sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup>

## Equality

The language does not generate `==` for structs: comparing two structs needs an `operator ==` for them, and without one it is an error. Arrays cannot be compared with `==` at all.<sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup>

## Boolean and logical operators

Boolean operators use short-circuit evaluation. Logical operators test each operand for truth on its own. `!` tests a number, a pointer or a string directly, with no cast to `bool`. An overloaded `!` may turn a struct into a boolean, and the overload's return type must be `bool`.<sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

## Rotations

The language provides bitwise rotate operators. A rotation is valid when its amount exceeds the word size.<sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

## Constant expressions

Constant expressions are always evaluated at compile time. A unary or binary operator applied to constants yields a constant.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup>

## Addresses and pointers

Taking an address uses a star attached to the operand, not one attached to the declaration. The compiler supplies storage automatically for some values whose address is taken. Applying the address operator to a field of a global struct, or to a struct literal, gives a pointer that is constant at compile time.<sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup>

The unary `*` also applies to types, not only to values. The postfix `.*` operator is unary. The older prefix form `<<p` still works but is deprecated and produces a warning; write `p.*`.<sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup>

## Pointer arithmetic and casts

Arithmetic on pointers is supported. Adding or subtracting a constant from a pointer is treated as a constant. A pointer written as the right operand of `+` is rejected as incorrect pointer arithmetic. A pointer to `Bar` converts to a pointer to `Foo` when all of `Foo`'s fields appear first in `Bar`'s struct.<sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup><sup>[\[57\]](#ref-57)</sup>

## Member access and subscripts

The dot operator reaches members through a pointer, and the language has no separate arrow operator. A dot whose right side is a field name accesses a field and does not by itself make the expression a dereference. The dot operator may be applied to a namespace. Array subscripts accept enum values as indices.<sup>[\[58\]](#ref-58)</sup><sup>[\[59\]](#ref-59)</sup><sup>[\[60\]](#ref-60)</sup><sup>[\[61\]](#ref-61)</sup>

## Comma operator

In a comma-separated assignment, each target may be any expression, such as an array element. A variable cannot be declared within the comma operator. Within an argument list, the comma operator sets the context for the duration of the call, the same effect as pushing that context by hand. End users cannot give operators new comma modifiers.<sup>[\[62\]](#ref-62)</sup><sup>[\[63\]](#ref-63)</sup><sup>[\[64\]](#ref-64)</sup><sup>[\[65\]](#ref-65)</sup>

## Precedence and associativity

Almost all operators are left-associative, and the parser has no right-associative operators. Parentheses override the evaluation order, so the enclosed expressions are evaluated first. Parentheses are not required around every subexpression. A cast binds more loosely than a bit shift, and more loosely than `&`. Precedence 10 belongs to the dot operator in its binary form.<sup>[\[66\]](#ref-66)</sup><sup>[\[67\]](#ref-67)</sup><sup>[\[68\]](#ref-68)</sup><sup>[\[69\]](#ref-69)</sup><sup>[\[70\]](#ref-70)</sup><sup>[\[71\]](#ref-71)</sup>

```jai
x.y
```

## See also

- [Comparison and assignment](Spec-Comparison-and-assignment)
- [Bitwise operators and shifts](Spec-Bitwise-operators-and-shifts)
- [Operator overloading](Spec-Operator-overloading)
- [or_else and or_return](Spec-or_else-and-or_return)
- [Keyword index](Spec-Keyword-index)
- [Directive index](Spec-Directive-index)
- [Operator index](Spec-Operator-index)
- [Symbol index](Spec-Symbol-index)

## References

1. <a id="ref-1"></a>[Livestream: Hotloaded Variable-Tweak File (Jonathan Blow, 2017), at 2:36:04](https://www.youtube.com/watch?v=Fl3CV7L6faQ&t=9364s)
2. <a id="ref-2"></a>[Happy Fun Compiler Bug Time (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:18:30](https://www.youtube.com/watch?v=dzhmIyyZ7XE&t=4710s)
3. <a id="ref-3"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:06:03](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=363s)
4. <a id="ref-4"></a>[Hammering on Font Code - 1 / 2 (Jonathan Blow, 2015), at 0:36:19](https://www.youtube.com/watch?v=f1Ljrpee6IU&t=2179s)
5. <a id="ref-5"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:29:49](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=1789s)
6. <a id="ref-6"></a>[Big Compiler Refactor (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:11:28](https://www.youtube.com/watch?v=eQouWcMqEoE&t=7888s)
7. <a id="ref-7"></a>[Super Stream Sunday: Compiler Debugging (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:50:44](https://www.youtube.com/watch?v=dKqujbVGvFM&t=3044s)
8. <a id="ref-8"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:21:20](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=1280s)
9. <a id="ref-9"></a>[r/Jai threads (DustinGadal, 2023), line 98](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/)
10. <a id="ref-10"></a>[Compiler Programming: Polymorphisthmus (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:46:06](https://www.youtube.com/watch?v=cuQ2Ity88Ag&t=2766s)
11. <a id="ref-11"></a>[Metaprogramming stuff. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:10:15](https://www.youtube.com/watch?v=c0y6oym1U_Y&t=7815s)
12. <a id="ref-12"></a>[Even Amazon can't lay me off and prevent me from working on native Linux applications in Jai (Valigo, 2025), at 1:53:43](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=6823s)
13. <a id="ref-13"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 6:24:09](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=23049s)
14. <a id="ref-14"></a>[Night Time Compiler Crash Fixes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:42:00](https://www.youtube.com/watch?v=2DoZXOuuTXw&t=6120s)
15. <a id="ref-15"></a>[Overtime Contingency Protocol (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:17:10](https://www.youtube.com/watch?v=2wBWC1FsueQ&t=4630s)
16. <a id="ref-16"></a>[Blast Processing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:02:02](https://www.youtube.com/watch?v=ok-4_Ybu150&t=122s)
17. <a id="ref-17"></a>[AI, jai, and the Future of Programming (Valentin Ignatev, 2026), at 0:36:54](https://www.youtube.com/watch?v=oa5hJ4bTCoc&t=2214s)
18. <a id="ref-18"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:36:40](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=2200s)
19. <a id="ref-19"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:52:39](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=3159s)
20. <a id="ref-20"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:52:57](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=3177s)
21. <a id="ref-21"></a>[Animation Blending Improvement 1 (Jonathan Blow, 2017), at 0:19:26](https://www.youtube.com/watch?v=DKL-8EmqoIU&t=1166s)
22. <a id="ref-22"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:11:39](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=699s)
23. <a id="ref-23"></a>[Harvey Dent, can we trust him? (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:55:12](https://www.youtube.com/watch?v=T45_0H727_4&t=10512s)
24. <a id="ref-24"></a>[Morning Compiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:44:45](https://www.youtube.com/watch?v=K5874b09sVY&t=2685s)
25. <a id="ref-25"></a>[Going over Sokoban looking at arithmetic overflows... (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:07:15](https://www.youtube.com/watch?v=t0ZewyXHmmw&t=4035s)
26. <a id="ref-26"></a>[I \*hate\* the x86 instruction encoding... (UNOFFICIAL Jonathan Blow stream archive, 2023), at 3:14:48](https://www.youtube.com/watch?v=1J29gpd8lP4&t=11688s)
27. <a id="ref-27"></a>[Morning Compiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:32:46](https://www.youtube.com/watch?v=K5874b09sVY&t=9166s)
28. <a id="ref-28"></a>[Creating Tests, Patriotically (tired late night) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:20:55](https://www.youtube.com/watch?v=5Z4tsESuURo&t=1255s)
29. <a id="ref-29"></a>[Creating Tests, Patriotically (tired late night) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:31:14](https://www.youtube.com/watch?v=5Z4tsESuURo&t=1874s)
30. <a id="ref-30"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:29:44](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1784s)
31. <a id="ref-31"></a>[Super Stream Sunday: Launcher Box (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:47:12](https://www.youtube.com/watch?v=FduMy4UB9yA&t=6432s)
32. <a id="ref-32"></a>[Super Stream Sunday: Launcher Box 2 (Jonathan Blow, 2018), at 1:44:06](https://www.youtube.com/watch?v=8WRXIveOQm4&t=6246s)
33. <a id="ref-33"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:29:13](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1753s)
34. <a id="ref-34"></a>[Compiler Work (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:13:08](https://www.youtube.com/watch?v=yP3Me4LzEik&t=7988s)
35. <a id="ref-35"></a>[We have been kicking compiler butt; let's do a little more ... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:46:33](https://www.youtube.com/watch?v=aD9gdTr98YU&t=2793s)
36. <a id="ref-36"></a>[Late Night Compiler Fixprovements (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:07:57](https://www.youtube.com/watch?v=nnEyR5DleQs&t=7677s)
37. <a id="ref-37"></a>[Treemap Viewer, part 5 (Jonathan Blow, 2023), at 0:01:25](https://www.youtube.com/watch?v=xNZr6wqm3Ik&t=85s)
38. <a id="ref-38"></a>[Game Engine Programming: Animation Playback (part 1) (Jonathan Blow, 2017), at 1:11:49](https://www.youtube.com/watch?v=wys4hGQTFvo&t=4309s)
39. <a id="ref-39"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:05:22](https://www.youtube.com/watch?v=BFSemTDX9Go&t=322s)
40. <a id="ref-40"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:34:54](https://www.youtube.com/watch?v=yO6vyTKXBoE&t=12894s)
41. <a id="ref-41"></a>[Making GAINS. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:01:10](https://www.youtube.com/watch?v=xAadhTR8P7g&t=7270s)
42. <a id="ref-42"></a>[AI, jai, and the Future of Programming (Valentin Ignatev, 2026), at 0:36:31](https://www.youtube.com/watch?v=oa5hJ4bTCoc&t=2191s)
43. <a id="ref-43"></a>[Programming: Night-Time Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:37:21](https://www.youtube.com/watch?v=XmmAYPxT3vo&t=9441s)
44. <a id="ref-44"></a>[Compiler Pro Gramming: Various Operator Stuff (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:30:50](https://www.youtube.com/watch?v=DnzHZHzRJq8&t=1850s)
45. <a id="ref-45"></a>[Late Night Compiler Tweaks (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:58:21](https://www.youtube.com/watch?v=-U76rEVymZE&t=3501s)
46. <a id="ref-46"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:37:34](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27454s)
47. <a id="ref-47"></a>[Compiler Work. (sorry for fake news, marathon is Sunday, not today). (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:10:36](https://www.youtube.com/watch?v=juXdhS_erNQ&t=7836s)
48. <a id="ref-48"></a>[Jonathan Blow on Why C's Declaration Syntax Is a Mess (Jonathan Blow Clips, 2026), at 0:13:35](https://www.youtube.com/watch?v=RIJtKO8Bywc&t=815s)
49. <a id="ref-49"></a>[Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:59:55](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=3595s)
50. <a id="ref-50"></a>[Programming: Compiler stuff, on not enough sleep. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:36:01](https://www.youtube.com/watch?v=gwwHZflJ13o&t=2161s)
51. <a id="ref-51"></a>[Jonathan Blow on Metaprogramming (Jonathan Blow Clips, 2026), at 0:04:15](https://www.youtube.com/watch?v=0lGSTBqJ2nM&t=255s)
52. <a id="ref-52"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 5:36:43](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=20203s)
53. <a id="ref-53"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 1:05:35](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=3935s)
54. <a id="ref-54"></a>[r/Jai threads (yanchith, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38sf7/)
55. <a id="ref-55"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:01:19](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=25279s)
56. <a id="ref-56"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:50:34](https://www.youtube.com/watch?v=Hc54pB7IXak&t=6634s)
57. <a id="ref-57"></a>[The power and simplicity of Jai (Valigo, 2026), at 0:32:43](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=1963s)
58. <a id="ref-58"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 9:12:09](https://www.youtube.com/watch?v=RWQhXr24vr8&t=33129s)
59. <a id="ref-59"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 0:55:50](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=3350s)
60. <a id="ref-60"></a>[#char directive, starting on ? operator (Jonathan Blow, 2015), at 1:09:59](https://www.youtube.com/watch?v=XJsgTjxSCcc&t=4199s)
61. <a id="ref-61"></a>[Compiler Q\&A, September 2024 (Jonathan Blow, 2024), at 2:05:27](https://www.youtube.com/watch?v=LPdMNsL5MgI&t=7527s)
62. <a id="ref-62"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:35:20](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2120s)
63. <a id="ref-63"></a>[Programming: Ocean Antics (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:50:05](https://www.youtube.com/watch?v=0lzLYyagy20&t=13805s)
64. <a id="ref-64"></a>[Documentholio (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:56:42](https://www.youtube.com/watch?v=f9VZpoRsq_Q&t=10602s)
65. <a id="ref-65"></a>[Game Programming: Bard Situation (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:09:32](https://www.youtube.com/watch?v=IKhtfalenr4&t=572s)
66. <a id="ref-66"></a>[r/Jai threads (dunkelziffer42, 2024)](https://www.reddit.com/r/Jai/comments/1ac8mym/leftassociative_exponentiation/)
67. <a id="ref-67"></a>[Discussion with Casey Muratori about how easy precedence is... (Jonathan Blow, 2024), at 1:01:56](https://www.youtube.com/watch?v=fIPO4G42wYE&t=3716s)
68. <a id="ref-68"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:38:33](https://www.youtube.com/watch?v=BFSemTDX9Go&t=2313s)
69. <a id="ref-69"></a>[Advent of Code 2021 - Day 5 (Jai) - Arrays are better than Hashmaps! (onelivesleft, 2021), at 0:46:31](https://www.youtube.com/watch?v=nxU9ihdxC-8&t=2791s)
70. <a id="ref-70"></a>[Improve Compiler Libraries (UNOFFICIAL Jonathan Blow stream archive, 2020), at 5:50:26](https://www.youtube.com/watch?v=LwXqaiSI-1Y&t=21026s)
71. <a id="ref-71"></a>[#char directive, starting on ? operator (Jonathan Blow, 2015), at 1:08:48](https://www.youtube.com/watch?v=XJsgTjxSCcc&t=4128s)

---

Generated from [`docs/language/operators.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/operators.md).
