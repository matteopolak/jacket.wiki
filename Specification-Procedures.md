[Specification](Specification) › [Procedures](Specification#procedures) › Procedures

Procedure declarations, types, calls, inlining and notes.

## Terminology

Jai uses the word procedure for what most other languages call a function. A procedure is a value, specifically an r-value, and every procedure is a lambda. A procedure declaration binds a name to a lambda. A function is a procedure with no side effects. Code generally says procedure and reserves function for pure procedures.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Declaration

A procedure is declared by writing `::` after its name, and the name then denotes a constant that cannot be changed. The header and body of a procedure may each depend on other things and on one another. Arguments in a prototype may omit the identifier and consist only of a type. Parameters that are not polymorphic need a type in a procedure declaration. Forward references to procedures are allowed within an imperative scope, and a procedure cannot be declared inside an enum.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Procedures in structs

A procedure written inside a struct uses the struct as its namespace. It is a static member, not a member function, and a struct has no member functions. A procedure declared inside a struct can refer to the struct's member variables, but it cannot use them to store values or to act on them as instance members.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

## Parameters

Each procedure accepts compile-time or runtime arguments. By default, each procedure is given a context parameter.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

A parameter can take `#caller_location` as its default value, so that an omitted argument supplies the location of the caller. The value is the place in the source where the caller's code lies. The example below shows a parameter whose default is `#caller_location`.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

```jai
loc := #caller_location
```

## Procedure values

A procedure may be passed as an argument to another procedure or assigned to a variable. An array can contain procedures. Any expression that yields a procedure of matching type is accepted where a procedure is required. An argument that is a type is handled like a value of that type.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

## Call resolution

The `procedure_of_call` directive identifies the procedure that a call expression would invoke, without calling it. The intended model is that the called procedure is determined at compile time.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

## Type inference

Procedure types are inferred by procedure substitution. Types are not inferred arbitrarily in every direction.<sup>[\[26\]](#ref-26)</sup>

## Calling convention

A procedure declared with [`#c_call`](Specification-Foreign-procedures-and-C-calls#calling-convention) is accepted by the compiler. The example below shows such a declaration, with `s32`, `WPARAM` and `LPARAM` parameters and an `s64` result.<sup>[\[27\]](#ref-27)</sup>

```jai
low_level_keyboard_proc :: (n_code: s32, wparam: WPARAM, lparam: LPARAM) -> s64 #c_call
```

## Naked procedures

The compiler generates no code for a naked procedure. The programmer supplies nearly all of the body as inline assembly.<sup>[\[28\]](#ref-28)</sup>

## Runtime presence

Neither procedures nor structs are present at runtime, so they cannot be invoked in that form. A const procedure takes no room in instances of the struct that declares it. Obtaining a procedure's address counts as a use of that procedure. Referring to a value that sits on the stack of another procedure is an error.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

## Notes and type information

Compile-time code can read the notes attached to procedures. With `#type_info_procedures_are_void`, each procedure in `Type_Info` is stored as a void pointer when its concrete procedure type is unnecessary. Procedure names and locations remain available, which reduces the amount of `Type_Info` data.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

## See also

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
- [The program entry point](Specification-The-program-entry-point)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:26:22](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=5182s)
2. <a id="ref-2"></a>[Livestream: Compiler Refactoring, Cleanup (Jonathan Blow, 2017), at 0:17:37](https://www.youtube.com/watch?v=9QE-z0aQheU&t=1057s)
3. <a id="ref-3"></a>[Checking Print Calls (Jonathan Blow, 2017), at 2:10:01](https://www.youtube.com/watch?v=7Plie4N2OO4&t=7801s)
4. <a id="ref-4"></a>[1. Jai Wednesday - Language Basics (UNOFFICIAL Abner Coimbre, 2019), at 0:03:56](https://www.youtube.com/watch?v=Q-nI_tn8b3M&t=236s)
5. <a id="ref-5"></a>[Demo: Self-browsing code, compiler message loop, workspaces. (Jonathan Blow, 2015), at 0:54:16](https://www.youtube.com/watch?v=OHZwYYW9koI&t=3256s)
6. <a id="ref-6"></a>[I Tried JAI, Can It Replace C++?! (Programming Language) (Cakez, 2023), at 0:09:12](https://www.youtube.com/watch?v=klE9bzWJbHc&t=552s)
7. <a id="ref-7"></a>[Happy Fun Compiler Bug Time (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:23:24](https://www.youtube.com/watch?v=dzhmIyyZ7XE&t=1404s)
8. <a id="ref-8"></a>[Quality Craftsmanship (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:42:06](https://www.youtube.com/watch?v=Sj12afDCKFc&t=6126s)
9. <a id="ref-9"></a>[Compiler: @Cleanup Patrol (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:38:25](https://www.youtube.com/watch?v=6mK6vXDWai4&t=2305s)
10. <a id="ref-10"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:13:41](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=15221s)
11. <a id="ref-11"></a>[Golden Monkeyfest '22 (UNOFFICIAL Jonathan Blow stream archive, 2023), at 3:14:08](https://www.youtube.com/watch?v=dWGMzx9AF3M&t=11648s)
12. <a id="ref-12"></a>[Learning Jai Programming (Episode 7 – Unions and Enums, 2026), at 0:22:57](https://www.youtube.com/watch?v=WCo58d1ou78&t=1377s)
13. <a id="ref-13"></a>[Learning ADTs in Clojure transpiled to WASM on AWS Lambda. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:46:47](https://www.youtube.com/watch?v=LiraiTbXTPE&t=6407s)
14. <a id="ref-14"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:12:54](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=7974s)
15. <a id="ref-15"></a>[Editing Text Files (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:51:51](https://www.youtube.com/watch?v=eGAFLhOEH48&t=3111s)
16. <a id="ref-16"></a>[Context \& dynamic scope in Lisp, Jai, Odin, TypeScript, Haskell, and more (Context Free, 2022), at 0:10:13](https://www.youtube.com/watch?v=ELRGR5A-MHw&t=613s)
17. <a id="ref-17"></a>[Harvey Dent, can we trust him? (9) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:55:06](https://www.youtube.com/watch?v=EmulLcXt9hE&t=10506s)
18. <a id="ref-18"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:25:06](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1506s)
19. <a id="ref-19"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:05:52](https://www.youtube.com/watch?v=7xrskLZe0OY&t=352s)
20. <a id="ref-20"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:59:32](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=7172s)
21. <a id="ref-21"></a>[Highlight: Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:52:18](https://www.youtube.com/watch?v=cOoOuIsVGsk&t=6738s)
22. <a id="ref-22"></a>[Demo: Renamers, Static If (Jonathan Blow, 2017), at 0:51:16](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=3076s)
23. <a id="ref-23"></a>[Investigating and reporting some surprising Jai behavior (Kevin Finn, 2021), at 0:46:18](https://www.youtube.com/watch?v=-dLSTt8ae8Q&t=2778s)
24. <a id="ref-24"></a>[Documentapalooza, Day 2 (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:00:10](https://www.youtube.com/watch?v=yke7obG0lQU&t=7210s)
25. <a id="ref-25"></a>[Libraries Discussion (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:24:18](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=5058s)
26. <a id="ref-26"></a>[Robustness of advanced polymorphism cases (recovering after the Wrong Turn) (Jonathan Blow, 2018), at 0:43:46](https://www.youtube.com/watch?v=g1vCmFx6Rpg&t=2626s)
27. <a id="ref-27"></a>[Jai game tools programming, Windows edition \[took a massive W\] (Valigo, 2025), at 0:26:25](https://www.youtube.com/watch?v=GOVgPaLyHE0&t=1585s)
28. <a id="ref-28"></a>[Rewriting "sleep" from scratch - no libraries, not even libc - only syscalls and some assembly magic (Valigo, 2025), at 0:15:49](https://www.youtube.com/watch?v=IbibjkI1kIs&t=949s)
29. <a id="ref-29"></a>[Programming: Compiler Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:05:00](https://www.youtube.com/watch?v=Kyx21X6zWDQ&t=7500s)
30. <a id="ref-30"></a>[Demo: Implicit Polymorphism, Stronger Type\_Info, Identifier Backslashes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:42:43](https://www.youtube.com/watch?v=0eYESiqMUmw&t=2563s)
31. <a id="ref-31"></a>[Automatically Removing Unused Code (Tsoding Daily, 2022), at 0:42:43](https://www.youtube.com/watch?v=9eOivtfswcE&t=2563s)
32. <a id="ref-32"></a>[Pre-Dinner Compiler Fixing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:20:12](https://www.youtube.com/watch?v=qGHodUPV7OU&t=1212s)
33. <a id="ref-33"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:29:54](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=1794s)
34. <a id="ref-34"></a>[Chaos, can we kill him? (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:42:23](https://www.youtube.com/watch?v=Qut2Wt1wBcY&t=6143s)

---

Source: [`docs/spec/procedures/procedures.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/procedures/procedures.md), published with its references linked.
