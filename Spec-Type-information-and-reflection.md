`Type_Info`, `type_of`, runtime type information and reflection.

[Spec](Spec) › [Types](Spec#types) › Type information and reflection

## Type info records

Type info is a reduced form of a compiler type, made available to programs with implementation internals removed. Its layout is independent of how the compiler represents types internally. Each type info value is a struct whose contents describe one type.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

The compiler keeps one type info record for each type, and type info pointers are guaranteed to be unique. Equal types therefore share a type info pointer. A user can write a type info struct by hand, and doing so creates no new type.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

The enum tag in a type info value identifies a general category of the type, but it is not a complete description. Types with no more specific type info subtype, such as `type` and `void`, yield a type info value that carries the tag.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

### Contents

Each type info struct gives a type together with that type's runtime size. A struct's runtime size can be unset while compilation is unfinished. Type info for a struct includes information about every field. It also includes the entities that the struct and its members point to, recursively.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

Integer type info records whether an integer type is signed. A struct's type info holds pointers to the struct's member functions. A procedure's type info refers to the type info of its argument types.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

Type info is kept apart from a procedure's compiled instructions, and no direct link joins them. Each syntax tree node that a metaprogram can see carries type info that gives its result type.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

## Obtaining type info

### The type_info operator

`type_info` gives the narrowest subtype that fits the inspected type, so a pointer yields `type_info pointer`. For a struct, `type_info` returns a `Type_Info_Struct`, which casts implicitly to `Type_Info`. `type_info` also applies to named types. The example below obtains the type info for `Filename` and reads its `variant_of` field.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

```jai
f := type_info(Filename);
print(f is %\n, f.variant_of);
```

### Casts to Type_Info

A constant type can be cast to a pointer to `Type_Info`. The example below casts the constant `T` to that pointer type and assigns the result to `ti`.<sup>[\[21\]](#ref-21)</sup>

```jai
ti := T.(*Type_Info);
```

Constant casts are permitted on `Type_Info` substructs. A cast of a type into `Type_Info`, or into any other pointer type, requires the struct to be complete first, after which the compiler returns a pointer to the compile-time info. Casting `void` into `Type_Info` is rejected with an error stating it cannot be cast. A zero-valued `type` converted into `Type_Info` is meant to produce `type void`.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

### The type_of operator

`type_of` yields the type of a value. In a declaration, it can refer to the type of an argument, which makes a return type depend on that argument's type. The line below applies `type_of` to an argument named `array`.<sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup>

```jai
type_of array
```

A struct field declaration can use `type_of` to derive the field's type from another expression. The declaration below gives `mode` the type of `Flow_Updater.mode`.<sup>[\[28\]](#ref-28)</sup>

```jai
mode: type_of(Flow_Updater.mode) = .FLOWING_FORWARD;
```

## Reflection

Reflection lets a program examine types and walk through their members. At compile time, Jai can inspect types, create new ones, analyze them, and generate code from them. Reflection through type info structs is available at runtime and at compile time.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup>

For a struct type `T`, `type_info(T)` makes the `members` field available. `type_info` takes a type, not a value, so the type info of a value is `type_info(type_of(value))`; jaic has no `type_info_of`. That pointer, cast to `Type_Info_Struct`, gives access to the struct's type info. When metaprogramming requests the type of an expression, the compiler requires that type info exist for it.<sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

## Runtime type info

### Types at runtime

No type is constructed while a program executes. The types of values are settled during compilation, and every type a program can express is recorded in the type info table. Struct type info is stored in that table.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

### Availability

Type info exists at compile time, and some of it remains accessible while the program runs. Whatever can be done with type info at runtime is also possible at compile time.<sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup>

The executable can embed type info for runtime use, and the same records can serve compile time and runtime. Runtime type information can describe values passed to procedures with type-safe variable arguments. Some compile-time values cannot be reached through `Type_Info`.<sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

### Storage in the executable

At the close of compilation, the compiler writes type info into the executable. Addresses held in the segment that stores type info are resolved while linking, so they are usable as soon as execution starts. The segment opens with a table of references to type info records, and the variable-length records follow that table immediately.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup>

Entries of the runtime type table are chosen from the compile-time table, keeping those that could be used while the program runs. When type info is exported, only the types the program references are included, together with the types those references point to recursively. The binary also contains the type info that is queried, along with the type info reachable from it.<sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup>

### Omission and export

Type info can be omitted from the executable while types keep working. `Type_Info` is exported to the executable by default, and the compiler can be configured not to export it. Type info can be removed from the runtime program, but it cannot be stripped at compile time.<sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup>

## Build options

When the `runtime_storageless_type_info` setting is on, a `Type` is essentially a numeric quantity rather than a reference to a Type_Info record. The setting also removes type information, so many features are unavailable. For embedded targets, a build can be set to reserve no space for runtime type information.<sup>[\[56\]](#ref-56)</sup><sup>[\[57\]](#ref-57)</sup>

With runtime type info generation disabled, or with type info switched off in embedded mode, type info exists only during compilation and occupies no place in the data segment.<sup>[\[1\]](#ref-1)</sup><sup>[\[58\]](#ref-58)</sup>

## Size and diagnostics

Type info adds to the size of the finished program. The compiler reports when a struct generates a large amount of type info, and `#type_info_no_size_complaint` disables that report. Marking a struct's members with `#type_info_none` removes nearly all of their Type_Info data when that information is unneeded.<sup>[\[59\]](#ref-59)</sup><sup>[\[60\]](#ref-60)</sup><sup>[\[61\]](#ref-61)</sup><sup>[\[62\]](#ref-62)</sup>

## Errors

A pointer to type info that a user constructs may not correspond to any type the program knows. Values of type info that code outside the compiler produces are invalid. A pointer to type info that has no storage cannot be dereferenced.<sup>[\[63\]](#ref-63)</sup><sup>[\[64\]](#ref-64)</sup><sup>[\[65\]](#ref-65)</sup>

Requesting type info that was omitted is a compile-time error. An error raised while generating type info is meant to halt processing that follows it.<sup>[\[51\]](#ref-51)</sup><sup>[\[66\]](#ref-66)</sup>

Applying `members` to type info that does not describe a struct is a compile-time error, since that type info has no such field. A non-constant struct member cannot be read through the struct's name unless an instance is supplied, and the compiler reports the attempt; `type_of(Flow_Updater.mode)` is allowed because it asks only for the member's type.<sup>[\[67\]](#ref-67)</sup><sup>[\[68\]](#ref-68)</sup>

## See also

- [Types](Spec-Types)
- [Pointers](Spec-Pointers)
- [Arrays and slices](Spec-Arrays-and-slices)
- [Strings](Spec-Strings)
- [Enums](Spec-Enums)
- [Unions and tagged unions](Spec-Unions-and-tagged-unions)
- [Casts and conversions](Spec-Casts-and-conversions)
- [Type inference](Spec-Type-inference)
- [Keyword index](Spec-Keyword-index)
- [Directive index](Spec-Directive-index)
- [Operator index](Spec-Operator-index)
- [Symbol index](Spec-Symbol-index)

## References

1. <a id="ref-1"></a>[Compiler Programming: Polymorphism Cleanup 3 (Jonathan Blow, 2017), at 3:25:23](https://www.youtube.com/watch?v=vMVGH2c_AVs&t=12323s)
2. <a id="ref-2"></a>[Compiler Programming: Tired Stream, just looking at polymorphism and thinking about what to do. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:33:10](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12790s)
3. <a id="ref-3"></a>[Compiler Programming: Tired Stream, just looking at polymorphism and thinking about what to do. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:33:33](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12813s)
4. <a id="ref-4"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:50:21](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=10221s)
5. <a id="ref-5"></a>[Demo: Run-Time (and Compile-Time) Type Information (Jonathan Blow, 2015), at 0:10:51](https://www.youtube.com/watch?v=JoNkttD_MUs&t=651s)
6. <a id="ref-6"></a>[Compiler Programming: Polymorphism Cleanup 3 (Jonathan Blow, 2017), at 3:25:36](https://www.youtube.com/watch?v=vMVGH2c_AVs&t=12336s)
7. <a id="ref-7"></a>[Demo: Run-Time (and Compile-Time) Type Information (Jonathan Blow, 2015), at 0:04:02](https://www.youtube.com/watch?v=JoNkttD_MUs&t=242s)
8. <a id="ref-8"></a>[Demo: Implicit Polymorphism, Stronger Type\_Info, Identifier Backslashes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:22:46](https://www.youtube.com/watch?v=0eYESiqMUmw&t=1366s)
9. <a id="ref-9"></a>[With Jai, you don't need Python (Valigo, 2025), at 0:27:37](https://www.youtube.com/watch?v=sG0BMBdTW8M&t=1657s)
10. <a id="ref-10"></a>[Type Reflections in Jai (Tsoding Daily, 2026), at 0:31:34](https://www.youtube.com/watch?v=Mxai0P3rUDk&t=1894s)
11. <a id="ref-11"></a>[With Jai, you don't need Python (Valigo, 2025), at 0:27:08](https://www.youtube.com/watch?v=sG0BMBdTW8M&t=1628s)
12. <a id="ref-12"></a>[Compiler Q\&A for the Beta People (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:13:34](https://www.youtube.com/watch?v=rq_jQ8FwmZE&t=4414s)
13. <a id="ref-13"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:29:19](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=8959s)
14. <a id="ref-14"></a>[Learning ADTs in Clojure transpiled to WASM on AWS Lambda. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:50:24](https://www.youtube.com/watch?v=LiraiTbXTPE&t=6624s)
15. <a id="ref-15"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:29:14](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=16154s)
16. <a id="ref-16"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:32:00](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=16320s)
17. <a id="ref-17"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:28:56](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=8936s)
18. <a id="ref-18"></a>[Demo: Implicit Polymorphism, Stronger Type\_Info, Identifier Backslashes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:21:18](https://www.youtube.com/watch?v=0eYESiqMUmw&t=1278s)
19. <a id="ref-19"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:58:18](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=3498s)
20. <a id="ref-20"></a>[Blast Processing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:40:00](https://www.youtube.com/watch?v=ok-4_Ybu150&t=6000s)
21. <a id="ref-21"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 4:13:51](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=15231s)
22. <a id="ref-22"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:39:39](https://www.youtube.com/watch?v=TpulrP96Dls&t=2379s)
23. <a id="ref-23"></a>[Compilermans (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:59:47](https://www.youtube.com/watch?v=fLhpH8knoP0&t=7187s)
24. <a id="ref-24"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:13:36](https://www.youtube.com/watch?v=70ZvcvevU24&t=4416s)
25. <a id="ref-25"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:07:29](https://www.youtube.com/watch?v=70ZvcvevU24&t=4049s)
26. <a id="ref-26"></a>[Learning Jai Programming – Episode 3 (Data Types, Variables \& Constants, 2026), at 0:19:32](https://www.youtube.com/watch?v=bSoT14x2iZE&t=1172s)
27. <a id="ref-27"></a>[Compiler Refactoring: Removing a bad thing about type matching. (Jonathan Blow, 2018), at 0:05:30](https://www.youtube.com/watch?v=8fl8Xo7AGG4&t=330s)
28. <a id="ref-28"></a>[River Diversion stuff (hope I don't get raided by EPA agent Walter Peck) (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:50:04](https://www.youtube.com/watch?v=Dqb2nOGsljw&t=3004s)
29. <a id="ref-29"></a>[Focus: A simple and fast text editor written in Jai (vblanco, 2023)](https://news.ycombinator.com/item?id=37368898)
30. <a id="ref-30"></a>[My approach to Parsing Command Line Arguments (Tsoding Daily, 2026), at 0:08:17](https://www.youtube.com/watch?v=DMuahT5Ae08&t=497s)
31. <a id="ref-31"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:17:50](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1070s)
32. <a id="ref-32"></a>[Livestream: Metaprogramming Use Case: Command-Line Argument Parsing, part 2 (Jonathan Blow, 2019), at 0:12:45](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=765s)
33. <a id="ref-33"></a>[Replacing printf, part 2 (Jonathan Blow, 2015), at 0:18:32](https://www.youtube.com/watch?v=1iuy05XQ4IA&t=1112s)
34. <a id="ref-34"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:47:06](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=2826s)
35. <a id="ref-35"></a>[Demo: Implicit Polymorphism, Stronger Type\_Info, Identifier Backslashes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:34:23](https://www.youtube.com/watch?v=0eYESiqMUmw&t=2063s)
36. <a id="ref-36"></a>[Q\&A: Making Programming Language Parsers, etc (Jonathan Blow, 2020), at 0:46:44](https://www.youtube.com/watch?v=lcF-HzlFYKE&t=2804s)
37. <a id="ref-37"></a>[Compiler programming: Splitting the Atom Table to remove contention. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:16:51](https://www.youtube.com/watch?v=lF1fR0CaGns&t=15411s)
38. <a id="ref-38"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 0:31:52](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1912s)
39. <a id="ref-39"></a>[Demo: Run-Time (and Compile-Time) Type Information (Jonathan Blow, 2015), at 0:37:03](https://www.youtube.com/watch?v=JoNkttD_MUs&t=2223s)
40. <a id="ref-40"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 0:40:12](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=2412s)
41. <a id="ref-41"></a>[Stealing ideas from NixOS (Tsoding Daily, 2026), at 0:11:53](https://www.youtube.com/watch?v=JWIregr388Y&t=713s)
42. <a id="ref-42"></a>[Jai is already better than C (absolute\_bajoding, 2026), at 0:02:06](https://www.youtube.com/watch?v=NXt-qH-rLJo&t=126s)
43. <a id="ref-43"></a>[Replacing printf (Jonathan Blow, 2015), at 0:04:03](https://www.youtube.com/watch?v=yXhYU74yVfY&t=243s)
44. <a id="ref-44"></a>[Type Reflections in Jai (Tsoding Daily, 2026), at 0:57:42](https://www.youtube.com/watch?v=Mxai0P3rUDk&t=3462s)
45. <a id="ref-45"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:28:14](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=16094s)
46. <a id="ref-46"></a>[Q\&A: Making Programming Language Parsers, etc (Jonathan Blow, 2020), at 0:48:24](https://www.youtube.com/watch?v=lcF-HzlFYKE&t=2904s)
47. <a id="ref-47"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:28:37](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=16117s)
48. <a id="ref-48"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:32:18](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=1938s)
49. <a id="ref-49"></a>[r/Jai threads (DustinGadal, 2023)](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ybhgn/)
50. <a id="ref-50"></a>[Making Value for the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:34:57](https://www.youtube.com/watch?v=BdpCscUNxo4&t=5697s)
51. <a id="ref-51"></a>[Compiler Programming (5) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:42:25](https://www.youtube.com/watch?v=hWzga7_44dE&t=6145s)
52. <a id="ref-52"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:45:06](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=2706s)
53. <a id="ref-53"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:40:00](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=6000s)
54. <a id="ref-54"></a>[Demo: Run-Time (and Compile-Time) Type Information (Jonathan Blow, 2015), at 0:08:39](https://www.youtube.com/watch?v=JoNkttD_MUs&t=519s)
55. <a id="ref-55"></a>[Metaprogramming: Further work on command line arguments module. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:23:48](https://www.youtube.com/watch?v=WUdOcgSASJo&t=1428s)
56. <a id="ref-56"></a>[r/Jai threads (DustinGadal, 2023), line 142](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/)
57. <a id="ref-57"></a>[Replacing printf, part 3 (Jonathan Blow, 2015), at 1:55:03](https://www.youtube.com/watch?v=ue5MOTCaqSw&t=6903s)
58. <a id="ref-58"></a>[Compiler Programming: Tired Stream, just looking at polymorphism and thinking about what to do. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:30:37](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12637s)
59. <a id="ref-59"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 5:02:19](https://www.youtube.com/watch?v=RWQhXr24vr8&t=18139s)
60. <a id="ref-60"></a>[Programming: Kompiler Kode Klean Up (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:17:32](https://www.youtube.com/watch?v=Il_s0jLlLxE&t=1052s)
61. <a id="ref-61"></a>[Juicing... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:15:44](https://www.youtube.com/watch?v=QIaVIYaxTbA&t=4544s)
62. <a id="ref-62"></a>[Harvey Dent, can we trust him? (12) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:42:02](https://www.youtube.com/watch?v=TamWO0cYRzk&t=6122s)
63. <a id="ref-63"></a>[Compiler Q\&A for the Beta People (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:31:24](https://www.youtube.com/watch?v=rq_jQ8FwmZE&t=1884s)
64. <a id="ref-64"></a>[Random: Compile-time Bindings Generator (in Jai + Go) (Judah, 2024), at 0:28:38](https://www.youtube.com/watch?v=q5k4ZGFBbxw&t=1718s)
65. <a id="ref-65"></a>[Demo: Run-Time (and Compile-Time) Type Information (Jonathan Blow, 2015), at 0:35:15](https://www.youtube.com/watch?v=JoNkttD_MUs&t=2115s)
66. <a id="ref-66"></a>[Super Stream Sunday: Compiler Debugging (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:03:08](https://www.youtube.com/watch?v=r36pSmvIIfE&t=10988s)
67. <a id="ref-67"></a>[Metaprogramming: Further work on command line arguments module. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:20:44](https://www.youtube.com/watch?v=WUdOcgSASJo&t=1244s)
68. <a id="ref-68"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:35:42](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=12942s)

---

Generated from [`docs/language/type-info.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/type-info.md).
