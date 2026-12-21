[Specification](Specification) › [Procedures](Specification#procedures) › Procedure types and values

Procedure types, pointers and values.

## Procedure type syntax

A procedure type is written as an argument list, then `->`, then a return type. Its arguments may be named, and the return type may be stated explicitly. An argument may also consist only of a type, with no identifier. The empty return list can be dropped, so `(int, int)` is a short way of writing a procedure type with two `int` arguments and no return value.<sup>[\[1\]](#ref-1)</sup> The following procedure type has an argument named `self` of type `Invader *` and returns `void`.<sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

```jai
(self: Invader *) -> void
```

## Procedure type declarations

A [`#type`](Specification-Procedure-declarations-and-bodies#declaration-syntax) declaration can name a procedure type. In the declaration below, `ident11` is a procedure type with one `int` argument and an `int` return type.<sup>[\[4\]](#ref-4)</sup>

```jai
ident11 :: #type (int) -> int;
```

## Procedure type identity

Two procedures whose signatures agree share one procedure type. Default values of arguments are excluded from procedure types, so procedures that differ only in those defaults can share a type. A signature may have polymorphic arguments or none, and procedures of either kind are interchangeable under the language semantics. Procedures of one type can be assigned to one another, and the assigned value keeps that same type.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

The return type does not contribute to the identity of a procedure type. Overloads that vary solely in their result type produce a compile error when called, even if the type expected at the destination is known. Procedure type information records each argument's type and each return type. Return types therefore appear in that information even though they are not part of procedure type identity.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

## Captures

A capture belongs to the code block of a procedure. It sits outside both the procedure type and the procedure's declaration.<sup>[\[11\]](#ref-11)</sup>

## Procedure values and pointers

A procedure value may be taken in a form that corresponds to a C function pointer. A procedure value can be invoked without inlining, even if the compiler cannot inline the call.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

## Static checks

A procedure signature is type checked even when its body is not live. The compiler also verifies statically that a returned procedure pointer has the expected number of arguments.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

## See also

- [Procedures](Specification-Procedures)
- [Procedure declarations and bodies](Specification-Procedure-declarations-and-bodies)
- [Procedure calls](Specification-Procedure-calls)
- [Parameters and arguments](Specification-Parameters-and-arguments)
- [Default, named and optional arguments](Specification-Default-named-and-optional-arguments)
- [Variadic arguments](Specification-Variadic-arguments)
- [Return values](Specification-Return-values)
- [Lambdas and nested procedures](Specification-Lambdas-and-nested-procedures)
- [Inlining](Specification-Inlining)
- [Procedure overloading](Specification-Procedure-overloading)
- [The program entry point](Specification-The-program-entry-point)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[r/Jai threads (shiMusa, 2022)](https://www.reddit.com/r/Jai/comments/uvzi0g/some_questions_about_jai/i9os9wj/)
2. <a id="ref-2"></a>[Working on dependency stuff. (Jonathan Blow, 2014), at 0:01:42](https://www.youtube.com/watch?v=xYcu3Y5DBIk&t=102s)
3. <a id="ref-3"></a>[Quality Craftsmanship (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:42:06](https://www.youtube.com/watch?v=Sj12afDCKFc&t=6126s)
4. <a id="ref-4"></a>[r/Jai threads (s0litar1us, 2024)](https://www.reddit.com/r/Jai/comments/1he82n2/minor_syntax_question/m2v3di7/)
5. <a id="ref-5"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:51:07](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=6667s)
6. <a id="ref-6"></a>[Game Engine Programming: Console commands, Cool metaprogramming (Jonathan Blow, 2017), at 1:47:53](https://www.youtube.com/watch?v=N2UdveBwWY4&t=6473s)
7. <a id="ref-7"></a>[Jonathan Blow on the Design of Jai (Jonathan Blow Clips, 2024), at 0:12:46](https://www.youtube.com/watch?v=i6KVMGT5kRE&t=766s)
8. <a id="ref-8"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:34:24](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=5664s)
9. <a id="ref-9"></a>[Focus: A simple and fast text editor written in Jai (mariusor, 2023)](https://news.ycombinator.com/item?id=37370952)
10. <a id="ref-10"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:29:30](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=8970s)
11. <a id="ref-11"></a>[A Programming Language for Games, talk #2 (Jonathan Blow, 2014), at 0:53:46](https://www.youtube.com/watch?v=5Nc68IdNKdg&t=3226s)
12. <a id="ref-12"></a>["The line must be drawn HERE!!" - Jean-Luc Bresenham (5) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:30:01](https://www.youtube.com/watch?v=-ebAElUDnfc&t=16201s)
13. <a id="ref-13"></a>["The line must be drawn HERE!!" - Jean-Luc Bresenham (5) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:30:22](https://www.youtube.com/watch?v=-ebAElUDnfc&t=16222s)
14. <a id="ref-14"></a>[Shipping the Beta (Bugsnax may be involved) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:28:47](https://www.youtube.com/watch?v=EWSdHR2Ft24&t=5327s)
15. <a id="ref-15"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 2:57:48](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=10668s)

---

Source: [`docs/spec/procedures/procedure-types.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/procedures/procedure-types.md), published with its references linked.
