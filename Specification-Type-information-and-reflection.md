[Specification](Specification) › [Types](Specification#types) › Type information and reflection

`Type_Info`, `type_of`, runtime type information and reflection.

## Type info

### Definition and records

Type info is an exported, reduced form of a compiler type, and it leaves out the compiler's internal details. It uses a format of its own, distinct from how the compiler represents types internally. A type info value is a struct whose role is to describe one type, and a program can declare and fill out such a struct without creating a new type.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

The `Type_Info` enum gives the general category of a type but does not fully describe it. The compiler keeps one type info record for each type, and equal types share the same type info pointer. A pointer to type info made by user code need not match any type the program knows.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

The type info for a struct reaches, recursively, the entities that the struct and its members point to, and it holds pointers to the struct's member functions. Each structure may hold references to further structures, such as the argument types of a procedure. The type info of a procedure is produced by a cast from the general base type.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

### Obtaining type info

Casting a type to `Type_Info` or another pointer type makes the compiler complete the struct type before it returns a pointer to the type's compile-time info. A `type_info` applied to a struct yields a `Type_Info_Struct`, which implicitly casts to `Type_Info`. Type info for a type is obtained at compile time with `type_info(T)`.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

```jai
ti := type_info(T);
```

`type_info_of` applied to a struct value yields that value's type info, and casting the result to a pointer to `Type_Info_Struct` accesses the struct's type information. `type_info_of` also accepts an enum name. A constant type can instead be cast to a pointer to `Type_Info`, and the substructs of `Type_Info` can be reached through constant casts.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

```jai
ti := T.(*Type_Info);
```

### Fields and substructs

`type_info` returns the most specific substruct of `Type_Info` available for the type it inspects, so a pointer yields the pointer substruct. Types such as `type` and `void` have no more specific substruct, and they yield a `Type_Info` value holding the tag. Integer type info records whether the integer is signed. Type info exposes a `variant_of` field.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

Each type info struct gives the type and the size it has at runtime. The info for a struct describes each of its fields. When `T` is a struct, `type_info(T)` yields type info whose `info.members` field is available.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

### Compile-time and runtime availability

Type information can be used at compile time, and it can also be used at runtime. Whatever a runtime query can do, a compile-time query can do as well. All types are known to the compiler at compile time, and part of the type information stays accessible when the program runs.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup>

A struct's runtime size may be unset at compile time while compilation is unfinished. Certain compile-time values cannot be reached via `Type_Info`. Even a type that stands for a table shows up as a struct in type info.<sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

### Runtime type creation

A running program cannot make new types. Each type a program can express is fixed at compile time, and the type info table holds a representation of it.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

### Embedding and storage

Type info may be embedded in the executable for use at runtime, and one set of type info serves both compile time and runtime. Type info exists at compile time and may be stripped from the runtime output. At compile time itself, it cannot be stripped.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

In embedded mode, type info may be turned off. In that case it exists only at compile time, and the executable's data segment does not hold it. Type info is packed alongside the program and can be omitted while the types keep working. `Type_Info` is written into the runtime executable, except when the compiler is directed to skip it.<sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup>

With `Build_Options.runtime_storageless_type_info` enabled, a `Type` value is essentially a number, not a pointer to `Type_Info`. Turning it on strips type information, so many features cannot be used. A type info pointer cannot be dereferenced without storage. When runtime type info is disabled, an `any` argument still holds type info as an opaque handle, and that handle cannot be followed to read the type.<sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup>

Applied to a struct's members when that info is not needed, the directive `#type_info_none` eliminates almost all type info for those members. A warning is issued when a struct produces a large volume of `Type_Info` data. The directive `#type_info_no_size_complaint` turns that warning off.<sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup>

```jai
#type_info_no_size_complaint
```

### Executable layout

Type info is written out into the binary once compilation finishes, and it is kept apart from the machine code of procedures, with no direct link to that code. Pointers stored in the type info segment are resolved while linking, and they are valid once the executable begins. In the type info segment, pointers to type info records come first, and the variable-length records follow them directly.<sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup>

Exported type info covers only the types a program refers to, along with the types those reach through pointers, recursively. The compiler includes type info that is queried, together with whatever it reaches, in the binary. Type info adds to the size of a program.<sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup>

## type_of

`type_of` gives the type of a value. A declaration may use `type_of` on an argument, so that its result type is derived from that argument. A struct field can take its type from another expression through `type_of`.<sup>[\[56\]](#ref-56)</sup><sup>[\[57\]](#ref-57)</sup><sup>[\[58\]](#ref-58)</sup>

## Reflection and metaprogramming

Reflection is available at runtime and at compile time through type info structs. A program's types each come with type info, which carries their names and values. At compile time, metaprograms may examine types, create new ones, analyse them, and emit code derived from them.<sup>[\[59\]](#ref-59)</sup><sup>[\[60\]](#ref-60)</sup><sup>[\[61\]](#ref-61)</sup><sup>[\[62\]](#ref-62)</sup>

Type info of a struct can be inspected at runtime to enumerate its members. A struct's type info may sit inside the binary and be read once `main` has started. Runtime type information also describes values passed to type-safe variable-argument procedures.<sup>[\[63\]](#ref-63)</sup><sup>[\[64\]](#ref-64)</sup><sup>[\[65\]](#ref-65)</sup><sup>[\[66\]](#ref-66)</sup>

A syntax tree node that a metaprogram can access carries type info naming its result type. When constant evaluation replaces an expression with its value, the compiler keeps the original syntax-tree pointer, so a metaprogram can inspect the original code.<sup>[\[67\]](#ref-67)</sup><sup>[\[68\]](#ref-68)</sup>

## Errors

A cast of `void` to `Type_Info` is rejected with a cannot-cast diagnostic. Requesting type info for a type when that info has been omitted from the executable is a compile-time error. Accessing `info.members` on type info that is not `type_info_struct` is a compile-time error, since such type info lacks a `members` field.<sup>[\[69\]](#ref-69)</sup><sup>[\[70\]](#ref-70)</sup><sup>[\[71\]](#ref-71)</sup>

If a non-constant struct member is referenced through reflection without an instance, the compiler reports it. An error raised while type info is generated is meant to halt compilation of what follows. Type info values that user code builds outside the compiler are invalid.<sup>[\[72\]](#ref-72)</sup><sup>[\[73\]](#ref-73)</sup><sup>[\[74\]](#ref-74)</sup>

## See also

- [Types](Specification-Types)
- [Pointers](Specification-Pointers)
- [Arrays and slices](Specification-Arrays-and-slices)
- [Strings](Specification-Strings)
- [Enums](Specification-Enums)
- [Unions and tagged unions](Specification-Unions-and-tagged-unions)
- [Casts and conversions](Specification-Casts-and-conversions)
- [Type inference](Specification-Type-inference)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Compiler Programming: Tired Stream, just looking at polymorphism and thinking about what to do. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:33:10](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12790s)
2. <a id="ref-2"></a>[Compiler Programming: Tired Stream, just looking at polymorphism and thinking about what to do. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:33:33](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12813s)
3. <a id="ref-3"></a>[Compiler Programming: Polymorphism Cleanup 3 (Jonathan Blow, 2017), at 3:25:23](https://www.youtube.com/watch?v=vMVGH2c_AVs&t=12323s)
4. <a id="ref-4"></a>[Compiler Programming: Tired Stream, just looking at polymorphism and thinking about what to do. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:31:00](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12660s)
5. <a id="ref-5"></a>[Demo: Run-Time (and Compile-Time) Type Information (Jonathan Blow, 2015), at 0:04:02](https://www.youtube.com/watch?v=JoNkttD_MUs&t=242s)
6. <a id="ref-6"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:50:21](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=10221s)
7. <a id="ref-7"></a>[Demo: Run-Time (and Compile-Time) Type Information (Jonathan Blow, 2015), at 0:10:51](https://www.youtube.com/watch?v=JoNkttD_MUs&t=651s)
8. <a id="ref-8"></a>[Compiler Q\&A for the Beta People (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:31:24](https://www.youtube.com/watch?v=rq_jQ8FwmZE&t=1884s)
9. <a id="ref-9"></a>[Compiler Q\&A for the Beta People (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:13:34](https://www.youtube.com/watch?v=rq_jQ8FwmZE&t=4414s)
10. <a id="ref-10"></a>[Learning ADTs in Clojure transpiled to WASM on AWS Lambda. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:50:24](https://www.youtube.com/watch?v=LiraiTbXTPE&t=6624s)
11. <a id="ref-11"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:29:14](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=16154s)
12. <a id="ref-12"></a>[Game Engine Programming: Console commands, Cool metaprogramming (Jonathan Blow, 2017), at 1:34:37](https://www.youtube.com/watch?v=N2UdveBwWY4&t=5677s)
13. <a id="ref-13"></a>[Compilermans (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:59:47](https://www.youtube.com/watch?v=fLhpH8knoP0&t=7187s)
14. <a id="ref-14"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:58:18](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=3498s)
15. <a id="ref-15"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 4:14:20](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=15260s)
16. <a id="ref-16"></a>[Replacing printf, part 2 (Jonathan Blow, 2015), at 0:18:32](https://www.youtube.com/watch?v=1iuy05XQ4IA&t=1112s)
17. <a id="ref-17"></a>[Jai enterprise OpenGL - can we actually use our bindings today??? \[live 2025-02-21\] (Valigo, 2025), at 3:40:31](https://www.youtube.com/watch?v=jnmEJIxybK0&t=13231s)
18. <a id="ref-18"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 4:13:51](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=15231s)
19. <a id="ref-19"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:39:39](https://www.youtube.com/watch?v=TpulrP96Dls&t=2379s)
20. <a id="ref-20"></a>[Demo: Implicit Polymorphism, Stronger Type\_Info, Identifier Backslashes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:21:18](https://www.youtube.com/watch?v=0eYESiqMUmw&t=1278s)
21. <a id="ref-21"></a>[Demo: Implicit Polymorphism, Stronger Type\_Info, Identifier Backslashes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:22:46](https://www.youtube.com/watch?v=0eYESiqMUmw&t=1366s)
22. <a id="ref-22"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:29:19](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=8959s)
23. <a id="ref-23"></a>[Blast Processing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:40:00](https://www.youtube.com/watch?v=ok-4_Ybu150&t=6000s)
24. <a id="ref-24"></a>[With Jai, you don't need Python (Valigo, 2025), at 0:27:37](https://www.youtube.com/watch?v=sG0BMBdTW8M&t=1657s)
25. <a id="ref-25"></a>[With Jai, you don't need Python (Valigo, 2025), at 0:27:08](https://www.youtube.com/watch?v=sG0BMBdTW8M&t=1628s)
26. <a id="ref-26"></a>[Livestream: Metaprogramming Use Case: Command-Line Argument Parsing, part 2 (Jonathan Blow, 2019), at 0:12:45](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=765s)
27. <a id="ref-27"></a>[Delivering Value to The People (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:39:04](https://www.youtube.com/watch?v=viPbaIV5P1U&t=2344s)
28. <a id="ref-28"></a>[Demo: Run-Time (and Compile-Time) Type Information (Jonathan Blow, 2015), at 0:37:03](https://www.youtube.com/watch?v=JoNkttD_MUs&t=2223s)
29. <a id="ref-29"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 0:31:52](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1912s)
30. <a id="ref-30"></a>[Type Reflections in Jai (Tsoding Daily, 2026), at 0:31:34](https://www.youtube.com/watch?v=Mxai0P3rUDk&t=1894s)
31. <a id="ref-31"></a>[Type Reflections in Jai (Tsoding Daily, 2026), at 0:57:42](https://www.youtube.com/watch?v=Mxai0P3rUDk&t=3462s)
32. <a id="ref-32"></a>[Type Reflections in Jai (Tsoding Daily, 2026), at 0:39:35](https://www.youtube.com/watch?v=Mxai0P3rUDk&t=2375s)
33. <a id="ref-33"></a>[Demo: Implicit Polymorphism, Stronger Type\_Info, Identifier Backslashes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:34:23](https://www.youtube.com/watch?v=0eYESiqMUmw&t=2063s)
34. <a id="ref-34"></a>[Discussion: Making Programming Language Parsers, etc (Q\&A is in separate video). (Jonathan Blow, 2020), at 0:30:23](https://www.youtube.com/watch?v=MnctEW1oL-E&t=1823s)
35. <a id="ref-35"></a>[Jai is already better than C (absolute\_bajoding, 2026), at 0:02:06](https://www.youtube.com/watch?v=NXt-qH-rLJo&t=126s)
36. <a id="ref-36"></a>[Demo: Run-Time (and Compile-Time) Type Information (Jonathan Blow, 2015), at 0:08:39](https://www.youtube.com/watch?v=JoNkttD_MUs&t=519s)
37. <a id="ref-37"></a>[Metaprogramming: Further work on command line arguments module. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:23:48](https://www.youtube.com/watch?v=WUdOcgSASJo&t=1428s)
38. <a id="ref-38"></a>[Compiler Programming: Tired Stream, just looking at polymorphism and thinking about what to do. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:30:37](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12637s)
39. <a id="ref-39"></a>[Compiler Programming (5) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:42:25](https://www.youtube.com/watch?v=hWzga7_44dE&t=6145s)
40. <a id="ref-40"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:40:00](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=6000s)
41. <a id="ref-41"></a>[r/Jai threads (DustinGadal, 2023), line 142](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/)
42. <a id="ref-42"></a>[Demo: Run-Time (and Compile-Time) Type Information (Jonathan Blow, 2015), at 0:35:15](https://www.youtube.com/watch?v=JoNkttD_MUs&t=2115s)
43. <a id="ref-43"></a>[Compiler Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:05:09](https://www.youtube.com/watch?v=mEXk8gnX2u0&t=3909s)
44. <a id="ref-44"></a>[Harvey Dent, can we trust him? (12) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:42:02](https://www.youtube.com/watch?v=TamWO0cYRzk&t=6122s)
45. <a id="ref-45"></a>[Juicing... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:50:34](https://www.youtube.com/watch?v=QIaVIYaxTbA&t=3034s)
46. <a id="ref-46"></a>[Programming: Kompiler Kode Klean Up (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:17:32](https://www.youtube.com/watch?v=Il_s0jLlLxE&t=1052s)
47. <a id="ref-47"></a>[Juicing... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:15:44](https://www.youtube.com/watch?v=QIaVIYaxTbA&t=4544s)
48. <a id="ref-48"></a>[Harvey Dent, can we trust him? (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 5:01:04](https://www.youtube.com/watch?v=T45_0H727_4&t=18064s)
49. <a id="ref-49"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:28:14](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=16094s)
50. <a id="ref-50"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:32:00](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=16320s)
51. <a id="ref-51"></a>[Q\&A: Making Programming Language Parsers, etc (Jonathan Blow, 2020), at 0:48:24](https://www.youtube.com/watch?v=lcF-HzlFYKE&t=2904s)
52. <a id="ref-52"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:28:37](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=16117s)
53. <a id="ref-53"></a>[r/Jai threads (DustinGadal, 2023)](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ybhgn/)
54. <a id="ref-54"></a>[Making Value for the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:34:57](https://www.youtube.com/watch?v=BdpCscUNxo4&t=5697s)
55. <a id="ref-55"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 5:02:19](https://www.youtube.com/watch?v=RWQhXr24vr8&t=18139s)
56. <a id="ref-56"></a>[Learning Jai Programming – Episode 3 (Data Types, Variables \& Constants, 2026), at 0:19:32](https://www.youtube.com/watch?v=bSoT14x2iZE&t=1172s)
57. <a id="ref-57"></a>[Compiler Refactoring: Removing a bad thing about type matching. (Jonathan Blow, 2018), at 0:05:30](https://www.youtube.com/watch?v=8fl8Xo7AGG4&t=330s)
58. <a id="ref-58"></a>[River Diversion stuff (hope I don't get raided by EPA agent Walter Peck) (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:50:04](https://www.youtube.com/watch?v=Dqb2nOGsljw&t=3004s)
59. <a id="ref-59"></a>[Compiler Programming (7) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:13:47](https://www.youtube.com/watch?v=rtzoDHc3PWw&t=11627s)
60. <a id="ref-60"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:17:50](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1070s)
61. <a id="ref-61"></a>[It doesn't have to be this bad (Valigo, 2026), at 0:04:59](https://www.youtube.com/watch?v=JPqcew5Ki8M&t=299s)
62. <a id="ref-62"></a>[My approach to Parsing Command Line Arguments (Tsoding Daily, 2026), at 0:08:17](https://www.youtube.com/watch?v=DMuahT5Ae08&t=497s)
63. <a id="ref-63"></a>[Focus: A simple and fast text editor written in Jai (vblanco, 2023)](https://news.ycombinator.com/item?id=37368898)
64. <a id="ref-64"></a>[Programming Language Beta Q\&A, January 2023 (Jonathan Blow, 2023), at 1:34:05](https://www.youtube.com/watch?v=TtHS9sZwvL4&t=5645s)
65. <a id="ref-65"></a>[Highlight: Programming Language Beta Q\&A (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:34:18](https://www.youtube.com/watch?v=8PknIuByV2k&t=5658s)
66. <a id="ref-66"></a>[Replacing printf (Jonathan Blow, 2015), at 0:04:03](https://www.youtube.com/watch?v=yXhYU74yVfY&t=243s)
67. <a id="ref-67"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:28:56](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=8936s)
68. <a id="ref-68"></a>[Compiler profilin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:17:30](https://www.youtube.com/watch?v=u5dhsdEU39k&t=1050s)
69. <a id="ref-69"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:13:36](https://www.youtube.com/watch?v=70ZvcvevU24&t=4416s)
70. <a id="ref-70"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:45:06](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=2706s)
71. <a id="ref-71"></a>[Metaprogramming: Further work on command line arguments module. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:20:44](https://www.youtube.com/watch?v=WUdOcgSASJo&t=1244s)
72. <a id="ref-72"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:35:42](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=12942s)
73. <a id="ref-73"></a>[Super Stream Sunday: Compiler Debugging (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:03:08](https://www.youtube.com/watch?v=r36pSmvIIfE&t=10988s)
74. <a id="ref-74"></a>[Random: Compile-time Bindings Generator (in Jai + Go) (Judah, 2024), at 0:28:38](https://www.youtube.com/watch?v=q5k4ZGFBbxw&t=1718s)

---

Source: [`docs/spec/types/type-info.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/types/type-info.md), published with its references linked.
