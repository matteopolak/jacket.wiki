[Specification](Specification) › [Macros and code](Specification#macros-and-code) › Macros

Macros and `#expand`: declarations, parameters, arguments and return.

## Declaration

A macro is a procedure whose declaration carries the `#expand` directive. The directive is written after the parameter list, and after the return type when the procedure has one. The body of such a procedure is expanded at the call site of each use.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

A macro with an empty parameter list places the directive after the parentheses. The declaration below shows this form.<sup>[\[4\]](#ref-4)</sup><sup>[\[2\]](#ref-2)</sup>

```jai
test :: () #expand {
    // ...
}
```

A procedure with a `bool` return type may carry the directive after the arrow, and its body then returns a boolean value. The declaration below shows such a macro.<sup>[\[5\]](#ref-5)</sup>

```jai
is_ready :: () -> bool #expand {
    return ready_state != .NOT_READY;
}
```

## Parameters and arguments

A parameter of type `Code` receives the code supplied as its argument, and the expansion uses that code. A declaration may combine a `Code` parameter with other typed parameters.<sup>[\[6\]](#ref-6)</sup><sup>[\[3\]](#ref-3)</sup>

Macro parameters are polymorphic over the types of their arguments. Each expansion binds every parameter to its supplied expression, inside a scope that contains the macro body.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

Passing an identifier evaluates it and yields the procedure it names, so the argument alone gives no access to the identifier's name as a string. A procedure call can be given to a parameter that accepts code without a `code` prefix. Parentheses are handled specially when commas separate the arguments of a macro call. Parameters are substituted directly into the body, so a macro that accepts general expressions must parenthesize them.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

A parameter may be declared with the type `reg`, and it can then be passed a register value. The example below declares a `reg` parameter and a `_reg` parameter, and its [`#asm`](Specification-Intrinsics-atomics-and-assembly#blocks) body uses both.<sup>[\[13\]](#ref-13)</sup>

```jai
add_regs :: (c: reg, d: _reg) #expand {
    #asm {
        add c, d;
    }
}
```

A procedure declared with `#expand` can be supplied as an argument through a compile-time constant parameter. The example below passes `add2` to `foo` in this way.<sup>[\[14\]](#ref-14)</sup>

```jai
foo :: ($f: (u32) -> u32, a: u32) -> u32 { return f(f(a)); }
add2 :: (a: u32) -> u32 #expand { return a + 2; }

result := foo(add2, 0);
```

## Expansion

Each use of a macro is expanded separately at its call site, so expansions are not shared or deduplicated between uses, unlike instances of a polymorphic procedure. A macro used twice in one function therefore produces two distinct expansions.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

The body is copied to each call site, and its statements land at that call site rather than in a separate procedure body. Because the body is copied into the caller, frequent use increases the size of the calling function. A macro can factor parts of its code into functions to limit that growth.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

A macro is processed as an insertion of syntax tree nodes, not as text substitution. The compiler duplicates the nodes of the macro body and places the duplicates in the function that contains the call. The input to a macro is parsed code that has not yet been type checked, and ordinary Jai code can inspect and modify its syntax tree nodes.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

A macro can expand into a [`switch`](Specification-Control-flow#switch) statement, and its body may contain an import, which the compiler processes. A macro can refer to the procedure that contains it, so the code it expands into can use that procedure. Placing `$` in front of a macro name is unnecessary and leaves the result unchanged.<sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup>

## Compile-time execution

A macro is baked in during compilation and is never called as a procedure at runtime. A call to a macro has the form of a procedure call, but the macro manipulates its arguments symbolically.<sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup>

A macro may run code at compile time, combine what that code produces, and insert the result into the program. Arbitrary compile-time execution can determine which code a macro inserts. A macro that generates code reinserts the newly generated code, with no string rewriting.<sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

A [`#run`](Specification-run#form) directive inside a macro is not executed before the macro's expansion places it in a function body. It runs once for each expansion of the macro, at the place where it is inserted.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

## Overloading and recursion

A macro can be overloaded with other macros and with functions, and call resolution selects either a macro or a function. A macro can call another macro. Macros have no declaration-order constraints. Compile-time recursion inside a macro is valid only when its expansion is bounded, because unbounded recursion would expand infinitely.<sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup>

## Scope and hygiene

Identifiers in a macro body are hygienic: they are lexically scoped to the macro and do not collide with identically named identifiers at the call site. A macro's declarations live in a local scope of their own, so temporary variables declared inside a macro are not visible outside it. Symbols declared inside an expansion stay out of the caller's scope, so the caller can reuse those names. Nested macro scopes are flattened and do not persist as nested layers.<sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup>

A macro can read variables of the scope in which it expands, and a macro defined inside a procedure can use variables of the scope enclosing that procedure. Variables declared in a macro are scoped like variables in a function, while pasted code keeps the scope it came from. Mechanisms exist for a macro to read the local variables of its calling site.<sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup>

Identifiers declared inside a macro reach an enclosing scope only when the macro names them as exports. A type declared in a macro cannot be used outside that macro. A macro cannot shadow a declaration that was already passed to the current context.<sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup><sup>[\[57\]](#ref-57)</sup>

## Return

A [`return`](Specification-Return-values#return-statements) statement inside a macro transfers control to the end of the macro and does not return from the enclosing function. A macro can return values in the same way as a regular procedure, and it can also modify code outside itself. A macro can return another macro, and the returned macro must be applied during compilation.<sup>[\[58\]](#ref-58)</sup><sup>[\[59\]](#ref-59)</sup><sup>[\[60\]](#ref-60)</sup>

## Restrictions and errors

Macros are not usable where a runtime value is needed. A macro cannot serve as a runtime argument to a procedure, and it cannot be stored in a variable.<sup>[\[14\]](#ref-14)</sup>

A macro can be declared at file scope or inside a procedure body, and a macro declared in a procedure can use that procedure's variables. Declaring a macro `foreign` is an error. Calling a macro that is not a compile-time constant is an error.<sup>[\[61\]](#ref-61)</sup><sup>[\[62\]](#ref-62)</sup><sup>[\[63\]](#ref-63)</sup>

## See also

- [Macro declarations, parameters and calls](Specification-Macro-declarations-parameters-and-calls)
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

1. <a id="ref-1"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 0:10:08](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=608s)
2. <a id="ref-2"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:27:25](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=8845s)
3. <a id="ref-3"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:55:03](https://www.youtube.com/watch?v=0JNYCWXvl3Y&t=10503s)
4. <a id="ref-4"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:15:08](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=4508s)
5. <a id="ref-5"></a>[Mirror Beam Stream (and maybe pizza) (UNOFFICIAL Jonathan Blow stream archive, 2026), at 2:33:51](https://www.youtube.com/watch?v=aHyxcGo-Ipw&t=9231s)
6. <a id="ref-6"></a>[Rescuing Sidney Coleman from Purgatory (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:23:00](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=1380s)
7. <a id="ref-7"></a>[Compiler Demo: Macros and Iteration (Jonathan Blow, 2019), at 0:43:26](https://www.youtube.com/watch?v=QX46eLqq1ps&t=2606s)
8. <a id="ref-8"></a>[Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:39:48](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=2388s)
9. <a id="ref-9"></a>[Harvey Dent, can we trust him? (4) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:03:11](https://www.youtube.com/watch?v=dZ61jRlGSNU&t=3791s)
10. <a id="ref-10"></a>[Even Amazon can't lay me off and prevent me from working on native Linux applications in Jai (Valigo, 2025), at 2:11:40](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=7900s)
11. <a id="ref-11"></a>[I streamed Programming on Kick (Tsoding Daily, 2025), at 1:06:55](https://www.youtube.com/watch?v=IA-QzNmn_i8&t=4015s)
12. <a id="ref-12"></a>[Compiler Pro Gramming: Various Operator Stuff (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:01:11](https://www.youtube.com/watch?v=DnzHZHzRJq8&t=7271s)
13. <a id="ref-13"></a>[Making Value for the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:20:00](https://www.youtube.com/watch?v=BdpCscUNxo4&t=12000s)
14. <a id="ref-14"></a>[r/Jai threads (o\_stef, 2022)](https://www.reddit.com/r/Jai/comments/wrtjwi/some_new_questions_about_jai/il2z0dj/)
15. <a id="ref-15"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 0:44:30](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=2670s)
16. <a id="ref-16"></a>[Compiler Q\&A: Macros and Iteration (Jonathan Blow, 2019), at 0:28:35](https://www.youtube.com/watch?v=6qkL_DmHOuo&t=1715s)
17. <a id="ref-17"></a>[Harvey Dent, can we trust him? (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:32:09](https://www.youtube.com/watch?v=XJpDfu7zjYY&t=5529s)
18. <a id="ref-18"></a>[Computers don't need line numbers, humans do! (absolute\_bajoding, 2026), at 0:04:53](https://www.youtube.com/watch?v=omHf0HePl8I&t=293s)
19. <a id="ref-19"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:34:15](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=2055s)
20. <a id="ref-20"></a>[Jonathan Blow posts 123503 (Jonathan\_Blow, 2020)](https://x.com/Jonathan_Blow/status/1235036007092764672)
21. <a id="ref-21"></a>[Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:37:50](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=2270s)
22. <a id="ref-22"></a>[Compiler: Refactoring + Improving some internal stuff about macros. (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:29:10](https://www.youtube.com/watch?v=emprEAqSC1c&t=5350s)
23. <a id="ref-23"></a>[Jonathan Blow on Who Controls an Open Source Language (Jonathan Blow Clips, 2026), at 0:14:18](https://www.youtube.com/watch?v=n4HzpVrlOwk&t=858s)
24. <a id="ref-24"></a>[Even Amazon can't lay me off and prevent me from working on native Linux applications in Jai (Valigo, 2025), at 2:13:50](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=8030s)
25. <a id="ref-25"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:08:21](https://www.youtube.com/watch?v=16F0PAWNVxo&t=501s)
26. <a id="ref-26"></a>[Programming. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:04:25](https://www.youtube.com/watch?v=ywtiRIcta-I&t=7465s)
27. <a id="ref-27"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:30:03](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=5403s)
28. <a id="ref-28"></a>[Frequency Modulation (Dimooper II Ep.04) (Tsoding Daily, 2026), at 0:34:58](https://www.youtube.com/watch?v=NhceGp6VMhg&t=2098s)
29. <a id="ref-29"></a>[Christmas Compiler Cleanup Club (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:35:16](https://www.youtube.com/watch?v=qbuINVcm8Bc&t=5716s)
30. <a id="ref-30"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:38:15](https://www.youtube.com/watch?v=D6ajlE5J5aE&t=16695s)
31. <a id="ref-31"></a>[Compiler: Attacc the Bacc End (4) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:23:35](https://www.youtube.com/watch?v=V1ZGPkJL-d8&t=1415s)
32. <a id="ref-32"></a>[Jonathan Blow on his programming language jai! (Wookash Podcast, 2025), at 0:33:07](https://www.youtube.com/watch?v=jamU6SQBtxk&t=1987s)
33. <a id="ref-33"></a>[Thinking about macros, how they currently work, how they should work. (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:07:47](https://www.youtube.com/watch?v=o9VWajFL-ds&t=467s)
34. <a id="ref-34"></a>[Jonathan Blow on his programming language jai! (Wookash Podcast, 2025), at 0:15:47](https://www.youtube.com/watch?v=jamU6SQBtxk&t=947s)
35. <a id="ref-35"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:17:18](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=8238s)
36. <a id="ref-36"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:17:29](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=8249s)
37. <a id="ref-37"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:17:21](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=8241s)
38. <a id="ref-38"></a>[Jonathan Blow on his programming language jai! (Wookash Podcast, 2025), at 0:15:28](https://www.youtube.com/watch?v=jamU6SQBtxk&t=928s)
39. <a id="ref-39"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:37:57](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=2277s)
40. <a id="ref-40"></a>[Compiler Demo: Macros and Iteration (Jonathan Blow, 2019), at 1:23:13](https://www.youtube.com/watch?v=QX46eLqq1ps&t=4993s)
41. <a id="ref-41"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:37:54](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=2274s)
42. <a id="ref-42"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:36:42](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=9402s)
43. <a id="ref-43"></a>[Compiler Q\&A: Macros and Iteration (Jonathan Blow, 2019), at 0:47:24](https://www.youtube.com/watch?v=6qkL_DmHOuo&t=2844s)
44. <a id="ref-44"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:36:05](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=2165s)
45. <a id="ref-45"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:04:52](https://www.youtube.com/watch?v=hx8laU_uyB4&t=11092s)
46. <a id="ref-46"></a>[Compiler Work. (sorry for fake news, marathon is Sunday, not today). (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:35:51](https://www.youtube.com/watch?v=juXdhS_erNQ&t=9351s)
47. <a id="ref-47"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:07:42](https://www.youtube.com/watch?v=16F0PAWNVxo&t=462s)
48. <a id="ref-48"></a>[Compiler Programming: Better Error Messages inside Macros take 2 (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:19:00](https://www.youtube.com/watch?v=IUIGvN_XeKg&t=1140s)
49. <a id="ref-49"></a>[Jai Meta-Programming is WILD (Tsoding Daily, 2025), at 0:55:59](https://www.youtube.com/watch?v=OpoxlJ9e3Qg&t=3359s)
50. <a id="ref-50"></a>[I rewrote my entire project in Jai (Tsoding Daily, 2026), at 0:47:22](https://www.youtube.com/watch?v=sFW7OSHOwiA&t=2842s)
51. <a id="ref-51"></a>[Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:42:58](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=2578s)
52. <a id="ref-52"></a>[Pre-Dinner Compiler Fixing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:26:51](https://www.youtube.com/watch?v=qGHodUPV7OU&t=5211s)
53. <a id="ref-53"></a>[Jonathan Blow on his programming language jai! (Wookash Podcast, 2025), at 0:14:57](https://www.youtube.com/watch?v=jamU6SQBtxk&t=897s)
54. <a id="ref-54"></a>[Jonathan Blow posts 123503 (Jonathan\_Blow, 2020)](https://x.com/Jonathan_Blow/status/1235035675973390337)
55. <a id="ref-55"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 2:30:31](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=9031s)
56. <a id="ref-56"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:16:04](https://www.youtube.com/watch?v=wLMxGSRnONQ&t=964s)
57. <a id="ref-57"></a>[Experimenting with before and after hooks, writing specs in Jai (Kevin Finn, 2021), at 0:41:43](https://www.youtube.com/watch?v=9fTFsNB0yx4&t=2503s)
58. <a id="ref-58"></a>[Harvey Dent, can we trust him? (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:47:42](https://www.youtube.com/watch?v=XJpDfu7zjYY&t=2862s)
59. <a id="ref-59"></a>[Valigo’s cursed jai macros (Wookash Podcast, 2026), at 0:32:46](https://www.youtube.com/watch?v=mBih2m_jNmE&t=1966s)
60. <a id="ref-60"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:49:44](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=2984s)
61. <a id="ref-61"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 5:13:10](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=18790s)
62. <a id="ref-62"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:31:27](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=5487s)
63. <a id="ref-63"></a>[Jai Meta-Programming is WILD (Tsoding Daily, 2025), at 0:56:36](https://www.youtube.com/watch?v=OpoxlJ9e3Qg&t=3396s)

---

Source: [`docs/spec/macros/macros.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/macros/macros.md), published with its references linked.
