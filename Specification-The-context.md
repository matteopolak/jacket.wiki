[Specification](Specification) › [Context and memory](Specification#context-and-memory) › The context

The implicit `context`, `push_context` and `#add_context`.

## The implicit context

The context is passed to every procedure as a hidden argument, and it is the first parameter in the parameter list. A caller does not name the context when it calls a procedure. A procedure reached through a C call routine requires a context before it can execute.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

Callers pass the context by reference, so its data is not copied at each call, and a change a callee makes to the context can be seen by the caller. A context may be stored at any location, and the code using it holds only a pointer.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

A procedure changes the context by writing to one of its members or by pushing a new context. A member change is visible to procedures called afterward and persists after the procedure returns. A callee may place information in the context for its caller to read.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Representation

The context itself is a structure held in memory, and code handles it through a pointer. The compiler stores that pointer outside thread-local storage and does not reserve R15 to hold it. Which register carries the context pointer is implementation-defined and differs by architecture.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

## Context members

The context begins with the members of `Context_Base`, and procedures may append further members to it. A custom context starts with the base context fields at its beginning. The compiler implements `context` itself, and the standard library does not. The base struct is available throughout the whole program.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

The base context holds a stack trace, a thread identifier, the allocation procedures, the logging and assertion procedures, and temporary storage. Some of these fields determine how allocation and logging behave. `Context_Base` holds a pointer to `Temporary_Storage`, and that pointer can be redirected to another storage object of the same kind.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

Every function that accepts a context knows the context type at compile time. Two pushed contexts can hold different values in their fields while sharing one type and one set of fields.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

## Adding members with `#add_context`

The directive takes a declaration, and that declaration enters the context unchanged. Arbitrary statements may also follow it. The following adds a member named `epic_fail` of type `Test_Report` to the context.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup>

```jai
#add_context epic_fail: Test_Report;
```

A declaration that carries an initial value makes the member hold that value from the start. The following adds a member `value` initialized to 42.<sup>[\[30\]](#ref-30)</sup>

```jai
#add_context value := 42;
```

Declarations from `#add_context` are processed before any function is compiled. Once the compiler has settled what the context contains, the context is locked and no member can be inserted into it. If the context does not compile, the program cannot proceed.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

The main program and every module it uses may add members to the context. The compiler adds the base context as its first `add context` operation.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

The members `#add_context` adds follow the base ones in alphabetical order of their names, so the layout of `Context` depends only on which members exist, not on the order modules are imported or loaded. A host program and a dynamic library built in a separate compile that add the same members agree on every offset, and can pass `context` across the boundary. A member declared after compile-time code has already used the context goes after the others, so the offsets of the earlier members hold; in that case the layout also depends on when the member loaded.

## Initialization

Code that the compiler runs when the program begins sets the context up. Setup of a context happens before the context is first used, and teardown happens after that use ends. Temporary storage for a new context is set up before `push_context` is called.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

## The `context` keyword

`context` is a keyword that denotes the global data record and cannot be used as an ordinary identifier. The compiler rejects a struct literal that assigns a value to `context`. At global scope the keyword has no meaning.<sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

Using `context` in a construct that has no context is a compile error. Taking the address of something reached through `context` is an error in a scope where that operation is meaningless, such as global scope.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup>

## Pushing a context

`push_context` makes the given context current. A context passed to it is taken by value, so what the block changes is not written back; a pointer to a context is used as it is. The pushed context is in effect inside the braces that follow, and when that scope closes, the prior context becomes current again.<sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

A `#context` scope makes the selected context the global context while the scope lasts, and it applies on that thread. A custom context may hold members that are set before it is pushed. Code in the pushed scope can read such a member through the context rather than through a global variable. The following sets `current_level_set` on `new_context` and then pushes it.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup>

```jai
new_context.current_level_set = editor_level_set
push_context new_context
```

Copying the context, modifying the copy and then pushing the copy leaves subsequent code unaffected. A procedure may push a new context, and that context is popped automatically.<sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup>

`push_context` is written with a block, `push_context ctx { ... }`, or as `push_context,defer_pop ctx;`, which keeps the context until the end of the enclosing block. A bare `push_context ctx;` is a compile error.<sup>[\[49\]](#ref-49)</sup>

## Allocators

Procedures use `context.allocator` as their default allocator, and that allocator may be overridden while the program runs. The standard memory allocator obtains memory by calling `context.allocator`, and programs may request memory from `context.allocator` directly.<sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup>

The compiler accepts `context.allocator` as the default value of a function argument, as a special case. Arrays whose size is dynamic draw their memory from `context.allocator`, and so do string allocations. The allocator field of the context determines which allocator external libraries employ for dynamic memory.<sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup><sup>[\[57\]](#ref-57)</sup>

If no allocator is named explicitly, allocation uses the contextual allocator when one is set, and otherwise the system's default allocator is used. A thread that receives a logging context while its allocator is null allocates through the system allocator.<sup>[\[58\]](#ref-58)</sup><sup>[\[59\]](#ref-59)</sup>

An allocator placed in the context reaches every procedure called beneath it, library code included. The allocator can be replaced by exchanging `context.allocator` for another. A context change can temporarily substitute an allocator or logger for a portion of the program.<sup>[\[60\]](#ref-60)</sup><sup>[\[61\]](#ref-61)</sup><sup>[\[62\]](#ref-62)</sup><sup>[\[63\]](#ref-63)</sup>

Within the scope of a pushed context, default allocation uses the allocator held by that context. Custom procedures may be substituted for the procedure pointers held in the context, so code that never anticipated allocator substitution still receives the substituted allocator. Custom allocators may be placed into the context, and the temporary allocator may be changed. Wrapping a library call in a context that uses the temporary allocator sends its allocations to temporary storage.<sup>[\[64\]](#ref-64)</sup><sup>[\[65\]](#ref-65)</sup><sup>[\[66\]](#ref-66)</sup><sup>[\[67\]](#ref-67)</sup>

## Threads

Each thread owns a separate context, and a context is not designed to be shared between threads. A thread receives its context as a pointer. Reading context data is thread-safe.<sup>[\[68\]](#ref-68)</sup><sup>[\[69\]](#ref-69)</sup><sup>[\[70\]](#ref-70)</sup><sup>[\[71\]](#ref-71)</sup><sup>[\[72\]](#ref-72)</sup>

The context behaves as thread-local without using operating-system thread-local storage. The temporary allocator keeps its per-thread data in the context instead.<sup>[\[73\]](#ref-73)</sup><sup>[\[74\]](#ref-74)</sup>

## See also

- [Allocators and temporary storage](Specification-Allocators-and-temporary-storage)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[AI, jai, and the Future of Programming (Valentin Ignatev, 2026), at 0:23:00](https://www.youtube.com/watch?v=oa5hJ4bTCoc&t=1380s)
2. <a id="ref-2"></a>[r/Jai threads (o\_stef, 2025)](https://www.reddit.com/r/Jai/comments/1o81cfx/do_you_know_how_the_implicit_context_is/njtvsry/)
3. <a id="ref-3"></a>[Compiler: Let's Documenting! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:21:54](https://www.youtube.com/watch?v=VWx1Fc--Ljw&t=1314s)
4. <a id="ref-4"></a>[making a UI library from scratch using the JAI programming language (gabriel miranda, 2026), at 0:41:53](https://www.youtube.com/watch?v=sj9sVRwCkmE&t=2513s)
5. <a id="ref-5"></a>[making a UI library from scratch using the JAI programming language (gabriel miranda, 2026), at 0:36:49](https://www.youtube.com/watch?v=sj9sVRwCkmE&t=2209s)
6. <a id="ref-6"></a>[Q\&A, Implicit Context (Jonathan Blow, 2015), at 0:01:58](https://www.youtube.com/watch?v=0KkW_Zo_pDc&t=118s)
7. <a id="ref-7"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:20:09](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=4809s)
8. <a id="ref-8"></a>[Compiler: Let's Documenting! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:27:14](https://www.youtube.com/watch?v=VWx1Fc--Ljw&t=1634s)
9. <a id="ref-9"></a>[Compiler: Let's Documenting! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:42:36](https://www.youtube.com/watch?v=VWx1Fc--Ljw&t=2556s)
10. <a id="ref-10"></a>[making a UI library from scratch using the JAI programming language (gabriel miranda, 2026), at 0:37:21](https://www.youtube.com/watch?v=sj9sVRwCkmE&t=2241s)
11. <a id="ref-11"></a>[Libraries Discussion (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:08:50](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=530s)
12. <a id="ref-12"></a>[r/Jai threads (smarimc, 2025)](https://www.reddit.com/r/Jai/comments/1o81cfx/do_you_know_how_the_implicit_context_is/njruci1/)
13. <a id="ref-13"></a>[Programming Language Beta User Q\&A (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:51:22](https://www.youtube.com/watch?v=tNTrc-DG9ug&t=6682s)
14. <a id="ref-14"></a>[Compiler Programming (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:54:51](https://www.youtube.com/watch?v=8D8oQu46O7s&t=6891s)
15. <a id="ref-15"></a>[Compiler Programming: More polymorphism cleanup work. #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:52:30](https://www.youtube.com/watch?v=9MDGVqOeVIE&t=6750s)
16. <a id="ref-16"></a>[Compiler Programming: More polymorphism cleanup work. #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:51:46](https://www.youtube.com/watch?v=9MDGVqOeVIE&t=6706s)
17. <a id="ref-17"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:44:30](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=2670s)
18. <a id="ref-18"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 2:41:52](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=9712s)
19. <a id="ref-19"></a>[Compiler: Let's Documenting! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:25:57](https://www.youtube.com/watch?v=VWx1Fc--Ljw&t=1557s)
20. <a id="ref-20"></a>[Demo: Temporary Storage, Expandable Context, Placeholders (Jonathan Blow, 2017), at 0:01:35](https://www.youtube.com/watch?v=SSVHWrYG974&t=95s)
21. <a id="ref-21"></a>[Compiler: Let's Documenting! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:24:50](https://www.youtube.com/watch?v=VWx1Fc--Ljw&t=1490s)
22. <a id="ref-22"></a>[The Joy of Programming in Jai - Part 10: Contexts \& Threads (Nuno Afonso, 2020), at 0:00:32](https://www.youtube.com/watch?v=sv4EtIBt1gI&t=32s)
23. <a id="ref-23"></a>[Compiler: Let's Documenting! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:38:03](https://www.youtube.com/watch?v=VWx1Fc--Ljw&t=2283s)
24. <a id="ref-24"></a>[r/Jai threads (DustinGadal, 2023)](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ycipk/)
25. <a id="ref-25"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 2:39:43](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=9583s)
26. <a id="ref-26"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 2:41:17](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=9677s)
27. <a id="ref-27"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:45:34](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=2734s)
28. <a id="ref-28"></a>[Finishing + Documenting Compiler Stuff in a Starbucks, Yay (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:29:16](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=8956s)
29. <a id="ref-29"></a>[Systems programming On Linux with Jai, test runner edition (Valigo, 2025), at 1:01:31](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=3691s)
30. <a id="ref-30"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:27:25](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=8845s)
31. <a id="ref-31"></a>[Dangerous Threads Crew starring Casey "White Couch" Muratori (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:59:26](https://www.youtube.com/watch?v=_HpGJeJowiY&t=3566s)
32. <a id="ref-32"></a>[Compiler Pro Gramming: Pipeline Cleanup Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:50:04](https://www.youtube.com/watch?v=B_qyPi2UygA&t=6604s)
33. <a id="ref-33"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:46:10](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=2770s)
34. <a id="ref-34"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 2:43:50](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=9830s)
35. <a id="ref-35"></a>[Compiler Work. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:56:26](https://www.youtube.com/watch?v=trovE-5Z_cI&t=14186s)
36. <a id="ref-36"></a>[Simulating Computer — Cellular Automata — Day 4 (Tsoding Daily, 2021), at 0:25:50](https://www.youtube.com/watch?v=hVQqePQSBRI&t=1550s)
37. <a id="ref-37"></a>[ChowDSP Coding LIvestream #9 (Jai and Real-Time Contexts) (The Audio Programmer, 2023), at 2:01:13](https://www.youtube.com/watch?v=5lMzqgrzOpw&t=7273s)
38. <a id="ref-38"></a>[Value. (UNOFFICIAL Jonathan Blow stream archive, 2026), at 0:43:30](https://www.youtube.com/watch?v=hktA9XENKYc&t=2610s)
39. <a id="ref-39"></a>[Maybe a few chill compiler things, I don't know. (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:25:02](https://www.youtube.com/watch?v=VdCVyB9QESI&t=1502s)
40. <a id="ref-40"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 4:23:21](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=15801s)
41. <a id="ref-41"></a>[Maybe a few chill compiler things, I don't know. (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:53:45](https://www.youtube.com/watch?v=VdCVyB9QESI&t=3225s)
42. <a id="ref-42"></a>[Programming Language Beta User Q\&A (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:51:30](https://www.youtube.com/watch?v=tNTrc-DG9ug&t=6690s)
43. <a id="ref-43"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:18:43](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=4723s)
44. <a id="ref-44"></a>[I rewrote my entire project in Jai (Tsoding Daily, 2026), at 1:46:45](https://www.youtube.com/watch?v=sFW7OSHOwiA&t=6405s)
45. <a id="ref-45"></a>[Game Engine Programming: Turn-Based Game Loop 2 (Jonathan Blow, 2017), at 1:42:36](https://www.youtube.com/watch?v=knNx4iNdduQ&t=6156s)
46. <a id="ref-46"></a>[Productive Programming with the JAI Programming Language (NWCPP - Northwest C++ Users Group, 2024), at 0:50:02](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=3002s)
47. <a id="ref-47"></a>[Context \& dynamic scope in Lisp, Jai, Odin, TypeScript, Haskell, and more (Context Free, 2022), at 0:10:43](https://www.youtube.com/watch?v=ELRGR5A-MHw&t=643s)
48. <a id="ref-48"></a>[Context \& dynamic scope in Lisp, Jai, Odin, TypeScript, Haskell, and more (Context Free, 2022), at 0:10:32](https://www.youtube.com/watch?v=ELRGR5A-MHw&t=632s)
49. <a id="ref-49"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 3:49:00](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=13740s)
50. <a id="ref-50"></a>[Let's Documenting about Memory Management for Compiler and also What Else? (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:07:01](https://www.youtube.com/watch?v=4O5DT1TEDYQ&t=11221s)
51. <a id="ref-51"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:21:19](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=1279s)
52. <a id="ref-52"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:22:57](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=1377s)
53. <a id="ref-53"></a>[Highlight: Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:47:34](https://www.youtube.com/watch?v=cOoOuIsVGsk&t=2854s)
54. <a id="ref-54"></a>[Compiler Beta Q\&A, March 4, 2023 (Jonathan Blow, 2023), at 0:47:34](https://www.youtube.com/watch?v=pg_Wk2GBZDw&t=2854s)
55. <a id="ref-55"></a>[Productive Programming with the JAI Programming Language (NWCPP - Northwest C++ Users Group, 2024), at 0:41:28](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=2488s)
56. <a id="ref-56"></a>[Native desktop programming with immediate mode UI with Jai on Linux LIVE (Valigo, 2025), at 0:56:04](https://www.youtube.com/watch?v=goMRxCarlbg&t=3364s)
57. <a id="ref-57"></a>[ChowDSP Coding LIvestream #9 (Jai and Real-Time Contexts) (The Audio Programmer, 2023), at 0:18:30](https://www.youtube.com/watch?v=5lMzqgrzOpw&t=1110s)
58. <a id="ref-58"></a>[Demo: Implicit Context (Jonathan Blow, 2015), at 0:45:10](https://www.youtube.com/watch?v=ciGQCP6HgqI&t=2710s)
59. <a id="ref-59"></a>[Q\&A, Implicit Context (Jonathan Blow, 2015), at 0:04:51](https://www.youtube.com/watch?v=0KkW_Zo_pDc&t=291s)
60. <a id="ref-60"></a>[🖥️ JP plays with Jai - Twitch stream - 2020-04-29 (JanPaul123, 2021), at 1:27:55](https://www.youtube.com/watch?v=lydpAi40x54&t=5275s)
61. <a id="ref-61"></a>[Demo: Implicit Context (Jonathan Blow, 2015), at 0:18:16](https://www.youtube.com/watch?v=ciGQCP6HgqI&t=1096s)
62. <a id="ref-62"></a>[Jonathan Blow - Jai Demo and Design Explanation (KEYNOTE) - Updated (LambdaConf, 2025), at 1:06:55](https://www.youtube.com/watch?v=IdpD5QIVOKQ&t=4015s)
63. <a id="ref-63"></a>[Documentholio (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:52:51](https://www.youtube.com/watch?v=f9VZpoRsq_Q&t=10371s)
64. <a id="ref-64"></a>[ChowDSP Coding LIvestream #9 (Jai and Real-Time Contexts) (The Audio Programmer, 2023), at 1:05:32](https://www.youtube.com/watch?v=5lMzqgrzOpw&t=3932s)
65. <a id="ref-65"></a>[Demo: Temporary Storage, Expandable Context, Placeholders (Jonathan Blow, 2017), at 0:01:56](https://www.youtube.com/watch?v=SSVHWrYG974&t=116s)
66. <a id="ref-66"></a>[Q\&A with Programming Language Beta Users (Jonathan Blow, 2020), at 2:48:09](https://www.youtube.com/watch?v=Wp9XD5FKZ2c&t=10089s)
67. <a id="ref-67"></a>[Q\&A: Temporary Storage, Expandable Context, Placeholders (Jonathan Blow, 2017), at 0:26:55](https://www.youtube.com/watch?v=FCbUV8oSDgI&t=1615s)
68. <a id="ref-68"></a>[Compiler: Let's Documenting! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:22:04](https://www.youtube.com/watch?v=VWx1Fc--Ljw&t=1324s)
69. <a id="ref-69"></a>[Smashing bugs in The Compiler (Raphael Luba, 2025), at 0:12:05](https://www.youtube.com/watch?v=Vv6_FgeoGOk&t=725s)
70. <a id="ref-70"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 1:40:54](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=6054s)
71. <a id="ref-71"></a>[Highlight: Programming Language Beta Q\&A (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:27:17](https://www.youtube.com/watch?v=8PknIuByV2k&t=1637s)
72. <a id="ref-72"></a>[Jonathan Blow on How Closures Should Work in Jai (Jonathan Blow Clips, 2026), at 0:09:49](https://www.youtube.com/watch?v=uGQ2sajAvvg&t=589s)
73. <a id="ref-73"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 2:10:07](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=7807s)
74. <a id="ref-74"></a>[OpenGL bindings from scratch in Jai \[part2\] (Valigo, 2025), at 1:11:22](https://www.youtube.com/watch?v=hFl7IyxbuE4&t=4282s)

---

Source: [`docs/spec/memory/context.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/memory/context.md), published with its references linked.
