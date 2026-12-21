[Specification](Specification) › [Types](Specification#types) › Type inference

How the compiler infers the type of a declaration or expression.

## Declarations

A declaration that gives no explicit type has its type inferred by the compiler. If the type of a declaration cannot be inferred, the compiler reports an error.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

### Variables and constants

The statement `foo := 5` declares a variable and gives it an integer type that the compiler infers. The example below shows a variable declaration whose type is inferred as integer.<sup>[\[3\]](#ref-3)</sup>

```jai
foo := 5      // is inferred as an integer
```

Writing `foo :: 5` creates a constant, and the compiler infers that constant's type as integer. The example below shows a constant declaration whose type is inferred as integer.<sup>[\[3\]](#ref-3)</sup>

```jai
foo :: 5      // is a constant inferred as an integer
```

A variable, parameter or member inferred from an untyped float constant is a `float32` (`x := 1.0;`, `opacity := 1.0` in a parameter list). A constant (`X :: 1.0;`) stays untyped, keeps `float64` precision and takes the type its context asks for. See [untyped float constants](https://github.com/matteopolak/jacket/blob/main/docs/extensions/float-locals.md). A `0h` bit pattern is typed by its width instead (4 digits `float16`, 8 `float32`, 16 `float64`, 32 `float128`).

```jai
x := 1.0      // float32
X :: 1.0      // untyped constant
```

### Comma-separated declarations

A comma-separated declaration without explicit types is split into separate declarations at the syntax level. Each variable receives its own inferred type, taken from the return value that corresponds to it.<sup>[\[4\]](#ref-4)</sup>

## Inference phase

The inference phase type-checks code, triggers specialization of polymorphic procedures, and resolves overloads. If an expression's type depends on an identifier that is still being resolved, inference of that expression pauses until the identifier is resolved and then continues.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

## Integer and numeric values

An integer value that has no further type constraints is eventually cast to the default integer type, which is a signed 64-bit integer. The type of a numeric constant is inferred from the type that a call argument expects.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

## Expressions

Downward inference applies to struct array literals but not to binary OR expressions. A value on one branch of a hierarchy, such as `mask`, imposes no cast on the expression `1 << bit`.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

## Procedures

Procedure return types are not inferred from procedure bodies. Inference of procedure types follows from procedure substitution and is not applied in every direction.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

## See also

- [Types](Specification-Types)
- [Pointers](Specification-Pointers)
- [Arrays and slices](Specification-Arrays-and-slices)
- [Strings](Specification-Strings)
- [Enums](Specification-Enums)
- [Unions and tagged unions](Specification-Unions-and-tagged-unions)
- [Casts and conversions](Specification-Casts-and-conversions)
- [Type information and reflection](Specification-Type-information-and-reflection)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[The power and simplicity of Jai (Valigo, 2026), at 0:15:49](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=949s)
2. <a id="ref-2"></a>[Programming: Compiler Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:34:30](https://www.youtube.com/watch?v=-fqhg2wb8QE&t=5670s)
3. <a id="ref-3"></a>[r/Jai threads (long\_march, 2020)](https://www.reddit.com/r/Jai/comments/gbp7bv/jai_faq/)
4. <a id="ref-4"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:40:15](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2415s)
5. <a id="ref-5"></a>[Livestream: Compiler Debugging (Jonathan Blow, 2017), at 0:01:07](https://www.youtube.com/watch?v=qxFXX4prrYk&t=67s)
6. <a id="ref-6"></a>[Pre-Stream Q\&A before Demo: Renamers, Static If (Jonathan Blow, 2017), at 0:11:58](https://www.youtube.com/watch?v=ZpgjnCgsGwk&t=718s)
7. <a id="ref-7"></a>[Demo: Bounds check, here strings, overloading. (Jonathan Blow, 2015), at 1:21:32](https://www.youtube.com/watch?v=4h-0Sc2jK88&t=4892s)
8. <a id="ref-8"></a>[Super Stream Sunday: More Compiler Debugging, Launcher Box 1 (retry) (Jonathan Blow, 2018), at 2:19:41](https://www.youtube.com/watch?v=z-BShQ92aiw&t=8381s)
9. <a id="ref-9"></a>[Compiler Q\&A for the Beta People (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:48:38](https://www.youtube.com/watch?v=rq_jQ8FwmZE&t=10118s)
10. <a id="ref-10"></a>[r/Jai threads (DustinGadal, 2023), line 96](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/)
11. <a id="ref-11"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:03:33](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=7413s)
12. <a id="ref-12"></a>[Robustness of weird polymorphism cases (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:48:21](https://www.youtube.com/watch?v=7C2X9KH-alM&t=2901s)

---

Source: [`docs/spec/types/type-inference.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/types/type-inference.md), published with its references linked.
