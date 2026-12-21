[Specification](Specification) › [Basic concepts](Specification#basic-concepts) › Variable declarations

Variable declarations, compound declarations, order and globals.

## Declaration forms

Each declaration ties an identifier to a value. A variable declaration lists the name first, followed by a colon, the type, an equals sign, and the initial value. Leaving out the type makes the compiler take it from the value. C-style declarations are refused, and the compiler should propose the Jai form in their place (jaic does not yet: see `negative/declarations-c-style-suggestion`).<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

A variable declaration may take the form `name: type;`. The compiler reports that a semicolon is expected after a declaration when a struct declaration has none. The example below declares an integer named `cbp` with no value.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

```jai
cbp: int;
```

A declaration may state the type and supply the initial value together. The example below defines an integer named `foo` with the value 5.<sup>[\[7\]](#ref-7)</sup>

```jai
foo : int = 5 // is an integer
```

## Type inference

The `:=` form declares a variable and initializes it, and the variable's type is inferred from the initializer. The inferred type is almost always that of the right-hand expression. The initialization is a runtime assignment, and a variable's type stays fixed after it is declared. The example below declares `length_max` with `:=`, so its type follows the right-hand expression.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

```jai
length_max := settings.squares_per_screen_x * 6;
```

Once `:=` has declared a variable, `=` gives it a new value. The example shows `old` declared from `root_size` and then assigned `sub`.<sup>[\[13\]](#ref-13)</sup>

```jai
old := root_size;
old = sub;
```

## Mutable and immutable declarations

The `:=` form declares a mutable variable, and `::` declares an immutable one. Using `::` with no type between the colons means the type is inferred.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

A declaration that puts its value after a colon, not after an equals sign, defines a compile-time constant. The variable's value is required to be known during compilation. The colon may be written beside the variable name or beside the type in the declaration. A non-imperative declaration accepts only constant values as its initial value.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## Compound declarations

A declaration with several identifiers on its left side is a compound declaration. Comma-separated forms accept any number of names rather than a fixed count. A single expression can initialize several newly declared variables in one statement, and a procedure that returns several values can be the source of that expression.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

A compound declaration begins with a comma-separated sequence of names and desugars into multiple individual declarations. Each name becomes a simple declaration of its own. The typer, not the parser, performs the desugaring when the declaration enters type checking.<sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

## Initial values

A declaration without a right-hand expression initializes its variable to the default value of its type. A local variable is initialized unless it is explicitly marked as uninitialized.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

Declaring a struct on the stack runs that struct's implicit constructor. A declaration cannot be referenced before it is initialized. A declaration that gives neither an explicit type nor an initial value is rejected during type inference.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup>

## Scope

A variable is tied to the scope where it is declared. A variable declared inside a procedure remains in effect until the procedure finishes. Writing a name followed by a colon creates a fresh variable, which may hide an existing variable with the same identifier. A variable placed in the `constants block` is visible from every other scope in the procedure.<sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup>

A variable declaration is not admitted among a block's declarations and belongs in the statement part of the block. An [`if`](Specification-Control-flow#if-statements) condition cannot hold a declaration. A [`while`](Specification-Control-flow#while-loops) condition can (see control flow).<sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup>

## Declaration order

Top-level declarations are not processed in source order, and declarations in a declarative scope need not appear in order for their names to be used. Changing where a declaration sits inside one file, by itself, causes no error. A top-level declaration may depend on a declaration located in any file of the program, and the compiler resolves that dependency.<sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup>

Using a variable before its declaration is an error that the compiler reports. Forward declarations are absent from the language. A function may call another function that a metaprogram adds later, even though that function is not yet defined.<sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup>

## Globals

The top level of a source file may hold global constants, variables, enumerations, data, struct types, and procedures. File-scoped declarations are supported. An assignment to an imported symbol held in global storage is rejected with an error. Global variables have a constant address, whereas a local variable does not have a constant address.<sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup>

Code introduced by a [`#run`](Specification-run#form) directive or a metaprogram can define new global variables. The compiler clears globals used during compilation, so a value that a global held at compile time is not kept for runtime.<sup>[\[57\]](#ref-57)</sup><sup>[\[58\]](#ref-58)</sup><sup>[\[59\]](#ref-59)</sup>

## Redeclaration

Declaring a name twice in one scope, in a procedure or at file scope, is an error: `x is already declared in this scope`. An inner scope may reuse an outer name and hide it.<sup>[\[60\]](#ref-60)</sup>

## See also

- [Lexical structure](Specification-Lexical-structure)
- [Constants](Specification-Constants)
- [Initialization](Specification-Initialization)
- [Scopes and identifiers](Specification-Scopes-and-identifiers)
- [Scope export and visibility](Specification-Scope-export-and-visibility)
- [using](Specification-using)
- [Errors and diagnostics](Specification-Errors-and-diagnostics)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Rewriting the Dependency System (Jonathan Blow, 2015), at 0:14:34](https://www.youtube.com/watch?v=4q0cgjXhhTo&t=874s)
2. <a id="ref-2"></a>[How to declare variables in Jai (absolute\_bajoding, 2026), at 0:00:05](https://www.youtube.com/watch?v=CSWNiZqsSUw&t=5s)
3. <a id="ref-3"></a>[How to declare variables in Jai (absolute\_bajoding, 2026), at 0:00:18](https://www.youtube.com/watch?v=CSWNiZqsSUw&t=18s)
4. <a id="ref-4"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:20:54](https://www.youtube.com/watch?v=hx8laU_uyB4&t=4854s)
5. <a id="ref-5"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:12:35](https://www.youtube.com/watch?v=yO6vyTKXBoE&t=4355s)
6. <a id="ref-6"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:30:16](https://www.youtube.com/watch?v=hx8laU_uyB4&t=9016s)
7. <a id="ref-7"></a>[r/Jai threads (long\_march, 2020)](https://www.reddit.com/r/Jai/comments/gbp7bv/jai_faq/)
8. <a id="ref-8"></a>[Jonathan Blow on Why C's Declaration Syntax Is a Mess (Jonathan Blow Clips, 2026), at 0:09:07](https://www.youtube.com/watch?v=RIJtKO8Bywc&t=547s)
9. <a id="ref-9"></a>[Learning Jai Programming – Episode 3 (Data Types, Variables \& Constants, 2026), at 0:48:39](https://www.youtube.com/watch?v=bSoT14x2iZE&t=2919s)
10. <a id="ref-10"></a>[Learning Jai Programming – Episode 3 (Data Types, Variables \& Constants, 2026), at 0:04:31](https://www.youtube.com/watch?v=bSoT14x2iZE&t=271s)
11. <a id="ref-11"></a>[Treemap Viewer, part 3 (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:09:02](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=7742s)
12. <a id="ref-12"></a>[Late Night Bugfixation (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:04:13](https://www.youtube.com/watch?v=bswPKc5Kv4k&t=253s)
13. <a id="ref-13"></a>[Treemap Viewer, part 3 (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:09:08](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=7748s)
14. <a id="ref-14"></a>[Deciding Upon Odin's General Declaration Syntax | Handmade Network (unkn)](https://handmade.network/)
15. <a id="ref-15"></a>[Game Programming: Animation Related Stuff (6) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:12:47](https://www.youtube.com/watch?v=tyyBOpnUgWg&t=767s)
16. <a id="ref-16"></a>[How to declare variables in Jai (absolute\_bajoding, 2026), at 0:01:03](https://www.youtube.com/watch?v=CSWNiZqsSUw&t=63s)
17. <a id="ref-17"></a>[How to declare variables in Jai (absolute\_bajoding, 2026), at 0:01:12](https://www.youtube.com/watch?v=CSWNiZqsSUw&t=72s)
18. <a id="ref-18"></a>[Game Programming: Animation Related Stuff (7) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:39:17](https://www.youtube.com/watch?v=O62-wj9gDkI&t=5957s)
19. <a id="ref-19"></a>[Game Programming: Animation Related Stuff (7) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:39:03](https://www.youtube.com/watch?v=O62-wj9gDkI&t=5943s)
20. <a id="ref-20"></a>[Maybe a few chill compiler things, I don't know. (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:27:12](https://www.youtube.com/watch?v=VdCVyB9QESI&t=1632s)
21. <a id="ref-21"></a>[Programming: Let's Compiler Fixing Problems (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:07:16](https://www.youtube.com/watch?v=RBBtsXBCAVI&t=436s)
22. <a id="ref-22"></a>[Compiler plus Ice Cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:41:38](https://www.youtube.com/watch?v=S3tdopGeVr8&t=2498s)
23. <a id="ref-23"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:42:03](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2523s)
24. <a id="ref-24"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:38:04](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2284s)
25. <a id="ref-25"></a>[The power and simplicity of Jai (Valigo, 2026), at 0:22:05](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=1325s)
26. <a id="ref-26"></a>[Compiler: Big Structural Changes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:05:43](https://www.youtube.com/watch?v=1PhTtrRfnW8&t=343s)
27. <a id="ref-27"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:48:03](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=2883s)
28. <a id="ref-28"></a>[Compiler plus Ice Cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:41:45](https://www.youtube.com/watch?v=S3tdopGeVr8&t=2505s)
29. <a id="ref-29"></a>[Late Night Compiler Tweaks (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:17:19](https://www.youtube.com/watch?v=-U76rEVymZE&t=1039s)
30. <a id="ref-30"></a>[Compiler plus Ice Cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:41:27](https://www.youtube.com/watch?v=S3tdopGeVr8&t=2487s)
31. <a id="ref-31"></a>[Refactoring portions of the code generator. (Jonathan Blow, 2019), at 0:06:43](https://www.youtube.com/watch?v=ndRrSGttlus&t=403s)
32. <a id="ref-32"></a>[Refactoring portions of the code generator. (Jonathan Blow, 2019), at 0:06:19](https://www.youtube.com/watch?v=ndRrSGttlus&t=379s)
33. <a id="ref-33"></a>[Compiler Debugging and Simplification (7) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:00:42](https://www.youtube.com/watch?v=NUzFCqJs048&t=3642s)
34. <a id="ref-34"></a>[Game Engine Programming: Drop-Down Console, part 5 (Jonathan Blow, 2017), at 3:55:26](https://www.youtube.com/watch?v=DTU8jtgUq3Y&t=14126s)
35. <a id="ref-35"></a>[Compiler Restructuration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:42:03](https://www.youtube.com/watch?v=b7L-TGEosZ8&t=6123s)
36. <a id="ref-36"></a>[Default values, explicit uninitialization (Part 1) (Jonathan Blow, 2014), at 0:08:06](https://www.youtube.com/watch?v=wWTon5J2uhs&t=486s)
37. <a id="ref-37"></a>[Jonathan Blow on Who Controls an Open Source Language (Jonathan Blow Clips, 2026), at 0:09:41](https://www.youtube.com/watch?v=n4HzpVrlOwk&t=581s)
38. <a id="ref-38"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 1:23:56](https://www.youtube.com/watch?v=BFSemTDX9Go&t=5036s)
39. <a id="ref-39"></a>[Animation Control 6 (Jonathan Blow, 2017), at 0:24:39](https://www.youtube.com/watch?v=No_YUmlzQXE&t=1479s)
40. <a id="ref-40"></a>[Documentapalooza, Day 2 (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:58:41](https://www.youtube.com/watch?v=yke7obG0lQU&t=10721s)
41. <a id="ref-41"></a>[Game Engine Programming: Animation Control (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:11:50](https://www.youtube.com/watch?v=6yW-T9Xuo_Y&t=710s)
42. <a id="ref-42"></a>[Compiler Programming: Polymorphism Cleanup #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:20:01](https://www.youtube.com/watch?v=29GUoTkn_kw&t=4801s)
43. <a id="ref-43"></a>[Making Gains. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:17:38](https://www.youtube.com/watch?v=-jUlUKPlIEw&t=15458s)
44. <a id="ref-44"></a>[Raphael Luba on jai compiler internals! (Wookash Podcast, 2025), at 1:11:11](https://www.youtube.com/watch?v=sT-RfeF3Ado&t=4271s)
45. <a id="ref-45"></a>[Compiler Programming over hotel wifi... we'll see how it goes. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:39:07](https://www.youtube.com/watch?v=IZu2p8d2Tbg&t=5947s)
46. <a id="ref-46"></a>[Compiler Pro Gramming: Pipeline Cleanup Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:24:22](https://www.youtube.com/watch?v=B_qyPi2UygA&t=12262s)
47. <a id="ref-47"></a>[Big Compiler Refactor (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:17:13](https://www.youtube.com/watch?v=xLdkdWRwUYM&t=1033s)
48. <a id="ref-48"></a>[Compiler programming: Splitting the Atom Table to remove contention. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:56:39](https://www.youtube.com/watch?v=lF1fR0CaGns&t=3399s)
49. <a id="ref-49"></a>[Livestream: Compiler Debugging (Jonathan Blow, 2017), at 0:02:08](https://www.youtube.com/watch?v=qxFXX4prrYk&t=128s)
50. <a id="ref-50"></a>[Making Value for the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:52:58](https://www.youtube.com/watch?v=BdpCscUNxo4&t=6778s)
51. <a id="ref-51"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 0:18:47](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=1127s)
52. <a id="ref-52"></a>[Raphael Luba on jai compiler internals! (Wookash Podcast, 2025), at 0:00:04](https://www.youtube.com/watch?v=sT-RfeF3Ado&t=4s)
53. <a id="ref-53"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 1:23:00](https://www.youtube.com/watch?v=BFSemTDX9Go&t=4980s)
54. <a id="ref-54"></a>[Juicing... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:43:57](https://www.youtube.com/watch?v=QIaVIYaxTbA&t=2637s)
55. <a id="ref-55"></a>[Compiler: Big Structural Changes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:45:50](https://www.youtube.com/watch?v=1PhTtrRfnW8&t=6350s)
56. <a id="ref-56"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:39:24](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27564s)
57. <a id="ref-57"></a>[Programming. (4) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:21:35](https://www.youtube.com/watch?v=jPcHigBMpi4&t=1295s)
58. <a id="ref-58"></a>[Animation Enhancements Variables, Turning Change (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:52:07](https://www.youtube.com/watch?v=ep_vyaogEHw&t=6727s)
59. <a id="ref-59"></a>[Animation Enhancements Variables, Turning Change (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:52:14](https://www.youtube.com/watch?v=ep_vyaogEHw&t=6734s)
60. <a id="ref-60"></a>[Jai enterprizzze xml opengl edition part 3 \[live 2025-02-11\] (Valigo, 2025), at 1:16:24](https://www.youtube.com/watch?v=kv3vV9Fc1bU&t=4584s)

---

Source: [`docs/spec/basics/declarations.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/basics/declarations.md), published with its references linked.
