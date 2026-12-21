Procedures and types of the `Compiler` module available to a metaprogram.

[Spec](Spec) › [Compile-time execution and metaprogramming](Spec#compile-time-execution-and-metaprogramming) › The Compiler module interface

## Code retrieval

`compiler_get_code()` may be given an optional second argument, which supplies the scope that is copied into the returned `Code`.<sup>[\[1\]](#ref-1)</sup>

## Reporting

`compiler_report(message, loc, mode)` reports a problem at `loc`, which is the call site by default. The mode is a `Report`: `ERROR` (the default) fails the build, `ERROR_CONTINUABLE` fails it but lets the reporting code go on, and `WARNING` and `INFO` only print. A second form takes a file name, line and character instead of a location.<sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

## Compiler availability

The compiler can be used as a library while code runs at compile time, but it is not available to code that runs at runtime. A call to `compiler_report` made at runtime stops the program with an error, because the compiler's routines may be called only from inside the compiler.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

## See also

- [Compile-time execution](Spec-Compile-time-execution)
- [Compile-time procedures](Spec-Compile-time-procedures)
- [Directives and notes](Spec-Directives-and-notes)
- [#run](Spec-run)
- [#insert and body text](Spec-insert-and-body-text)
- [Static if](Spec-Static-if)
- [The metaprogram](Spec-The-metaprogram)
- [Compilation model and the default metaprogram](Spec-Compilation-model-and-the-default-metaprogram)
- [Plugins and test runners](Spec-Plugins-and-test-runners)
- [The compiler message loop](Spec-The-compiler-message-loop)
- [Workspaces](Spec-Workspaces)
- [Keyword index](Spec-Keyword-index)
- [Directive index](Spec-Directive-index)
- [Operator index](Spec-Operator-index)
- [Symbol index](Spec-Symbol-index)

## References

1. <a id="ref-1"></a>[Someday we will have created enough value for the people, but that day is not yet today. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:17:14](https://www.youtube.com/watch?v=cZURS_OuS4I&t=4634s)
2. <a id="ref-2"></a>[Building an RSpec-style testing DSL in Jai (Kevin Finn, 2021), at 1:08:46](https://www.youtube.com/watch?v=Os-igsUdn_g&t=4126s)
3. <a id="ref-3"></a>[Compiler work improving the recent error message stuff (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:00:46](https://www.youtube.com/watch?v=Nd8d3rdRRYA&t=7246s)
4. <a id="ref-4"></a>[I rewrote my entire project in Jai (Tsoding Daily, 2026), at 4:00:58](https://www.youtube.com/watch?v=sFW7OSHOwiA&t=14458s)
5. <a id="ref-5"></a>[OpenGL loader library for Jai from scratch part 11? \[live 2025-02-26\] (Valigo, 2025), at 2:30:48](https://www.youtube.com/watch?v=vBa6wKvzsYo&t=9048s)
6. <a id="ref-6"></a>[Metaprogram Stuff (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:28:45](https://www.youtube.com/watch?v=_MbyhVwSvjU&t=5325s)

---

Generated from [`docs/language/compiler-interface.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/compiler-interface.md).
