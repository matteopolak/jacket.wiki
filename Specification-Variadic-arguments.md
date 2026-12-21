[Specification](Specification) › [Procedures](Specification#procedures) › Variadic arguments

Variadic parameters, spreading arrays into arguments and `..`.

## Declaration

A procedure can declare variadic arguments with `args:.. Any`, where `..` precedes the type. The example below declares a procedure with a string parameter followed by a variadic parameter named `args`.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

```jai
command_output :: (format: string, args:.. Any)
```

## Array representation

A variadic argument turns the arguments passed to it into an array, and that array is created on the stack. The array contains a length element, and the compiler determines its value at compile time. When a variadic expression has zero elements, or its element type has size zero, the compiler returns an empty array whose pointer is null.<sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

## Argument matching

When a call to a variadic procedure is type checked, the compiler sorts the arguments into their proper positions and determines which of them belong to the variadic list. Arguments passed beyond the named parameters are collected at the end into an array. An argument to a variadic call can introduce branching during argument evaluation.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

## Spreading with `..`

Spread passes an existing array into a variadic procedure using `..`. Spread is permitted only for the last parameter of a procedure declaration, whichever order the arguments take at the call site. The `..` designation also passes variadic arguments to polymorphic structs and procedures. The element type of a variadic parameter can remain marked polymorphic after it has been resolved elsewhere.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

## Restrictions

A procedure can have at most one variadic parameter, and it must be the last parameter that has no default value. A function with a variadic argument cannot return a variadic value. Parameters with default values may follow the variadic parameter; a call that omits them uses the defaults, and they can be given by name, as in `log(format, ..args, flags = .WARNING)`.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

## See also

- [Procedures](Specification-Procedures)
- [Procedure declarations and bodies](Specification-Procedure-declarations-and-bodies)
- [Procedure calls](Specification-Procedure-calls)
- [Procedure types and values](Specification-Procedure-types-and-values)
- [Parameters and arguments](Specification-Parameters-and-arguments)
- [Default, named and optional arguments](Specification-Default-named-and-optional-arguments)
- [Return values](Specification-Return-values)
- [Lambdas and nested procedures](Specification-Lambdas-and-nested-procedures)
- [Inlining](Specification-Inlining)
- [Procedure overloading](Specification-Procedure-overloading)
- [The program entry point](Specification-The-program-entry-point)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Try Editor (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:03:17](https://www.youtube.com/watch?v=ShNFl0cVY4c&t=197s)
2. <a id="ref-2"></a>[Game Engine Programming: Console commands, Cool metaprogramming (Jonathan Blow, 2017), at 0:30:10](https://www.youtube.com/watch?v=N2UdveBwWY4&t=1810s)
3. <a id="ref-3"></a>[Better Procedure Calls 1 (Jonathan Blow, 2018), at 0:11:25](https://www.youtube.com/watch?v=SBlnVlTCsB4&t=685s)
4. <a id="ref-4"></a>[Making The Thing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:22:08](https://www.youtube.com/watch?v=1vzyU37VKFc&t=4928s)
5. <a id="ref-5"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:24:27](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=5067s)
6. <a id="ref-6"></a>[Making Gains. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:08:14](https://www.youtube.com/watch?v=-jUlUKPlIEw&t=4094s)
7. <a id="ref-7"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:24:14](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=5054s)
8. <a id="ref-8"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:18:14](https://www.youtube.com/watch?v=CttIYXCUeVY&t=1094s)
9. <a id="ref-9"></a>[Making Gains. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:43:00](https://www.youtube.com/watch?v=-jUlUKPlIEw&t=2580s)
10. <a id="ref-10"></a>[Compiler Programming: More polymorphism cleanup work. #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:42:00](https://www.youtube.com/watch?v=9MDGVqOeVIE&t=2520s)
11. <a id="ref-11"></a>[Compiler Programming: More polymorphism cleanup work. #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:47:31](https://www.youtube.com/watch?v=9MDGVqOeVIE&t=2851s)
12. <a id="ref-12"></a>[Morning Bugsnax (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:03:38](https://www.youtube.com/watch?v=mVhv0M9WRqs&t=218s)
13. <a id="ref-13"></a>[Delivering Value to the People (short stream) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:09:50](https://www.youtube.com/watch?v=-36xXarIGlg&t=590s)
14. <a id="ref-14"></a>[Compilerino (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:20:30](https://www.youtube.com/watch?v=IAHkiJZmr7k&t=8430s)
15. <a id="ref-15"></a>[Making The Thing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:15:22](https://www.youtube.com/watch?v=1vzyU37VKFc&t=4522s)
16. <a id="ref-16"></a>[Delivering Value to the People (also tea) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:31:21](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=12681s)
17. <a id="ref-17"></a>[Super Stream Sunday: Launcher Box (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:23:51](https://www.youtube.com/watch?v=FduMy4UB9yA&t=8631s)

---

Source: [`docs/spec/procedures/varargs.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/procedures/varargs.md), published with its references linked.
