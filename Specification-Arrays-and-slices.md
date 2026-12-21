[Specification](Specification) › [Types](Specification#types) › Arrays and slices

Fixed, resizable and dynamic arrays, slices, bucket arrays and bounds checking.

## Fixed-size arrays

A fixed-size array type has its length between square brackets ahead of the element type. The length may be a compile-time count. Since a fixed-size array knows its own size, no count is needed for it. The declaration below shows a fixed-size array of eight elements.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

```jai
splashes: [8] Turbulence_Splash;
```

## Array kinds and type identity

Arrays are either static or dynamic. Two fixed-size arrays belong to the same type only when their lengths match. Array types are kept separate from polymorphic structs, and they are non-polymorphic by default. A multidimensional array occupies a single block of memory.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

## Array count and truth value

The count of an array has type `s64`. An array used as an [`if`](Specification-Control-flow#if-statements) condition is true when its count is nonzero, so an empty array is false.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

## Dynamically sized and unsized arrays

Writing `[..]` before an element type produces a dynamically sized array, and writing `[]` produces an array type whose size is unknown. A value of an unsized array type is stored as a struct holding a pointer to the array data, which adds one level of indirection. The declaration below shows a dynamically sized array of `Single_Move` values.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

```jai
single_moves: [..] Single_Move;
```

A procedure parameter can use `[..]` as well, including behind a pointer. The declaration below shows a parameter that takes a pointer to a dynamically sized array, with [`null`](Specification-Pointers#null) as its default.<sup>[\[16\]](#ref-16)</sup>

```jai
dragon_segments: *[..] Dragon_Segment = null
```

## Dynamic arrays

Dynamic arrays belong to the language itself and are not supplied by a library. A dynamic array stores its data, its count, its capacity and its allocator.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

Upon creation, an array takes its allocator from the context and keeps that allocator for later use. Operations performed under another context leave that allocator unchanged. Dynamic arrays require a context allocator. Dynamic arrays are normally released by explicit freeing, although the built-in destructor frees their allocated memory.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

Adding elements can reallocate the data, and elements of a resizable array can move, so earlier element pointers may no longer be valid. The built-in automatically resizing array exposes a `size` field that can be assigned directly, and in some cases the programmer is expected to assign it.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

## Array views and slices

When a variable has the explicit type `[]int` and is set from an array literal, it may be a non-constant view over read-only memory. Jai has no special notation for building an array view out of another range. The declaration below shows such a variable, initialized from a literal of five integers.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

```jai
numbers: []int = .[1, 3, 5, 7, 9];
```

Mutable and immutable slices are distinct types. A resizable array is automatically converted to an array view, so it can be passed to any procedure that accepts an array view.<sup>[\[29\]](#ref-29)</sup><sup>[\[25\]](#ref-25)</sup>

## Subscripting

Square brackets subscript an array, and the result of a subscript has the element type of the array. A subscript parses as a binary operation: the subscripted value appears on the left and the index on the right. Arrays provide an overload of `[]`, and each index operation invokes that operator function.<sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

A pointer to an element, such as the `data` of a string, can be subscripted too: the index counts elements from the pointer. Before overload resolution, the compiler verifies that a subscript is an integer. An attempt to subscript a value that is not an array is reported as an error, as the example below shows.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup>

```jai
prev_row :: [100] int; prev_row[0] = 1;
```

## Constant indexing

A constant index into an array is resolved, at compile time, to the element's real value. Type inference is the stage at which this substitution takes place. Obtaining a pointer to a substituted value is an error when that value has no address.<sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

## Value semantics

Arrays have value semantics: an assignment duplicates the elements. A fixed-size array passed to a parameter of the same fixed-size type is copied, and the procedure cannot change it. A fixed-size array passed to an array view parameter is not copied: the view reads and writes the caller's elements.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

## Element construction and destruction

Each array type keeps its constructor, destructor and initializer as distinct slots. The array itself does not construct or destruct its elements, and element types with complicated destructors must be handled by the programmer.<sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

A global array of struct elements has its constructors called at program start and its destructors called at shutdown. The data member of a global array whose size is not fixed is not constant.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup>

## Bucket arrays

Buckets are obtained one at a time, so element pointers stay valid while the bucket array is modified. A bucket array with capacity 20 places up to 20 items in each bucket, and it does not get resized to take in more.<sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup>

A new item is placed in the earliest non-full bucket, at that bucket's lowest free slot. Once a bucket is full, the array no longer lists it among its non-full buckets. When no bucket is non-full, a new bucket is obtained from the base allocator. A bucket array takes its memory from the default allocator unless other allocators are set for it.<sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup>

## Relative arrays

A relative modifier cannot be applied to a fixed array, since such arrays have no pointer storage. Resizable arrays lack a relative form, and they cannot be used with relative pointers. Array views have relative forms, and relative arrays share the designator used for other relative pointers.<sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup><sup>[\[57\]](#ref-57)</sup>

## Bounds checking

Bounds checking is active by default, and array bounds checks occur on all platforms. An index that is statically known to be out of range is reported at compile time. An array literal whose element count is statically known can fail the check at compile time. Indexing an array whose length cannot be determined during compilation fails at run time when the index is out of bounds.<sup>[\[58\]](#ref-58)</sup><sup>[\[59\]](#ref-59)</sup><sup>[\[60\]](#ref-60)</sup><sup>[\[61\]](#ref-61)</sup><sup>[\[62\]](#ref-62)</sup>

The checks may be disabled, or put into a fatal reporting mode. The array bounds check system cannot be hooked into.<sup>[\[63\]](#ref-63)</sup><sup>[\[64\]](#ref-64)</sup>

The `#no_abc` directive switches off array bounds checking. Its scope is either a single expression, placed ahead of a subscript, or a whole block. The effect is fixed by source position rather than at run time, so the directive adds no run-time cost.<sup>[\[65\]](#ref-65)</sup><sup>[\[66\]](#ref-66)</sup>

## See also

- [Types](Specification-Types)
- [Pointers](Specification-Pointers)
- [Strings](Specification-Strings)
- [Enums](Specification-Enums)
- [Unions and tagged unions](Specification-Unions-and-tagged-unions)
- [Casts and conversions](Specification-Casts-and-conversions)
- [Type inference](Specification-Type-inference)
- [Type information and reflection](Specification-Type-information-and-reflection)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[VRholio (UNOFFICIAL Jonathan Blow stream archive, 2024), at 0:27:46](https://www.youtube.com/watch?v=bfXC4md50bM&t=1666s)
2. <a id="ref-2"></a>[New Rewind UI (streaming as long as it takes to get it done) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:43:33](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=17013s)
3. <a id="ref-3"></a>[Jai compiler: figuring out the WASM situation #2. (Raphael Luba, 2023), at 0:45:53](https://www.youtube.com/watch?v=sfOQQpAl0a4&t=2753s)
4. <a id="ref-4"></a>[Finishing reading this long article ... then working on water stuff a bit. (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:50:09](https://www.youtube.com/watch?v=kh6_9Dp6UMw&t=3009s)
5. <a id="ref-5"></a>[Gam Programmin' (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:50:19](https://www.youtube.com/watch?v=2HQm_Wxz1lE&t=10219s)
6. <a id="ref-6"></a>[Let's Essaying to prepare to Expand Beta to more ///PRIVATE\\\ individuals. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:21:30](https://www.youtube.com/watch?v=Wv1e3Q-q4ng&t=1290s)
7. <a id="ref-7"></a>[A Wrong Turn, part 1 (Jonathan Blow, 2018), at 0:30:45](https://www.youtube.com/watch?v=gTtykZ8IHXQ&t=1845s)
8. <a id="ref-8"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:00:53](https://www.youtube.com/watch?v=hx8laU_uyB4&t=7253s)
9. <a id="ref-9"></a>[r/Jai threads (DustinGadal, 2023)](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7yhgr7/)
10. <a id="ref-10"></a>[The power and simplicity of Jai (Valigo, 2026), at 0:26:40](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=1600s)
11. <a id="ref-11"></a>[Focus: A simple and fast text editor written in Jai (vblanco, 2023)](https://news.ycombinator.com/item?id=37369342)
12. <a id="ref-12"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:46:31](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=17191s)
13. <a id="ref-13"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:46:50](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=17210s)
14. <a id="ref-14"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:46:57](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=17217s)
15. <a id="ref-15"></a>[Discussion: Puzzle Game Movement Systems, with Sean Barrett. (Jonathan Blow, 2020), at 2:18:50](https://www.youtube.com/watch?v=_tMb7OS2TOU&t=8330s)
16. <a id="ref-16"></a>[Mirror Beam Stream (and maybe pizza) (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:59:26](https://www.youtube.com/watch?v=aHyxcGo-Ipw&t=7166s)
17. <a id="ref-17"></a>[Computers don't need line numbers, humans do! (absolute\_bajoding, 2026), at 0:03:55](https://www.youtube.com/watch?v=omHf0HePl8I&t=235s)
18. <a id="ref-18"></a>[The power and simplicity of Jai (Valigo, 2026), at 0:25:21](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=1521s)
19. <a id="ref-19"></a>[Compiler Programming: Better Procedure Calls (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:25:34](https://www.youtube.com/watch?v=12dweiJvMXk&t=5134s)
20. <a id="ref-20"></a>[🖥️ JP plays with Jai - Twitch stream - 2020-04-29 (JanPaul123, 2021), at 1:51:12](https://www.youtube.com/watch?v=lydpAi40x54&t=6672s)
21. <a id="ref-21"></a>[Jai Sessions: Json parser from scratch (Judah, 2025), at 0:35:14](https://www.youtube.com/watch?v=X97gZ-o9Hvc&t=2114s)
22. <a id="ref-22"></a>[Demo: Arguments after varargs, array-to-bool, C string ergonomics (Jonathan Blow, 2018), at 0:56:51](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=3411s)
23. <a id="ref-23"></a>[Q\&A: Constructors, Destructors (Jonathan Blow, 2017), at 0:03:52](https://www.youtube.com/watch?v=wfG2mCPzIA4&t=232s)
24. <a id="ref-24"></a>[Programming: Player Turning and the Transaction System (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:27:45](https://www.youtube.com/watch?v=kAOYy-AaYHQ&t=1665s)
25. <a id="ref-25"></a>[Watch an Odin programmer try Jai, live! (Karl Zylinski, 2025), at 2:12:30](https://www.youtube.com/watch?v=Qx2-2IZVIN4&t=7950s)
26. <a id="ref-26"></a>[double tap EZ clap (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:51:54](https://www.youtube.com/watch?v=sNjQtMURp7g&t=6714s)
27. <a id="ref-27"></a>[Native desktop programming with immediate mode UI with Jai on Linux LIVE (Valigo, 2025), at 1:20:37](https://www.youtube.com/watch?v=goMRxCarlbg&t=4837s)
28. <a id="ref-28"></a>[r/Jai threads (NoelWidmer, 2024)](https://www.reddit.com/r/Jai/comments/1dh9kri/question_about_code_from_the_way_to_jai_chapter_18/l92vso5/)
29. <a id="ref-29"></a>[When UI Library is Bad — Offline Stream #13 (Tsoding Daily, 2021), at 0:15:26](https://www.youtube.com/watch?v=yUGvLUPtgXY&t=926s)
30. <a id="ref-30"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:43:52](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=17032s)
31. <a id="ref-31"></a>[Discussion with Casey Muratori about how easy precedence is... (Jonathan Blow, 2024), at 0:53:26](https://www.youtube.com/watch?v=fIPO4G42wYE&t=3206s)
32. <a id="ref-32"></a>[Wait, but Who's Debugging the Debugger?! (Tsoding Daily, 2023), at 0:49:46](https://www.youtube.com/watch?v=ux3s1IIvNdg&t=2986s)
33. <a id="ref-33"></a>[r/Jai threads (SanianCreations, 2022)](https://www.reddit.com/r/Jai/comments/y9dcr6/syntax_proposal_for_dereferencing_i_know_the/it6ktvp/)
34. <a id="ref-34"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 9:15:58](https://www.youtube.com/watch?v=RWQhXr24vr8&t=33358s)
35. <a id="ref-35"></a>[Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:12:26](https://www.youtube.com/watch?v=y1iH90Q6AS0&t=15146s)
36. <a id="ref-36"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:20:26](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=1226s)
37. <a id="ref-37"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:37:38](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27458s)
38. <a id="ref-38"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:37:52](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27472s)
39. <a id="ref-39"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:38:05](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27485s)
40. <a id="ref-40"></a>[Rescuing Sidney Coleman from Purgatory (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:27:14](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=8834s)
41. <a id="ref-41"></a>[Jonathan Blow on Why C's Declaration Syntax Is a Mess (Jonathan Blow Clips, 2026), at 0:08:51](https://www.youtube.com/watch?v=RIJtKO8Bywc&t=531s)
42. <a id="ref-42"></a>[Random: Compile-time Bindings Generator (in Jai + Go) (Judah, 2024), at 0:05:18](https://www.youtube.com/watch?v=q5k4ZGFBbxw&t=318s)
43. <a id="ref-43"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:29:06](https://www.youtube.com/watch?v=RWQhXr24vr8&t=8946s)
44. <a id="ref-44"></a>[Game Development To Do List: Infinity Minus One War (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:02:48](https://www.youtube.com/watch?v=KLPEpXZuiqM&t=3768s)
45. <a id="ref-45"></a>[Constructors, Destructors (Jonathan Blow, 2017), at 0:51:24](https://www.youtube.com/watch?v=8C6zuDDGU2w&t=3084s)
46. <a id="ref-46"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:39:24](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27564s)
47. <a id="ref-47"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:21:11](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=1271s)
48. <a id="ref-48"></a>[Chill Game Programming (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:53:47](https://www.youtube.com/watch?v=HhW5y7M47xc&t=6827s)
49. <a id="ref-49"></a>[Demo: Iterators, (Overloading x Polymorphism) (Jonathan Blow, 2016), at 0:23:17](https://www.youtube.com/watch?v=COQKyOCAxOQ&t=1397s)
50. <a id="ref-50"></a>[Demo: Iterators, (Overloading x Polymorphism) (Jonathan Blow, 2016), at 0:23:24](https://www.youtube.com/watch?v=COQKyOCAxOQ&t=1404s)
51. <a id="ref-51"></a>[Demo: Iterators, (Overloading x Polymorphism) (Jonathan Blow, 2016), at 0:23:33](https://www.youtube.com/watch?v=COQKyOCAxOQ&t=1413s)
52. <a id="ref-52"></a>[Chill Game Programming (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:55:51](https://www.youtube.com/watch?v=HhW5y7M47xc&t=6951s)
53. <a id="ref-53"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:53:42](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=6822s)
54. <a id="ref-54"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:05:14](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=7514s)
55. <a id="ref-55"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:52:30](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=6750s)
56. <a id="ref-56"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:50:50](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=6650s)
57. <a id="ref-57"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:25:04](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=1504s)
58. <a id="ref-58"></a>[r/Jai threads (wrapperup, 2026)](https://www.reddit.com/r/Jai/comments/1rs6z4u/how_would_you_describe_or_compare_jais_complexity/oa53wm4/)
59. <a id="ref-59"></a>[Compiler Debugging: x64 stuff, implicit cast fix (Jonathan Blow, 2017), at 0:00:30](https://www.youtube.com/watch?v=kVC4UmPv6ic&t=30s)
60. <a id="ref-60"></a>[The 4th of Compily Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:32:03](https://www.youtube.com/watch?v=XKf9N3F5LBY&t=5523s)
61. <a id="ref-61"></a>[Compiler Programming: Attacc the Bacc End (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:14:03](https://www.youtube.com/watch?v=pQSgbvlC0KY&t=11643s)
62. <a id="ref-62"></a>[Compiler Programming: Attacc the Bacc End (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:14:10](https://www.youtube.com/watch?v=pQSgbvlC0KY&t=11650s)
63. <a id="ref-63"></a>[Compiler Pro Gramming: Important Safety Features (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:04:14](https://www.youtube.com/watch?v=2aUs-F13kf8&t=7454s)
64. <a id="ref-64"></a>[Bananas: Resurrection (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:11:06](https://www.youtube.com/watch?v=LSN9QSaKg34&t=11466s)
65. <a id="ref-65"></a>[Demo: Bounds check, here strings, overloading. (Jonathan Blow, 2015), at 0:06:07](https://www.youtube.com/watch?v=4h-0Sc2jK88&t=367s)
66. <a id="ref-66"></a>[Demo: Bounds check, here strings, overloading. (Jonathan Blow, 2015), at 0:12:08](https://www.youtube.com/watch?v=4h-0Sc2jK88&t=728s)

---

Source: [`docs/spec/types/arrays.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/types/arrays.md), published with its references linked.
