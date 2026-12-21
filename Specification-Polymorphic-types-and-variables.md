[Specification](Specification) › [Polymorphism](Specification#polymorphism) › Polymorphic types and variables

Polymorphic type parameters, `$` variables, autopoly and size polymorphism.

## Polymorph variables

A name prefixed by `$` introduces a polymorph variable, and the `$` marker is accepted only inside a procedure's argument list. A polymorph variable is stored in a types scope that sits one scope above the procedure's arguments and before the procedure's parent scope. An inner procedure may return a polymorph variable that belongs to an outer procedure.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

## Type variables

`$T` both introduces and refers to a polymorphic parameter. A parameter whose type is written with `$` is a type variable, and the type it takes is fixed when the procedure is called. A `$t` type parameter takes its type from the argument where `$t` first appears in the parameter list, and that type is used to check the other parameters and the return type. The declaration below places `$T` on `p`, which determines the type checked for `q` and the return type.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

```jai
add :: (p: $T, q: T) -> T
```

## Type restrictions

A `$T/substruct` constraint requires the matched struct to relate to the struct that `T` represents. Type restrictions are checked while a polymorphic procedure is processed.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

## Polymorphic types

A type definition that carries the polymorphic flag counts as polymorphic. Polymorphism applies only to structs and procedures. A procedure call can instantiate a polymorphic type, and its polymorphic variables may be supplied in varying orders. Calling a procedure with concrete type arguments makes the polymorphic type it uses more specific. A pointer cannot refer to polymorphic data.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

### Matching and type checking

Matching a procedure that has polymorphic variables follows the regular type-matching rules. Array dimensions take part in the matching of polymorph variables. During type checking, a polymorphic value receives a special type that marks its type as unknown. When polymorphic variables in a signature are solved, constants may be baked into the resulting procedure.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

## Autopoly

With autopoly, a polymorphic struct is passed as if it were an ordinary struct, and the compiler supplies its polymorphic arguments. Autopoly structs are instantiated without a declaration written by the programmer. A polymorphic procedure that takes an auto-poly declaration is called in the same way as a procedure whose struct takes polymorphic parameters. A parameter whose struct has default arguments is not auto-polymorphized. A struct being polymorphed has its member types treated as available, provided its parameters and its polymorphic definition are both known.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

## Inline assembly

In inline assembly, a `?bits` suffix on a mnemonic makes its operand size count in bits.<sup>[\[25\]](#ref-25)</sup>

## Errors

Referring to a polymorph variable outside a procedure is an error. Illegal polymorph variable declarations are errors, whether they come from parsing or are added to a syntax tree directly. Storing polymorphic values in global data is an error. Matching against `$T/interface Poly` is an error when `Poly` is a polymorphic type.<sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup>

## See also

- [Polymorphic procedures](Specification-Polymorphic-procedures)
- [Polymorphic parameters](Specification-Polymorphic-parameters)
- [Polymorphic functions](Specification-Polymorphic-functions)
- [Polymorphic structs](Specification-Polymorphic-structs)
- [How polymorphic calls are matched](Specification-How-polymorphic-calls-are-matched)
- [#modify](Specification-modify)
- [Baking arguments](Specification-Baking-arguments)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Morning Compiler Improvement (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:09:07](https://www.youtube.com/watch?v=VnsVsbRxcYo&t=4147s)
2. <a id="ref-2"></a>[Game Programming: Animation Related Stuff (7) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:56:24](https://www.youtube.com/watch?v=O62-wj9gDkI&t=6984s)
3. <a id="ref-3"></a>[Compiler Programming: Prep for Polymorphism Cleanup (Jonathan Blow, 2017), at 0:57:20](https://www.youtube.com/watch?v=rvgiKDB3eUw&t=3440s)
4. <a id="ref-4"></a>[Compiler: @Cleanup Patrol (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:12:48](https://www.youtube.com/watch?v=6mK6vXDWai4&t=4368s)
5. <a id="ref-5"></a>[r/Jai threads (yanchith, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38mp3/)
6. <a id="ref-6"></a>[Polymorphic Procedures, part 1 (Jonathan Blow, 2015), at 0:03:48](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=228s)
7. <a id="ref-7"></a>[Jai w/ Judah 003: #modify (Judah, 2024), at 0:11:07](https://www.youtube.com/watch?v=jjtR4CAsz84&t=667s)
8. <a id="ref-8"></a>[Polymorphic Procedures, part 1 (Jonathan Blow, 2015), at 0:06:03](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=363s)
9. <a id="ref-9"></a>[Programming. (3) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:54:04](https://www.youtube.com/watch?v=un9RUfItj9M&t=10444s)
10. <a id="ref-10"></a>[Slow Day, Let's Get It Done Anyway (UNOFFICIAL Jonathan Blow stream archive, 2026), at 0:11:41](https://www.youtube.com/watch?v=wHHgWk3pZoE&t=701s)
11. <a id="ref-11"></a>[Compiler Pro Gramming: Code Deletion Party? (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:30:54](https://www.youtube.com/watch?v=f-EYCk689Ds&t=9054s)
12. <a id="ref-12"></a>[A Wrong Turn, part 2 (Jonathan Blow, 2018), at 0:14:34](https://www.youtube.com/watch?v=JizdzTOkgjM&t=874s)
13. <a id="ref-13"></a>[Compiler profilin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:38:00](https://www.youtube.com/watch?v=u5dhsdEU39k&t=2280s)
14. <a id="ref-14"></a>[Compiler Refactoring: Removing a bad thing about type matching. (Jonathan Blow, 2018), at 0:06:11](https://www.youtube.com/watch?v=8fl8Xo7AGG4&t=371s)
15. <a id="ref-15"></a>[Big structural change again on the compiler ... uh oh!!! (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:09:56](https://www.youtube.com/watch?v=yA832ZjouoA&t=7796s)
16. <a id="ref-16"></a>[Compiler Programming: Tired Stream, just looking at polymorphism and thinking about what to do. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:43:00](https://www.youtube.com/watch?v=FtlRerAJkrA&t=2580s)
17. <a id="ref-17"></a>[Editing Text Files (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:22:45](https://www.youtube.com/watch?v=uQOLoEoOaic&t=4965s)
18. <a id="ref-18"></a>[Compiler Programming: Prep for Polymorphism Cleanup (Jonathan Blow, 2017), at 0:17:24](https://www.youtube.com/watch?v=rvgiKDB3eUw&t=1044s)
19. <a id="ref-19"></a>[Jonathan Blow on the Design of Jai (Jonathan Blow Clips, 2024), at 0:12:52](https://www.youtube.com/watch?v=i6KVMGT5kRE&t=772s)
20. <a id="ref-20"></a>[A Wrong Turn, part 1 (Jonathan Blow, 2018), at 1:57:05](https://www.youtube.com/watch?v=gTtykZ8IHXQ&t=7025s)
21. <a id="ref-21"></a>[Big structural change again on the compiler ... uh oh!!! (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:12:08](https://www.youtube.com/watch?v=yA832ZjouoA&t=7928s)
22. <a id="ref-22"></a>[Programming: Compiler Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:15:46](https://www.youtube.com/watch?v=-fqhg2wb8QE&t=11746s)
23. <a id="ref-23"></a>[Robustness of weird polymorphism cases (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:49:43](https://www.youtube.com/watch?v=7C2X9KH-alM&t=2983s)
24. <a id="ref-24"></a>[Compiler Debugging, and experimenting with an eye tracker. (Jonathan Blow, 2018), at 0:14:17](https://www.youtube.com/watch?v=d0spnJhes2E&t=857s)
25. <a id="ref-25"></a>[Jai enterprizzze xml opengl edition part 3 \[live 2025-02-11\] (Valigo, 2025), at 1:46:39](https://www.youtube.com/watch?v=kv3vV9Fc1bU&t=6399s)
26. <a id="ref-26"></a>[Editing Text Files (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:11:12](https://www.youtube.com/watch?v=eGAFLhOEH48&t=672s)
27. <a id="ref-27"></a>[Compiler Programming: Polymorphism Cleanup #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:47:35](https://www.youtube.com/watch?v=29GUoTkn_kw&t=2855s)
28. <a id="ref-28"></a>[Compiler Fixins (UNOFFICIAL Jonathan Blow stream archive, 2021), at 5:01:29](https://www.youtube.com/watch?v=HiXWDFa8oM8&t=18089s)
29. <a id="ref-29"></a>[Delivering Value to the People (short stream) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:57:19](https://www.youtube.com/watch?v=-36xXarIGlg&t=3439s)

---

Source: [`docs/spec/polymorphism/polymorphic-types.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/polymorphism/polymorphic-types.md), published with its references linked.
