[Specification](Specification) › [Procedures](Specification#procedures) › Inlining

`inline` procedures and calls.

## Declaration

An inline procedure is declared by writing the `inline` keyword between `::` and the parameter list. The example declares `wrap_degrees`, which takes a `float` and returns a `float`, as an inline procedure.<sup>[\[1\]](#ref-1)</sup>

```jai
wrap_degrees :: inline (theta: float) -> float {
```

## Calls

Writing `inline` before a procedure call marks that call for inlining. The keyword can also be applied to a call that appears inside a larger expression. The example marks the call to `sin_or_cos` in a return statement as inline.<sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

```jai
return inline sin_or_cos(x, true);
```

## Behaviour

A call to an inline procedure does not pass control to a separate copy of the procedure's body. Execution continues directly into the body at the point of the call.<sup>[\[5\]](#ref-5)</sup>

## Constant procedures and pointers

A procedure value bound to a constant that identifies a specific procedure can be called inline. When a procedure is taken as a pointer, the compiler may keep a non-inlined version of it and use that version for the pointer.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

## Limitations

An inline procedure cannot use variables from the scope of the procedure that encloses it. Inlining does not work for recursive inline procedures. Forced inlining is not implemented, although the compiler type-checks it.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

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
- [Procedure overloading](Specification-Procedure-overloading)
- [The program entry point](Specification-The-program-entry-point)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:26:15](https://www.youtube.com/watch?v=0JNYCWXvl3Y&t=1575s)
2. <a id="ref-2"></a>[r/Jai threads (Dancymcgee, 2026)](https://www.reddit.com/r/Jai/comments/1uycvmz/can_i_inline_function_at_callsite_instead_of/oy3k3as/)
3. <a id="ref-3"></a>[Mirror Beam Stream (and maybe pizza) (UNOFFICIAL Jonathan Blow stream archive, 2026), at 2:40:31](https://www.youtube.com/watch?v=aHyxcGo-Ipw&t=9631s)
4. <a id="ref-4"></a>[Compiler: Let's Make This Cephes Math Trig Function Situation Better (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:18:50](https://www.youtube.com/watch?v=LTDHW-yItjo&t=8330s)
5. <a id="ref-5"></a>[The Importance of Handling Child Process Exit Status (Tsoding Daily, 2021), at 0:13:44](https://www.youtube.com/watch?v=MQCZieHhgMc&t=824s)
6. <a id="ref-6"></a>["The line must be drawn HERE!!" - Jean-Luc Bresenham (5) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:30:16](https://www.youtube.com/watch?v=-ebAElUDnfc&t=16216s)
7. <a id="ref-7"></a>[When optimization breaks your code (Tsoding Daily, 2021), at 0:53:54](https://www.youtube.com/watch?v=-gIWxGQkIJo&t=3234s)
8. <a id="ref-8"></a>[Pre-Dinner Compiler Fixing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:26:53](https://www.youtube.com/watch?v=qGHodUPV7OU&t=5213s)
9. <a id="ref-9"></a>[When optimization breaks your code (Tsoding Daily, 2021), at 1:03:37](https://www.youtube.com/watch?v=-gIWxGQkIJo&t=3817s)
10. <a id="ref-10"></a>[Compiler Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:06:16](https://www.youtube.com/watch?v=mEXk8gnX2u0&t=3976s)

---

Source: [`docs/spec/procedures/inlining.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/procedures/inlining.md), published with its references linked.
