[Specification](Specification) › [Types](Specification#types) › Casts and conversions

Explicit casts, `xx`, implicit conversions and numeric conversions.

## Cast syntax

An expression is cast with the form `cast(DestinationType, expression)`. The `cast` keyword is special syntax, not a compiler intrinsic procedure, and it binds tightly enough to have high operator precedence.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

## Numeric conversions

A value greater than `2**64` is not preserved when it is cast to `s64`. A floating-point value cast to an integer type rounds toward zero; when the value is nonnegative, the result equals its floor.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

```jai
j := cast(s64) (x/PI04);
```

### Runtime checks and cast modifiers

Every numeric cast can receive a runtime check when that check is requested at compile time. Giving the same cast modifier flag more than once is an error. A cast marked with `no_check` turns off overflow checking, so a value that does not fit the destination produces no error.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

```jai
cast, no_check (Key_Code) #char "D"
```

## Casts to any

A cast of a value to `any` stores that value's type information with it. When a `Variant` is cast to `any`, the resulting `any` carries the Variant's concrete type information, not that of its base type.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Pointer casts

A pointer cast makes the compiler regard a memory location as holding a value of another type. A cast of a `float` pointer to a `uint32` pointer makes the compiler interpret the bits behind it under the new type, and the stored value is left unchanged.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

The compiler accepts a cast from an integer to a pointer, and a pointer to `Type_Info` can be cast to `Type_Info_Pointer`. A relative pointer converted to its underlying integer type produces the integer held inside it.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

The compiler accepts casts from a pointer to an array type. Such a cast produces a stack-allocated duplicate of the array, so writes to the duplicate leave the data at the original pointer unchanged.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

## Auto casts

The auto cast is written `xx expression`, and the compiler infers its destination type. It is handled as though an explicit cast had been written, so the compiler must know how to convert between the two types, and it rejects the cast when no such conversion is known. An auto cast applies between types that can legitimately be cast, but not between two structs passed by value. A declaration whose inferred type comes from an auto cast produces a compile error at that declaration.<sup>[\[1\]](#ref-1)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

## Casts to bool

Applied to the literals 1 and 0, `xx` produces a `bool`. Applying `!!` to an integer yields a `bool`. Any nonzero value becomes true, and zero becomes false.<sup>[\[24\]](#ref-24)</sup>

```jai
foo : bool = !!1;
bar : bool = !!0;
```

An array cast to `bool` is false when it is empty and true otherwise. When the array's contents are known at compile time, the cast is evaluated at compile time. An array-to-`bool` cast is never applied implicitly when an array is passed to a procedure expecting `bool`, and that use is a compile-time error.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup>

## Implicit conversions

Jai does not implicitly convert an integer to a float; the programmer must request that cast explicitly. The compiler never carries out, on its own, a conversion that costs something at runtime.<sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

A numeric literal or variable converts implicitly into a wider type whenever that wider type has room for its value. Conversion is refused when the destination is too small, and a signed integer is refused when converted to an unsigned type. A literal needs no cast where a typed variable would need one. Passing an `Action_Icon` where a `u32` is expected is a type mismatch error.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

The type checker may insert an implicit cast at an expression position. An array is implicitly cast to a pointer, and Jai checks that conversion in procedure calls and in assignments. A cast that is not an easy cast remains explicit rather than being hidden as an implicit conversion.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

The compiler converts a value to a substruct type without a cast written in the source. A numeric constant is not accepted when implicitly converted to an alias of an integer type.<sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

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

1. <a id="ref-1"></a>[r/Jai threads (klungs, 2026)](https://www.reddit.com/r/Jai/comments/1rs6z4u/how_would_you_describe_or_compare_jais_complexity/oa6a9hu/)
2. <a id="ref-2"></a>[Morning Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:53:50](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=10430s)
3. <a id="ref-3"></a>[UI Situation (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:42:43](https://www.youtube.com/watch?v=TQGvM273dog&t=6163s)
4. <a id="ref-4"></a>[Compiler: Let's Make This Cephes Math Trig Function Situation Better (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:17:01](https://www.youtube.com/watch?v=LTDHW-yItjo&t=8221s)
5. <a id="ref-5"></a>[Compiler: Let's Make This Cephes Math Trig Function Situation Better (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:24:31](https://www.youtube.com/watch?v=LTDHW-yItjo&t=1471s)
6. <a id="ref-6"></a>[Compiler: Let's Make This Cephes Math Trig Function Situation Better (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:25:45](https://www.youtube.com/watch?v=LTDHW-yItjo&t=1545s)
7. <a id="ref-7"></a>[Compiler Pro Gramming: Important Safety Features (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:28:41](https://www.youtube.com/watch?v=2aUs-F13kf8&t=1721s)
8. <a id="ref-8"></a>[Value go brrrrrrr (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:43:23](https://www.youtube.com/watch?v=4MBXWFfGYpo&t=6203s)
9. <a id="ref-9"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:24:56](https://www.youtube.com/watch?v=Hc54pB7IXak&t=1496s)
10. <a id="ref-10"></a>[Compiler programming: Splitting the Atom Table to remove contention. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:45:36](https://www.youtube.com/watch?v=lF1fR0CaGns&t=13536s)
11. <a id="ref-11"></a>[Delivering Value to the People (short stream) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:57:19](https://www.youtube.com/watch?v=-36xXarIGlg&t=3439s)
12. <a id="ref-12"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 1:04:41](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=3881s)
13. <a id="ref-13"></a>[I thought this was IMPOSSIBLE without OpenGL (Olive.c Ep.13 - Depth Buffer a.k.a. Z-buffer) (Tsoding Daily, 2023), at 0:22:14](https://www.youtube.com/watch?v=hntJGPGdgLg&t=1334s)
14. <a id="ref-14"></a>[I thought this was IMPOSSIBLE without OpenGL (Olive.c Ep.13 - Depth Buffer a.k.a. Z-buffer) (Tsoding Daily, 2023), at 0:22:11](https://www.youtube.com/watch?v=hntJGPGdgLg&t=1331s)
15. <a id="ref-15"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 6:24:56](https://www.youtube.com/watch?v=RWQhXr24vr8&t=23096s)
16. <a id="ref-16"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:44:46](https://www.youtube.com/watch?v=7xrskLZe0OY&t=2686s)
17. <a id="ref-17"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:31:08](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5468s)
18. <a id="ref-18"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:08:57](https://www.youtube.com/watch?v=9nx08aBjG5s&t=537s)
19. <a id="ref-19"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:44:38](https://www.youtube.com/watch?v=9nx08aBjG5s&t=2678s)
20. <a id="ref-20"></a>[Game Engine Programming Sound HUD (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:07:18](https://www.youtube.com/watch?v=GR4wJEvo3Pc&t=4038s)
21. <a id="ref-21"></a>[Game Engine Programming: Sound HUD (Jonathan Blow, 2018), at 0:59:23](https://www.youtube.com/watch?v=6ajukJj5ImI&t=3563s)
22. <a id="ref-22"></a>[Compiler Debugging: x64 stuff, implicit cast fix (Jonathan Blow, 2017), at 2:40:17](https://www.youtube.com/watch?v=kVC4UmPv6ic&t=9617s)
23. <a id="ref-23"></a>[Auto-cast (Jonathan Blow, 2015), at 1:20:19](https://www.youtube.com/watch?v=NNvaT1lpvkk&t=4819s)
24. <a id="ref-24"></a>[r/Jai threads (s0litar1us, 2024)](https://www.reddit.com/r/Jai/comments/1avpzrd/can_booleans_be_declared_as_0_and_1_instead_of/krc9zlx/)
25. <a id="ref-25"></a>[Demo: Arguments after varargs, array-to-bool, C string ergonomics (Jonathan Blow, 2018), at 0:07:08](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=428s)
26. <a id="ref-26"></a>[Demo: Arguments after varargs, array-to-bool, C string ergonomics (Jonathan Blow, 2018), at 0:08:22](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=502s)
27. <a id="ref-27"></a>[Demo: Arguments after varargs, array-to-bool, C string ergonomics (Jonathan Blow, 2018), at 0:07:18](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=438s)
28. <a id="ref-28"></a>[Super Stream Sunday: More Compiler Debugging, Launcher Box 1 (retry) (Jonathan Blow, 2018), at 2:17:23](https://www.youtube.com/watch?v=z-BShQ92aiw&t=8243s)
29. <a id="ref-29"></a>[Super Stream Sunday: Compiler Debugging (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:20:29](https://www.youtube.com/watch?v=dKqujbVGvFM&t=8429s)
30. <a id="ref-30"></a>[Compiler Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:45:09](https://www.youtube.com/watch?v=mEXk8gnX2u0&t=2709s)
31. <a id="ref-31"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:29:49](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1789s)
32. <a id="ref-32"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:30:13](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1813s)
33. <a id="ref-33"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:38:03](https://www.youtube.com/watch?v=3GxLxfmMOc0&t=2283s)
34. <a id="ref-34"></a>[New Rewind UI (streaming as long as it takes to get it done) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:46:02](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=13562s)
35. <a id="ref-35"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:13:50](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=4430s)
36. <a id="ref-36"></a>[Metaprogram Stuff (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:12:36](https://www.youtube.com/watch?v=_MbyhVwSvjU&t=756s)
37. <a id="ref-37"></a>[Super Stream Sunday: Launcher Box (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:30:49](https://www.youtube.com/watch?v=FduMy4UB9yA&t=1849s)
38. <a id="ref-38"></a>[New Year's Streamve Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:12:31](https://www.youtube.com/watch?v=Xe3Ze0rMwsE&t=7951s)
39. <a id="ref-39"></a>[Compiler Programming \& Jon Blow plays Dead Cells (UNOFFICIAL Jonathan Blow stream archive, 2018), at 1:53:40](https://www.youtube.com/watch?v=52Tp3wuAuOw&t=6820s)

---

Source: [`docs/spec/types/casts.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/types/casts.md), published with its references linked.
