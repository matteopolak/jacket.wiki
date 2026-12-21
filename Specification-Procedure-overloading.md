[Specification](Specification) › [Procedures](Specification#procedures) › Procedure overloading

Overloaded procedures, overload sets and how a call picks one.

## Overloaded procedures

Procedures can share a name, and a name shared this way is overloaded. The input parameters tell one overload from another, so overloads differ by their argument types. A name bound by overloading denotes a set of procedure values rather than a single value. Whether overload symbols are mangled in the output is an implementation detail.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Where overloads may be declared

Overloads are permitted in every scope, but only procedures may be overloads. A non-constant declaration is rejected when it is part of an overload, so overloaded declarations must be constant.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

## Overload lists and declarations

Each declaration holds a list of its overloads, and every declaration is the first entry of its own list. Declarations with matching names in one scope can be placed together as overloads, and the first of them acts as the header for that group.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

A declaration added to global scope under the name of an existing declaration overloads it when the value can be overloaded. Otherwise, it is a redeclaration error. An overload head that holds something other than a procedure is also reported as a redeclaration.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

Identical entries in one overload list are an error. A non-procedure declaration placed in an overload list is an error. The compiler also checks an overload list for redundant entries.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

When several imported modules define functions under one name, those functions form a single overload group. Modules used by a program can contribute separate overloads of one name to a shared namespace, with no explicit marking needed. Inside an enum, a repeated name can end up in an overload list.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

### Adding overloads, locking and export

Once a call has selected an overload from a set, the compiler locks the set and rejects further additions to it. A metaprogram may add overloads to a set only before a use has locked that set. Importing a module ahead of a call lets its overloads be added before that call. Code generated after the initial setup may be unable to add an overload to a set that is already in use. Exporting an overloaded declaration exports every entry of its overload list.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

## Overload sets

The type of an overloaded name is a dedicated overload type instead of a procedure type, since the name may refer to any of its procedures. On its own, an overload type gives too little information for type checking. A variable typed as an overload set cannot be instantiated. A declaration that refers to an overload set has to be constant.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

A call through an overloaded name must select one specific procedure before that procedure can be called. Where a procedure of a given type is required, passing an overloaded procedure is expected to make resolution pick the procedure of that type. The compiler replaces the identifier's overload set with the single selected overload during resolution.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

## Overload resolution

A call is resolved by trying each candidate and choosing the candidate that matches its arguments. Selection is static: a value that changes while the program runs does not alter which overload a call binds to.<sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup>

### Candidate collection

Resolution starts from the declaration that the lookup has already found, which lies in the nearest scope. The search then covers every scope visible from the call, so a module whose declarations are visible from the call can contribute overloads.<sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup>

A call is rejected when the overloads it could use are declared later in its own scope. An error is reported when collection encounters a later-declared overload that may not have been meant.<sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup>

### Candidate checking

For each candidate, the compiler checks whether the call's arguments are valid for that overload, which requires its own argument sorting and type check. A candidate whose type match fails is rejected silently, and a rejected candidate does not stop the remaining overloads from being tried. Attempts to match different overloads are kept isolated from one another.<sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup>

A literal argument must be type checked when it arrives at an overloaded procedure, since that check settles whether the candidate is valid. Matching a generalized literal against one overload can fix the literal's type, after which later overloads fail to match. Selection uses the type of the input expression before any autocast, and an autocast may succeed for one overload and fail for another. A candidate may be checked speculatively, and that check can show that an integer argument does not satisfy the candidate's constraints.<sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup>

An untyped numeric literal may select the overload that takes `u64`, even when the same literal also fits the overload that takes `u16`. The example below asserts that `bar(10)` gives 3.<sup>[\[55\]](#ref-55)</sup>

```jai
suite_assert_equals(bar(10), 3);
```

### Scoring

A candidate's score depends on how many polymorphs and how many implicit casts it involves, and the compiler selects the candidate with the best score. Polymorph resolution is run at each call site to measure how well an overload fits. When two candidates are equally close, resolution cannot choose between them.<sup>[\[56\]](#ref-56)</sup><sup>[\[57\]](#ref-57)</sup><sup>[\[58\]](#ref-58)</sup><sup>[\[59\]](#ref-59)</sup>

Two polymorphic procedures with equal scores produce an ambiguous overload error. The ambiguity is reported even when one tied candidate seems narrower when the argument is an array. When a polymorphic procedure and a non-polymorphic overload both apply, the non-polymorphic one is chosen. A procedure whose parameter gives a polymorphic type a shape, such as `*Signal($T)`, ranks by conversion cost like a non-polymorphic one: an argument that matches it without a conversion beats a candidate that needs one, such as `*void`, and it loses only a tie to a non-polymorphic overload. A bare `$T` parameter loses to a non-polymorphic overload that needs only a mild conversion, such as widening.<sup>[\[60\]](#ref-60)</sup><sup>[\[61\]](#ref-61)</sup><sup>[\[62\]](#ref-62)</sup>

### Polymorphic overloads

Overload resolution returns the polymorphed procedure so that the actual call can use it. Checks inside a polymorphic body run after polymorphing, so they cannot reject that overload during resolution, and they report an error afterward if the overload matches.<sup>[\[63\]](#ref-63)</sup><sup>[\[64\]](#ref-64)</sup><sup>[\[65\]](#ref-65)</sup><sup>[\[66\]](#ref-66)</sup>

### Failure

The compiler type-checks each candidate to determine the overload to use. If no overload matches a call, the compiler reports an error. If more than one overload matches, the compiler reports an ambiguity error that identifies the matched overloads. When an overloaded operator cannot be resolved, the compiler lists the matching candidates with their source locations.<sup>[\[67\]](#ref-67)</sup><sup>[\[68\]](#ref-68)</sup><sup>[\[69\]](#ref-69)</sup><sup>[\[70\]](#ref-70)</sup><sup>[\[71\]](#ref-71)</sup><sup>[\[72\]](#ref-72)</sup>

## Constructor overloads

A constructor call may resolve among overloads. Resolution among constructor overloads is independent of declaration order, and the candidates may sit in global scope or in a mix of scopes.<sup>[\[73\]](#ref-73)</sup><sup>[\[74\]](#ref-74)</sup>

A constructor directive may name an overloaded procedure, and the entity pointer passed in first position selects the matching overload. A constructor may also resolve by its arguments when an overload has a struct pointer in first position.<sup>[\[75\]](#ref-75)</sup><sup>[\[76\]](#ref-76)</sup>

## Integer constants next to a float overload

An argument made of integer literals and constant names (`SCALE * 2`) stays an integer when one candidate takes a float and another takes integers, so the integer candidate can match it. An argument with a float literal in it (`n * 14.0`) still asks for the float type.

## `#code` arguments and procedure-typed candidates

A [`#code`](Specification-Code-values-and-code#code-directive) literal fits only a `Code` parameter. A candidate that takes a procedure type at that position is skipped, wherever it is declared among the overloads.

## See also

- [Procedures](Specification-Procedures)
- [Procedure declarations and bodies](Specification-Procedure-declarations-and-bodies)
- [Procedure calls](Specification-Procedure-calls)
- [Procedure types and values](Specification-Procedure-types-and-values)
- [Parameters and arguments](Specification-Parameters-and-arguments)
- [Default, named and optional arguments](Specification-Default-named-and-optional-arguments)
- [Variadic arguments](Specification-Variadic-arguments)
- [Return values](Specification-Return-values)
- [Lambdas and nested procedures](Specification-Lambdas-and-nested-procedures)
- [Inlining](Specification-Inlining)
- [The program entry point](Specification-The-program-entry-point)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Editing Text Files (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:51:55](https://www.youtube.com/watch?v=eGAFLhOEH48&t=3115s)
2. <a id="ref-2"></a>[Game Engine Programming Undo system rewrite (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:23:17](https://www.youtube.com/watch?v=PeF-9H6d7Lg&t=1397s)
3. <a id="ref-3"></a>[Native desktop programming with immediate mode UI with Jai on Linux LIVE (Valigo, 2025), at 2:03:05](https://www.youtube.com/watch?v=goMRxCarlbg&t=7385s)
4. <a id="ref-4"></a>[Compiler debugging / simplification, involving namespaces, overloading and 'using'. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:11:27](https://www.youtube.com/watch?v=1dgHOQV7Urc&t=687s)
5. <a id="ref-5"></a>[Compiler Programming: Polymorphisthmus (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:46:51](https://www.youtube.com/watch?v=NVq2f-UQHrE&t=6411s)
6. <a id="ref-6"></a>[Compiler refactor optimization Scope Representation (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:04:10](https://www.youtube.com/watch?v=UoqC8HdPPPk&t=3850s)
7. <a id="ref-7"></a>[Compiler debugging / simplification, involving namespaces, overloading and 'using'. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:11:41](https://www.youtube.com/watch?v=1dgHOQV7Urc&t=701s)
8. <a id="ref-8"></a>[Compiler Pro Gramming: Fixing problems. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:35:35](https://www.youtube.com/watch?v=OAcE3-LyVBQ&t=2135s)
9. <a id="ref-9"></a>[Compiler Programming over hotel wifi... we'll see how it goes. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:37:48](https://www.youtube.com/watch?v=IZu2p8d2Tbg&t=5868s)
10. <a id="ref-10"></a>[Compiler Pro Gramming: Fixing problems. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:34:32](https://www.youtube.com/watch?v=OAcE3-LyVBQ&t=2072s)
11. <a id="ref-11"></a>[Livestream: Early-morning bug fixes, 30 May 2018 (Jonathan Blow, 2018), at 0:13:22](https://www.youtube.com/watch?v=HG0pzy_PMiQ&t=802s)
12. <a id="ref-12"></a>[Compiler debugging / simplification, involving namespaces, overloading and 'using'. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:58:27](https://www.youtube.com/watch?v=1dgHOQV7Urc&t=7107s)
13. <a id="ref-13"></a>[Scope speedup, part 1 (Jonathan Blow, 2018), at 0:49:12](https://www.youtube.com/watch?v=RsuZx8TxCpk&t=2952s)
14. <a id="ref-14"></a>[Livestream: Compiler Refactoring, Cleanup (Jonathan Blow, 2017), at 0:45:31](https://www.youtube.com/watch?v=9QE-z0aQheU&t=2731s)
15. <a id="ref-15"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:56:55](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=3415s)
16. <a id="ref-16"></a>[Advanced Jai metaprogramming (Valigo, 2025), at 1:43:14](https://www.youtube.com/watch?v=xq-rts3Uqws&t=6194s)
17. <a id="ref-17"></a>[Compiler Debugging (February 3) (Jonathan Blow, 2018), at 0:53:37](https://www.youtube.com/watch?v=0wtU-3g6GX4&t=3217s)
18. <a id="ref-18"></a>[Compiler Pro Gramming: Fixing problems. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:36:18](https://www.youtube.com/watch?v=OAcE3-LyVBQ&t=5778s)
19. <a id="ref-19"></a>[Highlight: Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:37:32](https://www.youtube.com/watch?v=cOoOuIsVGsk&t=5852s)
20. <a id="ref-20"></a>[Compiler Programming over hotel wifi... we'll see how it goes. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:48:38](https://www.youtube.com/watch?v=IZu2p8d2Tbg&t=6518s)
21. <a id="ref-21"></a>[Compiler debugging / simplification, involving namespaces, overloading and 'using'. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:47:28](https://www.youtube.com/watch?v=1dgHOQV7Urc&t=6448s)
22. <a id="ref-22"></a>[Golden Monkeyfest '22 (UNOFFICIAL Jonathan Blow stream archive, 2023), at 3:14:00](https://www.youtube.com/watch?v=dWGMzx9AF3M&t=11640s)
23. <a id="ref-23"></a>[Highlight: Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:38:06](https://www.youtube.com/watch?v=cOoOuIsVGsk&t=5886s)
24. <a id="ref-24"></a>[Dangerous Threads Crew starring Casey "White Couch" Muratori (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:01:52](https://www.youtube.com/watch?v=_HpGJeJowiY&t=3712s)
25. <a id="ref-25"></a>[Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:51:32](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=6692s)
26. <a id="ref-26"></a>[Highlight: Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:40:55](https://www.youtube.com/watch?v=cOoOuIsVGsk&t=6055s)
27. <a id="ref-27"></a>[Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:54:38](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=6878s)
28. <a id="ref-28"></a>[Morning Bug Fix (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:15:53](https://www.youtube.com/watch?v=_YEGX9ywu9g&t=953s)
29. <a id="ref-29"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:38:49](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=9529s)
30. <a id="ref-30"></a>[More kompilerkleanup. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:21:03](https://www.youtube.com/watch?v=lR1g2Q98zrU&t=1263s)
31. <a id="ref-31"></a>[Programming: Compiler stuff, on not enough sleep. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:25:46](https://www.youtube.com/watch?v=gwwHZflJ13o&t=12346s)
32. <a id="ref-32"></a>[Compiler Bug Fixin', maybe String Surgery if we get that far. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:09:02](https://www.youtube.com/watch?v=F98DvzBbZOo&t=542s)
33. <a id="ref-33"></a>[Programming: Compiler stuff, on not enough sleep. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:13:16](https://www.youtube.com/watch?v=gwwHZflJ13o&t=11596s)
34. <a id="ref-34"></a>[Compiler Programming over hotel wifi... we'll see how it goes. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:22:11](https://www.youtube.com/watch?v=IZu2p8d2Tbg&t=4931s)
35. <a id="ref-35"></a>[Robustness of weird polymorphism cases (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:52:55](https://www.youtube.com/watch?v=7C2X9KH-alM&t=3175s)
36. <a id="ref-36"></a>[Morning Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:32:48](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=16368s)
37. <a id="ref-37"></a>[Compiler Programming over hotel wifi... we'll see how it goes. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:41:26](https://www.youtube.com/watch?v=IZu2p8d2Tbg&t=9686s)
38. <a id="ref-38"></a>[Jonathan Blow on Programming Language Design (Software Unscripted Podcast, 2025), at 0:08:42](https://www.youtube.com/watch?v=e6crOMC9WCE&t=522s)
39. <a id="ref-39"></a>[Working on that compiler stuff. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:00:43](https://www.youtube.com/watch?v=iiuWpSXwKt8&t=3643s)
40. <a id="ref-40"></a>[Demo: Bounds check, here strings, overloading. (Jonathan Blow, 2015), at 0:38:24](https://www.youtube.com/watch?v=4h-0Sc2jK88&t=2304s)
41. <a id="ref-41"></a>[Compiler debugging / simplification, involving namespaces, overloading and 'using'. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:56:54](https://www.youtube.com/watch?v=1dgHOQV7Urc&t=3414s)
42. <a id="ref-42"></a>[Compiler debugging / simplification, involving namespaces, overloading and 'using'. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:57:18](https://www.youtube.com/watch?v=1dgHOQV7Urc&t=3438s)
43. <a id="ref-43"></a>[Compiler debugging / simplification, involving namespaces, overloading and 'using'. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:24:00](https://www.youtube.com/watch?v=1dgHOQV7Urc&t=1440s)
44. <a id="ref-44"></a>[Compiler Improvement Stream (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:11:33](https://www.youtube.com/watch?v=Ize2MhbF7r0&t=4293s)
45. <a id="ref-45"></a>[Chillaxed Compiler Working Stream (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:16:22](https://www.youtube.com/watch?v=FjsLxRyfUsw&t=4582s)
46. <a id="ref-46"></a>[Compiler debugging / simplification, involving namespaces, overloading and 'using'. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:24:22](https://www.youtube.com/watch?v=1dgHOQV7Urc&t=1462s)
47. <a id="ref-47"></a>[Delivering Value to the People (also tea) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:14:19](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=859s)
48. <a id="ref-48"></a>[Delivering Value to the People (also tea) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:09:23](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=4163s)
49. <a id="ref-49"></a>[Pressing keys on computer keyboard. (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:18:16](https://www.youtube.com/watch?v=-uyWEc9l-A0&t=1096s)
50. <a id="ref-50"></a>[Delivering Value to the People (also tea) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:09:36](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=11376s)
51. <a id="ref-51"></a>[Delivering Value to the People (also tea) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:18:36](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=1116s)
52. <a id="ref-52"></a>[Delivering Value to the People (also tea) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:43:33](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=6213s)
53. <a id="ref-53"></a>[#if JACKASS (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:54:01](https://www.youtube.com/watch?v=PQN48JObCuM&t=3241s)
54. <a id="ref-54"></a>[Demo: Iterators, (Overloading x Polymorphism) (Jonathan Blow, 2016), at 0:50:13](https://www.youtube.com/watch?v=COQKyOCAxOQ&t=3013s)
55. <a id="ref-55"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:32:55](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=1975s)
56. <a id="ref-56"></a>[Highlight: Programming Language Beta Q\&A (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:54:18](https://www.youtube.com/watch?v=8PknIuByV2k&t=3258s)
57. <a id="ref-57"></a>[Metaprogramming stuff. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:44:45](https://www.youtube.com/watch?v=c0y6oym1U_Y&t=6285s)
58. <a id="ref-58"></a>[Delivering Value to The People (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:18:29](https://www.youtube.com/watch?v=Q9LCmfgJFZ4&t=1109s)
59. <a id="ref-59"></a>[Compiler Bug Fixin', maybe String Surgery if we get that far. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:51:51](https://www.youtube.com/watch?v=F98DvzBbZOo&t=13911s)
60. <a id="ref-60"></a>[Programming Language Beta Q\&A (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:59:59](https://www.youtube.com/watch?v=8zkJpwBhj8g&t=3599s)
61. <a id="ref-61"></a>[Highlight: Programming Language Beta Q\&A (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:54:10](https://www.youtube.com/watch?v=8PknIuByV2k&t=3250s)
62. <a id="ref-62"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:14:55](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=15295s)
63. <a id="ref-63"></a>[Demo: Iterators, (Overloading x Polymorphism) (Jonathan Blow, 2016), at 0:46:34](https://www.youtube.com/watch?v=COQKyOCAxOQ&t=2794s)
64. <a id="ref-64"></a>[Programming Language Beta User Q\&A (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:55:52](https://www.youtube.com/watch?v=tNTrc-DG9ug&t=6952s)
65. <a id="ref-65"></a>[New Year's Streamve Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:11:33](https://www.youtube.com/watch?v=Xe3Ze0rMwsE&t=11493s)
66. <a id="ref-66"></a>[Delivering Value to The People (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:33:23](https://www.youtube.com/watch?v=viPbaIV5P1U&t=2003s)
67. <a id="ref-67"></a>[Compiler Programming: More polymorphism cleanup work. #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:55:53](https://www.youtube.com/watch?v=9MDGVqOeVIE&t=6953s)
68. <a id="ref-68"></a>[Delivering Value to the People (also tea) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:11:44](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=11504s)
69. <a id="ref-69"></a>[Programming. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:26:11](https://www.youtube.com/watch?v=ywtiRIcta-I&t=1571s)
70. <a id="ref-70"></a>[Delivering Value to the People (also tea) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:06:40](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=7600s)
71. <a id="ref-71"></a>[Delivering Value to the People (also tea) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:39:44](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=9584s)
72. <a id="ref-72"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:41:53](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=6113s)
73. <a id="ref-73"></a>[Constructors, Destructors (Jonathan Blow, 2017), at 0:23:49](https://www.youtube.com/watch?v=8C6zuDDGU2w&t=1429s)
74. <a id="ref-74"></a>[Compiler Debugging and Simplification (8) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:37:53](https://www.youtube.com/watch?v=ELAwp-BEl6g&t=2273s)
75. <a id="ref-75"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:45:33](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=2733s)
76. <a id="ref-76"></a>[Constructors, Destructors (Jonathan Blow, 2017), at 0:23:29](https://www.youtube.com/watch?v=8C6zuDDGU2w&t=1409s)

---

Source: [`docs/spec/procedures/overloading.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/procedures/overloading.md), published with its references linked.
