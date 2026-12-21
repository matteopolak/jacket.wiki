[Specification](Specification) › [Macros and code](Specification#macros-and-code) › Code values and #code

`#code` values, code parameters, `code_of` and inserting code into a macro.

## Code values

Applying `#code` to source text produces a value of type `code`. A `code` value is a data type standing for a syntax tree of arbitrary shape, and the compiler checks that the text inside `#code` parses even when that code never executes. Such a value is meaningless at runtime.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

## Code directive

The enclosed text forms a scope, and a code block has its own scope in which local variables may appear. An anonymous code block opens a new local scope. Source enclosed in braces after `#code` is treated as code.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

```jai
#code { ... }
```

The `#code` directive treats an expression as data in cases where the default parse would not give a code node. It can also send a code value into a macro.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

## Typechecking

### Typed and untyped forms

Without the `typed` form, the expression after `#code` is not typechecked, and identifiers inside it are left unresolved at their place of definition. The `#code,typed` form typechecks the expression in the current scope and hands its type information to code that processes the resulting `Code` value.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

### Type member

Each constant of type `Code` exposes a `type` member, which gives the type of the outermost expression the code represents. A `#code { ... }` block has the type `void`, which lets a macro that returns `body.type` take blocks and expressions alike.<sup>[\[13\]](#ref-13)</sup> Dereferencing `.type` is an error when the `Code` value has no inferred type or is `#code,null`.<sup>[\[12\]](#ref-12)</sup><sup>[\[11\]](#ref-11)</sup>

## Passing code

### Arguments

Functions can take code as data. The `#code` prefix can pass an expression as an argument, so the callee receives it as code.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

```jai
status1 := h(#code f(3+4+5));
```

### Code parameters and blocks

An implicitly generated `Code` argument takes its enclosing scopes from the macro or procedure invocation site. A braced code block that follows `#code` can be passed to a macro as a `Code` parameter. A macro may declare a parameter of type `code`.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

```jai
my_code is code
```

### Wildcards

Inside a `#code` template, `#1` acts as a wildcard.<sup>[\[19\]](#ref-19)</sup>

```jai
#code f(#1 + y * z);
```

## Compile-time access

After parsing and typechecking, the compiler makes code visible to the user, who may inspect or alter it during compilation. Code counts as known at compile time once the compiler knows what it is, even when the result of running it is not known. `code_of` returns the code that matches its argument, with constants substituted.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

## Insertion

### Timing

Code supplied by `#code` enters the program at an early compilation stage, ahead of the backend. Inserted code involves no call and therefore adds no call or capture cost.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

### Representation

Code may be supplied for insertion as a string, as syntax tree nodes that the Compiler modules provide, or as a syntax tree directly. A string inserted this way is parsed, lexed, and typechecked during compilation, before it is inserted.<sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

### Source locations

Code built from a string goes into a file the compiler displays, and a pointer marks where the inserted text came from. A dynamically generated `Code` node with null location fields receives default locations. A file pointer on such a node may point only at file messages delivered to the metaprogram. File and line information attached to inserted code may be changed, and a procedure can span files when each node a metaprogram inserts has file and line information assigned.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

### Pasting

Each paste the macro performs reinserts the expression written after `#code`, so the macro may evaluate that expression more than once. A macro defined through `#code` is distinct from a lambda. Adding the `no_block` option to `#code` stops the macro body from counting as a block.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup>

### Scope and procedure calls

Inserted code has to resolve in the scope it is inserted into. A call to a procedure, given as a code node, may go into a scope unchanged when it needs neither fresh declarations nor backticks. A procedure call can also be assembled programmatically from code nodes for its header and arguments, and the result then goes into a syntax tree.<sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

### Limits

The language has no unquote operation for nested code chunks, and code chunks cannot be joined together. A bare operator cannot be given to a macro as code, since code has to be a self-contained subtree of the program.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup>

### Errors in generated code

Code produced by generation is parsed and typechecked ahead of insertion, and problems in it surface as standard compile errors. Modified or reinserted code is parsed and typechecked again, and it appears in the compiler's message loop. Inserted code remains statically typed, so a string given to an `s64` value is reported as a mismatch.<sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup>

## See also

- [Macros](Specification-Macros)
- [Macro declarations, parameters and calls](Specification-Macro-declarations-parameters-and-calls)
- [Macro expansion and scope](Specification-Macro-expansion-and-scope)
- [Scope values and #scope_* directives](Specification-Scope-values-and-scope_-directives)
- [Backticks](Specification-Backticks)
- [Syntax trees and code nodes](Specification-Syntax-trees-and-code-nodes)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:08:24](https://www.youtube.com/watch?v=7xrskLZe0OY&t=504s)
2. <a id="ref-2"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:51:58](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=3118s)
3. <a id="ref-3"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 2:33:04](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=9184s)
4. <a id="ref-4"></a>[r/Jai threads (DustinGadal, 2023), line 289](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/)
5. <a id="ref-5"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 2:28:10](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=8890s)
6. <a id="ref-6"></a>[Christmas Compiler Cleanup Club (UNOFFICIAL Jonathan Blow stream archive, 2025), at 3:13:52](https://www.youtube.com/watch?v=F3d2JnadRso&t=11632s)
7. <a id="ref-7"></a>[Learning Jai Programming – Episode 8 | Conditional Statements (Steven McCauley, 2026), at 0:01:47](https://www.youtube.com/watch?v=Fb-a8ZUVxoQ&t=107s)
8. <a id="ref-8"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 1:24:26](https://www.youtube.com/watch?v=BFSemTDX9Go&t=5066s)
9. <a id="ref-9"></a>[Even Amazon can't lay me off and prevent me from working on native Linux applications in Jai (Valigo, 2025), at 2:11:30](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=7890s)
10. <a id="ref-10"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:02:26](https://www.youtube.com/watch?v=o2CilboGtXs&t=7346s)
11. <a id="ref-11"></a>[UI Situation (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:30:02](https://www.youtube.com/watch?v=2TR3N6KxurQ&t=9002s)
12. <a id="ref-12"></a>[TWITCH PARTNER SWAG UNBOXING (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:27:31](https://www.youtube.com/watch?v=iQNB3-vFjU4&t=5251s)
13. <a id="ref-13"></a>[gabrielmfern/forbear, forbear.jai:6913](https://github.com/gabrielmfern/forbear/blob/3d5d731bb965eb35ef6920bf0713273d327b680d/forbear.jai#L6913)
14. <a id="ref-14"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:10:36](https://www.youtube.com/watch?v=7xrskLZe0OY&t=636s)
15. <a id="ref-15"></a>[TWITCH PARTNER SWAG UNBOXING (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:39:33](https://www.youtube.com/watch?v=iQNB3-vFjU4&t=2373s)
16. <a id="ref-16"></a>[r/Jai threads (AbsoluteCabbage1, 2022)](https://www.reddit.com/r/Jai/comments/yuk2vn/question_about_insert_string/iwfr1xo/)
17. <a id="ref-17"></a>[Someday we will have created enough value for the people, but that day is not yet today. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:17:14](https://www.youtube.com/watch?v=cZURS_OuS4I&t=4634s)
18. <a id="ref-18"></a>[The Joy of Programming in Jai - Part 9: Macros \& Iteration (Nuno Afonso, 2020), at 0:30:03](https://www.youtube.com/watch?v=uZuEmv_YDgk&t=1803s)
19. <a id="ref-19"></a>[r/Jai threads (DustinGadal, 2023), line 206](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/)
20. <a id="ref-20"></a>[r/Jai threads (shiMusa, 2021)](https://www.reddit.com/r/Jai/comments/lrjvcy/is_soa_memory_layout_still_a_focus_of_jai/gsqmqbi/)
21. <a id="ref-21"></a>[Making Meta-Programming in C possible (FROM SCRATCH) (Bit Enthusiastic, 2026), at 0:02:48](https://www.youtube.com/watch?v=ahxd8W3R6ys&t=168s)
22. <a id="ref-22"></a>[Late Night Compiler Bugsnax (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:14:07](https://www.youtube.com/watch?v=HSSTqjOS1oU&t=847s)
23. <a id="ref-23"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 0:58:06](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=3486s)
24. <a id="ref-24"></a>[UI Situation (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:51:33](https://www.youtube.com/watch?v=Aw6P0qYyZE0&t=13893s)
25. <a id="ref-25"></a>[UI Situation (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:50:32](https://www.youtube.com/watch?v=Aw6P0qYyZE0&t=13832s)
26. <a id="ref-26"></a>[Game Zero: metaprogramming part of the ECS implementation (Orphen, 2026), at 0:00:43](https://www.youtube.com/watch?v=tSHozt0GuZw&t=43s)
27. <a id="ref-27"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 2:25:10](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=8710s)
28. <a id="ref-28"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 2:24:57](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=8697s)
29. <a id="ref-29"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:29:07](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1747s)
30. <a id="ref-30"></a>[Delivering Value to The People (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:05:26](https://www.youtube.com/watch?v=2a0LbqdZzd4&t=3926s)
31. <a id="ref-31"></a>[Delivering Value to The People (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:05:38](https://www.youtube.com/watch?v=2a0LbqdZzd4&t=3938s)
32. <a id="ref-32"></a>[Compiler: Attacc the Bacc End (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:00:12](https://www.youtube.com/watch?v=7kprB4ZkP84&t=3612s)
33. <a id="ref-33"></a>[Compiler: Attacc the Bacc End (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:59:26](https://www.youtube.com/watch?v=7kprB4ZkP84&t=3566s)
34. <a id="ref-34"></a>[Jonathan Blow posts 123509 (Jonathan\_Blow, 2020)](https://x.com/Jonathan_Blow/status/1235092405017137152)
35. <a id="ref-35"></a>[Jonathan Blow posts 123509 (Jonathan\_Blow, 2020)](https://x.com/Jonathan_Blow/status/1235094153098170369)
36. <a id="ref-36"></a>[Programming: Compiler Bugs then Maybe Game Shadow Mapping Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:12:31](https://www.youtube.com/watch?v=KCwOHX0W0JM&t=15151s)
37. <a id="ref-37"></a>[Automatic error handling with crazy Jai metaprogramming (Valigo, 2025), at 0:36:09](https://www.youtube.com/watch?v=9k8m5KSc_yE&t=2169s)
38. <a id="ref-38"></a>[Automatic error handling with crazy Jai metaprogramming (Valigo, 2025), at 2:48:00](https://www.youtube.com/watch?v=9k8m5KSc_yE&t=10080s)
39. <a id="ref-39"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 3:28:52](https://www.youtube.com/watch?v=v5QXBSBLGW0&t=12532s)
40. <a id="ref-40"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 2:35:30](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=9330s)
41. <a id="ref-41"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 3:12:47](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=11567s)
42. <a id="ref-42"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:30:59](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1859s)
43. <a id="ref-43"></a>[Even Amazon can't lay me off and prevent me from working on native Linux applications in Jai (Valigo, 2025), at 2:20:44](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=8444s)
44. <a id="ref-44"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 0:48:22](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=2902s)
45. <a id="ref-45"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:10:55](https://www.youtube.com/watch?v=7xrskLZe0OY&t=655s)

---

Source: [`docs/spec/macros/code-values.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/macros/code-values.md), published with its references linked.
