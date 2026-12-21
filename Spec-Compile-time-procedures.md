Procedures that run at compile time and compiler-provided procedures.

[Spec](Spec) › [Compile-time execution and metaprogramming](Spec#compile-time-execution-and-metaprogramming) › Compile-time procedures

## Procedures

A procedure marked [`#compiler`](Spec-The-metaprogram#compiler-directive) stands for a routine built into the compiler. Declaring one the compiler does not provide is accepted, but running it at compile time is an error (`unsupported compiler operation`). Calling any such routine when the program runs stops the program, because the compiler is not there. Routines are not compiled on the fly during program execution.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

## Compiler functions

Some compiler functions, when run during compile-time execution, accept only types that the compiler itself produces. Passing a type that rests on a user-made pointer to type information, where that information does not describe a real type, to such a function produces a compiler error.<sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

## Metaprogramming

The result of turning a procedure body's root node into code, then reading its nodes, is a flat sequence of expressions in which procedure calls appear. Through a compile-time metaprogram, a function can be examined to see whether it refers to external entities.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

### Generated functions

Generated functions are placed at application scope, which behaves like global scope except that libraries cannot see them. The compiler does not place every generated function in the same scope as its originating construct.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

## See also

- [Compile-time execution](Spec-Compile-time-execution)
- [Directives and notes](Spec-Directives-and-notes)
- [#run](Spec-run)
- [#insert and body text](Spec-insert-and-body-text)
- [Static if](Spec-Static-if)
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

1. <a id="ref-1"></a>[Compiler Fixins (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:59:25](https://www.youtube.com/watch?v=HiXWDFa8oM8&t=3565s)
2. <a id="ref-2"></a>[Libraries Discussion (Jonathan Blow, 2018), at 1:06:20](https://www.youtube.com/watch?v=3TwEaRZ4H3w&t=3980s)
3. <a id="ref-3"></a>[Compiler Q\&A for the Beta People (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:32:46](https://www.youtube.com/watch?v=rq_jQ8FwmZE&t=1966s)
4. <a id="ref-4"></a>[Compiler Q\&A for the Beta People (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:32:54](https://www.youtube.com/watch?v=rq_jQ8FwmZE&t=1974s)
5. <a id="ref-5"></a>[Metaprogramming in Jai - implementing Odin's or\_return as Jai macro \[part 1\] (Valigo, 2024), at 3:05:41](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=11141s)
6. <a id="ref-6"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:57:15](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=7035s)
7. <a id="ref-7"></a>[Metaprogramming: SOA Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:07:49](https://www.youtube.com/watch?v=NUjsvUaB9jo&t=11269s)
8. <a id="ref-8"></a>[Metaprogramming: SOA Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:08:17](https://www.youtube.com/watch?v=NUjsvUaB9jo&t=11297s)

---

Generated from [`docs/language/compile-time-procedures.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/compile-time-procedures.md).
