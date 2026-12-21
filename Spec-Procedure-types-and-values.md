Procedure types, pointers and values.

[Spec](Spec) › [Procedures](Spec#procedures) › Procedure types and values

## Procedure type syntax

A procedure type lists its argument types in parentheses and gives the result type after an arrow. An entry in the list may pair a name with a colon and a type, or it may be a type alone with no identifier. The following example shows a procedure type with one named pointer argument and a `void` result.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

```jai
(self: Invader *) -> void
```

A function type may leave out an empty result list, so `(int, int)` is shorthand for `(int, int) -> ()`. The following example shows the shortened form, a type that takes two `int` arguments and has no result.<sup>[\[3\]](#ref-3)</sup>

```jai
(int, int)
```

## Named procedure types

A [`#type`](Spec-Procedure-declarations-and-bodies#declaration-syntax) declaration can name a procedure type, and that name then denotes a function pointer type. The example shows a named procedure type with one `int` argument and an `int` result.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

```jai
ident11 :: #type (int) -> int;
```

## Procedure signatures

A procedure's signature is type-checked regardless of whether its body is live. A returned procedure pointer is checked statically against the expected number of arguments.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

## Procedure type identity

Procedures sharing a signature share one procedure type. Default argument values are not part of a procedure type, so procedures that differ only in their defaults have the same type. The result type is not part of the identity of a procedure type, so two overloads that differ only by result type produce a compile-time error at the call site, even if the target type is fixed.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

Procedures of the same type can be assigned to one another, and each keeps that type. Procedures whose signatures include polymorphic variables and procedures whose signatures include none are interchangeable under the language semantics.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

## Procedure values

Procedure values can be taken in a representation that matches a C function pointer. A procedure value may be called with inlining disabled, including when the compiler could not inline it.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

## Type information

Procedure type information records the type of each argument and each result, and is therefore available to compile-time code for both parameters and return values.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

### Void-pointer procedure entries

Applying `#type_info_procedures_are_void_pointers` to a struct of procedures makes each procedure entry in `Type_Info` a void pointer, for use when the specific procedure types are not needed. Procedure names and locations remain available, and the resulting `Type_Info` data is smaller.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## See also

- [Procedures](Spec-Procedures)
- [Procedure declarations and bodies](Spec-Procedure-declarations-and-bodies)
- [Procedure calls](Spec-Procedure-calls)
- [Parameters and arguments](Spec-Parameters-and-arguments)
- [Default, named and optional arguments](Spec-Default-named-and-optional-arguments)
- [Variadic arguments](Spec-Variadic-arguments)
- [Return values](Spec-Return-values)
- [Lambdas and nested procedures](Spec-Lambdas-and-nested-procedures)
- [Inlining](Spec-Inlining)
- [Procedure overloading](Spec-Procedure-overloading)
- [The program entry point](Spec-The-program-entry-point)
- [Keyword index](Spec-Keyword-index)
- [Directive index](Spec-Directive-index)
- [Operator index](Spec-Operator-index)
- [Symbol index](Spec-Symbol-index)

## References

1. <a id="ref-1"></a>[Working on dependency stuff. (Jonathan Blow, 2014), at 0:01:42](https://www.youtube.com/watch?v=xYcu3Y5DBIk&t=102s)
2. <a id="ref-2"></a>[Quality Craftsmanship (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:42:06](https://www.youtube.com/watch?v=Sj12afDCKFc&t=6126s)
3. <a id="ref-3"></a>[r/Jai threads (shiMusa, 2022)](https://www.reddit.com/r/Jai/comments/uvzi0g/some_questions_about_jai/i9os9wj/)
4. <a id="ref-4"></a>[r/Jai threads (s0litar1us, 2024)](https://www.reddit.com/r/Jai/comments/1he82n2/minor_syntax_question/m2v3di7/)
5. <a id="ref-5"></a>[Super Stream Sunday: Q\&A, Compiler Debugging (Jonathan Blow, 2018), at 3:17:36](https://www.youtube.com/watch?v=0qgpeeMnRJ4&t=11856s)
6. <a id="ref-6"></a>[Shipping the Beta (Bugsnax may be involved) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:28:47](https://www.youtube.com/watch?v=EWSdHR2Ft24&t=5327s)
7. <a id="ref-7"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 2:57:48](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=10668s)
8. <a id="ref-8"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:51:07](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=6667s)
9. <a id="ref-9"></a>[Game Engine Programming: Console commands, Cool metaprogramming (Jonathan Blow, 2017), at 1:47:53](https://www.youtube.com/watch?v=N2UdveBwWY4&t=6473s)
10. <a id="ref-10"></a>[Focus: A simple and fast text editor written in Jai (mariusor, 2023)](https://news.ycombinator.com/item?id=37370952)
11. <a id="ref-11"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:34:24](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=5664s)
12. <a id="ref-12"></a>[Jonathan Blow on the Design of Jai (Jonathan Blow Clips, 2024), at 0:12:46](https://www.youtube.com/watch?v=i6KVMGT5kRE&t=766s)
13. <a id="ref-13"></a>["The line must be drawn HERE!!" - Jean-Luc Bresenham (5) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:30:01](https://www.youtube.com/watch?v=-ebAElUDnfc&t=16201s)
14. <a id="ref-14"></a>["The line must be drawn HERE!!" - Jean-Luc Bresenham (5) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:30:22](https://www.youtube.com/watch?v=-ebAElUDnfc&t=16222s)
15. <a id="ref-15"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:29:30](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=8970s)
16. <a id="ref-16"></a>[Random: Compile-time Bindings Generator (in Jai + Go) (Judah, 2024), at 0:02:07](https://www.youtube.com/watch?v=q5k4ZGFBbxw&t=127s)
17. <a id="ref-17"></a>[Harvey Dent, can we trust him? (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:56:32](https://www.youtube.com/watch?v=eZGdjvMyeH0&t=10592s)
18. <a id="ref-18"></a>[Harvey Dent, can we trust him? (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:37:36](https://www.youtube.com/watch?v=T45_0H727_4&t=16656s)

---

Generated from [`docs/language/procedure-types.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/procedure-types.md).
