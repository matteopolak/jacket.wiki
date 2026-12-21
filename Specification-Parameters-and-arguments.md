[Specification](Specification) › [Procedures](Specification#procedures) › Parameters and arguments

Parameters, default and named arguments, varargs and how arguments are passed.

## Declaring parameters

Procedures declare parameters, and each call supplies arguments for them. Argument lists accept comma-separated declarations, but a semicolon is not valid inside a parameter declaration. A parameter is declared as a name, a colon, and a type, and a pointer type is written with `*` before the type name. The example below declares a pointer parameter `vp` and a `float` parameter `dt`.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

```jai
draw_hud :: (vp: *Viewpoint, dt: float) {
```

A `$` written before a parameter's type makes that parameter polymorphic. The example below gives the parameter `count` the type `$32`.<sup>[\[6\]](#ref-6)</sup>

```jai
count: $32
```

A procedure can take an array as an argument, and an array-view parameter accepts a fixed-size array or a dynamic array, so a single procedure covers both. A procedure can be passed as an argument to another procedure. The example below passes `B` to `A`, which calls the procedure it receives with the value 5.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

```jai
A :: (proc : (int) -> int) -> int {
    return proc(5);
}

B :: (arg : int) -> int {
    return arg + 1;
}

A(B);
```

A procedure declaration contains an arguments block. Baking moves the arguments held there into a constants block. A procedure can have several out parameters, and their number can be verified via `out_params.count`.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Compile-time and type parameters

A procedure parameter whose name is prefixed with `$` is a compile-time parameter. Such an argument makes the procedure non-polymorphic, and each function the compiler produces fixes the parameter to [`false`](Specification-Types#booleans) or [`true`](Specification-Types#booleans) when the argument is Boolean. The compiler can tell whether an argument is constant. A Boolean compile-time parameter lets the compiler compile out parts of a procedure. The example below declares a `float64` parameter `x` and a compile-time `bool` parameter `IS_SIN`.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

```jai
sin_or_cos :: (x: float64, $IS_SIN: bool) -> float64
```

Types count as first-class values, so a function may receive one as an argument, and a call may supply a type as its argument. A parameter declared with the type `type` receives a type value, which must be fixed during compilation, and the body of the procedure can declare variables of that type. A value created from such a parameter needs its type fixed during compilation. When the compiler knows such a type during compilation, it can fold the parameter into a constant, and the effect on the return type goes with it.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

## Implicit context

Each procedure receives a runtime context as its implicit first parameter, and that context supplies procedures for allocation and logging. A double comma after a call's arguments sets changes to the global context that apply to that call. A call whose context substitutes a pool allocator makes its allocations through that pool.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

## Struct parameters

A struct can take parameters, and its parameter list has the same shape as a procedure's parameter list. Parameter-list syntax on a struct declares parameters for that struct and does not make the struct a procedure. Parameter values can be of any kind, and one or more parameters may have default values.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup>

Values supplied as struct parameters are settled during compilation, so they cannot change at run time and must be constant. A struct's array length may depend on a parameter, and such a parameter has to be known while compiling. A procedure argument may be a pointer to a struct whose size is not yet known for type checking. Overloads of parameterized types are unsupported, and trying one is an error.<sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup>

## Struct arguments

Arguments of a struct are evaluated during compilation in every case, so a `$` is not needed before them. For a struct, the arguments block is identical to the constants block, since its arguments are always constant. A struct argument list may not refer to `this`, because that would form a circular dependency. A default value may be an expression written in the struct's argument block, and that expression stays unbound.<sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

## Passing arguments

A struct argument travels by value unless the caller intends to change it. Internally, a by-value struct can be a pointer, yet the procedure is unable to modify it: a parameter is read-only inside the procedure, and assigning to it is an error.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

Arguments of up to eight bytes are passed by value. Arguments larger than eight bytes may be handed over by reference, and in the language's semantics those references do not behave as pointers. In C terms, a large struct parameter is comparable to a const reference. Code that modifies a by-reference large struct is expected to draw an error from the compiler.<sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup>

## Argument matching

Struct arguments can be supplied by name, and when a call uses named arguments the compiler sorts them. A call that names an argument with no matching parameter in the called procedure is rejected. No automatic conversion takes place between integer and float arguments of a polymorphic call. Compile-time results may be handed to a procedure that is invoked with `run`.<sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup>

When a parameter has an enum type, the argument written with a leading dot is inferred as a value of that enum. Struct values given as procedure arguments can be inferred too. The example below defines the enum `Foo` and passes `.A` to a procedure whose parameter has type `Foo`.<sup>[\[51\]](#ref-51)</sup>

```jai
Foo :: enum
{
A;
B;
}

bar :: (foo : Foo) {}
bar(.A);
```

## Argument errors

The compiler reports an error for a call that leaves out a required argument, including a call that gives one argument to a procedure requiring two. A fixed array given through a pointer to a parameter of variable size is reported as a compiler error, not an internal failure. Relative strings cannot be supplied straight into a procedure call, and the compiler rejects them. Inside the procedure, a fixed-size array received as a parameter is not modifiable.<sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup>

## Variable arguments

For a type-safe variable-argument procedure, the compiler places each argument into an `any` struct that the procedure can query. A 64-byte static array given to a variable-argument routine is expected to be converted into an unknown-size array, with a count passed rather than all of its bytes.<sup>[\[57\]](#ref-57)</sup><sup>[\[58\]](#ref-58)</sup>

## Module parameters

### Declaration

`#module_parameters` declares module parameters, each with a name and optionally a type and a default value. A module parameter may hold a struct, an enum value, an integer, or a type, and may be an enum with named members. A parameter may take a default with `:=`. The example below gives `DEBUG_MODE` a default of [`false`](Specification-Types#booleans) and declares `CACHE_LINE_SIZE` as a `$32` parameter with default `64`.<sup>[\[59\]](#ref-59)</sup><sup>[\[60\]](#ref-60)</sup><sup>[\[61\]](#ref-61)</sup><sup>[\[62\]](#ref-62)</sup>

```jai
#module_parameters (DEBUG_MODE := false, CACHE_LINE_SIZE : $32 = 64);
```

### Scope and evaluation

Module parameter declarations are in their own higher scope, so they never rely on the module's other variables. The module may define its parameter types, and other code can obtain those types before the rest of the module is compiled.<sup>[\[63\]](#ref-63)</sup><sup>[\[64\]](#ref-64)</sup>

Module parameters are evaluated during compilation, which lets the module shape its code from their values. The body of a module with parameters stays uncompiled until values for those parameters are given. Values of module parameters are not inferred before the common code runs.<sup>[\[65\]](#ref-65)</sup><sup>[\[66\]](#ref-66)</sup><sup>[\[67\]](#ref-67)</sup>

### Imports

Two [`#import`](Specification-Imports-loads-and-file-scopes#import-directive) directives with the same argument list are deduplicated, whereas those whose argument lists differ are kept apart. A module that has parameters can be imported.<sup>[\[68\]](#ref-68)</sup><sup>[\[69\]](#ref-69)</sup>

## Program parameters

A `#module_parameters` directive may hold a second parameter list, which is optional. The second list designates program parameters, which the main program sets once. The example below leaves the first list empty and gives defaults to two parameters in the second list.<sup>[\[70\]](#ref-70)</sup><sup>[\[71\]](#ref-71)</sup>

```jai
#module_parameters () (MEMORY_DEBUGGER := false, ENABLE_ASSERT := true);
```

A module can make use of a program parameter that the main program sets, and importing modules never have to know about or expose it. Submodules implicitly use the values of program parameters when they import other modules.<sup>[\[72\]](#ref-72)</sup><sup>[\[73\]](#ref-73)</sup>

## See also

- [Procedures](Specification-Procedures)
- [Procedure declarations and bodies](Specification-Procedure-declarations-and-bodies)
- [Procedure calls](Specification-Procedure-calls)
- [Procedure types and values](Specification-Procedure-types-and-values)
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

1. <a id="ref-1"></a>[Compiler Fixprovements (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:22:40](https://www.youtube.com/watch?v=pgGgwxjKEy8&t=1360s)
2. <a id="ref-2"></a>[Compiler Livestream Fixing Bugs and Small Tasks (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:42:30](https://www.youtube.com/watch?v=kk1PBZcR0KM&t=2550s)
3. <a id="ref-3"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:49:48](https://www.youtube.com/watch?v=yO6vyTKXBoE&t=2988s)
4. <a id="ref-4"></a>[New Rewind UI (streaming as long as it takes to get it done) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:19:22](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=1162s)
5. <a id="ref-5"></a>[Pressing keys on computer keyboard. (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:28:37](https://www.youtube.com/watch?v=-uyWEc9l-A0&t=1717s)
6. <a id="ref-6"></a>[New Rewind UI (streaming as long as it takes to get it done) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 7:10:02](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=25802s)
7. <a id="ref-7"></a>[The Joy of Programming in Jai - Part 5: Functions (Nuno Afonso, 2020), at 0:17:50](https://www.youtube.com/watch?v=fDEhNknPUmg&t=1070s)
8. <a id="ref-8"></a>[Livestream: Metaprogramming Use Case: Command-Line Argument Parsing, part 2 (Jonathan Blow, 2019), at 1:44:51](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=6291s)
9. <a id="ref-9"></a>[r/Jai threads (X4RC05, 2023)](https://www.reddit.com/r/Jai/comments/14wmozr/doeswill_jai_have_interfacetrait_types_doeswill/jrjtn90/)
10. <a id="ref-10"></a>[Compiler Debugging plus coolio eye tracker test (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:35:31](https://www.youtube.com/watch?v=uiF5bvDNeYc&t=2131s)
11. <a id="ref-11"></a>[Random: Compile-time Bindings Generator (in Jai + Go) (Judah, 2024), at 0:51:21](https://www.youtube.com/watch?v=q5k4ZGFBbxw&t=3081s)
12. <a id="ref-12"></a>[Compiler: Let's Make This Cephes Math Trig Function Situation Better (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:17:01](https://www.youtube.com/watch?v=LTDHW-yItjo&t=8221s)
13. <a id="ref-13"></a>[Game Programming: Animation Related Stuff (7) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:19:17](https://www.youtube.com/watch?v=O62-wj9gDkI&t=4757s)
14. <a id="ref-14"></a>[Compilers can compile programs. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:15:01](https://www.youtube.com/watch?v=ud6pEI8fkII&t=901s)
15. <a id="ref-15"></a>[Super Stream Sunday: More Compiler Debugging, Launcher Box 1 (retry) (Jonathan Blow, 2018), at 0:54:13](https://www.youtube.com/watch?v=z-BShQ92aiw&t=3253s)
16. <a id="ref-16"></a>[Worst thing about writing C (Valigo, 2026), at 0:18:42](https://www.youtube.com/watch?v=IlpddP5sdBA&t=1122s)
17. <a id="ref-17"></a>[Super Stream Sunday: Compiler Debugging (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:06:06](https://www.youtube.com/watch?v=r36pSmvIIfE&t=7566s)
18. <a id="ref-18"></a>[Compiler: Let's Documenting! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:43:00](https://www.youtube.com/watch?v=cmvLQWdukh0&t=9780s)
19. <a id="ref-19"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:51:44](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=3104s)
20. <a id="ref-20"></a>[New Year's Streamve Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:23:56](https://www.youtube.com/watch?v=Xe3Ze0rMwsE&t=8636s)
21. <a id="ref-21"></a>[Compiler Q\&A, September 2024 (Jonathan Blow, 2024), at 0:08:00](https://www.youtube.com/watch?v=LPdMNsL5MgI&t=480s)
22. <a id="ref-22"></a>[Livestream: Compiler Refactoring, Cleanup (Jonathan Blow, 2017), at 2:19:38](https://www.youtube.com/watch?v=9QE-z0aQheU&t=8378s)
23. <a id="ref-23"></a>[Stealing ideas from NixOS (Tsoding Daily, 2026), at 1:22:16](https://www.youtube.com/watch?v=JWIregr388Y&t=4936s)
24. <a id="ref-24"></a>[Stealing ideas from NixOS (Tsoding Daily, 2026), at 1:22:30](https://www.youtube.com/watch?v=JWIregr388Y&t=4950s)
25. <a id="ref-25"></a>[Demo: Structs with Parameters (Jonathan Blow, 2016), at 0:02:50](https://www.youtube.com/watch?v=2IBr0XZOPsk&t=170s)
26. <a id="ref-26"></a>[Discussion: Making Programming Language Parsers, etc (Q\&A is in separate video). (Jonathan Blow, 2020), at 0:29:34](https://www.youtube.com/watch?v=MnctEW1oL-E&t=1774s)
27. <a id="ref-27"></a>[Morning Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:20:16](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=15616s)
28. <a id="ref-28"></a>[Q\&A: Switch, For, Location (Jonathan Blow, 2017), at 0:16:20](https://www.youtube.com/watch?v=HXC5ufZf5wc&t=980s)
29. <a id="ref-29"></a>[Learning Jai Programming (Episode 7 – Unions and Enums, 2026), at 0:18:42](https://www.youtube.com/watch?v=WCo58d1ou78&t=1122s)
30. <a id="ref-30"></a>[Demo: Structs with Parameters (Jonathan Blow, 2016), at 0:03:26](https://www.youtube.com/watch?v=2IBr0XZOPsk&t=206s)
31. <a id="ref-31"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:38:01](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=2281s)
32. <a id="ref-32"></a>[Demo: Structs with Parameters (Jonathan Blow, 2016), at 0:03:19](https://www.youtube.com/watch?v=2IBr0XZOPsk&t=199s)
33. <a id="ref-33"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:10:08](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=4208s)
34. <a id="ref-34"></a>[Working on that compiler stuff. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:31:41](https://www.youtube.com/watch?v=pqJWAuTgd3s&t=1901s)
35. <a id="ref-35"></a>[Demo: Bounds check, here strings, overloading. (Jonathan Blow, 2015), at 1:08:05](https://www.youtube.com/watch?v=4h-0Sc2jK88&t=4085s)
36. <a id="ref-36"></a>[Learning Design Patterns for webscale Big Data in AspectJ. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:22:40](https://www.youtube.com/watch?v=p5AN1_v3FcE&t=12160s)
37. <a id="ref-37"></a>[Compiler Debugging, and experimenting with an eye tracker. (Jonathan Blow, 2018), at 0:26:32](https://www.youtube.com/watch?v=d0spnJhes2E&t=1592s)
38. <a id="ref-38"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:12:54](https://www.youtube.com/watch?v=UUO7OsIIuBg&t=4374s)
39. <a id="ref-39"></a>[Chadly Sector (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:44:37](https://www.youtube.com/watch?v=9atUijlJZ1E&t=6277s)
40. <a id="ref-40"></a>[Native desktop programming with immediate mode UI with Jai on Linux LIVE (Valigo, 2025), at 2:05:05](https://www.youtube.com/watch?v=CsJQfy5llU8&t=7505s)
41. <a id="ref-41"></a>[Native desktop programming with immediate mode UI with Jai on Linux LIVE (Valigo, 2025), at 2:06:30](https://www.youtube.com/watch?v=CsJQfy5llU8&t=7590s)
42. <a id="ref-42"></a>[Super Stream Sunday: Compiler Debugging (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:09:01](https://www.youtube.com/watch?v=dKqujbVGvFM&t=11341s)
43. <a id="ref-43"></a>[Native desktop programming with immediate mode UI with Jai on Linux LIVE (Valigo, 2025), at 2:03:12](https://www.youtube.com/watch?v=CsJQfy5llU8&t=7392s)
44. <a id="ref-44"></a>[Native desktop programming with immediate mode UI with Jai on Linux LIVE (Valigo, 2025), at 2:04:09](https://www.youtube.com/watch?v=CsJQfy5llU8&t=7449s)
45. <a id="ref-45"></a>[Native desktop programming with immediate mode UI with Jai on Linux LIVE (Valigo, 2025), at 2:04:19](https://www.youtube.com/watch?v=CsJQfy5llU8&t=7459s)
46. <a id="ref-46"></a>[Polymorphism Cleanup 5 (Jonathan Blow, 2017), at 0:15:58](https://www.youtube.com/watch?v=eG1IBlUtxIo&t=958s)
47. <a id="ref-47"></a>[Compiler Bug Fixin', maybe String Surgery if we get that far. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:33:15](https://www.youtube.com/watch?v=F98DvzBbZOo&t=5595s)
48. <a id="ref-48"></a>[Jai programming - hunting bugs in my gaming tooling \[live 2025-02-02\] (Valigo, 2025), at 2:33:39](https://www.youtube.com/watch?v=6NlSkpkCct0&t=9219s)
49. <a id="ref-49"></a>[Polymorphic Procedures, part 1 (Jonathan Blow, 2015), at 0:06:30](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=390s)
50. <a id="ref-50"></a>[Animation Enhancements Variables, Turning Change (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:53:40](https://www.youtube.com/watch?v=ep_vyaogEHw&t=6820s)
51. <a id="ref-51"></a>[r/Jai threads (iamfacts, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/msn1uew/)
52. <a id="ref-52"></a>[Harvey Dent, can we trust him? (9) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:19:54](https://www.youtube.com/watch?v=EmulLcXt9hE&t=8394s)
53. <a id="ref-53"></a>[Cutting down trees. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:30:08](https://www.youtube.com/watch?v=B8LP7c-EaJw&t=9008s)
54. <a id="ref-54"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:26:11](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=1571s)
55. <a id="ref-55"></a>[Compiler Programming: Rant, Polymorphic Intrinsics, Implementing 16 Intrinsics (part 1) (Jonathan Blow, 2019), at 0:39:29](https://www.youtube.com/watch?v=hjvtzriNlMU&t=2369s)
56. <a id="ref-56"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:02:03](https://www.youtube.com/watch?v=6caP-hXX0tU&t=123s)
57. <a id="ref-57"></a>[Replacing printf (Jonathan Blow, 2015), at 0:03:50](https://www.youtube.com/watch?v=yXhYU74yVfY&t=230s)
58. <a id="ref-58"></a>[Compiler Debugging 3 (Jonathan Blow, 2017), at 0:00:38](https://www.youtube.com/watch?v=Sbaml-WZhcg&t=38s)
59. <a id="ref-59"></a>[Libraries Discussion (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:48:45](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=6525s)
60. <a id="ref-60"></a>[Compiler / Thread Stuff (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:27:11](https://www.youtube.com/watch?v=x7bFnakoE5A&t=16031s)
61. <a id="ref-61"></a>[The line must be drawn HERE! (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:34:01](https://www.youtube.com/watch?v=30z_kF-sCP8&t=2041s)
62. <a id="ref-62"></a>[Overtime Contingency Protocol (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:16:50](https://www.youtube.com/watch?v=2wBWC1FsueQ&t=4610s)
63. <a id="ref-63"></a>[Nightpiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:25:19](https://www.youtube.com/watch?v=ZujGe5kOjdM&t=5119s)
64. <a id="ref-64"></a>[Nightpiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:24:47](https://www.youtube.com/watch?v=ZujGe5kOjdM&t=5087s)
65. <a id="ref-65"></a>[Libraries Discussion (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:48:32](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=6512s)
66. <a id="ref-66"></a>[Libraries Discussion (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:26:13](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=5173s)
67. <a id="ref-67"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:15:23](https://www.youtube.com/watch?v=L0FnsN9k0-o&t=923s)
68. <a id="ref-68"></a>[Making The Thing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:26:08](https://www.youtube.com/watch?v=1vzyU37VKFc&t=1568s)
69. <a id="ref-69"></a>[Making The Thing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:47:21](https://www.youtube.com/watch?v=1vzyU37VKFc&t=10041s)
70. <a id="ref-70"></a>[Making The Thing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:28:04](https://www.youtube.com/watch?v=1vzyU37VKFc&t=1684s)
71. <a id="ref-71"></a>[Making The Thing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:29:16](https://www.youtube.com/watch?v=1vzyU37VKFc&t=1756s)
72. <a id="ref-72"></a>[Harvey Dent, can we trust him? (8) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:47:51](https://www.youtube.com/watch?v=0dnr6IbeGZE&t=2871s)
73. <a id="ref-73"></a>[Making The Thing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:00:26](https://www.youtube.com/watch?v=1vzyU37VKFc&t=3626s)

---

Source: [`docs/spec/procedures/arguments.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/procedures/arguments.md), published with its references linked.
