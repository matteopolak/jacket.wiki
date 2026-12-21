[Specification](Specification) › [Compile-time execution and metaprogramming](Specification#compile-time-execution-and-metaprogramming) › Plugins and test runners

Metaprogram plugins and test runners.

## Metaprogram plugins

Compiler plugins can execute arbitrary computation at compile time.<sup>[\[1\]](#ref-1)</sup>

### Setup

A metaprogram that imports `Metaprogram_Plugins` calls `init_plugins()`, even with an empty list of plugins. The call fills in the placeholder that holds the code importing and creating the requested plugins, so skipping it leaves the plugins uninitialized.<sup>[\[2\]](#ref-2)</sup>

### Usage

A plugin may store long-term state in a custom struct, and on entry to its functions the `*Metaprogram_Plugin` pointer is cast to that struct to access the state. A program can invoke several metaprogram plugins programmatically from its custom metaprogram. Inside a macro, the body of a procedure handed over as code cannot be reached.<sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Test framework

When a regular Jai program is compiled, the testing framework is appended to it as a metaprogram plugin. The metaprogram plugin gives the test runner a new workspace of its own. Tests are discovered by metaprogramming: the suite scans every workspace and selects procedures whose names begin with `test`.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

## Test runner

The test runner produces a master executable that invokes the test executables, which are compiled separately. Each thread runs one test at a time. The test runner reads a test's result from the context once that test has finished.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## See also

- [Compile-time execution](Specification-Compile-time-execution)
- [Compile-time procedures](Specification-Compile-time-procedures)
- [Directives and notes](Specification-Directives-and-notes)
- [#run](Specification-run)
- [#insert and body text](Specification-insert-and-body-text)
- [Static if](Specification-Static-if)
- [The metaprogram](Specification-The-metaprogram)
- [Compilation model and the default metaprogram](Specification-Compilation-model-and-the-default-metaprogram)
- [The Compiler module interface](Specification-The-Compiler-module-interface)
- [The compiler message loop](Specification-The-compiler-message-loop)
- [Workspaces](Specification-Workspaces)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[More kompilerkleanup. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:21:11](https://www.youtube.com/watch?v=lR1g2Q98zrU&t=4871s)
2. <a id="ref-2"></a>[Compiler + Game Programming (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:58:40](https://www.youtube.com/watch?v=KY8v1dtzImA&t=3520s)
3. <a id="ref-3"></a>[Compiler + Game Programming (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:42:22](https://www.youtube.com/watch?v=KY8v1dtzImA&t=6142s)
4. <a id="ref-4"></a>[The power and simplicity of Jai (Valigo, 2026), at 0:36:52](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=2212s)
5. <a id="ref-5"></a>[Systems programming On Linux with Jai, test runner edition (Valigo, 2025), at 2:16:18](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=8178s)
6. <a id="ref-6"></a>[Systems programming On Linux with Jai, test runner edition (Valigo, 2025), at 2:09:13](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=7753s)
7. <a id="ref-7"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 0:22:27](https://www.youtube.com/watch?v=v5QXBSBLGW0&t=1347s)
8. <a id="ref-8"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:30:54](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=1854s)
9. <a id="ref-9"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 3:16:44](https://www.youtube.com/watch?v=v5QXBSBLGW0&t=11804s)
10. <a id="ref-10"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 2:09:48](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=7788s)
11. <a id="ref-11"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 2:10:57](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=7857s)

---

Source: [`docs/spec/compile-time/plugins.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/compile-time/plugins.md), published with its references linked.
