[Specification](Specification) › [Procedures](Specification#procedures) › Inlining

`inline` procedures and calls.

## Declaring inline procedures

A procedure is declared inline by writing `inline` after `::` in its declaration, so the keyword sits between the procedure name and its parameter list. The example below shows an inline procedure with one `float` parameter and a `float` return type.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

```jai
wrap_degrees :: inline (theta: float) -> float {
```

## Inlining call sites

The `inline` keyword can be written before a procedure call, which marks that call for inlining. It can also be applied to a call inside a larger expression, where the call is parenthesized and a field is read from its result. The example below shows an inline call inside such an expression, with the `mat4x3` field read from the result.<sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

```jai
object_to_world_matrix := (inline get_worldspace_transform(spawner.position + world_offset, e.scale, e.orientation)).mat4x3;
```

## Suppressing inlining

In a declaration, `no_inline` appears after `::` and before the parameter list, and the procedure it declares is not inlined. The example below shows a `no_inline` procedure that returns [`true`](Specification-Types#booleans) when its first `float64` argument is less than its second.<sup>[\[5\]](#ref-5)</sup>

```jai
row_if_lt  :: no_inline (t: float64, x: float64) -> bool { if t <  x return true; return false; }
```

### Suppressing a single call

The `no_inline` keyword written before a single call keeps that call from being inlined, while the procedure remains declared `inline` and its other calls are still inlined. The example below calls one inline procedure with and without `no_inline`, and shows that only the marked call is not inlined.<sup>[\[6\]](#ref-6)</sup>

```jai
test_local_inline :: inline (x:int) { /*...*/ }
test_local_inline(2); // (3) code of test_local_inline is inlined
no_inline test_local_inline(2); // (4) not inlined
```

## Behaviour of inline procedures

Calling an inline procedure does not make a call; control passes directly into the body of the procedure at the point of use. When an inline procedure is taken as a pointer, the compiler may use a non-inlined version of it instead. A procedure value bound to a constant can be called inline, because the constant lets the compiler determine which procedure is meant.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

## Restrictions

An inline procedure cannot refer to variables declared in the scope of the enclosing procedure. Inlining does not work for recursive inline procedures.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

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
2. <a id="ref-2"></a>[Rescuing Sidney Coleman from Purgatory (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:51:55](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=6715s)
3. <a id="ref-3"></a>[r/Jai threads (Dancymcgee, 2026)](https://www.reddit.com/r/Jai/comments/1uycvmz/can_i_inline_function_at_callsite_instead_of/oy3k3as/)
4. <a id="ref-4"></a>[Mirror Beam Stream (and maybe pizza) (UNOFFICIAL Jonathan Blow stream archive, 2026), at 2:40:31](https://www.youtube.com/watch?v=aHyxcGo-Ipw&t=9631s)
5. <a id="ref-5"></a>[frading/jai-2-029-nan-handling, repro\_full.jai:9](https://github.com/frading/jai-2-029-nan-handling/blob/79dd65f2e1519c62ad5cb028fa635c91369876f9/repro_full.jai#L9)
6. <a id="ref-6"></a>[ivo-balbaert/the\_way\_to\_jai, examples/17/17.7\_inlining.jai:9](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/17/17.7_inlining.jai#L9)
7. <a id="ref-7"></a>[The Importance of Handling Child Process Exit Status (Tsoding Daily, 2021), at 0:13:44](https://www.youtube.com/watch?v=MQCZieHhgMc&t=824s)
8. <a id="ref-8"></a>[When optimization breaks your code (Tsoding Daily, 2021), at 0:53:54](https://www.youtube.com/watch?v=-gIWxGQkIJo&t=3234s)
9. <a id="ref-9"></a>["The line must be drawn HERE!!" - Jean-Luc Bresenham (5) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:30:16](https://www.youtube.com/watch?v=-ebAElUDnfc&t=16216s)
10. <a id="ref-10"></a>[Pre-Dinner Compiler Fixing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:26:53](https://www.youtube.com/watch?v=qGHodUPV7OU&t=5213s)
11. <a id="ref-11"></a>[When optimization breaks your code (Tsoding Daily, 2021), at 1:03:37](https://www.youtube.com/watch?v=-gIWxGQkIJo&t=3817s)

---

Source: [`docs/spec/procedures/inlining.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/procedures/inlining.md), published with its references linked.
