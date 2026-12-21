[Specification](Specification) › [Compile-time execution and metaprogramming](Specification#compile-time-execution-and-metaprogramming) › #insert and body text

`#insert`, `#body_text` and here strings.

## Here strings

A here string runs from the point after `#string` through the matching terminator word, and it includes all the text in between. No semicolon is needed after a here string.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

```jai
#string DONE
```

## `#insert`

### Operands

The `#insert` directive places a code value at the point where it appears, and that value may come from compile-time execution or be code represented as data. A string operand is read as code, and its syntax must be valid before it is inserted. A syntax tree is also accepted as an operand.<sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

The directive can also take code produced by a [`#run`](Specification-run#form) expression, combined with a format string. Formatting placeholders are processed in a string that `#insert` assembles.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

### Names a metaprogram adds later

An `#insert` whose operand names something no source declares yet waits as long as a metaprogram can still add code. A metaprogram that adds the name with `add_build_string` after the `TYPECHECKED_ALL_WE_CAN` phase message satisfies it, as in `#insert tag_code;`. The unknown name is reported only once no more code can arrive.<sup>[\[10\]](#ref-10)</sup>

### Placement

The directive works in data scopes, and it is also valid inside a struct dereference, as in `x.(#insert y)`. Inside a struct body, it generates struct members, and it can turn code describing a struct into an actual struct. An expression can also be inserted into the body of `main`.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

### Anonymous procedure forms

When `#insert` is followed by `-> string` and a body, it stands for a shorthand that defines and calls a procedure at compile time, and that procedure yields a string. With `-> Code` and a body, `#insert` returns the code that [`#code`](Specification-Code-values-and-code#code-directive) produces in that body.<sup>[\[16\]](#ref-16)</sup>

```jai
#insert -> string { ... }
```

```jai
#insert -> Code { return #code  ...   }
```

### Type checking

Code passed to `#insert` is type checked at the point of insertion. Code that `#insert` copies arrives without the inferred types it had.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

### Scope

Code inserted by `#insert` takes its scoping from the scope of the directive itself, and strings inserted this way receive the same scoping. An insertion builds a subscope, which connects outward to the enclosing scope. Generated code is placed in the scope it originates from.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

The directive can take a `scope(caller_code)` argument together with a `Code` result type. The `insert scope` form puts metaprogram output at the call site's scope, and `#insert` can insert a scope whose declarations are visible to the current code.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

### Loop controls

Inside a [`for`](Specification-for-loops-and-for_expansion#loop-form) expansion, the directive takes named arguments called [`break`](Specification-Control-flow#break-and-continue), [`continue`](Specification-Control-flow#break-and-continue), and [`remove`](Specification-for_expansion-and-iterator-macros#loop-controls), and each one replaces the corresponding loop control. The `remove` keyword can take [`#assert false`](Specification-Directives-and-notes#assertions) as its value. A `continue` in a `for` body can be redirected to a construct of choice, and this includes vector4-style loop expansions.<sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

```jai
#insert (break = {break bucket;}, remove = {bucket.occupied[i]=false; bucket.count-=1;}) body;
```

A statement that follows `break` in a block of an inserted macro body produces a compiler warning. By default, code given to `#insert` has no view of the surrounding loop variables.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

### Macros

A macro can use `#insert` to place its `code` parameter into the macro body. Code inserted from outside a macro has no access to the macro's internal variables.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup>

```jai
dest[di] = cast(trunc(u8) (#insert code));
```

`#insert_internal` gives the code it inserts access to the macro's internal variables, among them `index`. The directive puts the expanded value of `code` into the enclosing text, and this keeps the code in the macro's own scope rather than the caller's.<sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

```jai
macro :: (code: Code) #expand f
#insert_internal code;
```

### Errors

Inserting a non-constant value is rejected. An `#insert` at file scope that inserts a statement, such as an assignment, is an error, because only declarations belong there. The compiler reports an error when there are too many recursive `#insert` directives.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

## Body text

### Struct body text

Body text is code whose output forms the body of a struct, so the body is generated rather than written in place. The generated output is a string that becomes that body. A body text must yield a whole struct.<sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

### Procedure body text

Body text can produce a procedure that differs depending on the struct that uses it as a constructor. It can also introduce conditional behavior into a function body. Code produced in body text belongs to the scope of the function that the body text is attached to. A body text procedure that returns null rejects the type it is applied to.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup>

### `#body_text`

The `#body_text` directive takes a string of Jai source and compiles it as the body of a procedure, and a string produced by code can be compiled in the same way. A type generated with `#body_text` can be used with the `Soa` syntax. A procedure that uses `#body_text` can receive a warning. Return-value analysis runs on the empty body before the generated text is processed.<sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup>

```jai
#body_text {
return "return 0;";
```

## See also

- [Compile-time execution](Specification-Compile-time-execution)
- [Compile-time procedures](Specification-Compile-time-procedures)
- [Directives and notes](Specification-Directives-and-notes)
- [#run](Specification-run)
- [Static if](Specification-Static-if)
- [The metaprogram](Specification-The-metaprogram)
- [Compilation model and the default metaprogram](Specification-Compilation-model-and-the-default-metaprogram)
- [The Compiler module interface](Specification-The-Compiler-module-interface)
- [Plugins and test runners](Specification-Plugins-and-test-runners)
- [The compiler message loop](Specification-The-compiler-message-loop)
- [Workspaces](Specification-Workspaces)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Demo: Code Modification (Jonathan Blow, 2016), at 0:25:35](https://www.youtube.com/watch?v=59lKAlb6cRg&t=1535s)
2. <a id="ref-2"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:04:11](https://www.youtube.com/watch?v=yO6vyTKXBoE&t=3851s)
3. <a id="ref-3"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:08:48](https://www.youtube.com/watch?v=7xrskLZe0OY&t=528s)
4. <a id="ref-4"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:15:24](https://www.youtube.com/watch?v=7xrskLZe0OY&t=924s)
5. <a id="ref-5"></a>[Game Zero: metaprogramming part of the ECS implementation (Orphen, 2026), at 0:00:36](https://www.youtube.com/watch?v=tSHozt0GuZw&t=36s)
6. <a id="ref-6"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:09:48](https://www.youtube.com/watch?v=7xrskLZe0OY&t=588s)
7. <a id="ref-7"></a>[Delivering Value to The People (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:06:28](https://www.youtube.com/watch?v=2a0LbqdZzd4&t=3988s)
8. <a id="ref-8"></a>[Buying Melania Coin (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:15:35](https://www.youtube.com/watch?v=k8tTHY_LOys&t=4535s)
9. <a id="ref-9"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 1:10:24](https://www.youtube.com/watch?v=v5QXBSBLGW0&t=4224s)
10. <a id="ref-10"></a>[onelivesleft/jai-cookbook, compiling/generate\_code\_for\_tags.jai:59](https://github.com/onelivesleft/jai-cookbook/blob/f930091e363248807f594e1b8443e87e27cb9678/compiling/generate_code_for_tags.jai#L59)
11. <a id="ref-11"></a>[Programming: Compiler Improvementing. Also Chai. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:39:08](https://www.youtube.com/watch?v=CHm6BnaKc2E&t=13148s)
12. <a id="ref-12"></a>[Someday we will have created enough value for the people, but that day is not yet today. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:17:14](https://www.youtube.com/watch?v=cZURS_OuS4I&t=4634s)
13. <a id="ref-13"></a>[Jai w/ Judah 001: #insert \& #run (Judah, 2023), at 0:22:45](https://www.youtube.com/watch?v=Y1RQHM9G4AM&t=1365s)
14. <a id="ref-14"></a>[OpenGL loader library for Jai from scratch part 11? \[live 2025-02-26\] (Valigo, 2025), at 2:27:21](https://www.youtube.com/watch?v=vBa6wKvzsYo&t=8841s)
15. <a id="ref-15"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 2:36:27](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=9387s)
16. <a id="ref-16"></a>[r/Jai threads (AbsoluteCabbage1, 2022)](https://www.reddit.com/r/Jai/comments/yuk2vn/question_about_insert_string/iwfr1xo/)
17. <a id="ref-17"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:09:03](https://www.youtube.com/watch?v=7xrskLZe0OY&t=543s)
18. <a id="ref-18"></a>[Shipping the Beta (Bugsnax may be involved) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:10:04](https://www.youtube.com/watch?v=EWSdHR2Ft24&t=604s)
19. <a id="ref-19"></a>[Let's Essaying to prepare to Expand Beta to more ///PRIVATE\\\ individuals. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:21:30](https://www.youtube.com/watch?v=Wv1e3Q-q4ng&t=1290s)
20. <a id="ref-20"></a>[Compiler: Attacc the Bacc End (3) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:09:11](https://www.youtube.com/watch?v=HhwWONJ0kgw&t=14951s)
21. <a id="ref-21"></a>[Compiler? I hardly (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:31:39](https://www.youtube.com/watch?v=CuImgDYRGsE&t=5499s)
22. <a id="ref-22"></a>[Even Amazon can't lay me off and prevent me from working on native Linux applications in Jai (Valigo, 2025), at 2:14:40](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=8080s)
23. <a id="ref-23"></a>[Systems programming On Linux with Jai, test runner edition (Valigo, 2025), at 1:01:31](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=3691s)
24. <a id="ref-24"></a>[Valigo’s cursed jai macros (Wookash Podcast, 2026), at 0:24:04](https://www.youtube.com/watch?v=mBih2m_jNmE&t=1444s)
25. <a id="ref-25"></a>[Compiler Q\&A, September 2024 (UNOFFICIAL Jonathan Blow stream archive, 2024), at 1:20:52](https://www.youtube.com/watch?v=FljsIkD3f3I&t=4852s)
26. <a id="ref-26"></a>[Compiler Q\&A for the Beta People (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:41:21](https://www.youtube.com/watch?v=rq_jQ8FwmZE&t=6081s)
27. <a id="ref-27"></a>[Programming Language Q\&A, December 2022 (Jonathan Blow, 2022), at 1:33:23](https://www.youtube.com/watch?v=OAIqCpqszVw&t=5603s)
28. <a id="ref-28"></a>[CSI: Compiler Source Improvement (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:10:40](https://www.youtube.com/watch?v=uhdcC9c-0rw&t=11440s)
29. <a id="ref-29"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:58:07](https://www.youtube.com/watch?v=16F0PAWNVxo&t=14287s)
30. <a id="ref-30"></a>[Value go brrrrrrr (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:21:20](https://www.youtube.com/watch?v=4MBXWFfGYpo&t=4880s)
31. <a id="ref-31"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:56:42](https://www.youtube.com/watch?v=16F0PAWNVxo&t=17802s)
32. <a id="ref-32"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 5:02:31](https://www.youtube.com/watch?v=16F0PAWNVxo&t=18151s)
33. <a id="ref-33"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:52:10](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=3130s)
34. <a id="ref-34"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:06:59](https://www.youtube.com/watch?v=16F0PAWNVxo&t=4019s)
35. <a id="ref-35"></a>[Rescuing Sidney Coleman from Purgatory (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:23:00](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=1380s)
36. <a id="ref-36"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:33:20](https://www.youtube.com/watch?v=16F0PAWNVxo&t=2000s)
37. <a id="ref-37"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:56:26](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=3386s)
38. <a id="ref-38"></a>[Making Value for the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:47:22](https://www.youtube.com/watch?v=BdpCscUNxo4&t=6442s)
39. <a id="ref-39"></a>[Compiler Demo: Macros and Iteration (Jonathan Blow, 2019), at 0:37:05](https://www.youtube.com/watch?v=QX46eLqq1ps&t=2225s)
40. <a id="ref-40"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 2:36:15](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=9375s)
41. <a id="ref-41"></a>[Programming: Compiler Improvementing. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:39:58](https://www.youtube.com/watch?v=RqpNMayi86A&t=5998s)
42. <a id="ref-42"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:57:33](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=7053s)
43. <a id="ref-43"></a>[Implementing User-Level SOA functionality, part 1. (Jonathan Blow, 2019), at 0:06:07](https://www.youtube.com/watch?v=zgoqZtu15kI&t=367s)
44. <a id="ref-44"></a>[Demo: Structs with Parameters (Jonathan Blow, 2016), at 1:06:14](https://www.youtube.com/watch?v=2IBr0XZOPsk&t=3974s)
45. <a id="ref-45"></a>[Compiler Debugging, maybe Optimization (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:09:37](https://www.youtube.com/watch?v=RkbarAgH0Ek&t=7777s)
46. <a id="ref-46"></a>[Demo: Structs with Parameters (Jonathan Blow, 2016), at 1:05:44](https://www.youtube.com/watch?v=2IBr0XZOPsk&t=3944s)
47. <a id="ref-47"></a>[Polymorphic Procedures, part 2 (Jonathan Blow, 2015), at 0:44:16](https://www.youtube.com/watch?v=7Fsy2WaxLOY&t=2656s)
48. <a id="ref-48"></a>[Q\&A, Polymorphic Procedures (Jonathan Blow, 2015), at 0:30:06](https://www.youtube.com/watch?v=DsLy0kyHJ-w&t=1806s)
49. <a id="ref-49"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:19:48](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=8388s)
50. <a id="ref-50"></a>[Q\&A after Compiler Demo: Small Features + Improvements (Jonathan Blow, 2018), at 0:14:36](https://www.youtube.com/watch?v=_tLk-JNGD60&t=876s)
51. <a id="ref-51"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:37:59](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=2279s)
52. <a id="ref-52"></a>[r/Jai threads (BinarySplit, 2021)](https://www.reddit.com/r/Jai/comments/lrjvcy/is_soa_memory_layout_still_a_focus_of_jai/gopd41b/)

---

Source: [`docs/spec/compile-time/directives-insert.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/compile-time/directives-insert.md), published with its references linked.
