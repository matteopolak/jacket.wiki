[Specification](Specification) › [Types](Specification#types) › Casts and conversions

Explicit casts, `xx`, implicit conversions and numeric conversions.

## Cast syntax

A cast takes the form `cast(DestinationType, expression)`, where the first argument names the destination type and the second is the value to convert. `cast` is dedicated syntax, not an intrinsic procedure. The general form of a cast is shown in the following block.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

```jai
cast(DestinationType, expression)
```

### Precedence

A prefix `cast(T)` or `xx` binds looser than the bitwise and shift operators and tighter than arithmetic. The bit operators `&`, `|`, `^`, `<<` and `>>` that follow its operand belong to the value being converted, and `+`, `-`, `*`, `/`, `%`, comparisons and the logical operators apply to the converted result. Postfix operators (`.`, `[]` and calls) bind before the cast. In `cast(u64) hi << 32` with a `u32` `hi`, the shift happens in `u32` and the high word is lost, so a conversion that must come first is parenthesized: `(cast(u64) hi) << 32`.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

## Cast modifiers

The `no_check` modifier can be applied to a cast, as in `cast,no_check`. It disables overflow checking, so a value that is out of range for the destination produces no error. The type checker checks combinations of cast modifier flags, because metaprograms can build casts with invalid combinations in the syntax tree. Setting a cast modifier flag redundantly is an error.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

## Implicit conversions

The compiler does not turn an integer-typed variable into a float implicitly, so a cast written by the programmer is required. A cast that is not an easy cast remains explicit instead of being hidden as an implicit conversion. Jai does not automatically perform conversions that carry a runtime cost. A literal needs no cast where a typed variable does.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

A numeric literal or variable can be assigned implicitly to a larger type that can hold it. A conversion is refused if the target type has too little room, and likewise if a signed integer would become unsigned.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

Casting a value to `any` stores its type information so the program can handle it. A value can also be cast down to a substruct automatically.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

The type checker can place an implicit cast in an expression slot. The compiler checks implicit array-to-pointer casts in procedure calls and in assignments.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

Passing a value of type `Action_Icon` where `u32` is expected is a type mismatch error. The compiler also does not accept an implicit cast of a numeric constant to an integer type alias in this case.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## Numeric casts

A floating-point value converted to an integer rounds toward zero, so a nonnegative input produces the same integer that flooring would.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

The compiler can insert a runtime check into every numeric cast when asked to do so at compile time.<sup>[\[24\]](#ref-24)</sup>

## Pointer casts

A cast can convert an integer into a pointer. A pointer cast makes the compiler interpret a memory address as referring to another type.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup>

A cast from a pointer to an array type yields a stack-allocated copy of the array's contents. Modifications made through that copy do not affect the memory that the original pointer designates.<sup>[\[28\]](#ref-28)</sup>

## Conversions to bool

The `xx` operator can turn the literal 1 or the literal 0 into a `bool`. The `!!` operator, applied to an integer, gives a `bool` that is true for any nonzero value.<sup>[\[29\]](#ref-29)</sup>

```jai
foo : bool = xx 1;
bar : bool = xx 0;
```

Casting an array to `bool` yields false for an empty array and true for a nonempty one. An array cast to `bool` is resolved during compilation when the array is known at that stage. An array is not implicitly converted to `bool` when it is passed to a procedure that expects `bool`, and doing so is a compile-time error.<sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

## Auto cast

The destination type of an auto cast, written `xx expression`, is inferred by the compiler. An auto cast behaves as an explicit cast, so the compiler must know how to convert between the two types.<sup>[\[1\]](#ref-1)</sup><sup>[\[33\]](#ref-33)</sup>

An auto cast does not currently convert between two structs passed by value, although it works between types that can legitimately be cast. The compiler rejects an auto cast when no conversion between the source and destination types is known. A declaration that writes no type, such as `x := xx y`, has no destination to infer, so `x` keeps the type of `y`.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup>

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
4. <a id="ref-4"></a>[r/Jai threads (dunkelziffer42, 2024)](https://www.reddit.com/r/Jai/comments/1ac8mym/leftassociative_exponentiation/)
5. <a id="ref-5"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:38:33](https://www.youtube.com/watch?v=BFSemTDX9Go&t=2313s)
6. <a id="ref-6"></a>[jdiaz97/bombjai, src/core/assets.jai:27](https://github.com/jdiaz97/bombjai/blob/ff24ff801b748b46ffcce721b430d9554f795980/src/core/assets.jai#L27)
7. <a id="ref-7"></a>[Value go brrrrrrr (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:43:23](https://www.youtube.com/watch?v=4MBXWFfGYpo&t=6203s)
8. <a id="ref-8"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:24:56](https://www.youtube.com/watch?v=Hc54pB7IXak&t=1496s)
9. <a id="ref-9"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:24:14](https://www.youtube.com/watch?v=Hc54pB7IXak&t=1454s)
10. <a id="ref-10"></a>[Super Stream Sunday: Compiler Debugging (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:20:29](https://www.youtube.com/watch?v=dKqujbVGvFM&t=8429s)
11. <a id="ref-11"></a>[Super Stream Sunday: Launcher Box (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:30:49](https://www.youtube.com/watch?v=FduMy4UB9yA&t=1849s)
12. <a id="ref-12"></a>[Compiler Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:45:09](https://www.youtube.com/watch?v=mEXk8gnX2u0&t=2709s)
13. <a id="ref-13"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:38:03](https://www.youtube.com/watch?v=3GxLxfmMOc0&t=2283s)
14. <a id="ref-14"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:29:49](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1789s)
15. <a id="ref-15"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:30:13](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1813s)
16. <a id="ref-16"></a>[Compiler programming: Splitting the Atom Table to remove contention. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:45:36](https://www.youtube.com/watch?v=lF1fR0CaGns&t=13536s)
17. <a id="ref-17"></a>[New Year's Streamve Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:12:31](https://www.youtube.com/watch?v=Xe3Ze0rMwsE&t=7951s)
18. <a id="ref-18"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:13:50](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=4430s)
19. <a id="ref-19"></a>[Metaprogram Stuff (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:12:36](https://www.youtube.com/watch?v=_MbyhVwSvjU&t=756s)
20. <a id="ref-20"></a>[New Rewind UI (streaming as long as it takes to get it done) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:46:02](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=13562s)
21. <a id="ref-21"></a>[Compiler Programming \& Jon Blow plays Dead Cells (UNOFFICIAL Jonathan Blow stream archive, 2018), at 1:53:40](https://www.youtube.com/watch?v=52Tp3wuAuOw&t=6820s)
22. <a id="ref-22"></a>[Compiler: Let's Make This Cephes Math Trig Function Situation Better (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:17:01](https://www.youtube.com/watch?v=LTDHW-yItjo&t=8221s)
23. <a id="ref-23"></a>[Compiler: Let's Make This Cephes Math Trig Function Situation Better (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:52:47](https://www.youtube.com/watch?v=LTDHW-yItjo&t=3167s)
24. <a id="ref-24"></a>[Compiler Pro Gramming: Important Safety Features (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:28:41](https://www.youtube.com/watch?v=2aUs-F13kf8&t=1721s)
25. <a id="ref-25"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 6:24:56](https://www.youtube.com/watch?v=RWQhXr24vr8&t=23096s)
26. <a id="ref-26"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 1:04:41](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=3881s)
27. <a id="ref-27"></a>[I thought this was IMPOSSIBLE without OpenGL (Olive.c Ep.13 - Depth Buffer a.k.a. Z-buffer) (Tsoding Daily, 2023), at 0:22:14](https://www.youtube.com/watch?v=hntJGPGdgLg&t=1334s)
28. <a id="ref-28"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:44:38](https://www.youtube.com/watch?v=9nx08aBjG5s&t=2678s)
29. <a id="ref-29"></a>[r/Jai threads (s0litar1us, 2024)](https://www.reddit.com/r/Jai/comments/1avpzrd/can_booleans_be_declared_as_0_and_1_instead_of/krc9zlx/)
30. <a id="ref-30"></a>[Demo: Arguments after varargs, array-to-bool, C string ergonomics (Jonathan Blow, 2018), at 0:07:08](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=428s)
31. <a id="ref-31"></a>[Demo: Arguments after varargs, array-to-bool, C string ergonomics (Jonathan Blow, 2018), at 0:08:22](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=502s)
32. <a id="ref-32"></a>[Demo: Arguments after varargs, array-to-bool, C string ergonomics (Jonathan Blow, 2018), at 0:07:18](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=438s)
33. <a id="ref-33"></a>[Game Engine Programming Sound HUD (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:07:18](https://www.youtube.com/watch?v=GR4wJEvo3Pc&t=4038s)
34. <a id="ref-34"></a>[Game Engine Programming: Sound HUD (Jonathan Blow, 2018), at 0:59:23](https://www.youtube.com/watch?v=6ajukJj5ImI&t=3563s)
35. <a id="ref-35"></a>[Compiler Debugging: x64 stuff, implicit cast fix (Jonathan Blow, 2017), at 2:40:17](https://www.youtube.com/watch?v=kVC4UmPv6ic&t=9617s)
36. <a id="ref-36"></a>[Auto-cast (Jonathan Blow, 2015), at 1:20:19](https://www.youtube.com/watch?v=NNvaT1lpvkk&t=4819s)

---

Source: [`docs/spec/types/casts.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/types/casts.md), published with its references linked.
