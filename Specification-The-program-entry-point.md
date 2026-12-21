[Specification](Specification) › [Procedures](Specification#procedures) › The program entry point

`main` and how the compiler picks the entry point.

## Designating the entry point

A program's entry point is the function named `main`, and the compiler searches for functions with that name and tags them as the entry point. The entry point must be declared in global scope, and a function definition for it is written as `main :: ()`.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

## Signature

The entry point takes no arguments and returns no values, and the compiler rejects an entry point that declares arguments. It must not be foreign, polymorphic, or compile-time-only.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

## Restrictions

A procedure named `main` cannot be an intrinsic, and the entry point cannot be marked `compiler`.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

## Generated entry point

The compiler generates an entry point that calls `main` and halts after `main` returns. An empty entry point name string selects the default entry point.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Missing entry point

Compilation fails when the source has no entry point, even if its compile-time code runs. When the compiler cannot find the entry point procedure, it reports a general error, because there is no source location to attach the error to.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

## See also

- [Procedures](Specification-Procedures)
- [Procedure declarations and bodies](Specification-Procedure-declarations-and-bodies)
- [Procedure calls](Specification-Procedure-calls)
- [Procedure types and values](Specification-Procedure-types-and-values)
- [Parameters and arguments](Specification-Parameters-and-arguments)
- [Default, named and optional arguments](Specification-Default-named-and-optional-arguments)
- [Variadic arguments](Specification-Variadic-arguments)
- [Return values](Specification-Return-values)
- [Lambdas and nested procedures](Specification-Lambdas-and-nested-procedures)
- [Inlining](Specification-Inlining)
- [Procedure overloading](Specification-Procedure-overloading)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:25:51](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=5151s)
2. <a id="ref-2"></a>[Livestream: Compiler Refactoring, Cleanup (Jonathan Blow, 2017), at 0:07:37](https://www.youtube.com/watch?v=9QE-z0aQheU&t=457s)
3. <a id="ref-3"></a>[Livestream: Compiler Refactoring, Cleanup (Jonathan Blow, 2017), at 0:24:31](https://www.youtube.com/watch?v=9QE-z0aQheU&t=1471s)
4. <a id="ref-4"></a>[Trying Jai Language for the First Time (Tsoding Daily, 2022), at 0:27:33](https://www.youtube.com/watch?v=AwbLjR46HkY&t=1653s)
5. <a id="ref-5"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:04:17](https://www.youtube.com/watch?v=7xrskLZe0OY&t=257s)
6. <a id="ref-6"></a>[Compiler Debugging: Message / Phase Loop (Jonathan Blow, 2017), at 1:07:40](https://www.youtube.com/watch?v=KHIeP_-Kp00&t=4060s)
7. <a id="ref-7"></a>[Livestream: Compiler Refactoring, Cleanup (Jonathan Blow, 2017), at 0:32:18](https://www.youtube.com/watch?v=9QE-z0aQheU&t=1938s)
8. <a id="ref-8"></a>[Compiler Programming: Intrinsics for memcpy, memset, memcmp (Jonathan Blow, 2019), at 0:36:22](https://www.youtube.com/watch?v=KCWVusIztlY&t=2182s)
9. <a id="ref-9"></a>[Livestream: Compiler Refactoring, Cleanup (Jonathan Blow, 2017), at 1:29:43](https://www.youtube.com/watch?v=9QE-z0aQheU&t=5383s)
10. <a id="ref-10"></a>[what Functions ACTUALLY compile to (Tsoding Daily, 2021), at 0:09:32](https://www.youtube.com/watch?v=kslvmVyf8f8&t=572s)
11. <a id="ref-11"></a>[Livestream: Compiler Refactoring, Cleanup (Jonathan Blow, 2017), at 2:45:16](https://www.youtube.com/watch?v=9QE-z0aQheU&t=9916s)
12. <a id="ref-12"></a>[Raylib from Jai (Tsoding Daily, 2026), at 0:13:16](https://www.youtube.com/watch?v=RtXQ5kHOpMo&t=796s)
13. <a id="ref-13"></a>[what Functions ACTUALLY compile to (Tsoding Daily, 2021), at 1:46:31](https://www.youtube.com/watch?v=kslvmVyf8f8&t=6391s)

---

Source: [`docs/spec/procedures/entry-point.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/procedures/entry-point.md), published with its references linked.
