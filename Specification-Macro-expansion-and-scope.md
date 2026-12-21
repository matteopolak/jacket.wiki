[Specification](Specification) › [Macros and code](Specification#macros-and-code) › Macro expansion and scope

How a macro call is expanded, where its names resolve and what it can see or export.

## Macro calls and expansion

### Form and expansion

A macro call has the form of a function call, but expansion copies the macro's code and places it at the call site rather than performing a call. A call whose target is a constant procedure is expanded like a macro.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

### Repetition and pipeline stage

Each use of a macro is expanded separately, whereas polymorphic procedure instances with the same type arguments are merged into one. A macro expansion may itself contain macros. The compiler handles macros no earlier than the type checker stage of its pipeline. A metaprogram gives access to the expanded code of a macro for inspection.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

## Arguments and declarations

### Arguments

The macro receives the body of the expansion as an argument and is responsible for placing that body back into the result. A macro can take varargs. The `expand` form substitutes a function body as a macro with its own scope, and backticks let the body refer to names outside that scope.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

### Declarations

A macro may run and place declarations before they enter the scope, and their entry into the scope is deferred until they are inferred. The example below shows a macro whose body declares a member of type `Thing` and prints it.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

```jai
InsertMember :: () #expand {
    thing: Thing;
    print("%\n", thing);
}
```

## Expansion blocks and scope

### Records and blocks

Active macro expansions are recorded on a stack that may hold several entries. Expansion sets up a hidden expansion block within the location being expanded. For an expansion record, the associated block is the block that contains the macro call. The compiler also keeps an array of these records and consults it when determining the target scope of a declaration.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

### Syntax tree and block stack

Expanding a macro yields a syntax tree in which one scope binds the macro's arguments to the values that were passed, and a second scope holds the macro body. Expanding `each` skips pushing a block on the block stack, so some of its code lands in the parent function scope.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

### Moved statements

Statements taken from one scope can be moved into the scope that surrounds it during expansion, after which the first scope might no longer exist on the following pass. A macro that appears in those statements is not expanded in the original scope.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## Hygiene

### Confinement

Jai macros observe scope rules and apply hygiene. Names local to a macro are confined to it, so they cannot clash with names at the call site. A value used inside a hygienic macro is hidden from code outside the macro, including code the macro inserts.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

Under hygiene, the scope that owns a variable can differ from the place where it was introduced. A variable's storage location cannot be determined from its scope alone.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

### Name lookup

A name lookup in a macro body traverses the enclosing scopes and then reaches the global scope. As a result, a macro body cannot refer to variables at the calling site. A macro declared inside a function can refer hygienically to variables from that function's enclosing scope.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

### Calling context and insertion

While a hygienic macro executes, its code is linked both to the macro and to the function that invokes it. A calling context is available from inside a macro, and it gives no access to the surrounding scope of the caller. Inserted code in a macro scope does not have access to every function of the surrounding program. By default, an ordinary `insert` in a macro does not bind identifiers to names in a parent scope. A few constructs place code into a namespace without hygiene, which is an exception to the hygiene rule.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

### Macro scope

A macro's scope holds its own names and is transparent to defers. When a macro is scoped, it may refer to identifiers in an enclosing scope while its contents remain confined. Expanding a macro opens a separate scope, so a [`return`](Specification-Return-values#return-statements) in the macro body leaves only the macro. To leave the procedure that called the macro, write `return,invoker`; the older form `` `return `` still works but is deprecated.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup>

## Exports

### Nested visibility

Without export, a declaration in a nested macro cannot be seen from the main procedure. A symbol can be exported outward across several levels of nested macro expansion. Declarations produced inside a macro may be exported into the scope that encloses it.<sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

### Export names

A declaration such as [`it_index`](Specification-for_expansion-and-iterator-macros#named-iteration-variables) stays exported when it is declared several scopes inside the macro. The [`for`](Specification-for-loops-and-for_expansion#loop-form) form may give exported [`it`](Specification-for-loops-and-for_expansion#names-and-direction) or `it_index` declarations new names. Identifiers that should be reachable from outside a macro are written in backticks. Explicit export of a macro name up to the main procedure is not supported.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

## See also

- [Macros](Specification-Macros)
- [Macro declarations, parameters and calls](Specification-Macro-declarations-parameters-and-calls)
- [Scope values and #scope_* directives](Specification-Scope-values-and-scope_-directives)
- [Backticks](Specification-Backticks)
- [Code values and #code](Specification-Code-values-and-code)
- [Syntax trees and code nodes](Specification-Syntax-trees-and-code-nodes)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:55:09](https://www.youtube.com/watch?v=o2CilboGtXs&t=6909s)
2. <a id="ref-2"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:10:46](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=7846s)
3. <a id="ref-3"></a>[Jonathan Blow - Jai Demo and Design Explanation (KEYNOTE) - Updated (LambdaConf, 2025), at 0:27:55](https://www.youtube.com/watch?v=IdpD5QIVOKQ&t=1675s)
4. <a id="ref-4"></a>[Compiler Programming: Better Error Messages inside Macros (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:25:47](https://www.youtube.com/watch?v=aMqgFrx98Go&t=1547s)
5. <a id="ref-5"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:17:53](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=8273s)
6. <a id="ref-6"></a>[Metaprogramming in Jai - implementing Odin's or\_return as Jai macro \[part 1\] (Valigo, 2024), at 2:54:56](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=10496s)
7. <a id="ref-7"></a>[Compiler Programming: Better Error Messages inside Macros (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:40:08](https://www.youtube.com/watch?v=aMqgFrx98Go&t=2408s)
8. <a id="ref-8"></a>[Compiler Q\&A: Macros and Iteration (Jonathan Blow, 2019), at 0:37:55](https://www.youtube.com/watch?v=6qkL_DmHOuo&t=2275s)
9. <a id="ref-9"></a>[Automatic error handling with crazy Jai metaprogramming (Valigo, 2025), at 0:44:10](https://www.youtube.com/watch?v=9k8m5KSc_yE&t=2650s)
10. <a id="ref-10"></a>[Making Gains. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:25:25](https://www.youtube.com/watch?v=-jUlUKPlIEw&t=8725s)
11. <a id="ref-11"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:19:40](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=4780s)
12. <a id="ref-12"></a>[Compilerino (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:32:56](https://www.youtube.com/watch?v=MhfXXiVdrxQ&t=5576s)
13. <a id="ref-13"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:51:01](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=6661s)
14. <a id="ref-14"></a>[Compiler: Refactoring + Improving some internal stuff about macros. (UNOFFICIAL Jonathan Blow stream archive, 2025), at 3:29:38](https://www.youtube.com/watch?v=emprEAqSC1c&t=12578s)
15. <a id="ref-15"></a>[Compiler: Refactoring + Improving some internal stuff about macros. (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:51:08](https://www.youtube.com/watch?v=emprEAqSC1c&t=10268s)
16. <a id="ref-16"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:18:14](https://www.youtube.com/watch?v=mt6es5EcXTc&t=1094s)
17. <a id="ref-17"></a>[Compiler: Refactoring + Improving some internal stuff about macros. (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:08:47](https://www.youtube.com/watch?v=emprEAqSC1c&t=4127s)
18. <a id="ref-18"></a>[Compiler Beta Q\&A, March 4, 2023 (Jonathan Blow, 2023), at 0:26:09](https://www.youtube.com/watch?v=pg_Wk2GBZDw&t=1569s)
19. <a id="ref-19"></a>[Compiler Programming: Better Error Messages inside Macros take 2 (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:09:47](https://www.youtube.com/watch?v=IUIGvN_XeKg&t=14987s)
20. <a id="ref-20"></a>[Compiler Programming: Better Error Messages inside Macros (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:35:24](https://www.youtube.com/watch?v=aMqgFrx98Go&t=5724s)
21. <a id="ref-21"></a>[Compiler Programming: Better Error Messages inside Macros (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:35:47](https://www.youtube.com/watch?v=aMqgFrx98Go&t=5747s)
22. <a id="ref-22"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 0:12:13](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=733s)
23. <a id="ref-23"></a>[Compiler Demo: Macros and Iteration (Jonathan Blow, 2019), at 0:17:06](https://www.youtube.com/watch?v=QX46eLqq1ps&t=1026s)
24. <a id="ref-24"></a>[Compiler Fixnado (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:48:31](https://www.youtube.com/watch?v=mM1FmeUwBTQ&t=10111s)
25. <a id="ref-25"></a>[Jonathan Blow sips Golden Monkey and talks gamedev (Wookash Podcast, 2026), at 2:11:03](https://www.youtube.com/watch?v=1blhmslxkWg&t=7863s)
26. <a id="ref-26"></a>[Jonathan Blow on Who Controls an Open Source Language (Jonathan Blow Clips, 2026), at 0:09:57](https://www.youtube.com/watch?v=n4HzpVrlOwk&t=597s)
27. <a id="ref-27"></a>[Compiler Beta Q\&A, March 4, 2023 (Jonathan Blow, 2023), at 0:28:11](https://www.youtube.com/watch?v=pg_Wk2GBZDw&t=1691s)
28. <a id="ref-28"></a>[Compiler Beta Q\&A, March 4, 2023 (Jonathan Blow, 2023), at 0:29:32](https://www.youtube.com/watch?v=pg_Wk2GBZDw&t=1772s)
29. <a id="ref-29"></a>[Compiler: Attacc the Bacc End (4) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:22:21](https://www.youtube.com/watch?v=V1ZGPkJL-d8&t=1341s)
30. <a id="ref-30"></a>[Advanced Jai metaprogramming (Valigo, 2025), at 0:12:44](https://www.youtube.com/watch?v=xq-rts3Uqws&t=764s)
31. <a id="ref-31"></a>[Automatic error handling with crazy Jai metaprogramming (Valigo, 2025), at 2:50:05](https://www.youtube.com/watch?v=9k8m5KSc_yE&t=10205s)
32. <a id="ref-32"></a>[Even Amazon can't lay me off and prevent me from working on native Linux applications in Jai (Valigo, 2025), at 0:23:40](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=1420s)
33. <a id="ref-33"></a>[Compiler Fixnado (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:48:43](https://www.youtube.com/watch?v=mM1FmeUwBTQ&t=10123s)
34. <a id="ref-34"></a>[Compiler Demo: Macros and Iteration (Jonathan Blow, 2019), at 0:28:00](https://www.youtube.com/watch?v=QX46eLqq1ps&t=1680s)
35. <a id="ref-35"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 4:08:44](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=14924s)
36. <a id="ref-36"></a>[Making Adaptable Music Player (Tsoding Daily, 2026), at 1:15:10](https://www.youtube.com/watch?v=S7FvdaMUTdc&t=4510s)
37. <a id="ref-37"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 3:04:55](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=11095s)
38. <a id="ref-38"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:47:32](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=2852s)
39. <a id="ref-39"></a>[Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:52:55](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=3175s)
40. <a id="ref-40"></a>[Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:51:53](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=3113s)
41. <a id="ref-41"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 2:39:00](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=9540s)
42. <a id="ref-42"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 3:05:47](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=11147s)

---

Source: [`docs/spec/macros/macro-scope.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/macros/macro-scope.md), published with its references linked.
