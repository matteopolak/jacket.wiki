[Specification](Specification) › [Basic concepts](Specification#basic-concepts) › Constants

Constant declarations, compile-time constants and `is_constant`.

## Declaration syntax

A declaration written with `::` defines a named constant, and it stays constant when its value refers to other declarations. The value follows `::`, which follows the name. The block below declares `NUM_COLUMNS` as 4.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

```jai
NUM_COLUMNS :: 4;
```

The value may be a parenthesized expression. The block below declares `ASPECT` as the quotient of 224.0 and 288.0.<sup>[\[3\]](#ref-3)</sup>

```jai
ASPECT :: (224.0 / 288.0);
```

### Explicit type

A constant with an explicit type is written as `NAME : type : value`, where the second colon separates the type from the value. The block below declares `MARGIN_X` as a constant of type `s32` with the value 7.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

```jai
MARGIN_X : s32 : 7;
```

The `::` operator can also give a constant an explicit type, with a struct literal as the value. The block below declares `HEIGHT_OFFSET` as a `Vector3` constant whose field `Z` is 1.1.<sup>[\[7\]](#ref-7)</sup>

```jai
HEIGHT_OFFSET :: Vector3.{Z=1.1};
```

## Kinds and types

A constant can name a static value, an enum, a struct, or a procedure. Each entry in a constants block is a declaration.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

When the expression of a constant declaration introduces a new type, the type of the constant is `type`. A numeric constant's type can be inferred from an argument passed to a call.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Placement and use before declaration

In imperative scopes, a constant declaration may appear at the bottom of the scope or at any other point in it. Timeliness does not apply to constant expressions, so inside a procedure a constant can be referenced before its lexical position.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

## Substitution and folding

At compile time, every use of a constant's name is replaced by the constant's value. After declaration, a constant's value cannot be altered.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

Arithmetic on constants is folded by the compiler, so a constant multiplication inside a procedure is computed at compile time instead of at run time. String and array values are folded too. A member read from a struct literal cannot appear in a constant expression.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## Scope and compile-time parameters

Constants and global variables are in scope across the whole code file, including code files that this file loads. A procedure can read a constant in scope without taking it as a parameter. A procedure can require that a given value be available at compile time, and that value may then be used in a later constant expression.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## `is_constant`

The built-in `is_constant(expression)` yields true when an expression is a compile-time constant and false for a value that is not one. Applied to a `bool` cast of `S1`, a fixed array, it yields true; applied to a `bool` cast of `S2`, a runtime array, it yields false.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

## Errors

Every constant declaration requires a value that is itself constant; when the expression on the right is not constant, the compiler reports an error for that declaration. The same error is reported wherever a constant is expected and a non-constant declaration is found instead.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

## See also

- [Lexical structure](Specification-Lexical-structure)
- [Variable declarations](Specification-Variable-declarations)
- [Initialization](Specification-Initialization)
- [Scopes and identifiers](Specification-Scopes-and-identifiers)
- [Scope export and visibility](Specification-Scope-export-and-visibility)
- [using](Specification-using)
- [Errors and diagnostics](Specification-Errors-and-diagnostics)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:37:34](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27454s)
2. <a id="ref-2"></a>[UI Situation (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:16:42](https://www.youtube.com/watch?v=Aw6P0qYyZE0&t=8202s)
3. <a id="ref-3"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:29:43](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=1783s)
4. <a id="ref-4"></a>[Ocean Man (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:16:20](https://www.youtube.com/watch?v=fsAQuDlEdNA&t=4580s)
5. <a id="ref-5"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:02:26](https://www.youtube.com/watch?v=7xrskLZe0OY&t=146s)
6. <a id="ref-6"></a>[r/Jai threads (long\_march, 2020)](https://www.reddit.com/r/Jai/comments/gbp7bv/jai_faq/)
7. <a id="ref-7"></a>[Ball Passing (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:15:36](https://www.youtube.com/watch?v=gn9cj9LxasU&t=4536s)
8. <a id="ref-8"></a>[Learning Jai Programming – Episode 3 (Data Types, Variables \& Constants, 2026), at 0:30:24](https://www.youtube.com/watch?v=bSoT14x2iZE&t=1824s)
9. <a id="ref-9"></a>[Compiler Restructuration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:42:17](https://www.youtube.com/watch?v=b7L-TGEosZ8&t=6137s)
10. <a id="ref-10"></a>[Compiler Cleanups and Restructurings (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:35:45](https://www.youtube.com/watch?v=_YoS6DXR8DU&t=5745s)
11. <a id="ref-11"></a>[Super Stream Sunday: Compiler Debugging (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:22:40](https://www.youtube.com/watch?v=dKqujbVGvFM&t=8560s)
12. <a id="ref-12"></a>[Compiler Situation (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:24:38](https://www.youtube.com/watch?v=9RN4Q6mt8iA&t=5078s)
13. <a id="ref-13"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:44:58](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=6298s)
14. <a id="ref-14"></a>[Learning Jai Programming – Episode 3 (Data Types, Variables \& Constants, 2026), at 0:21:04](https://www.youtube.com/watch?v=bSoT14x2iZE&t=1264s)
15. <a id="ref-15"></a>[Learning Jai Programming – Episode 3 (Data Types, Variables \& Constants, 2026), at 0:29:32](https://www.youtube.com/watch?v=bSoT14x2iZE&t=1772s)
16. <a id="ref-16"></a>[Compiler Pro Gramming: Important Safety Features (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:12:10](https://www.youtube.com/watch?v=2aUs-F13kf8&t=730s)
17. <a id="ref-17"></a>[The Most Powerful Idea in Computer Graphics (Tsoding Daily, 2023), at 0:16:49](https://www.youtube.com/watch?v=aqK_nRCpcX8&t=1009s)
18. <a id="ref-18"></a>[Compiler Work (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:00:45](https://www.youtube.com/watch?v=xF9XK1DPIX8&t=3645s)
19. <a id="ref-19"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 1:23:36](https://www.youtube.com/watch?v=BFSemTDX9Go&t=5016s)
20. <a id="ref-20"></a>[Programming: Compiler Improvementing. Also Chai. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:43:45](https://www.youtube.com/watch?v=CHm6BnaKc2E&t=13425s)
21. <a id="ref-21"></a>[Compiler Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:20:52](https://www.youtube.com/watch?v=mEXk8gnX2u0&t=1252s)
22. <a id="ref-22"></a>[Demo: Arguments after varargs, array-to-bool, C string ergonomics (Jonathan Blow, 2018), at 0:08:28](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=508s)
23. <a id="ref-23"></a>[Compiler Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:19:59](https://www.youtube.com/watch?v=mEXk8gnX2u0&t=1199s)
24. <a id="ref-24"></a>[Compiler Programming (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:47:00](https://www.youtube.com/watch?v=8D8oQu46O7s&t=6420s)
25. <a id="ref-25"></a>[Programming: Compiler stuff, on not enough sleep. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:58:05](https://www.youtube.com/watch?v=gwwHZflJ13o&t=10685s)
26. <a id="ref-26"></a>[Bug Fix / Program\_Print work (Jonathan Blow, 2018), at 0:00:36](https://www.youtube.com/watch?v=izptPXizzmk&t=36s)

---

Source: [`docs/spec/basics/constants.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/basics/constants.md), published with its references linked.
