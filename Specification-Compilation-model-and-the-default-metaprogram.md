[Specification](Specification) › [Compile-time execution and metaprogramming](Specification#compile-time-execution-and-metaprogramming) › Compilation model and the default metaprogram

Compilation order, units, phases and the default metaprogram.

## Compilation order

A program does not need a particular compilation order, and its declarations may appear in any sequence. Functions are compiled out of order, and each one advances through the pipeline at a rate of its own.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

## Compilation units and stages

The compiler divides its work among compilation units, each sized to balance small units against the cost of managing a large number of them. Ahead of compiling a module, the compiler performs a lookup for that module.<sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

The compiler runs lexical analysis and parsing first, then type checking and sizing, then a message pipe, bytecode generation, execution at compile time, and the machine code layer. Each unit passes through these stages in sequence without backtracking, and it ends by producing a `.o` object file.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

## The default metaprogram

When the compiler binary starts, it loads the default metaprogram, a user-space program that can be swapped for another one. At startup, the default metaprogram compiles the first workspace, and it runs underneath all compilation at all times. A program that does not supply its own metaprogram is compiled with the default metaprogram.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

The default metaprogram may be superseded during a compile. The default metaprogram performs the initial `set_working_directory()` call. It assigns the executable's name and path, and any metaprogram layered over it receives those values. If the default metaprogram sits outside the modules folder, its folder must be given on the command line.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

## Metaprogram messages

The stages send messages to a metaprogram, whether or not a metaprogram has been supplied. Messages reach the default metaprogram through a distinct message mechanism. Because compilation is pipelined where possible, a metaprogram may not have received the type-checked message for a piece of code before that code's run directive has been compiled or executed.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

## Default metaprogram options

The default metaprogram takes charge of command-line options and acts as the compiler's control program. It holds the help text for the compiler command and turns the command-line options into the build settings the compiler uses. The compiler executable recognizes a smaller set of options than the default metaprogram does, and the default metaprogram accepts the additional options. Setting the `release` option enables optimizations, and the default metaprogram is what reads that option.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## Compilation modes

Separate compilation is not what the compiler does by default. A user may set it up through a metaprogram. Compiling one file per unit can stop procedures from being made polymorphic when only their object files exist.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

When lazy compilation is switched on, code that seems to compile can later break once something uses it. A failure of this kind appears at the point of use, not at compilation.<sup>[\[24\]](#ref-24)</sup>

Pressing the build key starts a compile of all of a program's code at once, and every build recompiles everything from scratch. The standard library is recompiled on each compile too.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

## Errors and warnings

Reporting an undeclared identifier is not reliable until every file has been compiled. The reason is that a name can be introduced at global scope.<sup>[\[27\]](#ref-27)</sup>

The default metaprogram checks for a call to `format` that passes too few arguments. It can additionally issue a warning for print calls that omit a default argument.<sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup>

## See also

- [Compile-time execution](Specification-Compile-time-execution)
- [Compile-time procedures](Specification-Compile-time-procedures)
- [Directives and notes](Specification-Directives-and-notes)
- [#run](Specification-run)
- [#insert and body text](Specification-insert-and-body-text)
- [Static if](Specification-Static-if)
- [The metaprogram](Specification-The-metaprogram)
- [The Compiler module interface](Specification-The-Compiler-module-interface)
- [Plugins and test runners](Specification-Plugins-and-test-runners)
- [The compiler message loop](Specification-The-compiler-message-loop)
- [Workspaces](Specification-Workspaces)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Big Compiler Refactor (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:17:07](https://www.youtube.com/watch?v=xLdkdWRwUYM&t=1027s)
2. <a id="ref-2"></a>[Raphael Luba on jai compiler internals! (Wookash Podcast, 2025), at 1:03:54](https://www.youtube.com/watch?v=sT-RfeF3Ado&t=3834s)
3. <a id="ref-3"></a>[Discussion: Making Programming Language Parsers, etc (Q\&A is in separate video). (Jonathan Blow, 2020), at 1:45:28](https://www.youtube.com/watch?v=MnctEW1oL-E&t=6328s)
4. <a id="ref-4"></a>[Why Include Files Only Once? (Tsoding Daily, 2022), at 0:30:42](https://www.youtube.com/watch?v=LGvfGuE8maY&t=1842s)
5. <a id="ref-5"></a>[Compiler Work: Cool inline assembly feature... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:48:30](https://www.youtube.com/watch?v=_buMXq9AKfg&t=2910s)
6. <a id="ref-6"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:25:01](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=8701s)
7. <a id="ref-7"></a>[How Jai Runs Code at Compile Time (Jonathan Blow Clips, 2026), at 0:01:49](https://www.youtube.com/watch?v=pBoZaO-fEmo&t=109s)
8. <a id="ref-8"></a>[Do Things, Document, Ship Beta (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:16:01](https://www.youtube.com/watch?v=_D1YlyKDC4o&t=4561s)
9. <a id="ref-9"></a>[Do Things, Document, Ship Beta (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:12:59](https://www.youtube.com/watch?v=_D1YlyKDC4o&t=4379s)
10. <a id="ref-10"></a>[Default\_Metaparty (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:31:36](https://www.youtube.com/watch?v=cZ_c7ynBWKs&t=1896s)
11. <a id="ref-11"></a>[Default\_Metaparty (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:31:53](https://www.youtube.com/watch?v=cZ_c7ynBWKs&t=1913s)
12. <a id="ref-12"></a>[Do Things, Document, Ship Beta (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:40:42](https://www.youtube.com/watch?v=_D1YlyKDC4o&t=6042s)
13. <a id="ref-13"></a>[Default\_Metaparty (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:37:32](https://www.youtube.com/watch?v=cZ_c7ynBWKs&t=9452s)
14. <a id="ref-14"></a>[Do Things, Document, Ship Beta (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:25:02](https://www.youtube.com/watch?v=_D1YlyKDC4o&t=5102s)
15. <a id="ref-15"></a>[Las Vegas Hotel Room Compiler Programming. (Let's wreck the main loop again!!) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:11:17](https://www.youtube.com/watch?v=wh8jVdadAKM&t=677s)
16. <a id="ref-16"></a>[Compiler Work. (sorry for fake news, marathon is Sunday, not today). (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:15:44](https://www.youtube.com/watch?v=juXdhS_erNQ&t=15344s)
17. <a id="ref-17"></a>[Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:17:32](https://www.youtube.com/watch?v=y1iH90Q6AS0&t=15452s)
18. <a id="ref-18"></a>[Jonathan Blow - Jai Demo and Design Explanation (KEYNOTE) - Updated (LambdaConf, 2025), at 0:11:30](https://www.youtube.com/watch?v=IdpD5QIVOKQ&t=690s)
19. <a id="ref-19"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:10:22](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4222s)
20. <a id="ref-20"></a>[Programming Language Q\&A, December 2022 (Jonathan Blow, 2022), at 1:11:40](https://www.youtube.com/watch?v=OAIqCpqszVw&t=4300s)
21. <a id="ref-21"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:20:42](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4842s)
22. <a id="ref-22"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:00:13](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=3613s)
23. <a id="ref-23"></a>[Status Update, January 2018 (Jonathan Blow, 2018), at 0:14:13](https://www.youtube.com/watch?v=rFaBs-CUX5w&t=853s)
24. <a id="ref-24"></a>[Harvey Dent, can we trust him? (9) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:42:43](https://www.youtube.com/watch?v=EmulLcXt9hE&t=6163s)
25. <a id="ref-25"></a>[Libraries Discussion (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:40:38](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=2438s)
26. <a id="ref-26"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 2:52:44](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=10364s)
27. <a id="ref-27"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:52:36](https://www.youtube.com/watch?v=hx8laU_uyB4&t=3156s)
28. <a id="ref-28"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:13:36](https://www.youtube.com/watch?v=Hc54pB7IXak&t=4416s)
29. <a id="ref-29"></a>[Rescuing Sidney Coleman from Purgatory (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:31:05](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=12665s)

---

Source: [`docs/spec/compile-time/compilation-model.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/compile-time/compilation-model.md), published with its references linked.
