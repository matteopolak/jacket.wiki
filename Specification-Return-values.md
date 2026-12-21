[Specification](Specification) › [Procedures](Specification#procedures) › Return values

Return values, multiple returns, named returns and `#must`.

## Return types

A function must state its return type or types in its signature, after `->`. A return type can be given as a compile-time value marked by a leading `$`, as in `-> $32`. A procedure whose result is a type can serve as the type of a variable only if it is evaluated at compile time or is polymorphic, which makes the type known during compilation.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

A variable that receives a return value takes the type of that value. A struct may be a return type, and a struct returned by value is copied shallowly. A procedure may return an array whose length is fixed at compile time. A procedure declared with `-> float` returns a `float`.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

## Multiple return values

A procedure can return several values. Its return list can be a parenthesized list of types, as in `-> (int, int)`, or a comma-separated list of types without parentheses. Any number of values may be returned, each with its own type, although an extremely large count may make the compiler fail. The example below shows the comma-separated form with an `int` and a `bool`.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

```jai
some_func :: () -> int, bool { ... }
```

A call can assign its returned values to several variables in one declaration, with each value going to its own variable, not packed into a tuple. The example below declares three variables from one call.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

```jai
screen_center, room_x0, room_x1 := get_camera_target_position_for_single_subroom(manager, hero_position);
```

A caller may ignore some returned values and is not required to unpack every one. A caller can examine only as many values as it needs, and it can use only the first return value.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

A call that returns several values can be an argument of another call, and it supplies only its first value, as a single argument. The other values are not spread over the parameters that follow, so a call that is the whole argument list is an error when the callee has a second parameter without a default, and relaying several returned values through successive functions is not supported. A struct can carry them across the functions instead. The example below gives such a call as the whole argument list of `f`, which takes two parameters.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

```jai
f(one_two());
```

## Named return values

The return list may name each returned value, separated by commas, and the body assigns those values by name. Return values can also be declared without names. A named return value may have a default value, and a return value with a default may be omitted. Array literals and types may appear in default values in argument and return declarations. The example below gives two of its three named return values a default of `0`.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

```jai
get_screen_index :: (manager: *Entity_Manager, position: Vector3) -> (screen_index: s32, screen_1: s32 = 0, screen_j: s32 = 0)
```

A name in a return list can be assigned in the body, and `return` can also pick a slot by name, as in `return (success = true, value = 3)`. A name that the return list does not have is an error. A named return value that the body does not assign keeps its starting value when the procedure returns early. For a named return value of an entity type, that starting value is [`null`](Specification-Pointers#null).<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

## Return statements

A `return` with no expression ends the enclosing procedure. A procedure with a single return value may use `return` to hand back that value directly. A procedure with several return values accepts a bare `return` when each of them is named.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup>

Parentheses around a return list are optional, but a procedure with several return values needs them to disambiguate when it is passed as an argument. Returning an l-value is done by returning a pointer to the value.<sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup>

## Returns in macros

Within an [`#expand`](Specification-Macros#declaration) macro, `return,invoker` exits the procedure in which the macro was called. The modifier `invoker` is accepted on `return`, and the statement may serve as the body of a postfix [`if`](Specification-Control-flow#if-statements). A return value follows the modifier, as in `return,invoker false;`, and several values may follow it.<sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

## #must

The `#must` directive sets a flag on a declaration, marking it as one that must be received. Applied to a procedure, it prevents callers from ignoring its return values: a call to that procedure that does not use them makes the compiler report the discarded values.<sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup>

### Declaration

In a procedure declaration, `#must` is written after the return list. The example below shows a procedure with a named return value marked `#must`.<sup>[\[46\]](#ref-46)</sup>

```jai
platform_init :: (window: HWND) -> success: bool #must {
```

### Argument passing

A procedure declared with `#must` can be passed as an argument for a compile-time constant parameter of function type. The example below passes `add3`, which is declared with `#must`, to `foo`.<sup>[\[47\]](#ref-47)</sup>

```jai
foo :: ($f : (u32)->u32, a : u32) -> u32 { return f(f(a)); }
add3 :: (a : u32) -> u32 #must { return a + 3; }
foo(add3, 0)
```

### Checking

Enforcement of `#must` takes place during code generation rather than during typechecking. Source that breaks the rule temporarily, such as during macro argument passing, is accepted, while generated output that breaks it is an error. The compiler also checks `#must` on the return values of macro expansions. A call to a `#must` procedure from inside `#ifx` does not produce an incorrect error.<sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup>

## Return errors

Omitting a required return value from a return statement is an error, and a return statement that gives a value in a procedure with no return values is also an error. Requesting more values from a call than the procedure provides is reported as an error. When a procedure declared to return `s32` produces a `float` value, the compiler reports a number mismatch.<sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup>

Return paths are checked recursively, with every branch of each [`if`](Specification-Control-flow#if-statements) statement examined. The compiler warns when any branch fails to return, and it also warns about statements that follow a return in the same block.<sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup><sup>[\[57\]](#ref-57)</sup>

A compound declaration that takes two values from a procedure is an error once that procedure is changed to return one value. The compiler does not reuse the single value for both declarations.<sup>[\[58\]](#ref-58)</sup>

## See also

- [Procedures](Specification-Procedures)
- [Procedure declarations and bodies](Specification-Procedure-declarations-and-bodies)
- [Procedure calls](Specification-Procedure-calls)
- [Procedure types and values](Specification-Procedure-types-and-values)
- [Parameters and arguments](Specification-Parameters-and-arguments)
- [Default, named and optional arguments](Specification-Default-named-and-optional-arguments)
- [Variadic arguments](Specification-Variadic-arguments)
- [Lambdas and nested procedures](Specification-Lambdas-and-nested-procedures)
- [Inlining](Specification-Inlining)
- [Procedure overloading](Specification-Procedure-overloading)
- [The program entry point](Specification-The-program-entry-point)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[r/Jai threads (smarimc, 2024)](https://www.reddit.com/r/Jai/comments/1dvh6c2/does_jai_support_return_type_inference/lbqw915/)
2. <a id="ref-2"></a>[Programming: Oceananigans (8) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:15:54](https://www.youtube.com/watch?v=wgBubNXQlZw&t=4554s)
3. <a id="ref-3"></a>[Aggro Situation (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:20:53](https://www.youtube.com/watch?v=5vf5z51xWPI&t=4853s)
4. <a id="ref-4"></a>[Compiler Fixnado (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:04:38](https://www.youtube.com/watch?v=mM1FmeUwBTQ&t=11078s)
5. <a id="ref-5"></a>[1. Jai Wednesday - Language Basics (UNOFFICIAL Abner Coimbre, 2019), at 0:37:37](https://www.youtube.com/watch?v=Q-nI_tn8b3M&t=2257s)
6. <a id="ref-6"></a>[Random: Compile-time Bindings Generator (in Jai + Go) (Judah, 2024), at 0:46:51](https://www.youtube.com/watch?v=q5k4ZGFBbxw&t=2811s)
7. <a id="ref-7"></a>[r/Jai threads (yanchith, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38sf7/)
8. <a id="ref-8"></a>[Super Stream Sunday: Compiler Debugging (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:28:01](https://www.youtube.com/watch?v=r36pSmvIIfE&t=8881s)
9. <a id="ref-9"></a>[Programming: Player Turning and the Transaction System (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:39:48](https://www.youtube.com/watch?v=kAOYy-AaYHQ&t=5988s)
10. <a id="ref-10"></a>[r/Jai threads (shiMusa, 2022)](https://www.reddit.com/r/Jai/comments/uvzi0g/some_questions_about_jai/i9os9wj/)
11. <a id="ref-11"></a>[r/Jai threads (PanKurzcak, 2020)](https://www.reddit.com/r/Jai/comments/icnlcz/nonnull_pointers/g2wkok6/)
12. <a id="ref-12"></a>[Finishing reading this long article ... then working on water stuff a bit. (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:50:13](https://www.youtube.com/watch?v=kh6_9Dp6UMw&t=3013s)
13. <a id="ref-13"></a>[Polymorphic Procedures, part 1 (Jonathan Blow, 2015), at 0:15:17](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=917s)
14. <a id="ref-14"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:28:33](https://www.youtube.com/watch?v=CttIYXCUeVY&t=1713s)
15. <a id="ref-15"></a>[Building Flatpaks with cmake ninja for GraalVM in Docker on Kubernetes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:16:42](https://www.youtube.com/watch?v=1vTvy6X2Q90&t=4602s)
16. <a id="ref-16"></a>[Fast Travel (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:04:57](https://www.youtube.com/watch?v=3vk4-6YxGLg&t=297s)
17. <a id="ref-17"></a>[Someday we will have created enough value for the people, but that day is not yet today. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:28:11](https://www.youtube.com/watch?v=cZURS_OuS4I&t=1691s)
18. <a id="ref-18"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:34:30](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2070s)
19. <a id="ref-19"></a>[Implemented Subtitles (Tsoding Daily, 2026), at 0:48:24](https://www.youtube.com/watch?v=7tCZrpB9iwA&t=2904s)
20. <a id="ref-20"></a>[Someday we will have created enough value for the people, but that day is not yet today. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:27:56](https://www.youtube.com/watch?v=cZURS_OuS4I&t=1676s)
21. <a id="ref-21"></a>[r/Jai threads (DustinGadal, 2023)](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ybd7v/)
22. <a id="ref-22"></a>[Someday we will have created enough value for the people, but that day is not yet today. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:31:30](https://www.youtube.com/watch?v=cZURS_OuS4I&t=1890s)
23. <a id="ref-23"></a>[Someday we will have created enough value for the people, but that day is not yet today. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:32:20](https://www.youtube.com/watch?v=cZURS_OuS4I&t=1940s)
24. <a id="ref-24"></a>[lucasmeijer/once-campfire-jai, tests/richtext\_corpus\_test.jai:476](https://github.com/lucasmeijer/once-campfire-jai/blob/b0952a20541fadda3ac0eb7991e9d75acca25799/tests/richtext_corpus_test.jai#L476)
25. <a id="ref-25"></a>[Metaprogramming in Jai - implementing Odin's or\_return as Jai macro \[part 1\] (Valigo, 2024), at 0:03:17](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=197s)
26. <a id="ref-26"></a>[Late Night Tired Sokoban Error Log Reduction (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:50:40](https://www.youtube.com/watch?v=7EewJ3jrsbE&t=3040s)
27. <a id="ref-27"></a>[Ball Passing (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:09:34](https://www.youtube.com/watch?v=oEpziD4shUM&t=4174s)
28. <a id="ref-28"></a>[Livestream: Metaprogramming Use Case: Command-Line Argument Parsing, part 2 (Jonathan Blow, 2019), at 1:46:23](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=6383s)
29. <a id="ref-29"></a>[Cutting down trees. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:28:58](https://www.youtube.com/watch?v=B8LP7c-EaJw&t=5338s)
30. <a id="ref-30"></a>[Programming: Let's Compiler Fixing Problems (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:32:32](https://www.youtube.com/watch?v=RBBtsXBCAVI&t=1952s)
31. <a id="ref-31"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:53:51](https://www.youtube.com/watch?v=CttIYXCUeVY&t=3231s)
32. <a id="ref-32"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:52:27](https://www.youtube.com/watch?v=CttIYXCUeVY&t=3147s)
33. <a id="ref-33"></a>[Buying Melania Coin (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:24:48](https://www.youtube.com/watch?v=k8tTHY_LOys&t=5088s)
34. <a id="ref-34"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:56:14](https://www.youtube.com/watch?v=CttIYXCUeVY&t=3374s)
35. <a id="ref-35"></a>[Metaprogramming in Jai - implementing Odin's or\_return as Jai macro \[part 1\] (Valigo, 2024), at 0:08:05](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=485s)
36. <a id="ref-36"></a>[Metaprogramming in Jai - implementing Odin's or\_return as Jai macro \[part 1\] (Valigo, 2024), at 0:13:30](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=810s)
37. <a id="ref-37"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:29:04](https://www.youtube.com/watch?v=CttIYXCUeVY&t=1744s)
38. <a id="ref-38"></a>[More kompilerkleanup. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:33:15](https://www.youtube.com/watch?v=lR1g2Q98zrU&t=1995s)
39. <a id="ref-39"></a>[fixes for jai beta \<version\> (Kevin Watters, 2026)](https://github.com/kevinw/sgpu/commit/c01791b51fff6d7bdab65927f440cec5f871ed0d)
40. <a id="ref-40"></a>[Update jai syntax highlighting for version \<version\> (unknown, 2026)](https://github.com/focus-editor/focus/commit/c6cf21a8304a0fae5a7d37f0e56964e39dcd26ea)
41. <a id="ref-41"></a>[Updates for beta \<version\> (Raphael Luba, 2026)](https://github.com/rluba/hyperserve/commit/f8a0a2e15950a05a7b1f890f100b9f260470c0b9)
42. <a id="ref-42"></a>[beta 3 and remove extra dot syntax (Dan Bechard, 2026)](https://github.com/dbechrd/jai-3d/commit/07d0c92655b3402727c5d78b7bbf9c75eb4744be)
43. <a id="ref-43"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:17:02](https://www.youtube.com/watch?v=yO6vyTKXBoE&t=1022s)
44. <a id="ref-44"></a>[1. Jai Wednesday - Language Basics (UNOFFICIAL Abner Coimbre, 2019), at 0:41:04](https://www.youtube.com/watch?v=Q-nI_tn8b3M&t=2464s)
45. <a id="ref-45"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 1:00:38](https://www.youtube.com/watch?v=CttIYXCUeVY&t=3638s)
46. <a id="ref-46"></a>[Jai game tools programming, Windows taskbar tray edition (Valigo, 2025), at 4:42:00](https://www.youtube.com/watch?v=4Jv2zjoTvWk&t=16920s)
47. <a id="ref-47"></a>[r/Jai threads (o\_stef, 2022)](https://www.reddit.com/r/Jai/comments/wrtjwi/some_new_questions_about_jai/il2z0dj/)
48. <a id="ref-48"></a>[Compiler Work: Cool inline assembly feature... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:57:29](https://www.youtube.com/watch?v=_buMXq9AKfg&t=3449s)
49. <a id="ref-49"></a>[Delivering Value to The People (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:05:04](https://www.youtube.com/watch?v=2a0LbqdZzd4&t=7504s)
50. <a id="ref-50"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:10:02](https://www.youtube.com/watch?v=hx8laU_uyB4&t=15002s)
51. <a id="ref-51"></a>[The line must be drawn HERE! (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:16:28](https://www.youtube.com/watch?v=30z_kF-sCP8&t=988s)
52. <a id="ref-52"></a>[UI Situation (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:20:37](https://www.youtube.com/watch?v=Aw6P0qYyZE0&t=12037s)
53. <a id="ref-53"></a>[Aggro Situation (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:28:26](https://www.youtube.com/watch?v=5vf5z51xWPI&t=5306s)
54. <a id="ref-54"></a>[Overtime Contingency Protocol (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:08:58](https://www.youtube.com/watch?v=2wBWC1FsueQ&t=4138s)
55. <a id="ref-55"></a>[Compiler + Game Programming (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:45:00](https://www.youtube.com/watch?v=KY8v1dtzImA&t=6300s)
56. <a id="ref-56"></a>[Editing Text Files (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:00:32](https://www.youtube.com/watch?v=uc-P30LS1e8&t=7232s)
57. <a id="ref-57"></a>[Compiler: Let's Do Math Functions and then Rewrite Core Things That I Wish I Didn't Have To (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:33:44](https://www.youtube.com/watch?v=d3AqE1Z49o4&t=16424s)
58. <a id="ref-58"></a>[High Bitrate Pro Compiler Streamer (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:42:15](https://www.youtube.com/watch?v=Qi2leGzE2NI&t=13335s)

---

Source: [`docs/spec/procedures/returns.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/procedures/returns.md), published with its references linked.
