Compile-time `#if`.

[Spec](Spec) › [Compile-time execution and metaprogramming](Spec#compile-time-execution-and-metaprogramming) › Static if

## Syntax

A static if is written with `#if` and is a statement. It is a compile-time conditional that can include or exclude code based on a value known when compiling. Its effect is structural, so it is not a textual substitution in the way the C preprocessor performs one.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

### Conditions

Two comparisons may be joined with `||`, and the condition holds when either one holds. Further branches are attached with `else #if`, and each one tests `OS` against its own enum value. A condition may also be a bare compile-time parameter, and the parameter name then forms the entire condition. A condition may test `OS` for equality with an operating-system enum value such as `.WINDOWS`, and the block that follows is included only when that comparison holds.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

```jai
#if OS == .WINDOWS {
```

## Scope

A static if has no scope of its own. Its block is delimited by braces, but those braces do not open a lexical region, and by default its declarations are moved into the enclosing scope, where they are visible. A symbol referenced inside a static if may be looked up outward as far as module scope.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

## Declarations

A declaration introduced by a static if is marked as inserted by it, and a declaration written in its block may also be marked as exported. A static if may appear between the members of a struct, and the declarations it includes are placed at the lexical position where it is written. A static if may also insert declarations into data scopes, and an overload inserted this way is placed at the same spot in the struct as the declaration it overloads. A static if inside a struct can add a field.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

```jai
#if OS == .WINDOWS {
    wgl_window: WglWindow;
}
```

## Evaluation

A static if adds no runtime cost. Its condition is evaluated when the macro that contains it is inserted, so an excluded branch contributes no runtime work. A polymorphic procedure has its static if evaluated as the compiler generates each procedure for a given type instantiation. A polymorphic struct has its static if evaluated when the compiler produces the struct. A static if whose condition depends on a Boolean compile-time parameter, such as `$IS_SIN`, is not guaranteed to have its branch eliminated by optimization when the compiler does not know the parameter's value.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

## Errors and restrictions

Code inside a static if must parse, but it need not type-check, and a procedure it references need not exist when the code is excluded. A static if cannot wrap only one line inside a [`while`](Spec-Control-flow#while-loops) loop. When the condition is false, the compiler discards everything in the block. A compile-time if can therefore remove a block that would otherwise cause a compilation error. A static if is expected to let the compiler remove assembly blocks in code paths that do not apply.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

## See also

- [Compile-time execution](Spec-Compile-time-execution)
- [Compile-time procedures](Spec-Compile-time-procedures)
- [Directives and notes](Spec-Directives-and-notes)
- [#run](Spec-run)
- [#insert and body text](Spec-insert-and-body-text)
- [The metaprogram](Spec-The-metaprogram)
- [Compilation model and the default metaprogram](Spec-Compilation-model-and-the-default-metaprogram)
- [The Compiler module interface](Spec-The-Compiler-module-interface)
- [Plugins and test runners](Spec-Plugins-and-test-runners)
- [The compiler message loop](Spec-The-compiler-message-loop)
- [Workspaces](Spec-Workspaces)
- [Keyword index](Spec-Keyword-index)
- [Directive index](Spec-Directive-index)
- [Operator index](Spec-Operator-index)
- [Symbol index](Spec-Symbol-index)

## References

1. <a id="ref-1"></a>[Compiler Programming (6) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:09:36](https://www.youtube.com/watch?v=X6JC3JC8dyQ&t=4176s)
2. <a id="ref-2"></a>[Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:38:47](https://www.youtube.com/watch?v=y1iH90Q6AS0&t=5927s)
3. <a id="ref-3"></a>[Demo: Renamers, Static If (Jonathan Blow, 2017), at 1:22:50](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=4970s)
4. <a id="ref-4"></a>[Compiler Progress Report, July 2019 (Jonathan Blow, 2019), at 0:08:53](https://www.youtube.com/watch?v=4_ODvZ01CjU&t=533s)
5. <a id="ref-5"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 5:00:29](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=18029s)
6. <a id="ref-6"></a>[Bananas: Resurrections (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:21:13](https://www.youtube.com/watch?v=rJ_8Kj_VcqE&t=12073s)
7. <a id="ref-7"></a>[Compiler: Let's Make This Cephes Math Trig Function Situation Better (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:17:01](https://www.youtube.com/watch?v=LTDHW-yItjo&t=8221s)
8. <a id="ref-8"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 1:16:00](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=4560s)
9. <a id="ref-9"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 5:00:01](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=18001s)
10. <a id="ref-10"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 4:18:41](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=15521s)
11. <a id="ref-11"></a>[Compiler Modules+Game: Making Profiling Happen Again (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:20:28](https://www.youtube.com/watch?v=obk844gskfM&t=8428s)
12. <a id="ref-12"></a>[Jai compiler bug smashing party! 🐞🔨 (Raphael Luba, 2026), at 0:21:09](https://www.youtube.com/watch?v=jXx1k-AXAEs&t=1269s)
13. <a id="ref-13"></a>[Overtime Contingency Protocol (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:17:24](https://www.youtube.com/watch?v=2wBWC1FsueQ&t=4644s)
14. <a id="ref-14"></a>[Livestream: Early-morning bug fixes, 30 May 2018 (Jonathan Blow, 2018), at 0:07:49](https://www.youtube.com/watch?v=HG0pzy_PMiQ&t=469s)
15. <a id="ref-15"></a>[Morning Bug Fix (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:10:16](https://www.youtube.com/watch?v=_YEGX9ywu9g&t=616s)
16. <a id="ref-16"></a>[Compiler refactor optimization Scope Representation (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:04:51](https://www.youtube.com/watch?v=xoeZnrlzGAg&t=3891s)
17. <a id="ref-17"></a>[Scope speedup, part 2 (Jonathan Blow, 2018), at 0:47:53](https://www.youtube.com/watch?v=Jc1X3sdv9-k&t=2873s)
18. <a id="ref-18"></a>[Compiler refactor optimization Scope Representation (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:56:57](https://www.youtube.com/watch?v=xoeZnrlzGAg&t=7017s)
19. <a id="ref-19"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 2:55:49](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=10549s)
20. <a id="ref-20"></a>[Compiler: Let's Make This Cephes Math Trig Function Situation Better (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:56:17](https://www.youtube.com/watch?v=LTDHW-yItjo&t=3377s)
21. <a id="ref-21"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:35:00](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=5700s)
22. <a id="ref-22"></a>[Demo: Renamers, Static If (Jonathan Blow, 2017), at 1:30:12](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=5412s)
23. <a id="ref-23"></a>[Demo: Renamers, Static If (Jonathan Blow, 2017), at 1:30:04](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=5404s)
24. <a id="ref-24"></a>[Compiler: Let's Make This Cephes Math Trig Function Situation Better (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:41:49](https://www.youtube.com/watch?v=LTDHW-yItjo&t=2509s)
25. <a id="ref-25"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:40:48](https://www.youtube.com/watch?v=b7HAxbhsatI&t=6048s)
26. <a id="ref-26"></a>[Pressing keys on computer keyboard. (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:12:48](https://www.youtube.com/watch?v=LnWkZB7_Vbk&t=11568s)
27. <a id="ref-27"></a>[Compiler Debugging (Jonathan Blow, 2017), at 0:07:51](https://www.youtube.com/watch?v=hQ8G6Kt2HBs&t=471s)
28. <a id="ref-28"></a>[Compiler Programming (3) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:11:09](https://www.youtube.com/watch?v=alHdjXnaECw&t=669s)
29. <a id="ref-29"></a>[This language is created for GameDev and it shows (Rope in Jai - Ep.02) (Tsoding Daily, 2022), at 0:51:38](https://www.youtube.com/watch?v=cvx55uRMcLs&t=3098s)
30. <a id="ref-30"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 1:51:40](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=6700s)

---

Generated from [`docs/language/static-if.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/static-if.md).
