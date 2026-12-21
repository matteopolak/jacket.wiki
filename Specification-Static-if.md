[Specification](Specification) › [Compile-time execution and metaprogramming](Specification#compile-time-execution-and-metaprogramming) › Static if

Compile-time `#if`.

## Definition

A `static if` is a statement whose condition is a compile-time value, and it includes or excludes code based on that value. The `#if` directive tests its condition during compilation. Unlike C preprocessor substitution, the construct works on program structure rather than on text.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

## Conditions

A condition can compare `OS` with an operating-system enum member, such as `.WINDOWS`, and the code is included only when the comparison holds. Two members can be tested together with `||`, as in `OS == .MACOS || OS == .IOS`. A condition can also be a compile-time parameter named directly, as in `#if IS_SIN`. An `#if` can be followed by `else #if` branches that test `.WINDOWS`, then `.LINUX`, then `.MACOS`. The example below shows the opening line of a block that is selected only when `OS` equals `.WINDOWS`.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

```jai
#if OS == .WINDOWS {
```

## Scope

A `static if` block opens no scope under the language's rules, although its braces look like one. Its members are spliced into the enclosing scope and are visible there. Name resolution inside the block reaches up to module scope.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

## Struct members and overloads

A `static if` may be placed among the members of a struct, and any declarations it includes appear in the struct at the position where the `static if` is written. When it inserts an overload of an existing declaration, the overload takes that same position. Declarations in the block may carry the flag that marks them as inserted by a `static if`, and they may also be exported. The example below shows a struct field that is included only when `OS` equals `.WINDOWS`.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

```jai
#if OS == .WINDOWS {
    wgl_window: WglWindow;
}
```

## Excluded code

Code in an excluded branch must still parse, but it need not type-check. A procedure referenced only inside an excluded branch does not have to exist. Once its items have passed through the compilation stages, they are discarded when a scope is rejected. A compile-time if is expected to remove assembly blocks from paths that are not selected, and it can remove a block whose compilation would otherwise fail.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup>

## Evaluation and restrictions

For a polymorphic procedure, the condition is evaluated as the compiler generates the procedure for a type instantiation. A polymorphic struct's condition is evaluated as the compiler generates that struct. The `static if` adds no runtime overhead; its condition is evaluated when the macro containing it is inserted, so an excluded branch adds nothing at runtime. Placing a `static if` around just one line of a [`while`](Specification-Control-flow#while-loops) loop body is not allowed.<sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

## See also

- [Compile-time execution](Specification-Compile-time-execution)
- [Compile-time procedures](Specification-Compile-time-procedures)
- [Directives and notes](Specification-Directives-and-notes)
- [#run](Specification-run)
- [#insert and body text](Specification-insert-and-body-text)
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

1. <a id="ref-1"></a>[Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:38:47](https://www.youtube.com/watch?v=y1iH90Q6AS0&t=5927s)
2. <a id="ref-2"></a>[Compiler Programming (6) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:09:36](https://www.youtube.com/watch?v=X6JC3JC8dyQ&t=4176s)
3. <a id="ref-3"></a>[Finishing reading this long article ... then working on water stuff a bit. (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:50:09](https://www.youtube.com/watch?v=kh6_9Dp6UMw&t=3009s)
4. <a id="ref-4"></a>[Jai programming - hunting bugs in my gaming tooling \[live 2025-02-02\] (Valigo, 2025), at 3:18:47](https://www.youtube.com/watch?v=6NlSkpkCct0&t=11927s)
5. <a id="ref-5"></a>[Compiler Progress Report, July 2019 (Jonathan Blow, 2019), at 0:08:53](https://www.youtube.com/watch?v=4_ODvZ01CjU&t=533s)
6. <a id="ref-6"></a>[Demo: Renamers, Static If (Jonathan Blow, 2017), at 1:22:50](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=4970s)
7. <a id="ref-7"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 5:00:01](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=18001s)
8. <a id="ref-8"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 5:00:29](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=18029s)
9. <a id="ref-9"></a>[Compiler: Let's Make This Cephes Math Trig Function Situation Better (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:17:01](https://www.youtube.com/watch?v=LTDHW-yItjo&t=8221s)
10. <a id="ref-10"></a>[Bananas: Resurrections (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:21:13](https://www.youtube.com/watch?v=rJ_8Kj_VcqE&t=12073s)
11. <a id="ref-11"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 1:16:00](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=4560s)
12. <a id="ref-12"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 4:18:41](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=15521s)
13. <a id="ref-13"></a>[Jai compiler bug smashing party! 🐞🔨 (Raphael Luba, 2026), at 0:21:09](https://www.youtube.com/watch?v=jXx1k-AXAEs&t=1269s)
14. <a id="ref-14"></a>[Compiler Modules+Game: Making Profiling Happen Again (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:20:28](https://www.youtube.com/watch?v=obk844gskfM&t=8428s)
15. <a id="ref-15"></a>[Compiler Restructuration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:51:37](https://www.youtube.com/watch?v=b7L-TGEosZ8&t=6697s)
16. <a id="ref-16"></a>[Overtime Contingency Protocol (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:17:24](https://www.youtube.com/watch?v=2wBWC1FsueQ&t=4644s)
17. <a id="ref-17"></a>[Compiler refactor optimization Scope Representation (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:04:51](https://www.youtube.com/watch?v=xoeZnrlzGAg&t=3891s)
18. <a id="ref-18"></a>[Compiler refactor optimization Scope Representation (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:05:00](https://www.youtube.com/watch?v=xoeZnrlzGAg&t=3900s)
19. <a id="ref-19"></a>[Compiler refactor optimization Scope Representation (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:56:57](https://www.youtube.com/watch?v=xoeZnrlzGAg&t=7017s)
20. <a id="ref-20"></a>[Morning Bug Fix (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:10:16](https://www.youtube.com/watch?v=_YEGX9ywu9g&t=616s)
21. <a id="ref-21"></a>[Livestream: Early-morning bug fixes, 30 May 2018 (Jonathan Blow, 2018), at 0:07:49](https://www.youtube.com/watch?v=HG0pzy_PMiQ&t=469s)
22. <a id="ref-22"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 2:55:49](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=10549s)
23. <a id="ref-23"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:40:48](https://www.youtube.com/watch?v=b7HAxbhsatI&t=6048s)
24. <a id="ref-24"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:40:55](https://www.youtube.com/watch?v=b7HAxbhsatI&t=6055s)
25. <a id="ref-25"></a>[Compiler Programming (3) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:11:09](https://www.youtube.com/watch?v=alHdjXnaECw&t=669s)
26. <a id="ref-26"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 1:51:40](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=6700s)
27. <a id="ref-27"></a>[This language is created for GameDev and it shows (Rope in Jai - Ep.02) (Tsoding Daily, 2022), at 0:51:38](https://www.youtube.com/watch?v=cvx55uRMcLs&t=3098s)
28. <a id="ref-28"></a>[Demo: Renamers, Static If (Jonathan Blow, 2017), at 1:30:12](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=5412s)
29. <a id="ref-29"></a>[Demo: Renamers, Static If (Jonathan Blow, 2017), at 1:30:04](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=5404s)
30. <a id="ref-30"></a>[Compiler: Let's Make This Cephes Math Trig Function Situation Better (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:56:17](https://www.youtube.com/watch?v=LTDHW-yItjo&t=3377s)
31. <a id="ref-31"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:35:00](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=5700s)
32. <a id="ref-32"></a>[Pressing keys on computer keyboard. (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:12:48](https://www.youtube.com/watch?v=LnWkZB7_Vbk&t=11568s)

---

Source: [`docs/spec/compile-time/static-if.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/compile-time/static-if.md), published with its references linked.
