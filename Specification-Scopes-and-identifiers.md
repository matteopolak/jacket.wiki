[Specification](Specification) › [Basic concepts](Specification#basic-concepts) › Scopes and identifiers

Scopes, file and global scope, identifier lookup, shadowing and export.

## Scopes

A block and a scope are treated as roughly synonymous. Names declared inside an explicit scope stay confined to it and do not appear in the enclosing scope. A scope opened with curly braces inside a procedure has no name. The following example shows an unnamed scope made of nothing but a pair of braces.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

```jai
{ }
```

## Global scope

Declarations at global scope are not stack variables. Global scopes spanning several files have no fixed order, and references between them are resolved over multiple passes when needed. Sub-blocks are illegal at global scope.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

Assignments placed directly at global scope are not currently supported. The example below shows a declaration followed by such an assignment.<sup>[\[7\]](#ref-7)</sup>

```jai
a_thing: u8;
a_thing = 5;
```

## File scope

Every source file supplies exactly one file scope. A file that is imported or loaded has its own file scope, and it may place declarations into the global scope. Identifiers not explicitly exported live in file scope and are not visible to code in other files. Code that follows `Scope file` stays private to its file and is not exposed through `import` or `load`.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

A declaration in file scope is visible in other files only when `#scope export` is applied to it, and an exported declaration also receives an import declaration in the global or enclosing scope. The `#file_scope` directive limits visibility. A folder has no scope comparable to a file scope, and names in file scope cannot be shadowed.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

## Module scope

Every module owns a scope sealed off from the application's scope and from other modules, and a declaration in module scope cannot be seen from code outside that module. Code imported from a module receives its own module scope and has no view of the global scope of the importing program.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

## Identifier lookup

A name is resolved by starting in the scope where it is used. If the current scope does not contain the name, lookup moves to the parent scope in lexical order.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

A name may refer to another identifier declared later in the same scope. A failed lookup is not reported as an undeclared identifier at once, since further code can still be introduced, and a name undefined at its first use may become defined afterward.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

At parse time, identifiers cannot all be known, since metaprograms can introduce declarations and generated members come from body text directives. Another constant context may use a constant identifier. A unary `.` identifier refers to an enum value whenever context fixes the enum type.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup>

## Shadowing and redeclaration

Redeclaring a name in the same scope is an error. Before a declaration is added, the scope is searched for a matching identifier. A declaration in a nested scope shadows the outer variable instead, and a name present in both an outer scope and a nearer scope resolves to the nearer one.<sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

A shadowed name produces a compiler warning. An identifier that resolves to a non-procedure item hides same-named entries that might be imported afterwards.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

A name that a program declares at its own scope wins over the same name a module it imports exports, whether it is a constant, a variable, a type or a procedure: uses in the program find the program's own, and the import stays reachable through a namespace (`M :: #import "Math";`, then `M.PI`). Inside the module, the module's own declaration is used.

## Overloads

A scope keeps its names in a collection, and every name keeps the overloads attached to it. Adding a name that the scope already holds merges compatible declarations into one overload, and incompatible declarations are not combined. A procedure body may refer to a procedure whose overloads come later in the scope, but calling a procedure with overloads declared later is an error.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

## Imperative scopes

Statement order is significant in an imperative scope: statements are read from top to bottom and take effect in that order. Processing an imperative scope in sequence is required, because a [`#run`](Specification-run#form) placed later or an [`if`](Specification-Control-flow#if-statements) condition can depend on constants declared before it.<sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup>

In an imperative scope, a variable must be declared before the statement that uses it. A procedure or constant declared in the scope may be used before its declaration.<sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

## Declarative scopes

Statements in a declarative scope, such as a top-level scope or a struct scope, carry no order relative to each other. A procedure placed in a declarative scope need not be defined before the statements that call it.<sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

## Data scopes

A data scope holds declarations and does not execute code at runtime. Declarations in a data scope do not follow any order relative to one another. Most data scopes that appear inside procedures are introduced by enum or struct declarations.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup>

Runtime-code statements are illegal inside data scopes, since nothing defines when they would execute, and type inference rejects any imperative statement found inside one. A bare call to a procedure is not permitted as a statement within a data scope. A procedure that appears later in a data scope may still be called from earlier in it.<sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup>

A [`#run`](Specification-run#form) directive inside a data scope is queued and runs separately from other declarations. An identifier that is undeclared within a data scope receives a second lookup at a later point.<sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup>

## See also

- [Lexical structure](Specification-Lexical-structure)
- [Variable declarations](Specification-Variable-declarations)
- [Constants](Specification-Constants)
- [Initialization](Specification-Initialization)
- [Scope export and visibility](Specification-Scope-export-and-visibility)
- [using](Specification-using)
- [Errors and diagnostics](Specification-Errors-and-diagnostics)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Livestream: Compiler Refactoring, Cleanup (Jonathan Blow, 2017), at 0:45:15](https://www.youtube.com/watch?v=9QE-z0aQheU&t=2715s)
2. <a id="ref-2"></a>[Particle Simulation With OpenGL — Offline Stream #04 (Tsoding Daily, 2021), at 3:26:53](https://www.youtube.com/watch?v=t-e8PBRPL6w&t=12413s)
3. <a id="ref-3"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:17:17](https://www.youtube.com/watch?v=b7HAxbhsatI&t=8237s)
4. <a id="ref-4"></a>[Let's try to make lockfree data structures while jetlagged. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:20:38](https://www.youtube.com/watch?v=wEo0pjW9858&t=12038s)
5. <a id="ref-5"></a>[Demo: Base language, compile-time execution (Jonathan Blow, 2014), at 0:18:32](https://www.youtube.com/watch?v=UTqZNujQOlA&t=1112s)
6. <a id="ref-6"></a>[Night Time Compiler Crash Fixes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:40:39](https://www.youtube.com/watch?v=2DoZXOuuTXw&t=2439s)
7. <a id="ref-7"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:22:40](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=4960s)
8. <a id="ref-8"></a>[Finishing + Documenting Compiler Stuff in a Starbucks, Yay (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:29:56](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=5396s)
9. <a id="ref-9"></a>[Compiler Demo Small Features + Improvements (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:24:25](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=5065s)
10. <a id="ref-10"></a>[Game Gramming, Pro Edition (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:49:11](https://www.youtube.com/watch?v=6CH82aUc0DA&t=10151s)
11. <a id="ref-11"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 0:30:09](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1809s)
12. <a id="ref-12"></a>[New Rewind UI (streaming as long as it takes to get it done) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:50:18](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=17418s)
13. <a id="ref-13"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:08:25](https://www.youtube.com/watch?v=AH9eIPCy-AE&t=4105s)
14. <a id="ref-14"></a>[Watch an Odin programmer try Jai, live! (Karl Zylinski, 2025), at 2:46:20](https://www.youtube.com/watch?v=Qx2-2IZVIN4&t=9980s)
15. <a id="ref-15"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:41:38](https://www.youtube.com/watch?v=b7HAxbhsatI&t=6098s)
16. <a id="ref-16"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:28:33](https://www.youtube.com/watch?v=Z6TKjSK0Ixk&t=1713s)
17. <a id="ref-17"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 0:23:14](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1394s)
18. <a id="ref-18"></a>[Compiler EZ Claps (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:21:12](https://www.youtube.com/watch?v=TWIlpYoRlPo&t=8472s)
19. <a id="ref-19"></a>[Game Gramming, Pro Edition (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:49:13](https://www.youtube.com/watch?v=6CH82aUc0DA&t=10153s)
20. <a id="ref-20"></a>[Late Night Compiler Work (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:20:07](https://www.youtube.com/watch?v=Ho_Btj4J0rY&t=1207s)
21. <a id="ref-21"></a>[Compiler Work. (sorry for fake news, marathon is Sunday, not today). (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:54:31](https://www.youtube.com/watch?v=juXdhS_erNQ&t=10471s)
22. <a id="ref-22"></a>[Compiler refactor optimization Scope Representation (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:32:25](https://www.youtube.com/watch?v=UoqC8HdPPPk&t=1945s)
23. <a id="ref-23"></a>[Compiler Debugging (Jonathan Blow, 2018), at 0:01:47](https://www.youtube.com/watch?v=wxiAeXGRw5g&t=107s)
24. <a id="ref-24"></a>[Hammering on Font Code - 1 / 2 (Jonathan Blow, 2015), at 0:09:50](https://www.youtube.com/watch?v=f1Ljrpee6IU&t=590s)
25. <a id="ref-25"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:11:42](https://www.youtube.com/watch?v=Z6TKjSK0Ixk&t=4302s)
26. <a id="ref-26"></a>[I took today "off" to do something weird, and it has been and is still very grindy... (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:17:41](https://www.youtube.com/watch?v=bZrVZ98mZQE&t=4661s)
27. <a id="ref-27"></a>[Compiler refactor optimization Scope Representation (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:56:52](https://www.youtube.com/watch?v=UoqC8HdPPPk&t=3412s)
28. <a id="ref-28"></a>[Compiler Work. (sorry for fake news, marathon is Sunday, not today). (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:10:50](https://www.youtube.com/watch?v=juXdhS_erNQ&t=7850s)
29. <a id="ref-29"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:26:11](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=1571s)
30. <a id="ref-30"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:30:00](https://www.youtube.com/watch?v=hx8laU_uyB4&t=5400s)
31. <a id="ref-31"></a>[Compiler refactor optimization Scope Representation (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:36:23](https://www.youtube.com/watch?v=UoqC8HdPPPk&t=2183s)
32. <a id="ref-32"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:27:04](https://www.youtube.com/watch?v=Z6TKjSK0Ixk&t=1624s)
33. <a id="ref-33"></a>[Focus: A simple and fast text editor written in Jai (ohgodplsno, 2023)](https://news.ycombinator.com/item?id=37369003)
34. <a id="ref-34"></a>[Working on that compiler stuff. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:01:08](https://www.youtube.com/watch?v=iiuWpSXwKt8&t=3668s)
35. <a id="ref-35"></a>[Compiler debugging / simplification, involving namespaces, overloading and 'using'. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:12:21](https://www.youtube.com/watch?v=1dgHOQV7Urc&t=741s)
36. <a id="ref-36"></a>[Compiler Programming over hotel wifi... we'll see how it goes. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:25:42](https://www.youtube.com/watch?v=IZu2p8d2Tbg&t=1542s)
37. <a id="ref-37"></a>[Compiler Debugging 4 (Jonathan Blow, 2017), at 1:03:02](https://www.youtube.com/watch?v=sC9xK0gl668&t=3782s)
38. <a id="ref-38"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:18:35](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=4715s)
39. <a id="ref-39"></a>[Night Time Compiler Improvement Stream (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:51:18](https://www.youtube.com/watch?v=YLRZ862KJQM&t=10278s)
40. <a id="ref-40"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:11:35](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=15095s)
41. <a id="ref-41"></a>[Compiler Improvement Stream (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:17:32](https://www.youtube.com/watch?v=Ize2MhbF7r0&t=1052s)
42. <a id="ref-42"></a>[Compiler Improvement Stream (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:19:52](https://www.youtube.com/watch?v=Ize2MhbF7r0&t=4792s)
43. <a id="ref-43"></a>[Compiler Improvement Stream (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:28:09](https://www.youtube.com/watch?v=Ize2MhbF7r0&t=5289s)
44. <a id="ref-44"></a>[Compiler Improvement Stream (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:18:25](https://www.youtube.com/watch?v=Ize2MhbF7r0&t=1105s)
45. <a id="ref-45"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 1:22:37](https://www.youtube.com/watch?v=BFSemTDX9Go&t=4957s)
46. <a id="ref-46"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 1:22:51](https://www.youtube.com/watch?v=BFSemTDX9Go&t=4971s)
47. <a id="ref-47"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:34:32](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=5672s)
48. <a id="ref-48"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:21:12](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=4872s)
49. <a id="ref-49"></a>[Programming: Compiler Improvementing. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:39:31](https://www.youtube.com/watch?v=RqpNMayi86A&t=5971s)
50. <a id="ref-50"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:41:14](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=6074s)
51. <a id="ref-51"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:45:10](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=6310s)
52. <a id="ref-52"></a>[Chillaxed Compiler Working Stream (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:37:04](https://www.youtube.com/watch?v=FjsLxRyfUsw&t=2224s)
53. <a id="ref-53"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:11:25](https://www.youtube.com/watch?v=Z6TKjSK0Ixk&t=4285s)

---

Source: [`docs/spec/basics/scopes.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/basics/scopes.md), published with its references linked.
