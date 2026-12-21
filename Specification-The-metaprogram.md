[Specification](Specification) › [Compile-time execution and metaprogramming](Specification#compile-time-execution-and-metaprogramming) › The metaprogram

Metaprograms, plugins, the `Compiler` module interface and test runners.

## Definition

A metaprogram is a Jai program that specifies how the rest of a program is built. It runs while Jai builds the program and exists only during compilation, so it never runs when the built program executes. Metaprograms and regular programs use the same language, and every operation available inside a metaprogram can also be performed in an ordinary program.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Forms and invocation

A metaprogram runs during compilation and controls the compiler. Code can be evaluated at nearly any location in a program during compilation. Metaprogramming in Jai takes two forms: a separate stage for metaprograms and an inline form.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

Handing the compiler a plain source file in the terminal runs no metaprogram by default. A command-line option can substitute a different metaprogram for the default one.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Compiler directive

The `#compiler` directive can be placed on a procedure declaration. The example below shows a procedure named `write_string` whose declaration carries `#no_context` and `#compiler`.<sup>[\[12\]](#ref-12)</sup>

```jai
write_string :: (s: string) #no_context #compiler;
```

## Execution

Metaprograms run in a bytecode engine rather than as native machine code. The compiler currently interprets that bytecode, which makes metaprogram execution substantially slower, and metaprograms run more slowly than the compiler itself.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

A metaprogram runs on a separate thread while the compiler continues compiling the rest of the program. A metaprogram that occupies an entire CPU core can become a compilation bottleneck, and so can one that takes longer to run than the compile-time slack available. The compiler does not cache metaprogramming results. The compile-time system runs only one [`#run`](Specification-run#form) at a time.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

## Compiler messages

Declarations pass from the compiler to the user's program through the messaging pipeline. Each declaration remains at its stage until the user's program is finished with it, and the messaging system runs in parallel.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

The last message a metaprogram receives is a complete message, which carries the newest compiler status officially exposed to it. A metaprogram can observe compiler events, such as a file being loaded or a procedure declaration being type checked. Items reach a metaprogram in dependency order as the compiler resolves their dependencies. Source comments are not passed to metaprograms.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

## Code representation

The code a metaprogram receives is a syntax tree annotated with type information. Values handed to metaprograms carry strong types, unlike Lisp-style macro data. Each item of code arrives as a struct whose members include the kind of declaration, the expression it is bound to, and its syntactic modifiers. The compiler's intermediate representation is not available to a metaprogram at present.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

### Typechecked data

A proposal for the `Typechecked` structure keeps type-checked declarations, procedures and structs in distinct arrays, plus an array of expressions for cross-expression lookup. A proposed `Typechecked.majors` array would hold type-checked major expressions, and the kind of each one must be determined by examining its code node. The example below lists the arrays of the proposed structure.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

```jai
declarations: [] Typechecked(Code_Declaration);
procedures: [] Typechecked(Code_Procedure);
structs: [] Typechecked(Code_Struct);
expressions: [] *Code_Node;
```

## Code manipulation

A metaprogram can inspect and modify code before it is compiled, including code that already exists. Manipulation of the abstract syntax tree at compile time is described as type-safe and as carrying compile guarantees. Code must type-check before a metaprogram can change it into a different form. Metaprograms usually observe functions from the outside, after the compiler compiles them, and then operate on them.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

## Generated code and output

A metaprogram can declare variables and fill placeholders with values produced during compilation. Generated data can be merged into the program as a supplementary file, and a metaprogram can read details about the code it produces. A metaprogram can place extra code in the output binary and inject code while the executable is being built. A metaprogram can emit a struct that a procedure refers to before the struct has been defined.<sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup>

## Composition and workspaces

One metaprogram may construct a second one. A metaprogram can start new workspaces, each compiling another program or a fragment of one. When a metaprogram compiles the main program, that compilation runs in its own workspace and can use different settings. A metaprogram lets the programmer choose where executables are placed. Setting the workspace's `output_type` to `.NO_OUTPUT` prevents the compiler from producing an executable for that workspace, and a running build can turn output off with `do_output = false` in the options it passes to `set_build_options_dc`.<sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup>

## Libraries and build output

A metaprogram can build components into a library and link that library afterwards. It can find the structs that rely on a given procedure as their constructor.<sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup>

## Scripting

Jai code can serve as a scripting language for the compiler, and such scripts can also be built into native executables. A metaprogram can pass source files through a preprocessor that it selects.<sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup>

## Errors and debugging

### Error checking

A metaprogram can check that a procedure refers to nothing outside itself, and it can detect implicit dereferences. A metaprogram can perform error checking beyond what the compiler ordinarily provides. It can detect a condition in a codebase and emit an error that links to an explanation of why that condition is undesirable. It can also check code again whenever it is recompiled.<sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup><sup>[\[57\]](#ref-57)</sup><sup>[\[58\]](#ref-58)</sup><sup>[\[59\]](#ref-59)</sup><sup>[\[60\]](#ref-60)</sup>

### Enforcement

A metaprogram can make selected kinds of declarations non-mutable, which enforces a house style. It can also assert a Boolean's truth whenever a variable from a hand-picked set is referenced.<sup>[\[61\]](#ref-61)</sup><sup>[\[62\]](#ref-62)</sup>

### Debugging

Debugging a metaprogram is harder than debugging ordinary code. Metaprograms currently cannot be debugged effectively except with printf debugging. Generated code can be inspected, and a breakpoint can be set inside it. Taking metaprogramming too far can make the compiler crash.<sup>[\[63\]](#ref-63)</sup><sup>[\[64\]](#ref-64)</sup><sup>[\[65\]](#ref-65)</sup><sup>[\[66\]](#ref-66)</sup>

## See also

- [Compile-time execution](Specification-Compile-time-execution)
- [Compile-time procedures](Specification-Compile-time-procedures)
- [Directives and notes](Specification-Directives-and-notes)
- [#run](Specification-run)
- [#insert and body text](Specification-insert-and-body-text)
- [Static if](Specification-Static-if)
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

1. <a id="ref-1"></a>[Productive Programming with the JAI Programming Language (NWCPP - Northwest C++ Users Group, 2024), at 0:30:01](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=1801s)
2. <a id="ref-2"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:20:21](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4821s)
3. <a id="ref-3"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:36:19](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=2179s)
4. <a id="ref-4"></a>[#if JACKASS (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:46:53](https://www.youtube.com/watch?v=JTF41bSQmuE&t=2813s)
5. <a id="ref-5"></a>[#if JACKASS (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:46:38](https://www.youtube.com/watch?v=JTF41bSQmuE&t=2798s)
6. <a id="ref-6"></a>[Jai's Goal: 1 Million Lines per Second (Jonathan Blow Clips, 2026), at 0:13:49](https://www.youtube.com/watch?v=XRxg7sOHOfE&t=829s)
7. <a id="ref-7"></a>[r/Jai threads (wrapperup, 2026)](https://www.reddit.com/r/Jai/comments/1s5gmes/best_language_to_learn_prior_to_jai/ocvqsf3/)
8. <a id="ref-8"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 0:19:06](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=1146s)
9. <a id="ref-9"></a>[Creating a performance-enhancing tooling for gamers in Jai (Valigo, 2025), at 0:30:19](https://www.youtube.com/watch?v=belxEcPB27g&t=1819s)
10. <a id="ref-10"></a>[Q\&A with Programming Language Beta Users (Jonathan Blow, 2020), at 0:19:03](https://www.youtube.com/watch?v=Wp9XD5FKZ2c&t=1143s)
11. <a id="ref-11"></a>[Default\_Metaparty (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:47:22](https://www.youtube.com/watch?v=cZ_c7ynBWKs&t=10042s)
12. <a id="ref-12"></a>[Bananas: Resurrections (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:58:15](https://www.youtube.com/watch?v=rJ_8Kj_VcqE&t=10695s)
13. <a id="ref-13"></a>[Jai's Goal: 1 Million Lines per Second (Jonathan Blow Clips, 2026), at 0:18:16](https://www.youtube.com/watch?v=XRxg7sOHOfE&t=1096s)
14. <a id="ref-14"></a>[Metaprogramming stuff. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:37:25](https://www.youtube.com/watch?v=c0y6oym1U_Y&t=13045s)
15. <a id="ref-15"></a>[Automatic error handling with crazy Jai metaprogramming (Valigo, 2025), at 1:21:45](https://www.youtube.com/watch?v=9k8m5KSc_yE&t=4905s)
16. <a id="ref-16"></a>[Programming: Night-Time Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:18:55](https://www.youtube.com/watch?v=XmmAYPxT3vo&t=1135s)
17. <a id="ref-17"></a>[Programming: Night-Time Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:19:04](https://www.youtube.com/watch?v=XmmAYPxT3vo&t=1144s)
18. <a id="ref-18"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:10:31](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=15031s)
19. <a id="ref-19"></a>[Compiler: Attacc the Bacc End (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:19:15](https://www.youtube.com/watch?v=D1Ktz8WNE8Q&t=1155s)
20. <a id="ref-20"></a>[Compiler Work. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:51:46](https://www.youtube.com/watch?v=trovE-5Z_cI&t=10306s)
21. <a id="ref-21"></a>[Compiler Debugging: Message / Phase Loop (Jonathan Blow, 2017), at 0:50:34](https://www.youtube.com/watch?v=KHIeP_-Kp00&t=3034s)
22. <a id="ref-22"></a>[Value. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:55:05](https://www.youtube.com/watch?v=tP3T5cJ8Jo4&t=3305s)
23. <a id="ref-23"></a>[Programming Language Beta Q\&A, January 2023 (Jonathan Blow, 2023), at 0:32:20](https://www.youtube.com/watch?v=TtHS9sZwvL4&t=1940s)
24. <a id="ref-24"></a>[#Gamelab2018 - Jon Blow's Design decisions on creating Jai a new language for game programmers (Gamelab Conference, 2018), at 0:35:54](https://www.youtube.com/watch?v=uZgbKrDEzAs&t=2154s)
25. <a id="ref-25"></a>[Compiler Restructuration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:29:45](https://www.youtube.com/watch?v=b7L-TGEosZ8&t=1785s)
26. <a id="ref-26"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:40:29](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=9629s)
27. <a id="ref-27"></a>[New gameplay code stuff (MEGASPOILERS) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:18:16](https://www.youtube.com/watch?v=UYymcE32cZc&t=4696s)
28. <a id="ref-28"></a>[Jonathan Blow sips Golden Monkey and talks gamedev (Wookash Podcast, 2026), at 2:16:32](https://www.youtube.com/watch?v=1blhmslxkWg&t=8192s)
29. <a id="ref-29"></a>[Jonathan Blow on Who Controls an Open Source Language (Jonathan Blow Clips, 2026), at 0:15:10](https://www.youtube.com/watch?v=n4HzpVrlOwk&t=910s)
30. <a id="ref-30"></a>[Making Gains. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:19:32](https://www.youtube.com/watch?v=-jUlUKPlIEw&t=1172s)
31. <a id="ref-31"></a>[Value. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:19:23](https://www.youtube.com/watch?v=tP3T5cJ8Jo4&t=1163s)
32. <a id="ref-32"></a>[Value. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:13:18](https://www.youtube.com/watch?v=tP3T5cJ8Jo4&t=798s)
33. <a id="ref-33"></a>[r/Jai threads (SanianCreations, 2026)](https://www.reddit.com/r/Jai/comments/1xtk5vt/sell_me_on_jai/19shdn16etepx/)
34. <a id="ref-34"></a>[Epic metaprogramming - maybe wrapping it up? (Valigo, 2024), at 2:12:07](https://www.youtube.com/watch?v=cA0qzsnmiQE&t=7927s)
35. <a id="ref-35"></a>[Epic metaprogramming - maybe wrapping it up? (Valigo, 2024), at 2:12:23](https://www.youtube.com/watch?v=cA0qzsnmiQE&t=7943s)
36. <a id="ref-36"></a>[Morning Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:14:02](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=4442s)
37. <a id="ref-37"></a>[Compiler Q\&A, September 2024 (UNOFFICIAL Jonathan Blow stream archive, 2024), at 2:28:23](https://www.youtube.com/watch?v=FljsIkD3f3I&t=8903s)
38. <a id="ref-38"></a>[Jonathan Blow on Running Code at Compile Time (Jonathan Blow Clips, 2026), at 0:16:20](https://www.youtube.com/watch?v=R6rH8IGtrTI&t=980s)
39. <a id="ref-39"></a>[Game Engine Programming: Console commands, Cool metaprogramming (Jonathan Blow, 2017), at 1:42:15](https://www.youtube.com/watch?v=N2UdveBwWY4&t=6135s)
40. <a id="ref-40"></a>[Metaprogramming in Jai - implementing Odin's or\_return as Jai macro \[part 1\] (Valigo, 2024), at 2:23:30](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=8610s)
41. <a id="ref-41"></a>[Raphael Luba on jai compiler internals! (Wookash Podcast, 2025), at 0:00:19](https://www.youtube.com/watch?v=sT-RfeF3Ado&t=19s)
42. <a id="ref-42"></a>[Compiler Demo Small Features + Improvements (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:24:01](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=5041s)
43. <a id="ref-43"></a>[Programming. (3) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:26:37](https://www.youtube.com/watch?v=un9RUfItj9M&t=5197s)
44. <a id="ref-44"></a>[Full Stack Parser Combinators with WebSockets and Bootstrap 4 (UNOFFICIAL Jonathan Blow stream archive, 2019), at 5:33:27](https://www.youtube.com/watch?v=ZonHa8xvGw8&t=20007s)
45. <a id="ref-45"></a>[Programming: Slideshow software, from scratch #programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:23:12](https://www.youtube.com/watch?v=0QdFSLUqKv0&t=1392s)
46. <a id="ref-46"></a>[The power and simplicity of Jai (Valigo, 2026), at 0:09:10](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=550s)
47. <a id="ref-47"></a>[Libraries Discussion (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:56:22](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=3382s)
48. <a id="ref-48"></a>[Libraries Discussion (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:58:04](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=7084s)
49. <a id="ref-49"></a>[Livestream: Metaprogramming Use Case: Command-Line Argument Parsing, part 2 (Jonathan Blow, 2019), at 1:37:03](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=5823s)
50. <a id="ref-50"></a>[Compiler Debugging, maybe Optimization (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:09:25](https://www.youtube.com/watch?v=RkbarAgH0Ek&t=7765s)
51. <a id="ref-51"></a>[CTags vs ETags (Tsoding Daily, 2026), at 0:25:13](https://www.youtube.com/watch?v=1p3JUvYGnYw&t=1513s)
52. <a id="ref-52"></a>[Game Pro Gramming: Fixing movement problems in the gameplay code. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:56:58](https://www.youtube.com/watch?v=ddqIGKRm-tk&t=10618s)
53. <a id="ref-53"></a>[Compiler Debugging: x64 stuff, implicit cast fix (Jonathan Blow, 2017), at 2:41:48](https://www.youtube.com/watch?v=kVC4UmPv6ic&t=9708s)
54. <a id="ref-54"></a>[Compiler Q\&A, September 2024 (Jonathan Blow, 2024), at 1:09:53](https://www.youtube.com/watch?v=LPdMNsL5MgI&t=4193s)
55. <a id="ref-55"></a>[Q\&A: Constructors, Destructors (Jonathan Blow, 2017), at 0:36:51](https://www.youtube.com/watch?v=wfG2mCPzIA4&t=2211s)
56. <a id="ref-56"></a>[Jai enterprizzze xml opengl edition part 3 \[live 2025-02-11\] (Valigo, 2025), at 2:49:18](https://www.youtube.com/watch?v=kv3vV9Fc1bU&t=10158s)
57. <a id="ref-57"></a>[Compiler profilin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:54:56](https://www.youtube.com/watch?v=u5dhsdEU39k&t=6896s)
58. <a id="ref-58"></a>[Programming: Slideshow software, from scratch #programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:17:39](https://www.youtube.com/watch?v=0QdFSLUqKv0&t=1059s)
59. <a id="ref-59"></a>[Discussion: Making Programming Language Parsers, etc (Q\&A is in separate video). (Jonathan Blow, 2020), at 2:35:30](https://www.youtube.com/watch?v=MnctEW1oL-E&t=9330s)
60. <a id="ref-60"></a>[Automatic error handling with crazy Jai metaprogramming (Valigo, 2025), at 1:21:25](https://www.youtube.com/watch?v=9k8m5KSc_yE&t=4885s)
61. <a id="ref-61"></a>[Super Stream Sunday: More Compiler Debugging, Launcher Box 1 (retry) (Jonathan Blow, 2018), at 0:16:56](https://www.youtube.com/watch?v=z-BShQ92aiw&t=1016s)
62. <a id="ref-62"></a>[Game Development To Do List: Infinity War (3) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:45:54](https://www.youtube.com/watch?v=8M18CU5YA9g&t=2754s)
63. <a id="ref-63"></a>[Q\&A after Compiler Demo: Small Features + Improvements (Jonathan Blow, 2018), at 0:36:51](https://www.youtube.com/watch?v=_tLk-JNGD60&t=2211s)
64. <a id="ref-64"></a>[Metaprogramming stuff. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:36:12](https://www.youtube.com/watch?v=c0y6oym1U_Y&t=12972s)
65. <a id="ref-65"></a>[Valigo’s cursed jai macros (Wookash Podcast, 2026), at 0:23:47](https://www.youtube.com/watch?v=mBih2m_jNmE&t=1427s)
66. <a id="ref-66"></a>[Integrating more OpenGL - live Jai programming (Valigo, 2025), at 0:50:51](https://www.youtube.com/watch?v=uuQE4qBPPNw&t=3051s)

---

Source: [`docs/spec/compile-time/metaprogram.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/compile-time/metaprogram.md), published with its references linked.
