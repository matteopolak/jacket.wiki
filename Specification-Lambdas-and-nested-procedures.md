[Specification](Specification) › [Procedures](Specification#procedures) › Lambdas and nested procedures

Anonymous procedures, quick lambdas, nested and local procedures and captures.

## Anonymous procedures

A procedure is either anonymous or non-anonymous. Because anonymous procedures exist, scanning declarations alone cannot locate every procedure in a program. Lambdas, methods and functions each count as procedures.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

A lambda expression may be anonymous, and it can be handed to a procedure as an argument. A declaration can bind a name to a lambda expression, and that name binding is distinct from the anonymous declaration. A block that follows a call cannot currently be used to supply a lambda's body.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

## Nested and local procedures

One procedure can be declared within another, and such a nested procedure is visible only inside the procedure that encloses it. Outside its scope, a local procedure is not accessible unless it is exported.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

## Captures

Anonymous procedures do not capture data automatically. Closing over a variable is not possible in a lambda, and the compiler rejects the attempt with an error.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[7\]](#ref-7)</sup>

The language has no closures. Code that names a variable belonging to an enclosing stack frame produces a compile-time error, and a compile-time `run` procedure that does so is rejected in the same way. Local procedures fall under the same restriction.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

A nested procedure may refer to constant variables of an enclosing scope. It has no access to the local variables of the enclosing procedure. Inline functions capture no local variables at present.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## Lambda scopes and name lookup

A lambda owns four scopes: its body, its return declarations, its argument declarations and its types. These scopes are linked through inheritance. Values baked into a lambda are placed in its types scope.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

A name used in a lambda body is searched for first in the body scope, and the return scope is passed over. After that, lookup continues through the arguments, then the types, then the enclosing scopes. Names in the return scope are resolved inside return statements.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

The constants block of a lambda is always contained within a scope. Declaring a polymorph variable within a lambda's block is forbidden.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

Local variables of a lambda may live on the heap. A value that a lambda returns can refer to the lambda's own scope, and that scope is kept alive while such a value remains alive.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

## Quick lambdas

A quick lambda is written with the `=>` operator, with the parameters on its left and the body expression (or a block) on its right. A quick lambda is a shorthand for a polymorphic lambda, and the compiler produces its code separately for the type of the argument at every call.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup> A block body's result type is that of the first value it returns.

```jai
array_find(test_array, (element) => array_find(element.a, 1));
```

A quick lambda may contain more than one return statement. The compiler does not currently type-check the values given to return in a quick lambda. A quick lambda may appear in a constructor, where it can assign a generated serial number.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup>

## See also

- [Procedures](Specification-Procedures)
- [Procedure declarations and bodies](Specification-Procedure-declarations-and-bodies)
- [Procedure calls](Specification-Procedure-calls)
- [Procedure types and values](Specification-Procedure-types-and-values)
- [Parameters and arguments](Specification-Parameters-and-arguments)
- [Default, named and optional arguments](Specification-Default-named-and-optional-arguments)
- [Variadic arguments](Specification-Variadic-arguments)
- [Return values](Specification-Return-values)
- [Inlining](Specification-Inlining)
- [Procedure overloading](Specification-Procedure-overloading)
- [The program entry point](Specification-The-program-entry-point)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Compiler Debugging and Simplification (dec 2) (Jonathan Blow, 2017), at 0:20:12](https://www.youtube.com/watch?v=4waX_VgbIOo&t=1212s)
2. <a id="ref-2"></a>[Value. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:23:11](https://www.youtube.com/watch?v=tP3T5cJ8Jo4&t=1391s)
3. <a id="ref-3"></a>[Morning Compiler Work Syntax Tree Location In File Improvement (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:18:03](https://www.youtube.com/watch?v=Tef_6J1JFfM&t=1083s)
4. <a id="ref-4"></a>[Game Engine Programming: Compile-Time Checks in user code #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:34:56](https://www.youtube.com/watch?v=bh_GBcJIAq8&t=2096s)
5. <a id="ref-5"></a>[Checking Print Calls (Jonathan Blow, 2017), at 0:27:46](https://www.youtube.com/watch?v=7Plie4N2OO4&t=1666s)
6. <a id="ref-6"></a>[Jai Sessions: Json parser from scratch (Judah, 2025), at 0:14:12](https://www.youtube.com/watch?v=X97gZ-o9Hvc&t=852s)
7. <a id="ref-7"></a>[r/Jai threads (DustinGadal, 2023)](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ycska/)
8. <a id="ref-8"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:33:06](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=9186s)
9. <a id="ref-9"></a>[UI Situation (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:48:22](https://www.youtube.com/watch?v=UZS406DpsHE&t=2902s)
10. <a id="ref-10"></a>[Compiler Pro Gramming: Various Operator Stuff (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:43:43](https://www.youtube.com/watch?v=DnzHZHzRJq8&t=9823s)
11. <a id="ref-11"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:41:59](https://www.youtube.com/watch?v=9nx08aBjG5s&t=9719s)
12. <a id="ref-12"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 1:36:17](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=5777s)
13. <a id="ref-13"></a>[Treemap Viewer, part 3 (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:15:09](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=4509s)
14. <a id="ref-14"></a>[Compiler Programming (5) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:09:51](https://www.youtube.com/watch?v=hWzga7_44dE&t=591s)
15. <a id="ref-15"></a>[Pre-Stream Q\&A before Demo: Renamers, Static If (Jonathan Blow, 2017), at 0:03:28](https://www.youtube.com/watch?v=ZpgjnCgsGwk&t=208s)
16. <a id="ref-16"></a>[Documentapalooza, Day 2 (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:09:52](https://www.youtube.com/watch?v=yke7obG0lQU&t=11392s)
17. <a id="ref-17"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:56:42](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=7002s)
18. <a id="ref-18"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:28:37](https://www.youtube.com/watch?v=16F0PAWNVxo&t=16117s)
19. <a id="ref-19"></a>[Compiler Programming: Polymorphism Cleanup #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:31:46](https://www.youtube.com/watch?v=29GUoTkn_kw&t=9106s)
20. <a id="ref-20"></a>[Compiler Programming: Polymorphism Cleanup #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:32:45](https://www.youtube.com/watch?v=29GUoTkn_kw&t=9165s)
21. <a id="ref-21"></a>[Compiler Programming: Polymorphism Cleanup #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:32:37](https://www.youtube.com/watch?v=29GUoTkn_kw&t=9157s)
22. <a id="ref-22"></a>[Compiler Programming: Polymorphism Cleanup #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:32:34](https://www.youtube.com/watch?v=29GUoTkn_kw&t=9154s)
23. <a id="ref-23"></a>[Compiler Debugging and Simplification (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:17:49](https://www.youtube.com/watch?v=OXO5kjwteh8&t=1069s)
24. <a id="ref-24"></a>[Compiler Programming: Polymorphism Cleanup #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:09:03](https://www.youtube.com/watch?v=29GUoTkn_kw&t=4143s)
25. <a id="ref-25"></a>[Morning Compiler Work Syntax Tree Location In File Improvement (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:18:14](https://www.youtube.com/watch?v=Tef_6J1JFfM&t=1094s)
26. <a id="ref-26"></a>[Morning Compiler Work Syntax Tree Location In File Improvement (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:19:34](https://www.youtube.com/watch?v=Tef_6J1JFfM&t=1174s)
27. <a id="ref-27"></a>[Delivering the Bitter Herb to the People (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:18:08](https://www.youtube.com/watch?v=l9qU4DPiazQ&t=8288s)
28. <a id="ref-28"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:47:06](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=2826s)
29. <a id="ref-29"></a>[Crank Session: Quick Lambda robustness, maybe other stuff. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:48:17](https://www.youtube.com/watch?v=uPt6CReL-ks&t=6497s)
30. <a id="ref-30"></a>[Crank Session: Quick Lambda robustness, maybe other stuff. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:48:31](https://www.youtube.com/watch?v=uPt6CReL-ks&t=6511s)
31. <a id="ref-31"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:47:16](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=2836s)

---

Source: [`docs/spec/procedures/lambdas.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/procedures/lambdas.md), published with its references linked.
