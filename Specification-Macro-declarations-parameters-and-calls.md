[Specification](Specification) › [Macros and code](Specification#macros-and-code) › Macro declarations, parameters and calls

Declaring a macro, its parameters and arguments, calls and return.

## Declaration

A macro declared at file scope can be called from code written before its declaration, as with any other file-scope declaration. A variable declared inside a macro can be referred to from another function's scope without a backtick prefix. That variable exists in both the local scope and the other function's scope, and the two are linked, which lets the other function's scope locate it.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

## Calls

A macro call uses function-call syntax, not a token-level syntax extension. During overload resolution, a macro is matched through an implicit cast to `code`, and the casting distance of that cast sets its priority.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Arguments

Each macro argument is a run of tokens delimited by commas, and it is not a parsed expression. Wrapping an expression in parentheses makes its tokens count as one argument. Macros are polymorphic in their arguments. In a varargs list, every argument has the same type unless the `any` type is used.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

## Passing macros to procedures

A macro may be given to a procedure as an argument when the procedure's parameter is compile-time, and the procedure evaluates the macro at that point. Anonymous macros can be supplied this way with values of different types.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

## Return

A [`return`](Specification-Return-values#return-statements) inside a macro exits the macro and continues at the calling site, as it does in a function. A return can also be marked so that it exits the enclosing procedure instead.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

## Placement

A macro call can appear wherever a call to a procedure can: in an [`if`](Specification-Control-flow#if-statements) or [`while`](Specification-Control-flow#while-loops) condition, in the subject of an `if ==` case block, and inside a larger expression.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## See also

- [Macros](Specification-Macros)
- [Macro expansion and scope](Specification-Macro-expansion-and-scope)
- [Scope values and #scope_* directives](Specification-Scope-values-and-scope_-directives)
- [Backticks](Specification-Backticks)
- [Code values and #code](Specification-Code-values-and-code)
- [Syntax trees and code nodes](Specification-Syntax-trees-and-code-nodes)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Jonathan Blow on Who Controls an Open Source Language (Jonathan Blow Clips, 2026), at 0:13:46](https://www.youtube.com/watch?v=n4HzpVrlOwk&t=826s)
2. <a id="ref-2"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:13:01](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=7981s)
3. <a id="ref-3"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:13:14](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=7994s)
4. <a id="ref-4"></a>[Programming. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:03:46](https://www.youtube.com/watch?v=ywtiRIcta-I&t=7426s)
5. <a id="ref-5"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:27:03](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=8823s)
6. <a id="ref-6"></a>[You don't need DOM (Tsoding Daily, 2024), at 1:27:55](https://www.youtube.com/watch?v=ZN4Nk4zHksU&t=5275s)
7. <a id="ref-7"></a>[You don't need DOM (Tsoding Daily, 2024), at 1:31:38](https://www.youtube.com/watch?v=ZN4Nk4zHksU&t=5498s)
8. <a id="ref-8"></a>[You don't need DOM (Tsoding Daily, 2024), at 1:28:45](https://www.youtube.com/watch?v=ZN4Nk4zHksU&t=5325s)
9. <a id="ref-9"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:02:25](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=3745s)
10. <a id="ref-10"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:19:30](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=4770s)
11. <a id="ref-11"></a>[Compiler Programming: Better Error Messages inside Macros take 2 (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:18:25](https://www.youtube.com/watch?v=IUIGvN_XeKg&t=8305s)
12. <a id="ref-12"></a>[r/Jai threads (o\_stef, 2022)](https://www.reddit.com/r/Jai/comments/wrtjwi/some_new_questions_about_jai/ikxsnux/)
13. <a id="ref-13"></a>[Compiler Programming: Better Error Messages inside Macros take 2 (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:17:52](https://www.youtube.com/watch?v=IUIGvN_XeKg&t=8272s)
14. <a id="ref-14"></a>[High Bitrate Pro Compiler Streamer (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:20:45](https://www.youtube.com/watch?v=Qi2leGzE2NI&t=15645s)
15. <a id="ref-15"></a>[Compiler Work. (sorry for fake news, marathon is Sunday, not today). (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:36:04](https://www.youtube.com/watch?v=juXdhS_erNQ&t=9364s)
16. <a id="ref-16"></a>[Compiler Work. (sorry for fake news, marathon is Sunday, not today). (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:36:13](https://www.youtube.com/watch?v=juXdhS_erNQ&t=9373s)
17. <a id="ref-17"></a>[Saturday Compiler Improvement (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:33:31](https://www.youtube.com/watch?v=ovcF1veIYqo&t=9211s)
18. <a id="ref-18"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:40:50](https://www.youtube.com/watch?v=hx8laU_uyB4&t=9650s)

---

Source: [`docs/spec/macros/macro-calls.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/macros/macro-calls.md), published with its references linked.
