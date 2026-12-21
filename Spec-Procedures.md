Procedure declarations, types, calls, inlining and notes.

[Spec](Spec) › [Procedures](Spec#procedures) › Procedures

## Terminology

Jai code typically says procedure rather than function, except for a pure function. In the pure sense, a function has no side effects and matches the mathematical notion of one.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

## Procedure values

A procedure is a value, more precisely an r-value. Every procedure is a lambda, and an ordinary function declaration associates a name with a lambda. A procedure may be given as an argument to a function, or stored in a variable. Where a procedure is expected, any expression that yields a procedure of the matching type is accepted.<sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

## Declaration

A procedure declaration writes `::` after the name, which makes the name a constant that cannot be reassigned. The example declares `glInit` with an empty parameter list.<sup>[\[8\]](#ref-8)</sup>

```jai
glInit :: () -> ...
```

Each procedure consists of a header and a body, and either part may depend on other declarations, including the other part. A parameter that is not polymorphic must be given a type in a procedure declaration. Declaring a procedure within an enum is not permitted.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Parameters

Arguments to a procedure may be known at compile time or supplied at runtime. In a procedure prototype, an argument may omit its identifier and consist of just a type. Every procedure is given a [`context`](Spec-The-context#the-context-keyword) parameter automatically.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

## Caller location

The `#caller_location` directive yields where the caller is located in the source. It can serve as the default value of a procedure parameter, and the example gives the parameter `loc` the caller location as its default.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

```jai
loc := #caller_location
```

## Body

A procedure may return before the end of its body. A value residing on another procedure's stack may not be used, and doing so is an error.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## Calls

A procedure may be referred to before its declaration within an imperative scope. A type given to a function as an argument is treated as a value belonging to that type. A basic operation is meant to resolve its procedure at compile time. The `procedure_of_call` directive reports the target of a call expression without performing the call.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

## Procedures in structs

A procedure declared in a struct uses that struct only as a namespace; it is not a member of the struct, and the language has no member functions. Code in such a procedure can refer to the struct's member variables, but it cannot treat them as instance members for storing or changing values. A const procedure declared in a struct takes no room in instances of that struct and is absent at run time.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

## Procedure types

Arrays may hold procedures as their elements. Matching procedure types within a struct literal is not supported. Types are not inferred in every direction; for a procedure, inference comes from substituting arguments. Serializing procedures is not supported by the compiler.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

## Calling convention

The compiler accepts a procedure declared with [`#c_call`](Spec-Foreign-procedures-and-C-calls#calling-convention) whose parameters are `s32`, `WPARAM`, and `LPARAM` and whose return type is `s64`. The example shows such a declaration with three parameters.<sup>[\[31\]](#ref-31)</sup>

```jai
low_level_keyboard_proc :: (n_code: s32, wparam: WPARAM, lparam: LPARAM) -> s64 #c_call
```

## Naked procedures

A naked procedure has no compiler-generated code. The programmer therefore writes nearly all of its body as inline assembly.<sup>[\[32\]](#ref-32)</sup>

## Dead code elimination

An import inside a procedure is carried out only when the procedure survives dead code elimination. Taking a procedure's address counts as a use of it, so dead code elimination is meant to keep it.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

## Notes and metaprogramming

A metaprogram can read procedure notes at compile time. By default, a metaprogram inspects every procedure, and a flag limits this to procedures that carry notes. Once a procedure has been type checked, its syntax tree may be altered, and the procedure may then be compiled again.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

## See also

- [Procedure declarations and bodies](Spec-Procedure-declarations-and-bodies)
- [Procedure calls](Spec-Procedure-calls)
- [Procedure types and values](Spec-Procedure-types-and-values)
- [Parameters and arguments](Spec-Parameters-and-arguments)
- [Default, named and optional arguments](Spec-Default-named-and-optional-arguments)
- [Variadic arguments](Spec-Variadic-arguments)
- [Return values](Spec-Return-values)
- [Lambdas and nested procedures](Spec-Lambdas-and-nested-procedures)
- [Inlining](Spec-Inlining)
- [Procedure overloading](Spec-Procedure-overloading)
- [The program entry point](Spec-The-program-entry-point)
- [Keyword index](Spec-Keyword-index)
- [Directive index](Spec-Directive-index)
- [Operator index](Spec-Operator-index)
- [Symbol index](Spec-Symbol-index)

## References

1. <a id="ref-1"></a>[1. Jai Wednesday - Language Basics (UNOFFICIAL Abner Coimbre, 2019), at 0:03:56](https://www.youtube.com/watch?v=Q-nI_tn8b3M&t=236s)
2. <a id="ref-2"></a>[Demo: Self-browsing code, compiler message loop, workspaces. (Jonathan Blow, 2015), at 0:54:16](https://www.youtube.com/watch?v=OHZwYYW9koI&t=3256s)
3. <a id="ref-3"></a>[Livestream: Compiler Refactoring, Cleanup (Jonathan Blow, 2017), at 0:17:37](https://www.youtube.com/watch?v=9QE-z0aQheU&t=1057s)
4. <a id="ref-4"></a>[Checking Print Calls (Jonathan Blow, 2017), at 2:10:01](https://www.youtube.com/watch?v=7Plie4N2OO4&t=7801s)
5. <a id="ref-5"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:05:52](https://www.youtube.com/watch?v=7xrskLZe0OY&t=352s)
6. <a id="ref-6"></a>[Demo: Renamers, Static If (Jonathan Blow, 2017), at 0:51:16](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=3076s)
7. <a id="ref-7"></a>[Highlight: Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:52:18](https://www.youtube.com/watch?v=cOoOuIsVGsk&t=6738s)
8. <a id="ref-8"></a>[I Tried JAI, Can It Replace C++?! (Programming Language) (Cakez, 2023), at 0:09:12](https://www.youtube.com/watch?v=klE9bzWJbHc&t=552s)
9. <a id="ref-9"></a>[Happy Fun Compiler Bug Time (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:23:24](https://www.youtube.com/watch?v=dzhmIyyZ7XE&t=1404s)
10. <a id="ref-10"></a>[Compiler: @Cleanup Patrol (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:38:25](https://www.youtube.com/watch?v=6mK6vXDWai4&t=2305s)
11. <a id="ref-11"></a>[Golden Monkeyfest '22 (UNOFFICIAL Jonathan Blow stream archive, 2023), at 3:14:08](https://www.youtube.com/watch?v=dWGMzx9AF3M&t=11648s)
12. <a id="ref-12"></a>[Editing Text Files (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:51:51](https://www.youtube.com/watch?v=eGAFLhOEH48&t=3111s)
13. <a id="ref-13"></a>[Quality Craftsmanship (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:42:06](https://www.youtube.com/watch?v=Sj12afDCKFc&t=6126s)
14. <a id="ref-14"></a>[Context \& dynamic scope in Lisp, Jai, Odin, TypeScript, Haskell, and more (Context Free, 2022), at 0:10:13](https://www.youtube.com/watch?v=ELRGR5A-MHw&t=613s)
15. <a id="ref-15"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:25:06](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1506s)
16. <a id="ref-16"></a>[Harvey Dent, can we trust him? (9) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:55:06](https://www.youtube.com/watch?v=EmulLcXt9hE&t=10506s)
17. <a id="ref-17"></a>[Compiler programming: Reducing dependencies. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:32:53](https://www.youtube.com/watch?v=aOemlL7eL-I&t=1973s)
18. <a id="ref-18"></a>[Pre-Dinner Compiler Fixing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:20:12](https://www.youtube.com/watch?v=qGHodUPV7OU&t=1212s)
19. <a id="ref-19"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:13:41](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=15221s)
20. <a id="ref-20"></a>[Investigating and reporting some surprising Jai behavior (Kevin Finn, 2021), at 0:46:18](https://www.youtube.com/watch?v=-dLSTt8ae8Q&t=2778s)
21. <a id="ref-21"></a>[Libraries Discussion (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:24:18](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=5058s)
22. <a id="ref-22"></a>[Documentapalooza, Day 2 (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:00:10](https://www.youtube.com/watch?v=yke7obG0lQU&t=7210s)
23. <a id="ref-23"></a>[Learning Jai Programming (Episode 7 – Unions and Enums, 2026), at 0:22:57](https://www.youtube.com/watch?v=WCo58d1ou78&t=1377s)
24. <a id="ref-24"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:52:14](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=6734s)
25. <a id="ref-25"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:12:54](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=7974s)
26. <a id="ref-26"></a>[Demo: Implicit Polymorphism, Stronger Type\_Info, Identifier Backslashes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:42:43](https://www.youtube.com/watch?v=0eYESiqMUmw&t=2563s)
27. <a id="ref-27"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:59:32](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=7172s)
28. <a id="ref-28"></a>[Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:09:50](https://www.youtube.com/watch?v=y1iH90Q6AS0&t=11390s)
29. <a id="ref-29"></a>[Robustness of advanced polymorphism cases (recovering after the Wrong Turn) (Jonathan Blow, 2018), at 0:43:46](https://www.youtube.com/watch?v=g1vCmFx6Rpg&t=2626s)
30. <a id="ref-30"></a>[Have cake, will program Animation features, then particles (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:23:47](https://www.youtube.com/watch?v=qQQyK0IxRbs&t=8627s)
31. <a id="ref-31"></a>[Jai game tools programming, Windows edition \[took a massive W\] (Valigo, 2025), at 0:26:25](https://www.youtube.com/watch?v=GOVgPaLyHE0&t=1585s)
32. <a id="ref-32"></a>[Rewriting "sleep" from scratch - no libraries, not even libc - only syscalls and some assembly magic (Valigo, 2025), at 0:15:49](https://www.youtube.com/watch?v=IbibjkI1kIs&t=949s)
33. <a id="ref-33"></a>[Compiler Q\&A, September 2024 (Jonathan Blow, 2024), at 1:29:23](https://www.youtube.com/watch?v=LPdMNsL5MgI&t=5363s)
34. <a id="ref-34"></a>[Automatically Removing Unused Code (Tsoding Daily, 2022), at 0:42:43](https://www.youtube.com/watch?v=9eOivtfswcE&t=2563s)
35. <a id="ref-35"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:29:54](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=1794s)
36. <a id="ref-36"></a>[Game Graphics (UNOFFICIAL Jonathan Blow stream archive, 2026), at 0:09:04](https://www.youtube.com/watch?v=3h7QAPkJbag&t=544s)
37. <a id="ref-37"></a>[Is Meta Programming actually useful? (absolute\_bajoding, 2026), at 0:01:06](https://www.youtube.com/watch?v=anQjoOGCETo&t=66s)

---

Generated from [`docs/language/procedures.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/procedures.md).
