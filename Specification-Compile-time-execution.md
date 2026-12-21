[Specification](Specification) › [Compile-time execution and metaprogramming](Specification#compile-time-execution-and-metaprogramming) › Compile-time execution

Running code at compile time: what can run, what it can touch and what it returns.

## Overview

Compile-time execution runs Jai code while the compiler is building the program. Every piece of code is meant to be runnable during compilation as well as when the program runs. The steps a procedure takes at compile time match its steps at runtime. Compile-time code can produce output before the program has a runtime entry point. Compile-time execution is fully general in a systems programming environment.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Forms of compile-time execution

Compile-time execution takes one of two forms. One is a metaprogram outside the program, which executes alongside the compiler's work. The other is code inside the program whose result is bound to a value that the compiler uses. Because the compiler runs compile-time execution alongside its own work, when compile-time execution is the slower part it lengthens the total compile time. Results computed at compile time, including procedures produced by metaprogramming, are inserted back into the program text before compilation proceeds.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

### Variables bound by compile-time execution

A variable defined through compile-time execution can depend on a program that yields a Boolean. Compilation cannot continue past such a variable until its value is known.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

## Execution model

Compile-time code runs on a bytecode interpreter inside the compiler, which interprets the intermediate representation and executes those instructions directly rather than running the code it compiles for the target. Compile-time execution is therefore not native code, and it is harder to debug than native code.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

### Calling convention

Compile-time execution uses the Jai calling convention. It relies on ordinary code and not on compiler internals.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

## Evaluation of expressions

The compiler computes an expression that [`#run`](Specification-run#form) marks, and places the result in the program. Conditions resolved during compilation have no runtime cost. The example below shows a call to `factorial(5)` that is evaluated before the program is linked.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

```jai
#run factorial(5)
```

## Directives and text substitution

[`#run`](Specification-run#form) is the directive that runs code at compile time. Data that the code computes or reads from files is in the output binary only when the program uses the result, for example as a constant or a global initializer.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

## Compile-time procedures

A value supplied as a type argument must be fixed during compilation, and a procedure may require that one of its arguments be fixed at compile time. A procedure executed during compilation may produce a type as its result. The same procedure may be invoked during compilation in some modes and during runtime in others, and that does not count as an error.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

### Runtime functions

A runtime function is generated during compilation but executes only at runtime. The body of code given to a compile-time function can be inspected and changed. Code added to the program with `add_build_string` goes to the top level of the program unless a scope is given. A call at run time to a routine that exists only inside the compiler stops the program with an error.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

## Values returned from compile-time execution

Values of integer, float, and enum kinds can be returned. Strings, types, structs and arrays can be returned too; the result is stored in the program as constant data. Arrays whose elements are C-call procedures cannot be returned, and relative strings are not among the values compile-time execution can return. Compile-time programs accept arrays as input.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup>

## Global state and data

The compiler clears all global space whenever it starts a compile-time execution, so state held in globals during compile-time execution is not kept for the runtime program. Data produced by compile-time code may be emitted as static storage that the running program reads. A struct occupies the same number of bytes in compile-time bytecode as in the final binary.<sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

## Access to the environment

Arbitrary code runs at compile time unless the compiler is launched in a sandbox. Code can load a DLL and call functions in it during compilation. A procedure brought in by a library directive that uses the no-DLL option cannot be invoked during compilation.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup>

## Errors

The compiler reports an error when a value expected from compile-time execution is never filled in. A circular dependency arises when a compile-time call requires a procedure body that exists only after that call has run. Execution at compile time can hang when it reaches a dynamic type. Failed compile-time checks produce error messages.<sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup>

### Crashes

If the compiler crashes during compile-time execution, it can show a trace of the program's own functions rather than of compiler internals. The report can also name the workspace in which the crash occurred.<sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup>

## See also

- [Compile-time procedures](Specification-Compile-time-procedures)
- [Directives and notes](Specification-Directives-and-notes)
- [#run](Specification-run)
- [#insert and body text](Specification-insert-and-body-text)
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

1. <a id="ref-1"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:12:20](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=15140s)
2. <a id="ref-2"></a>[Game Programming: Animation Related Stuff (7) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:56:50](https://www.youtube.com/watch?v=O62-wj9gDkI&t=7010s)
3. <a id="ref-3"></a>[Demo: Code Modification (Jonathan Blow, 2016), at 0:03:10](https://www.youtube.com/watch?v=59lKAlb6cRg&t=190s)
4. <a id="ref-4"></a>[Is Jai Ready for Production? (Tsoding Daily, 2024), at 0:32:36](https://www.youtube.com/watch?v=Gfx7e8WQKCk&t=1956s)
5. <a id="ref-5"></a>[Jonathan Blow on Programming Language Design (Software Unscripted Podcast, 2025), at 0:14:34](https://www.youtube.com/watch?v=e6crOMC9WCE&t=874s)
6. <a id="ref-6"></a>[Jonathan Blow - Jai Demo and Design Explanation (KEYNOTE) - Updated (LambdaConf, 2025), at 0:45:18](https://www.youtube.com/watch?v=IdpD5QIVOKQ&t=2718s)
7. <a id="ref-7"></a>[Metaprogramming: SOA Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:25:44](https://www.youtube.com/watch?v=NUjsvUaB9jo&t=1544s)
8. <a id="ref-8"></a>[Learning Jai Programming – Episode 2 (Compiler Options \& Memory Basics, 2026), at 0:30:59](https://www.youtube.com/watch?v=uM3MVgmin-s&t=1859s)
9. <a id="ref-9"></a>[More kompilerkleanup. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:18:05](https://www.youtube.com/watch?v=lR1g2Q98zrU&t=1085s)
10. <a id="ref-10"></a>[Jonathan Blow - Jai Demo and Design Explanation (KEYNOTE) - Updated (LambdaConf, 2025), at 0:45:37](https://www.youtube.com/watch?v=IdpD5QIVOKQ&t=2737s)
11. <a id="ref-11"></a>[Compiler Modules+Game: Making Profiling Happen Again (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:03:47](https://www.youtube.com/watch?v=obk844gskfM&t=3827s)
12. <a id="ref-12"></a>[Q\&A: Making Programming Language Parsers, etc (Jonathan Blow, 2020), at 0:28:48](https://www.youtube.com/watch?v=lcF-HzlFYKE&t=1728s)
13. <a id="ref-13"></a>[Q\&A: Making Programming Language Parsers, etc (Jonathan Blow, 2020), at 0:28:03](https://www.youtube.com/watch?v=lcF-HzlFYKE&t=1683s)
14. <a id="ref-14"></a>[Q\&A after Compiler Debugging (Jonathan Blow, 2017), at 0:15:38](https://www.youtube.com/watch?v=b0kDt4HcSxw&t=938s)
15. <a id="ref-15"></a>[Compilersgiving (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:47:35](https://www.youtube.com/watch?v=b42YANnRsns&t=6455s)
16. <a id="ref-16"></a>[Smashing bugs in The Compiler (Raphael Luba, 2025), at 2:35:37](https://www.youtube.com/watch?v=Vv6_FgeoGOk&t=9337s)
17. <a id="ref-17"></a>[Making Value for the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:21:33](https://www.youtube.com/watch?v=BdpCscUNxo4&t=8493s)
18. <a id="ref-18"></a>[Compiler go brrrrrrrr (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:23:50](https://www.youtube.com/watch?v=URmcUFvQE7c&t=8630s)
19. <a id="ref-19"></a>[Compiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:48:16](https://www.youtube.com/watch?v=BFLHKkXJCnw&t=6496s)
20. <a id="ref-20"></a>[Porting 58k lines of D and C++ to Jai (P5fRxh5kUvp2th, 2022)](https://news.ycombinator.com/item?id=33722903)
21. <a id="ref-21"></a>[what Functions ACTUALLY compile to (Tsoding Daily, 2021), at 1:26:17](https://www.youtube.com/watch?v=kslvmVyf8f8&t=5177s)
22. <a id="ref-22"></a>[Compiler Debugging and Simplification (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:32:04](https://www.youtube.com/watch?v=OXO5kjwteh8&t=1924s)
23. <a id="ref-23"></a>[Jonathan Blow sips Golden Monkey and talks gamedev (Wookash Podcast, 2026), at 1:25:00](https://www.youtube.com/watch?v=1blhmslxkWg&t=5100s)
24. <a id="ref-24"></a>[Compiler go brrrrrrrr (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:02:30](https://www.youtube.com/watch?v=URmcUFvQE7c&t=7350s)
25. <a id="ref-25"></a>[Compiler Debugging: x64 stuff, implicit cast fix (Jonathan Blow, 2017), at 2:41:37](https://www.youtube.com/watch?v=kVC4UmPv6ic&t=9697s)
26. <a id="ref-26"></a>[Programming Language Q\&A, December 2022 (Jonathan Blow, 2022), at 0:04:30](https://www.youtube.com/watch?v=OAIqCpqszVw&t=270s)
27. <a id="ref-27"></a>[Super Stream Sunday: Compiler Debugging (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:05:59](https://www.youtube.com/watch?v=r36pSmvIIfE&t=7559s)
28. <a id="ref-28"></a>[Demo: Arguments after varargs, array-to-bool, C string ergonomics (Jonathan Blow, 2018), at 0:09:38](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=578s)
29. <a id="ref-29"></a>[Compiler Debugging: x64 stuff, implicit cast fix (Jonathan Blow, 2017), at 3:55:37](https://www.youtube.com/watch?v=kVC4UmPv6ic&t=14137s)
30. <a id="ref-30"></a>[Compiler Debugging: x64 stuff, implicit cast fix (Jonathan Blow, 2017), at 0:54:44](https://www.youtube.com/watch?v=kVC4UmPv6ic&t=3284s)
31. <a id="ref-31"></a>[Jonathan Blow on Programming Language Design (Software Unscripted Podcast, 2025), at 0:21:35](https://www.youtube.com/watch?v=e6crOMC9WCE&t=1295s)
32. <a id="ref-32"></a>[The 4th of Compily Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:35:44](https://www.youtube.com/watch?v=XKf9N3F5LBY&t=12944s)
33. <a id="ref-33"></a>[New gameplay code stuff (MEGASPOILERS) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:17:51](https://www.youtube.com/watch?v=UYymcE32cZc&t=4671s)
34. <a id="ref-34"></a>[Game Engine Programming: Console commands, Cool metaprogramming (Jonathan Blow, 2017), at 2:37:35](https://www.youtube.com/watch?v=N2UdveBwWY4&t=9455s)
35. <a id="ref-35"></a>[Editing Text Files (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:03:16](https://www.youtube.com/watch?v=F34nl5G1ZYM&t=3796s)
36. <a id="ref-36"></a>[Treemap Viewer, part 7 The Last (Jonathan Blow, 2023), at 0:25:08](https://www.youtube.com/watch?v=f_TWdyAbKwQ&t=1508s)
37. <a id="ref-37"></a>[Compilermans (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:12:38](https://www.youtube.com/watch?v=fLhpH8knoP0&t=7958s)
38. <a id="ref-38"></a>[Editing Text Files (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:37:00](https://www.youtube.com/watch?v=F34nl5G1ZYM&t=5820s)
39. <a id="ref-39"></a>[Compiler programming: Crash fix! (Jonathan Blow, 2017), at 0:44:00](https://www.youtube.com/watch?v=fwqFaKESJt0&t=2640s)
40. <a id="ref-40"></a>[Editing Text Files (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:09:30](https://www.youtube.com/watch?v=F34nl5G1ZYM&t=4170s)
41. <a id="ref-41"></a>[Compiler Modules+Game: Making Profiling Happen Again (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:24:24](https://www.youtube.com/watch?v=obk844gskfM&t=8664s)
42. <a id="ref-42"></a>[Programming: More nuggets. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:47:04](https://www.youtube.com/watch?v=jb_pncLuNnM&t=6424s)
43. <a id="ref-43"></a>[2. Jai Wednesday - Workspaces (UNOFFICIAL Abner Coimbre, 2019), at 1:03:24](https://www.youtube.com/watch?v=etdYSfmzV20&t=3804s)
44. <a id="ref-44"></a>[Q\&A after Compiler Debugging (Jonathan Blow, 2017), at 0:16:49](https://www.youtube.com/watch?v=b0kDt4HcSxw&t=1009s)
45. <a id="ref-45"></a>[Demo: Base language, compile-time execution (Jonathan Blow, 2014), at 1:27:35](https://www.youtube.com/watch?v=UTqZNujQOlA&t=5255s)
46. <a id="ref-46"></a>[Stealing ideas from NixOS (Tsoding Daily, 2026), at 0:50:23](https://www.youtube.com/watch?v=JWIregr388Y&t=3023s)
47. <a id="ref-47"></a>[OpenGL bindings from scratch in Jai (Valigo, 2025), at 1:22:08](https://www.youtube.com/watch?v=9VflRBTLzOM&t=4928s)
48. <a id="ref-48"></a>[Watch an Odin programmer try Jai, live! (Karl Zylinski, 2025), at 4:05:53](https://www.youtube.com/watch?v=Qx2-2IZVIN4&t=14753s)
49. <a id="ref-49"></a>[Raylib from Jai (Tsoding Daily, 2026), at 0:28:17](https://www.youtube.com/watch?v=RtXQ5kHOpMo&t=1697s)
50. <a id="ref-50"></a>[Jonathan Blow sips Golden Monkey and talks gamedev (Wookash Podcast, 2026), at 1:44:34](https://www.youtube.com/watch?v=1blhmslxkWg&t=6274s)
51. <a id="ref-51"></a>[CBI: Compiler Bug Investigation (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:04:25](https://www.youtube.com/watch?v=i4L5QG8OOdw&t=265s)
52. <a id="ref-52"></a>[Compilermans (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:41:34](https://www.youtube.com/watch?v=fLhpH8knoP0&t=6094s)
53. <a id="ref-53"></a>[r/Jai threads (mkdir\_not\_war, 2020)](https://www.reddit.com/r/Jai/comments/icnlcz/nonnull_pointers/g23vqc9/)
54. <a id="ref-54"></a>[Crank Session: Let's Make Bytecode Debugger! (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:12:12](https://www.youtube.com/watch?v=RYbTcNPatdc&t=15132s)
55. <a id="ref-55"></a>[Crank Session: Let's Make Bytecode Debugger! (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:53:30](https://www.youtube.com/watch?v=RYbTcNPatdc&t=14010s)
56. <a id="ref-56"></a>[Epic metaprogramming - maybe wrapping it up? (Valigo, 2024), at 3:12:33](https://www.youtube.com/watch?v=cA0qzsnmiQE&t=11553s)

---

Source: [`docs/spec/compile-time/compile-time-execution.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/compile-time/compile-time-execution.md), published with its references linked.
