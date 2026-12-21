[Specification](Specification) › [Polymorphism](Specification#polymorphism) › Baking arguments

`#bake_arguments`, `#bake_constants` and baked constants.

## Argument baking

Applying `#bake_arguments` to a call yields a procedure in which the specified compile-time arguments are fixed. Argument baking can produce a procedure that takes fewer arguments than the original, which is essentially currying, and it can reduce one procedure to another with some of its arguments substituted, yielding simpler procedures. The declaration below sets `x` to 33 in `proc`.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

```jai
proc2 := #bake_arguments proc(x = 33);
```

### Named arguments

Named arguments may be passed to `#bake_arguments` when it bakes a polymorphic procedure, and they may be written in any order, as in a regular procedure call. The declaration below passes `N` and `T` by name.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

```jai
bar := #bake_arguments foo(N = 4, T = float);
```

## Value baking

A named argument may be supplied to `#bake_arguments` for a parameter of the procedure being baked. Arguments to a value bake can each be omitted. A value bake yields a procedure in which a specified argument is pre-applied, so the caller no longer supplies a baked value when the procedure is called. The declaration below gives the `b` parameter of `multiplier` the value `-9`.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

```jai
muller :: #bake_arguments multiplier(b = -9);
```

## Polymorphic baking

A bake yields a procedure by giving values to type parameters. Polymorphic variables can be baked selectively, and `procedure of call` supplies whichever remain. The `bake` directive yields a procedure that is compiled and non-polymorphic, since its polymorphic type variables are fixed during compilation.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

A bake call can omit some arguments, and that complicates overload resolution. Calling a polymorphic procedure that has value bakes may polymorph that procedure twice. A lambda's baked values are recorded in its types scope. A source lambda of a polymorphic procedure may carry an `auto-value bake`.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## Compile-time behaviour

Calling a procedure with a constant argument for `y` under `#bake` makes the compiler specialize that procedure. `bake` runs at compile time, and the procedure it produces is compiled ahead of time rather than generated while the program runs. A baked procedure is separately compiled and does not call the procedure it was made from.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

A value baked into a procedure yields a newly compiled copy of that procedure at compile time, and no closure is created. A procedure produced by `bake` is not placed in the current stack frame. A bake compiles to an optimized procedure that a debugger can step through.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

## Baking structs

Argument baking applies to structs, and a struct literal is baked by default. `#bake_constants` may partly bake a struct, and the parameters left over are provided afterwards. Giving a struct its arguments, to obtain its baked-down form, is done wholly at compile time, and those arguments must be constant.<sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup>

## Errors and constraints

Arguments given to `bake` have to be constants, an expression that evaluates to a constant qualifies, and a non-constant argument is rejected with an error. Applying a bake to something that is not a procedure produces a user-facing error. A baked procedure takes arguments whose types agree with those fixed at bake time, and an argument of a non-matching type is an error.<sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

The compiler checks named value-bake arguments during type checking, and a mismatch between an argument's type and its parameter's type is reported at that argument. The compiler also detects type mismatches that involve auto-bakes. The declaration below passes a string to the `b` parameter, which has type `float`.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup>

```jai
multiplier :: (a: float, b: float) -> float { return a * b; }
muller :: #bake_arguments multiplier(b = "hello")
```

## See also

- [Polymorphic procedures](Specification-Polymorphic-procedures)
- [Polymorphic types and variables](Specification-Polymorphic-types-and-variables)
- [Polymorphic parameters](Specification-Polymorphic-parameters)
- [Polymorphic functions](Specification-Polymorphic-functions)
- [Polymorphic structs](Specification-Polymorphic-structs)
- [How polymorphic calls are matched](Specification-How-polymorphic-calls-are-matched)
- [#modify](Specification-modify)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 5:02:35](https://www.youtube.com/watch?v=9nx08aBjG5s&t=18155s)
2. <a id="ref-2"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:56:53](https://www.youtube.com/watch?v=hx8laU_uyB4&t=10613s)
3. <a id="ref-3"></a>[A Wrong Turn, part 2 (Jonathan Blow, 2018), at 1:29:18](https://www.youtube.com/watch?v=JizdzTOkgjM&t=5358s)
4. <a id="ref-4"></a>[Big structural change again on the compiler ... uh oh!!! (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:40:54](https://www.youtube.com/watch?v=yA832ZjouoA&t=6054s)
5. <a id="ref-5"></a>[Programming: Compiler stuff, on not enough sleep. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:21:26](https://www.youtube.com/watch?v=gwwHZflJ13o&t=8486s)
6. <a id="ref-6"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:57:25](https://www.youtube.com/watch?v=9nx08aBjG5s&t=17845s)
7. <a id="ref-7"></a>[Polymorphic Procedures, part 1 (Jonathan Blow, 2015), at 0:40:22](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=2422s)
8. <a id="ref-8"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:54:34](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=6874s)
9. <a id="ref-9"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:27:46](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=5266s)
10. <a id="ref-10"></a>[Polymorphic Procedures, part 2 (Jonathan Blow, 2015), at 0:48:18](https://www.youtube.com/watch?v=7Fsy2WaxLOY&t=2898s)
11. <a id="ref-11"></a>[Compiler Programming: More polymorphism cleanup work. #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:42:21](https://www.youtube.com/watch?v=9MDGVqOeVIE&t=6141s)
12. <a id="ref-12"></a>[Robustness of weird polymorphism cases (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:55:43](https://www.youtube.com/watch?v=7C2X9KH-alM&t=3343s)
13. <a id="ref-13"></a>[Compiler Demo Small Features + Improvements (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:32:27](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=5547s)
14. <a id="ref-14"></a>[Polymorphic Procedures, part 1 (Jonathan Blow, 2015), at 0:36:10](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=2170s)
15. <a id="ref-15"></a>[Compiler Bug Fixin', maybe String Surgery if we get that far. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:17:54](https://www.youtube.com/watch?v=F98DvzBbZOo&t=8274s)
16. <a id="ref-16"></a>[Polymorphism Cleanup 5 (Jonathan Blow, 2017), at 0:01:33](https://www.youtube.com/watch?v=eG1IBlUtxIo&t=93s)
17. <a id="ref-17"></a>[Compiler Programming: Polymorphism Cleanup 1 (Jonathan Blow, 2017), at 2:25:51](https://www.youtube.com/watch?v=K2rvoCQksG8&t=8751s)
18. <a id="ref-18"></a>[Compiler Programming: More polymorphism cleanup work. #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:39:24](https://www.youtube.com/watch?v=9MDGVqOeVIE&t=5964s)
19. <a id="ref-19"></a>[Programming: Compiler stuff, on not enough sleep. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:38:34](https://www.youtube.com/watch?v=gwwHZflJ13o&t=9514s)
20. <a id="ref-20"></a>[Compiler Bug Fixin', maybe String Surgery if we get that far. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:21:09](https://www.youtube.com/watch?v=F98DvzBbZOo&t=4869s)
21. <a id="ref-21"></a>[Polymorphic Procedures, part 1 (Jonathan Blow, 2015), at 0:36:15](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=2175s)
22. <a id="ref-22"></a>[Q\&A after Compiler Demo: Small Features + Improvements (Jonathan Blow, 2018), at 0:01:46](https://www.youtube.com/watch?v=_tLk-JNGD60&t=106s)
23. <a id="ref-23"></a>[Polymorphic Procedures, part 2 (Jonathan Blow, 2015), at 0:48:57](https://www.youtube.com/watch?v=7Fsy2WaxLOY&t=2937s)
24. <a id="ref-24"></a>[Compiler Bug Fixin', maybe String Surgery if we get that far. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:18:47](https://www.youtube.com/watch?v=F98DvzBbZOo&t=4727s)
25. <a id="ref-25"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:57:17](https://www.youtube.com/watch?v=hx8laU_uyB4&t=10637s)
26. <a id="ref-26"></a>[Compiler Fixins (UNOFFICIAL Jonathan Blow stream archive, 2021), at 5:01:29](https://www.youtube.com/watch?v=HiXWDFa8oM8&t=18089s)
27. <a id="ref-27"></a>[Experimenting with before and after hooks, writing specs in Jai (Kevin Finn, 2021), at 0:44:20](https://www.youtube.com/watch?v=9fTFsNB0yx4&t=2660s)
28. <a id="ref-28"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:46:36](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=2796s)
29. <a id="ref-29"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:26:23](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=1583s)
30. <a id="ref-30"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:47:46](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=2866s)
31. <a id="ref-31"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:58:37](https://www.youtube.com/watch?v=9nx08aBjG5s&t=17917s)
32. <a id="ref-32"></a>[Compiler Bug Fixin', maybe String Surgery if we get that far. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:30:42](https://www.youtube.com/watch?v=F98DvzBbZOo&t=5442s)
33. <a id="ref-33"></a>[Polymorphic Procedures, part 1 (Jonathan Blow, 2015), at 0:36:49](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=2209s)
34. <a id="ref-34"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:32:17](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=5537s)
35. <a id="ref-35"></a>[Delivering Value to the People (short stream) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:57:19](https://www.youtube.com/watch?v=-36xXarIGlg&t=3439s)

---

Source: [`docs/spec/polymorphism/baking.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/polymorphism/baking.md), published with its references linked.
