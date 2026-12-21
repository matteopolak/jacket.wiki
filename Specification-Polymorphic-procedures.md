[Specification](Specification) › [Polymorphism](Specification#polymorphism) › Polymorphic procedures

Polymorphic procedures: `$` parameters, polymorphic types and values, return types.

## Declaration

### Polymorphic parameters

A `$` placed before a parameter name declares a polymorphic type parameter. An array parameter may be written `[]$T`. The declaration below has such an array parameter together with a `$func` parameter whose type refers to `T`.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

```jai
array_contains :: inline (array: []$T, user_var: $12, $func: (*T, T2) ) ()
```

### Constants scope and body

The constants block of a polymorphic procedure belongs to that procedure alone. It forms an extra scope placed above the argument, return, and body scopes. Every polymorphic procedure needs a body, and the compiler type-checks each one to confirm that it is present.<sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

### Return types

A trailing return type computes the return type from the parameter types. A type parameter introduced with `::` in the constants block is settled during compilation and can serve as a type inside the returns block.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

## Compile-time evaluation

### Detection

The compiler can determine a procedure's polymorphic status, but until the header is type-checked it may be unable to tell whether the procedure must be polymorphic. Metaprograms run at compile time can check a polymorphic procedure statically, although the types of the values it contains can be unknown.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

### Binding

Resolution of polymorphism happens during compilation, and the language has no runtime mechanism for it. A polymorphic procedure is lexically scoped, bound at compile time, and not generated at runtime. An uninstantiated polymorphic procedure is kept as data in memory rather than compiled into machine code. Polymorphs are semantic objects, not macros.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

### Code generation

A polymorphic procedure produces no code unless a call to it exists. Compilation of it cannot begin until its arguments are supplied, because the argument types determine the code to generate. Directives written inside it take no effect merely from its declaration.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

## Instantiation

### Copying

A call to a polymorphic procedure makes a copy of the procedure, or of the portion of it that matters, then writes values into the names of its constants block and infers the copy again. The instance is then fixed as a non-polymorphic procedure, which the compiler creates and type-checks. Specialization is performed fully at compile time.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

### Syntax tree copies

Instantiation works on a duplicate of the procedure's syntax tree, processing each copy for its own types rather than reparsing the source. Expressions whose resolution may differ under polymorphism are copied separately for each instance, because the name they use can resolve to a different symbol for each type.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

### Per-type instances

Each instantiation with a new type causes the whole procedure to be compiled again. Every instance is emitted as its own function, and all instances share one name. Each instance needs its own distinct set of arguments, and two instances of one procedure may have distinct types.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

### Matching

Matching types against a polymorphic procedure fixes its polymorphic variables, which are taken from those types. An instance is specialized for the types its call sites need. A type that has to be available while compiling is hard-coded into a generated version of the procedure.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup>

### Baking

Baking fixes a parameter inside the procedure and causes recompilation. One argument may be baked while the procedure stays polymorphic for other callers. Baking and call-time polymorphism are handled in a single phase.<sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup>

### Call-dependent versions

How a polymorphic procedure is called determines its type. A parameter may take an adaptable type in place of a concrete one. The call site selects the version a call uses, and whether an argument is a constant can change which version runs. Separate versions share no code at the level of machine instructions.<sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

### Identity

An instance is identified with an existing instance when their type blocks match. The type blocks of one procedure's instances have the same number of entries, in the same order, and corresponding slots carry matching names.<sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

## Resolution

### Overloads

Until an overload selects a polymorphic procedure as the closer match, the compiler holds it as a proposal, and the selected candidate alone is compiled. Resolving an overload that includes a polymorphic candidate takes extra checking. Checking an overload can require solving the procedure's polymorphism as part of resolving the call.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup>

### Nested matches

Nested polymorphic matches may need several passes, because a type can depend on types that remain unresolved. Polymorphic expressions may nest to arbitrary depth, and the compiler is intended to resolve them whenever a solution exists.<sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup>

### Solving before use

Polymorphic resolution happens at compile time, so each call must have all of its types determined when it finishes. Every polymorphic variable must be fixed before compiled code may use the procedure. Polymorph resolution assigns the type variables, yet it never verifies afterward that the instances agree.<sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup>

### Unknown types

A polymorphic expression is given a special type that marks its type as unknown. That marking moves upward until it reaches the procedure's outermost level.<sup>[\[53\]](#ref-53)</sup>

## Restrictions

### Foreign procedures and entry points

Neither a foreign procedure nor the entry point of a program may be polymorphic. Preload code cannot use polymorphism, since that code depends on data structures not yet compiled.<sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup>

### Runtime use

A polymorphic procedure is not legal as a runtime expression. It may not be stored in a runtime variable.<sup>[\[57\]](#ref-57)</sup><sup>[\[58\]](#ref-58)</sup>

### Operators and types

Binary math operators applied to polymorphic procedures are illegal. Declaring a polymorphic procedure type is forbidden.<sup>[\[59\]](#ref-59)</sup><sup>[\[60\]](#ref-60)</sup>

### Exports and metadata

Polymorphic procedures are exported by the compiler. Instantiation preserves the no-context status of a procedure. The argument count of a `VerArgs` procedure is not treated as a polymorphic variable.<sup>[\[61\]](#ref-61)</sup><sup>[\[62\]](#ref-62)</sup><sup>[\[63\]](#ref-63)</sup>

### Polymorphic variables

A polymorphic procedure works when its polymorphic variable sits at the top level. It does not work when that variable is inside another procedure.<sup>[\[64\]](#ref-64)</sup>

## Errors

### Unresolved calls

An attempt to call a procedure whose polymorphism is unresolved is an error, as is a procedure that remains polymorphic after instantiation. A procedure still polymorphic when compilation ends is reported as an error, because too few parameter definitions were given to make it fully specific. Instantiation that leaves some polymorph variables unsatisfied is also an error.<sup>[\[65\]](#ref-65)</sup><sup>[\[66\]](#ref-66)</sup><sup>[\[67\]](#ref-67)</sup><sup>[\[68\]](#ref-68)</sup>

### Undefined parameters

A call whose result stays polymorphic is meaningless when a needed type parameter is not defined, and it is rejected. The compiler reports a polymorphic variable whose binding is itself a still-polymorphic type. If inference fails for a polymorphic procedure, the compiler undoes the polymorph.<sup>[\[69\]](#ref-69)</sup><sup>[\[70\]](#ref-70)</sup><sup>[\[71\]](#ref-71)</sup>

### Sizes and dimensions

Matching a polymorphic array dimension against an array that is not fixed-size is reported by the compiler. A polymorphic procedure may accept arguments of unequal numeric sizes if the smaller one converts into the other's type, and an oversized value yields a type-check error.<sup>[\[72\]](#ref-72)</sup><sup>[\[73\]](#ref-73)</sup>

## See also

- [Polymorphic types and variables](Specification-Polymorphic-types-and-variables)
- [Polymorphic parameters](Specification-Polymorphic-parameters)
- [Polymorphic functions](Specification-Polymorphic-functions)
- [Polymorphic structs](Specification-Polymorphic-structs)
- [How polymorphic calls are matched](Specification-How-polymorphic-calls-are-matched)
- [#modify](Specification-modify)
- [Baking arguments](Specification-Baking-arguments)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Morning Movement Debugging (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:13:55](https://www.youtube.com/watch?v=ivB54Rvio1s&t=835s)
2. <a id="ref-2"></a>[Pressing keys on computer keyboard. (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:28:37](https://www.youtube.com/watch?v=-uyWEc9l-A0&t=1717s)
3. <a id="ref-3"></a>[Big structural change again on the compiler ... uh oh!!! (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:12:44](https://www.youtube.com/watch?v=yA832ZjouoA&t=764s)
4. <a id="ref-4"></a>[Documentapalooza, Day 2 (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:56:27](https://www.youtube.com/watch?v=yke7obG0lQU&t=10587s)
5. <a id="ref-5"></a>[Compiler: @Cleanup Patrol (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:58:28](https://www.youtube.com/watch?v=6mK6vXDWai4&t=10708s)
6. <a id="ref-6"></a>[Compiler: @Cleanup Patrol (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:56:34](https://www.youtube.com/watch?v=6mK6vXDWai4&t=3394s)
7. <a id="ref-7"></a>[r/Jai threads (long\_march, 2020)](https://www.reddit.com/r/Jai/comments/g7epy0/syntax/fokwat4/)
8. <a id="ref-8"></a>[Documentapalooza, Day 2 (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:05:05](https://www.youtube.com/watch?v=yke7obG0lQU&t=11105s)
9. <a id="ref-9"></a>[Checking Print Calls (Jonathan Blow, 2017), at 0:37:34](https://www.youtube.com/watch?v=7Plie4N2OO4&t=2254s)
10. <a id="ref-10"></a>[Late Night Compiler Crash Fixes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:15:30](https://www.youtube.com/watch?v=0n2KkvztS-k&t=930s)
11. <a id="ref-11"></a>[Late Night Compiler Programming, Chill Style (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:38:52](https://www.youtube.com/watch?v=s5q3kVIisWk&t=2332s)
12. <a id="ref-12"></a>[Jonathan Blow on the Design of Jai (Jonathan Blow Clips, 2024), at 0:11:41](https://www.youtube.com/watch?v=i6KVMGT5kRE&t=701s)
13. <a id="ref-13"></a>[Compiler Programming: Tired Stream, just looking at polymorphism and thinking about what to do. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:09:34](https://www.youtube.com/watch?v=FtlRerAJkrA&t=11374s)
14. <a id="ref-14"></a>[Compiler Programming: Polymorphism Cleanup 3 (Jonathan Blow, 2017), at 3:04:10](https://www.youtube.com/watch?v=vMVGH2c_AVs&t=11050s)
15. <a id="ref-15"></a>[A Wrong Turn, part 1 (Jonathan Blow, 2018), at 0:04:45](https://www.youtube.com/watch?v=gTtykZ8IHXQ&t=285s)
16. <a id="ref-16"></a>[Compiler: Working on Small Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:11:14](https://www.youtube.com/watch?v=Pr4me8-Kjb8&t=4274s)
17. <a id="ref-17"></a>[Compiler plus Ice Cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:41:48](https://www.youtube.com/watch?v=OWQu3NVi9Yw&t=2508s)
18. <a id="ref-18"></a>[Documentapalooza, Day 2 (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:17:54](https://www.youtube.com/watch?v=yke7obG0lQU&t=8274s)
19. <a id="ref-19"></a>[Documentapalooza, Day 2 (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:13:05](https://www.youtube.com/watch?v=yke7obG0lQU&t=7985s)
20. <a id="ref-20"></a>[Documentapalooza, Day 2 (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:17:42](https://www.youtube.com/watch?v=yke7obG0lQU&t=8262s)
21. <a id="ref-21"></a>[Programming: Compiler Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:15:17](https://www.youtube.com/watch?v=-fqhg2wb8QE&t=11717s)
22. <a id="ref-22"></a>[Game Engine Programming: Compile-Time Checks in user code #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:39:22](https://www.youtube.com/watch?v=bh_GBcJIAq8&t=2362s)
23. <a id="ref-23"></a>[Compiler Programming: Polymorphism Cleanup #programming #gamedev (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:15:54](https://www.youtube.com/watch?v=r2XiJ0B6neE&t=954s)
24. <a id="ref-24"></a>[Evening Movement Debugging (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:13:11](https://www.youtube.com/watch?v=_H-1yt0aiJI&t=4391s)
25. <a id="ref-25"></a>[Q\&A: LLVM Back-End, Speed Overview (Jonathan Blow, 2016), at 0:18:32](https://www.youtube.com/watch?v=rJ7-j1nK9gk&t=1112s)
26. <a id="ref-26"></a>[Compiler Restructuration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:27:52](https://www.youtube.com/watch?v=b7L-TGEosZ8&t=1672s)
27. <a id="ref-27"></a>[Compiler Work: Cool inline assembly feature... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 3:10:27](https://www.youtube.com/watch?v=OEduaaTHFOI&t=11427s)
28. <a id="ref-28"></a>[Compiler Work: Cool inline assembly feature... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 3:10:15](https://www.youtube.com/watch?v=OEduaaTHFOI&t=11415s)
29. <a id="ref-29"></a>[Demo: Implicit Polymorphism, Stronger Type\_Info, Identifier Backslashes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:32:26](https://www.youtube.com/watch?v=0eYESiqMUmw&t=1946s)
30. <a id="ref-30"></a>[Treemap Viewer, part 7 The Last (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:10:34](https://www.youtube.com/watch?v=vn4IalFf3J4&t=634s)
31. <a id="ref-31"></a>[#if JACKASS (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:18:58](https://www.youtube.com/watch?v=JTF41bSQmuE&t=4738s)
32. <a id="ref-32"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:02:35](https://www.youtube.com/watch?v=TpulrP96Dls&t=7355s)
33. <a id="ref-33"></a>[Livestream: Compiler Debugging (Jonathan Blow, 2017), at 0:07:33](https://www.youtube.com/watch?v=qxFXX4prrYk&t=453s)
34. <a id="ref-34"></a>[Game Engine Programming Sound HUD (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:03:21](https://www.youtube.com/watch?v=GR4wJEvo3Pc&t=3801s)
35. <a id="ref-35"></a>[New Year's Streamve Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:23:42](https://www.youtube.com/watch?v=Xe3Ze0rMwsE&t=8622s)
36. <a id="ref-36"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:09:01](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=4141s)
37. <a id="ref-37"></a>[A Wrong Turn, part 1 (Jonathan Blow, 2018), at 0:26:57](https://www.youtube.com/watch?v=gTtykZ8IHXQ&t=1617s)
38. <a id="ref-38"></a>[Compiler Programming: More polymorphism cleanup work. #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:47:13](https://www.youtube.com/watch?v=9MDGVqOeVIE&t=6433s)
39. <a id="ref-39"></a>[Documentapalooza, Day 2 (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:20:23](https://www.youtube.com/watch?v=yke7obG0lQU&t=1223s)
40. <a id="ref-40"></a>[Documentapalooza, Day 2 (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:37:11](https://www.youtube.com/watch?v=yke7obG0lQU&t=2231s)
41. <a id="ref-41"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:17:04](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=1024s)
42. <a id="ref-42"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:17:20](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=1040s)
43. <a id="ref-43"></a>[Compiler Programming: Polymorphism Cleanup 1 (Jonathan Blow, 2017), at 1:26:20](https://www.youtube.com/watch?v=K2rvoCQksG8&t=5180s)
44. <a id="ref-44"></a>[Compiler Programming: Polymorphism Cleanup #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:35:02](https://www.youtube.com/watch?v=29GUoTkn_kw&t=5702s)
45. <a id="ref-45"></a>[Compiler Programming: Polymorphisthmus (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:56:42](https://www.youtube.com/watch?v=cuQ2Ity88Ag&t=7002s)
46. <a id="ref-46"></a>[Compiler debugging / simplification, involving namespaces, overloading and 'using'. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:24:31](https://www.youtube.com/watch?v=1dgHOQV7Urc&t=1471s)
47. <a id="ref-47"></a>[Programming. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:31:40](https://www.youtube.com/watch?v=ywtiRIcta-I&t=1900s)
48. <a id="ref-48"></a>[Compiler profilin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:23:20](https://www.youtube.com/watch?v=u5dhsdEU39k&t=1400s)
49. <a id="ref-49"></a>[A Wrong Turn, part 2 (Jonathan Blow, 2018), at 1:18:38](https://www.youtube.com/watch?v=JizdzTOkgjM&t=4718s)
50. <a id="ref-50"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:46:17](https://www.youtube.com/watch?v=u7twMK0W9Bg&t=9977s)
51. <a id="ref-51"></a>[Harvey Dent, can we trust him? (6) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:05:30](https://www.youtube.com/watch?v=enVTi7sWCmU&t=7530s)
52. <a id="ref-52"></a>[Morning Bugsnax (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:31:22](https://www.youtube.com/watch?v=mVhv0M9WRqs&t=5482s)
53. <a id="ref-53"></a>[Compiler Programming: Polymorphism Cleanup #programming #gamedev (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:20:00](https://www.youtube.com/watch?v=r2XiJ0B6neE&t=1200s)
54. <a id="ref-54"></a>[Better Procedure Calls 1 (Jonathan Blow, 2018), at 0:28:13](https://www.youtube.com/watch?v=SBlnVlTCsB4&t=1693s)
55. <a id="ref-55"></a>[Livestream: Compiler Refactoring, Cleanup (Jonathan Blow, 2017), at 1:27:43](https://www.youtube.com/watch?v=9QE-z0aQheU&t=5263s)
56. <a id="ref-56"></a>[Las Vegas Hotel Room Compiler Programming. (Let's wreck the main loop again!!) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:10:32](https://www.youtube.com/watch?v=wh8jVdadAKM&t=632s)
57. <a id="ref-57"></a>[Compiler Night (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:16:25](https://www.youtube.com/watch?v=PvpA65V25YI&t=985s)
58. <a id="ref-58"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:56:46](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=10606s)
59. <a id="ref-59"></a>[Compiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:13:05](https://www.youtube.com/watch?v=X9VuZATCA5c&t=785s)
60. <a id="ref-60"></a>[Big structural change again on the compiler ... uh oh!!! (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:05:50](https://www.youtube.com/watch?v=yA832ZjouoA&t=7550s)
61. <a id="ref-61"></a>[Big Compiler Refactor (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:14:49](https://www.youtube.com/watch?v=eQouWcMqEoE&t=4489s)
62. <a id="ref-62"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:19:15](https://www.youtube.com/watch?v=UUO7OsIIuBg&t=4755s)
63. <a id="ref-63"></a>[Discussion: Iteration (Jonathan Blow, 2016), at 0:20:55](https://www.youtube.com/watch?v=O9xn9h_874U&t=1255s)
64. <a id="ref-64"></a>[A Wrong Turn, part 2 (Jonathan Blow, 2018), at 0:00:38](https://www.youtube.com/watch?v=JizdzTOkgjM&t=38s)
65. <a id="ref-65"></a>[Compiler Bug Divestment Program (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:33:00](https://www.youtube.com/watch?v=xsnw-cFcbRE&t=1980s)
66. <a id="ref-66"></a>[Compiler Debugging (February 3) (Jonathan Blow, 2018), at 1:51:46](https://www.youtube.com/watch?v=0wtU-3g6GX4&t=6706s)
67. <a id="ref-67"></a>[Morning Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:46:11](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=6371s)
68. <a id="ref-68"></a>[Compiler Programming: Polymorphism Cleanup 1 (Jonathan Blow, 2017), at 1:39:53](https://www.youtube.com/watch?v=K2rvoCQksG8&t=5993s)
69. <a id="ref-69"></a>[Morning Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:03:05](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=3785s)
70. <a id="ref-70"></a>[Morning Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:00:31](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=7231s)
71. <a id="ref-71"></a>[Compiler Debugging: Autopoly fix (Jonathan Blow, 2018), at 0:36:42](https://www.youtube.com/watch?v=sNwrtvgf1-8&t=2202s)
72. <a id="ref-72"></a>[Dangerous Nights Crew (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:21:08](https://www.youtube.com/watch?v=RQZVBT11zlQ&t=4868s)
73. <a id="ref-73"></a>[Compiler Programming: Implementing 16 Intrinsics (part 2) (Jonathan Blow, 2019), at 2:30:50](https://www.youtube.com/watch?v=aWHjd-nHDL8&t=9050s)

---

Source: [`docs/spec/polymorphism/polymorphism.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/polymorphism/polymorphism.md), published with its references linked.
