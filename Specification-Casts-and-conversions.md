[Specification](Specification) › [Types](Specification#types) › Casts and conversions

Explicit casts, `xx`, implicit conversions and numeric conversions.

## Explicit casts

Casting uses dedicated syntax rather than a call to an intrinsic procedure. The form is `cast(DestinationType, expression)`, which names the destination type first. A cast has high operator precedence: in an expression that divides a cast of `clock` by 90000.0, the cast is applied before the division.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

Specifying a modifier flag that is already set is an error. The `no_check` modifier applies to a cast and turns off overflow checking, so a value that does not fit the destination type produces no error.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

```jai
cast, no_check (Key_Code) #char "D"
```

## Numeric conversions

A cast from a floating-point type to an integer truncates toward zero, so a nonnegative input gives the same integer as `floor`. A value above `2**64` is not kept by a cast to `s64`. A runtime check can be added to each numeric cast at compile time on request.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

## Implicit conversions

The compiler does not implicitly convert an integer variable to a float, so the programmer must write a cast for that conversion. Numeric values may be assigned without a cast to a wider type whenever that type can represent them. A conversion is refused when the destination is too narrow, and also when a signed integer would be converted to an unsigned type.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

Passing an `Action_Icon` value where `u32` is expected yields a type mismatch error. A numeric constant does not convert implicitly into an integer type alias in the case in question. Conversions with a runtime cost are not performed automatically.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

During type checking, an implicit cast may be placed in an expression slot. Jai examines implicit array-to-pointer casts in procedure calls and in assignments. A value of a struct can be converted implicitly to a substruct.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## Auto casts

The form `xx expression` is an auto cast, and the destination type is deduced by the compiler. An AutoCast is handled as though a cast had been spelled out, so an AutoCast with no known conversion between the types is rejected.<sup>[\[2\]](#ref-2)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

An AutoCast is available for pairs of types that a cast may legitimately connect, but two structs passed by value are excluded. An AutoCast used to infer a declaration's type is an error reported at that declaration.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

## Boolean conversions

Applying `!!` to an integer yields a `bool`: nonzero inputs produce true, and zero produces false. Integer literals with values `1` and `0` are accepted by `xx` where a `bool` is expected.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

```jai
foo : bool = xx 1;
bar : bool = xx 0;
```

Casting an array to `bool` is resolved during compilation when the array is known at compile time. An empty array converts to [`false`](Specification-Types#booleans) under a `bool` cast, and a nonempty array converts to [`true`](Specification-Types#booleans). The array-to-bool conversion never happens implicitly: a procedure parameter of type `bool` rejects an array argument at compile time.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup>

## Pointer casts

A pointer cast makes an address be treated as pointing to another type. Retargeting a pointer from `float` to `uint32` leaves the value in memory unchanged. The compiler accepts a cast from a pointer to an array type, but the result of such a cast may be incorrect. Such a cast copies the array onto the stack, so changes to the copy do not modify the data the original pointer refers to.<sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup>

An integer can be cast to a pointer. A pointer to `Type_Info` can be cast to `Type_Info_Pointer`. The result of casting a constant pointer to an integer remains a constant. A relative pointer converted to the integer type used for its storage yields the integer held inside that pointer.<sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup>

## Casts to any

A cast to `any` records the type information required to handle the original value. A `Variant` converted to `Any` produces an `Any` holding the variant's own type_info, not the type_info of its base type.<sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

## See also

- [Types](Specification-Types)
- [Pointers](Specification-Pointers)
- [Arrays and slices](Specification-Arrays-and-slices)
- [Strings](Specification-Strings)
- [Enums](Specification-Enums)
- [Unions and tagged unions](Specification-Unions-and-tagged-unions)
- [Type inference](Specification-Type-inference)
- [Type information and reflection](Specification-Type-information-and-reflection)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Morning Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:53:50](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=10430s)
2. <a id="ref-2"></a>[r/Jai threads (klungs, 2026)](https://www.reddit.com/r/Jai/comments/1rs6z4u/how_would_you_describe_or_compare_jais_complexity/oa6a9hu/)
3. <a id="ref-3"></a>[UI Situation (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:42:43](https://www.youtube.com/watch?v=TQGvM273dog&t=6163s)
4. <a id="ref-4"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:55:41](https://www.youtube.com/watch?v=hx8laU_uyB4&t=3341s)
5. <a id="ref-5"></a>[Value go brrrrrrr (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:43:23](https://www.youtube.com/watch?v=4MBXWFfGYpo&t=6203s)
6. <a id="ref-6"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:24:56](https://www.youtube.com/watch?v=Hc54pB7IXak&t=1496s)
7. <a id="ref-7"></a>[Compiler: Let's Make This Cephes Math Trig Function Situation Better (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:17:01](https://www.youtube.com/watch?v=LTDHW-yItjo&t=8221s)
8. <a id="ref-8"></a>[Compiler: Let's Make This Cephes Math Trig Function Situation Better (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:53:15](https://www.youtube.com/watch?v=LTDHW-yItjo&t=3195s)
9. <a id="ref-9"></a>[Compiler Pro Gramming: Important Safety Features (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:28:41](https://www.youtube.com/watch?v=2aUs-F13kf8&t=1721s)
10. <a id="ref-10"></a>[Super Stream Sunday: Compiler Debugging (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:20:29](https://www.youtube.com/watch?v=dKqujbVGvFM&t=8429s)
11. <a id="ref-11"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:29:49](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1789s)
12. <a id="ref-12"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:30:13](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1813s)
13. <a id="ref-13"></a>[New Rewind UI (streaming as long as it takes to get it done) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:46:02](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=13562s)
14. <a id="ref-14"></a>[Compiler Programming \& Jon Blow plays Dead Cells (UNOFFICIAL Jonathan Blow stream archive, 2018), at 1:53:40](https://www.youtube.com/watch?v=52Tp3wuAuOw&t=6820s)
15. <a id="ref-15"></a>[Compiler Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:45:09](https://www.youtube.com/watch?v=mEXk8gnX2u0&t=2709s)
16. <a id="ref-16"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:13:50](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=4430s)
17. <a id="ref-17"></a>[Metaprogram Stuff (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:12:36](https://www.youtube.com/watch?v=_MbyhVwSvjU&t=756s)
18. <a id="ref-18"></a>[New Year's Streamve Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:12:31](https://www.youtube.com/watch?v=Xe3Ze0rMwsE&t=7951s)
19. <a id="ref-19"></a>[Game Engine Programming Sound HUD (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:07:18](https://www.youtube.com/watch?v=GR4wJEvo3Pc&t=4038s)
20. <a id="ref-20"></a>[Game Engine Programming: Sound HUD (Jonathan Blow, 2018), at 0:59:23](https://www.youtube.com/watch?v=6ajukJj5ImI&t=3563s)
21. <a id="ref-21"></a>[Compiler Debugging: x64 stuff, implicit cast fix (Jonathan Blow, 2017), at 2:40:17](https://www.youtube.com/watch?v=kVC4UmPv6ic&t=9617s)
22. <a id="ref-22"></a>[Auto-cast (Jonathan Blow, 2015), at 1:20:19](https://www.youtube.com/watch?v=NNvaT1lpvkk&t=4819s)
23. <a id="ref-23"></a>[r/Jai threads (s0litar1us, 2024)](https://www.reddit.com/r/Jai/comments/1avpzrd/can_booleans_be_declared_as_0_and_1_instead_of/krc9zlx/)
24. <a id="ref-24"></a>[beattiecameron/gltf\_parser, modules/jaison/module.jai:262](https://github.com/beattiecameron/gltf_parser/blob/061fb83bd38f44e2ec01eeb76c237305319c4af4/modules/jaison/module.jai#L262)
25. <a id="ref-25"></a>[Demo: Arguments after varargs, array-to-bool, C string ergonomics (Jonathan Blow, 2018), at 0:08:22](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=502s)
26. <a id="ref-26"></a>[Demo: Arguments after varargs, array-to-bool, C string ergonomics (Jonathan Blow, 2018), at 0:07:08](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=428s)
27. <a id="ref-27"></a>[Demo: Arguments after varargs, array-to-bool, C string ergonomics (Jonathan Blow, 2018), at 0:07:18](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=438s)
28. <a id="ref-28"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 1:04:41](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=3881s)
29. <a id="ref-29"></a>[I thought this was IMPOSSIBLE without OpenGL (Olive.c Ep.13 - Depth Buffer a.k.a. Z-buffer) (Tsoding Daily, 2023), at 0:22:11](https://www.youtube.com/watch?v=hntJGPGdgLg&t=1331s)
30. <a id="ref-30"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:08:57](https://www.youtube.com/watch?v=9nx08aBjG5s&t=537s)
31. <a id="ref-31"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:44:38](https://www.youtube.com/watch?v=9nx08aBjG5s&t=2678s)
32. <a id="ref-32"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 6:24:56](https://www.youtube.com/watch?v=RWQhXr24vr8&t=23096s)
33. <a id="ref-33"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:44:46](https://www.youtube.com/watch?v=7xrskLZe0OY&t=2686s)
34. <a id="ref-34"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:39:24](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27564s)
35. <a id="ref-35"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:31:08](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5468s)
36. <a id="ref-36"></a>[Compiler programming: Splitting the Atom Table to remove contention. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:45:36](https://www.youtube.com/watch?v=lF1fR0CaGns&t=13536s)
37. <a id="ref-37"></a>[Delivering Value to the People (short stream) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:57:19](https://www.youtube.com/watch?v=-36xXarIGlg&t=3439s)

---

Source: [`docs/spec/types/casts.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/types/casts.md), published with its references linked.
