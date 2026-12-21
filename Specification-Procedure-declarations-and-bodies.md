[Specification](Specification) › [Procedures](Specification#procedures) › Procedure declarations and bodies

Declaring procedures: headers, bodies, signatures and notes.

## Declaration syntax

A procedure declaration begins with the procedure name, followed by `::` and a parameter list in parentheses. A return type, when present, is written after `->` following the parameter list. A braced body, when present, follows the signature. The keyword `proc` is not part of this form.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

A signature without a body is not a procedure. In a constant, `name :: (r: int) -> bool;` is an error: write `#type (r: int) -> bool` to name a procedure type, or add a directive such as [`#foreign`](Specification-Foreign-procedures-and-C-calls#declaring-foreign-procedures) for a procedure defined elsewhere.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

```jai
is_left_handed :: (r: Accumulated_Reflections) -> bool #foreign;
Predicate :: #type (r: int) -> bool;
```

A procedure with no parameters is written with an empty parameter list, `()`, followed by its braced body. The example below opens the body of such a procedure.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

```jai
draw_side_undo_panel :: () {
```

A procedure value can be declared with a single colon rather than `::`, and its signature may contain a pointer parameter. The example below declares a procedure value with one pointer parameter named `self`.<sup>[\[11\]](#ref-11)</sup>

```jai
update_proc : (self : *Invader);
```

## Parameters and return values

A procedure may declare named return values, written as a parenthesized list of names and types after `->`. A single named return value can be written in the same parentheses. The example below declares one named return value, `pressed_flash_factor`, of type `float`.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

```jai
update_action_durations :: (state: *Button_State, theme: *Button_Theme, begin: bool, dt: float) -> (pressed_flash_factor: float)
```

A parameter may be given a default value, written after its type following `=`. A parameter list may end with a trailing comma after its last item, and the parser accepts it. The example below gives the parameter `handle` a default value of [`null`](Specification-Pointers#null).<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

```jai
ui_get_button_state :: (key: Key_Code, handle: *void = null) -> Key_Current_State
```

## Constant procedures

A procedure declared as a constant with the `::` shorthand has its type inferred from its value, so the type is not written. The shorthand is equivalent to the explicit long form. A constant procedure declaration is substituted early in compilation, so a call that names it is rewritten to name the procedure it refers to.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

## Names and notes

All procedures are lambdas, and a declaration that binds a name to a lambda makes that procedure named. A procedure is anonymous when no name is bound to it, and non-anonymous when one is.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

A procedure declaration note can sit only on a declaration, and other statements and expressions cannot carry one. Notes on the declaration apply to the procedure, although they are technically stored on the declaration.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

## Procedure headers

The compiler processes each procedure in two parts, its header and its body. Headers pass through the pipeline before bodies, so a header can be made available before its body, which may arrive later. Once a header is ready, enough type information exists for other code to check calls to that procedure. Waiting for every body before compiling can prevent mutually recursive procedures from compiling.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup>

## Procedure bodies

A procedure owns its whole body, and the declarations inside the body are resolved in order after the header is available. An earlier call can be resolved while a later declaration in the body has not yet had its type inferred. Within a procedure scope, a call may refer to a later declaration when that declaration is constant.<sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

A procedure body is type checked only when it is live. The compiler reaches a header when it is needed, for example for overload resolution, but it does not always compile the body, which waits until the procedure is called.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

Statements inside a procedure body are not treated as separate compilation units, and individual declarations inside a body are not queued separately.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup>

A procedure body can dereference pointers automatically. Resubmitting a body can change the types of expressions inside it, but the procedure's signature remains the same.<sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup>

## Header restrictions

A procedure declared inside a struct may name the struct with `#this` in its header. A header that makes the struct's own type depend on that procedure's type would be circular, so keep such dependencies in the body. A header must not produce a struct instantiation that depends on the struct's size, and that size dependency should be produced by the body. The compiler determines whether a procedure is polymorphic while parsing, but a procedure with struct arguments can be unrecognized as polymorphic at that stage.<sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup>

## See also

- [Procedures](Specification-Procedures)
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

1. <a id="ref-1"></a>[PONG from scratch in JAI #1 (AndreHerman, 2026), at 0:03:54](https://www.youtube.com/watch?v=LZ0GZU7mcwc&t=234s)
2. <a id="ref-2"></a>[I Tried JAI, Can It Replace C++?! (Programming Language) (Cakez, 2023), at 0:09:08](https://www.youtube.com/watch?v=klE9bzWJbHc&t=548s)
3. <a id="ref-3"></a>[VRholio (UNOFFICIAL Jonathan Blow stream archive, 2024), at 0:27:41](https://www.youtube.com/watch?v=bfXC4md50bM&t=1661s)
4. <a id="ref-4"></a>[Buying Melania Coin (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:15:31](https://www.youtube.com/watch?v=k8tTHY_LOys&t=4531s)
5. <a id="ref-5"></a>[r/Jai threads (Altruistic-Fan5020, 2026)](https://www.reddit.com/r/Jai/comments/1wwk1y3/im_building_a_gui_framework_in_jai_and_writing/pdojmrr/)
6. <a id="ref-6"></a>[Watch an Odin programmer try Jai, live! (Karl Zylinski, 2025), at 0:04:24](https://www.youtube.com/watch?v=Qx2-2IZVIN4&t=264s)
7. <a id="ref-7"></a>[Mirror Beam Stream (and maybe pizza) (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:59:29](https://www.youtube.com/watch?v=aHyxcGo-Ipw&t=7169s)
8. <a id="ref-8"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:31:54](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=9114s)
9. <a id="ref-9"></a>[New Rewind UI (streaming as long as it takes to get it done) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:18:13](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=1093s)
10. <a id="ref-10"></a>[New Rewind UI (streaming as long as it takes to get it done) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:30:26](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=9026s)
11. <a id="ref-11"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:50:04](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=3004s)
12. <a id="ref-12"></a>[Kick out the JAMs (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:15:32](https://www.youtube.com/watch?v=jatkiFy_HMQ&t=932s)
13. <a id="ref-13"></a>[Chaos, can we kill him? (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:42:45](https://www.youtube.com/watch?v=Qut2Wt1wBcY&t=6165s)
14. <a id="ref-14"></a>[Try Editor (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:05:09](https://www.youtube.com/watch?v=ShNFl0cVY4c&t=309s)
15. <a id="ref-15"></a>[Compiler (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:11:51](https://www.youtube.com/watch?v=ncA0PlEqbW4&t=4311s)
16. <a id="ref-16"></a>[Harvey Dent, can we trust him? (9) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:06:13](https://www.youtube.com/watch?v=EmulLcXt9hE&t=7573s)
17. <a id="ref-17"></a>[The Joy of Programming in Jai - Part 5: Functions (Nuno Afonso, 2020), at 0:07:05](https://www.youtube.com/watch?v=fDEhNknPUmg&t=425s)
18. <a id="ref-18"></a>[The Joy of Programming in Jai - Part 5: Functions (Nuno Afonso, 2020), at 0:06:33](https://www.youtube.com/watch?v=fDEhNknPUmg&t=393s)
19. <a id="ref-19"></a>[Compiler Programming: Prep for Polymorphism Cleanup (Jonathan Blow, 2017), at 1:03:13](https://www.youtube.com/watch?v=rvgiKDB3eUw&t=3793s)
20. <a id="ref-20"></a>[Game Engine Programming: Compile-Time Checks in user code #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:17:18](https://www.youtube.com/watch?v=bh_GBcJIAq8&t=8238s)
21. <a id="ref-21"></a>[Compiler Debugging and Simplification (8) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:21:48](https://www.youtube.com/watch?v=ELAwp-BEl6g&t=1308s)
22. <a id="ref-22"></a>[Q\&A with Programming Language Beta Users (Jonathan Blow, 2020), at 1:36:42](https://www.youtube.com/watch?v=Wp9XD5FKZ2c&t=5802s)
23. <a id="ref-23"></a>[Compiler Demo Small Features + Improvements (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:51:55](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=6715s)
24. <a id="ref-24"></a>[Game Engine Programming: Compile-Time Checks in user code #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:23:50](https://www.youtube.com/watch?v=bh_GBcJIAq8&t=1430s)
25. <a id="ref-25"></a>[Game Engine Programming: Compile-Time Checks in user code #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:23:25](https://www.youtube.com/watch?v=bh_GBcJIAq8&t=1405s)
26. <a id="ref-26"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:08:17](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=7697s)
27. <a id="ref-27"></a>[Value. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:35:16](https://www.youtube.com/watch?v=tP3T5cJ8Jo4&t=2116s)
28. <a id="ref-28"></a>[Value. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:50:13](https://www.youtube.com/watch?v=tP3T5cJ8Jo4&t=6613s)
29. <a id="ref-29"></a>[Game Engine Programming: Compile-Time Checks in user code #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:23:41](https://www.youtube.com/watch?v=bh_GBcJIAq8&t=1421s)
30. <a id="ref-30"></a>[Rewriting the Dependency System (Jonathan Blow, 2015), at 0:16:06](https://www.youtube.com/watch?v=4q0cgjXhhTo&t=966s)
31. <a id="ref-31"></a>[Compiler Debugging Programming #programming #gamedev (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:50:59](https://www.youtube.com/watch?v=AupbNHAoCio&t=3059s)
32. <a id="ref-32"></a>[Chillaxed Compiler Working Stream (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:16:04](https://www.youtube.com/watch?v=FjsLxRyfUsw&t=4564s)
33. <a id="ref-33"></a>[Shipping the Beta (Bugsnax may be involved) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:29:06](https://www.youtube.com/watch?v=EWSdHR2Ft24&t=5346s)
34. <a id="ref-34"></a>[Compiler programming: Splitting the Atom Table to remove contention. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:42:13](https://www.youtube.com/watch?v=lF1fR0CaGns&t=6133s)
35. <a id="ref-35"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:32:40](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=9160s)
36. <a id="ref-36"></a>[Compiler Debugging 4 (Jonathan Blow, 2017), at 0:44:50](https://www.youtube.com/watch?v=sC9xK0gl668&t=2690s)
37. <a id="ref-37"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 0:03:43](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=223s)
38. <a id="ref-38"></a>[Gameplay code to help fill out the game's structure (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:46:12](https://www.youtube.com/watch?v=Ko2cOPFKfyE&t=2772s)
39. <a id="ref-39"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:09:36](https://www.youtube.com/watch?v=UUO7OsIIuBg&t=4176s)
40. <a id="ref-40"></a>[Working on that compiler stuff. (3) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:56:12](https://www.youtube.com/watch?v=ZNIF_QEgjaQ&t=17772s)
41. <a id="ref-41"></a>[Compiler: @Cleanup Patrol (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:24:49](https://www.youtube.com/watch?v=6mK6vXDWai4&t=1489s)

---

Source: [`docs/spec/procedures/procedure-declarations.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/procedures/procedure-declarations.md), published with its references linked.
