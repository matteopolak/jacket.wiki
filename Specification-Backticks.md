[Specification](Specification) › [Macros and code](Specification#macros-and-code) › Backticks

The backtick in macros, which names or acts in the caller's scope.

## Form

A backtick may precede an identifier or one of the keywords [`defer`](Specification-defer#syntax), [`return`](Specification-Return-values#return-statements), [`operator`](Specification-Operator-overloading#declaring-an-overload) and [`push_context`](Specification-The-context#pushing-a-context). Two consecutive backticks have no defined meaning. For an accepted backticked identifier or keyword, the lexer sets `ident_is_backticked = true`.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

```jai
token->ident_is_backticked = true;
```

## Outside macros

Outside a macro, a backtick has nothing to refer to, and a backticked name there is an error. A backtick on [`push_context`](Specification-The-context#pushing-a-context) is covered below.<sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

## Name resolution in macros

Within a macro, a backticked name starts name lookup in the outer scope where the macro is applied, and a backticked macro-local variable refers to a variable in the enclosing scope. A backtick on an identifier sets its enclosing-scope pointer to the block containing the macro expansion, so lookup skips that block. A backtick on a variable in a macro overrides its normal scoping, so the variable's scope lies outside the macro.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

## Bypassing scoping and inserting values

A backtick in a macro can bypass ordinary scoping and grammar rules. A backtick before a value inserts that value into the outer scope.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

```jai
`something
```

## Declarations in macros

Within a macro, a backticked declaration defines its variable in the scope of the caller, and the variable lives on the stack of the macro's caller.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

```jai
`negation := -value;
```

## Exported names

A backticked name in generated macro code is exported into the surrounding scope and is available in the enclosing macro, and export currently reaches one level outward. In a hygienic macro, a backtick makes a macro value visible to outside code, including code inserted at the macro's use site.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

## Loops

In a [`for`](Specification-for-loops-and-for_expansion#loop-form) expansion, backticked code is inserted into the loop's current scope and can affect code outside the loop. In a `for` expansion, a backticked remapped name is available outside the expansion under that name.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## Push context

A backtick on [`push_context`](Specification-The-context#pushing-a-context) makes the push apply to the caller's context. A backticked `push_context` used outside a macro produces an error.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

## Errors

A backtick before a keyword that cannot be backticked is a parse error. The compiler reports an error when a backticked declaration is not discarded.<sup>[\[1\]](#ref-1)</sup><sup>[\[21\]](#ref-21)</sup>

## Status

The backtick is being deprecated.<sup>[\[22\]](#ref-22)</sup>

## See also

- [Macros](Specification-Macros)
- [Macro declarations, parameters and calls](Specification-Macro-declarations-parameters-and-calls)
- [Macro expansion and scope](Specification-Macro-expansion-and-scope)
- [Scope values and #scope_* directives](Specification-Scope-values-and-scope_-directives)
- [Code values and #code](Specification-Code-values-and-code)
- [Syntax trees and code nodes](Specification-Syntax-trees-and-code-nodes)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Weekend Project: Lexer (part 1) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:01:22](https://www.youtube.com/watch?v=pYqbb3Urs3U&t=7282s)
2. <a id="ref-2"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:19:39](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=8379s)
3. <a id="ref-3"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:44:21](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=9861s)
4. <a id="ref-4"></a>[Compiler Q\&A: Macros and Iteration (Jonathan Blow, 2019), at 0:10:55](https://www.youtube.com/watch?v=6qkL_DmHOuo&t=655s)
5. <a id="ref-5"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:19:44](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=8384s)
6. <a id="ref-6"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:43:37](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=2617s)
7. <a id="ref-7"></a>[Compiler Demo: Macros and Iteration (Jonathan Blow, 2019), at 0:25:56](https://www.youtube.com/watch?v=QX46eLqq1ps&t=1556s)
8. <a id="ref-8"></a>[Compiler Programming: Better Error Messages inside Macros (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:57:49](https://www.youtube.com/watch?v=aMqgFrx98Go&t=3469s)
9. <a id="ref-9"></a>[Compiler Beta Q\&A, March 4, 2023 (Jonathan Blow, 2023), at 0:28:36](https://www.youtube.com/watch?v=pg_Wk2GBZDw&t=1716s)
10. <a id="ref-10"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:42:34](https://www.youtube.com/watch?v=TpulrP96Dls&t=9754s)
11. <a id="ref-11"></a>[Advanced Jai metaprogramming (Valigo, 2025), at 1:25:47](https://www.youtube.com/watch?v=xq-rts3Uqws&t=5147s)
12. <a id="ref-12"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:50:56](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=3056s)
13. <a id="ref-13"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:51:48](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=3108s)
14. <a id="ref-14"></a>[Even Amazon can't lay me off and prevent me from working on native Linux applications in Jai (Valigo, 2025), at 2:13:08](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=7988s)
15. <a id="ref-15"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 3:05:10](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=11110s)
16. <a id="ref-16"></a>[Programming: Compiler Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:23:50](https://www.youtube.com/watch?v=Kyx21X6zWDQ&t=8630s)
17. <a id="ref-17"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:11:11](https://www.youtube.com/watch?v=16F0PAWNVxo&t=4271s)
18. <a id="ref-18"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:40:26](https://www.youtube.com/watch?v=0JNYCWXvl3Y&t=9626s)
19. <a id="ref-19"></a>[Christmas Compiler Cleanup Club (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:25:05](https://www.youtube.com/watch?v=F3d2JnadRso&t=8705s)
20. <a id="ref-20"></a>[Christmas Compiler Cleanup Club (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:42:13](https://www.youtube.com/watch?v=F3d2JnadRso&t=9733s)
21. <a id="ref-21"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:46:00](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=2760s)
22. <a id="ref-22"></a>[update for big jai beta \<version\> (Kevin Watters, 2026)](https://github.com/kevinw/peel/commit/c94c182cff8c36f127ec5371050f993b85e91075)

---

Source: [`docs/spec/macros/backticks.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/macros/backticks.md), published with its references linked.
