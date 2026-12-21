[Specification](Specification) › [Types](Specification#types) › Types

Built-in and user-defined types: integers, floats, bool, `any`, optional, aliases and `size_of`.

## Types as values

Each type has the type `type`, and `type` is also its own type. Types are first-class values, so a procedure can take one as an argument, and an array can hold types as its elements. A type such as `s32` may be stored in a variable.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

A value's type fixes both its representation and the operations that may be applied to it. The language is statically typed, and the compiler fixes the type of each constant, variable and expression during compilation. Every type is determined at compile time, and type decisions are made then rather than at runtime. Code that runs at compile time can compute a type, and a variable declaration can then use that type.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

Types can be used both during compilation and at runtime, and while the program runs, a type value is stored as an integer that names one of the compiler's types. The language never creates types at runtime, but user code can build a pointer to type information and fill it in, even when that pointer corresponds to no type the program knows.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

## Type declarations

A type is declared by placing `::` between the name and its definition. The type position of a declaration is expected to hold a constant type.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

```jai
Pid :: u32;
```

A declaration whose right-hand side is `int` binds its name to a type value, because `int` is itself of type `Type`. Struct types are introduced by the keyword [`struct`](Specification-Structs#declaration), and their members sit between braces. A variable whose initial value is a struct instance takes that struct as its type.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

```jai
Lily_Move_Info :: struct {
    lily: *Lily;
    target_position: Vector3;
}
```

## Anonymous types

Any type can be anonymous. Type lists are a native structure and need no variadics. Struct and enum types that are anonymous can be handed around as type values.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[2\]](#ref-2)</sup>

## Type identity

Type checking compares the types themselves, not their names. The language does not rely on nominal typing, so types that share a name are not automatically compatible. Aliases that name the same underlying type are not separate types when type checking. The language also has no type classes.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

## Type expressions

The compiler can tell from where an expression appears whether it denotes a type, even though that type's definition comes later in compilation. Each type is a symbol that the parser treats as an expression. Writing [`#type`](Specification-Procedure-declarations-and-bodies#declaration-syntax) before a procedure type marks the expression as a type rather than a function pointer.<sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

## Built-in types

Structs are not the only kind of type, since integers, floating-point numbers, procedures, arrays and pointers are types too. The operand of `size_of` is a type, which avoids ambiguity.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

## Integer types

The name `int` is an alias for `S64`. Integer types widen automatically. Integers of different types may be combined in one expression, but an integer and a floating-point value cannot be.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

### Signedness

The compiler applies strict checks to mismatched signedness in subtraction. Values of an unsigned type are never below zero.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup>

## Literals and floating-point constants

A literal that is not constant may appear only inside imperative scope. A float constant takes no `F` suffix.<sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

## Overflow

Math overflow checks are enabled. Some integer operations wrap by definition of the language, so wrapping is a defined result rather than undefined behavior.<sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

## Booleans

The compiler rejects `signed` combined with type `bool`. The integer literal `0` cannot initialize a `bool` directly.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup>

```jai
value : bool = 0;
```

Negation turns `true` into `false` and `false` into `true`. A boolean AND is true exactly when both of its operands are true. A boolean OR is false exactly when both of its operands are false. Adding a Boolean to an integer is rejected, because the language is strongly typed.<sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup>

## The `any` type

The `any` type holds values whose type cannot be fixed beforehand, and it is handled at runtime. The same `any` can contain a string or a value of another type.<sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup>

Internally an `any` value is a two-member struct: its first member points to type information, and its second member is a void pointer to the value. Its type is reachable as `any.type`, and the value's address as `any.value`. Runtime type information is kept in one of these fields.<sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup>

A value converted implicitly to `any` yields two pointers: one to its type data and one to the value itself. Passing an argument of type `any` does not make the procedure polymorphic. The compiler performs this implicit conversion for any value.<sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup>

## Distinct types

A distinct type declared over `u32` is not implicitly converted to or from `u32`, but numeric literals convert implicitly to it.<sup>[\[53\]](#ref-53)</sup>

```jai
Handle :: #type, distinct u32;
a: Handle = 5;
```

Values that are not literals never convert implicitly to `Handle`, so [`cast`](Specification-Casts-and-conversions#explicit-casts) must be used. Applying `cast` to a string literal yields a value of the named distinct type. Built-in arithmetic operators accept a distinct integer together with integer literals, without a cast.<sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup>

## isa types

A type declared as `isa Filename` implicitly converts to `Filename`, and `Filename` implicitly converts to `string`. `Velocity3` and `Position3` each implicitly convert to `Vector3`, and neither implicitly converts to the other. Casting the integer `3` to `Fully_Pathed` does not yield a value of that type.<sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup>

## Type restrictions

If an argument's type differs from the one a restriction requires, the compiler can report an error. A variant currently cannot be used with a type restriction.<sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup>

## Optional access

The `optional` macro takes a member access chain. When a null pointer occurs anywhere along the chain, starting at the receiver, the result is a zeroed value whose type is that of the final member.<sup>[\[57\]](#ref-57)</sup>

```jai
optional(person.address.country.name)
```

`optional` takes an argument of kind `Code`, and its result has the type of that argument. The signature shows `$code` as a parameter of type `Code` and `code.type` as the return type.<sup>[\[57\]](#ref-57)</sup>

```jai
optional :: ($code: Code) -> code.type
```

## See also

- [Pointers](Specification-Pointers)
- [Arrays and slices](Specification-Arrays-and-slices)
- [Strings](Specification-Strings)
- [Enums](Specification-Enums)
- [Unions and tagged unions](Specification-Unions-and-tagged-unions)
- [Casts and conversions](Specification-Casts-and-conversions)
- [Type inference](Specification-Type-inference)
- [Type information and reflection](Specification-Type-information-and-reflection)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 0:31:25](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1885s)
2. <a id="ref-2"></a>[Compiler Progress Report + Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:55:42](https://www.youtube.com/watch?v=DAZ2naafvB4&t=3342s)
3. <a id="ref-3"></a>[Bootstrapping my Jai OpenGL loader \[live 2025-02-27\] (Valigo, 2025), at 1:33:11](https://www.youtube.com/watch?v=nP0m1KVsYLQ&t=5591s)
4. <a id="ref-4"></a>[Bootstrapping my Jai OpenGL loader \[live 2025-02-27\] (Valigo, 2025), at 1:33:01](https://www.youtube.com/watch?v=nP0m1KVsYLQ&t=5581s)
5. <a id="ref-5"></a>[Learning Jai Programming – Episode 3 (Data Types, Variables \& Constants, 2026), at 0:01:50](https://www.youtube.com/watch?v=bSoT14x2iZE&t=110s)
6. <a id="ref-6"></a>[Learning Jai Programming – Episode 3 (Data Types, Variables \& Constants, 2026), at 0:04:21](https://www.youtube.com/watch?v=bSoT14x2iZE&t=261s)
7. <a id="ref-7"></a>[Libraries Discussion (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:24:00](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=5040s)
8. <a id="ref-8"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:14:35](https://www.youtube.com/watch?v=7xrskLZe0OY&t=875s)
9. <a id="ref-9"></a>[Value. (4) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:29:33](https://www.youtube.com/watch?v=tDTrTUxoSME&t=5373s)
10. <a id="ref-10"></a>[Compiler Programming: Tired Stream, just looking at polymorphism and thinking about what to do. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:30:52](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12652s)
11. <a id="ref-11"></a>[Compiler Programming: Tired Stream, just looking at polymorphism and thinking about what to do. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:32:54](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12774s)
12. <a id="ref-12"></a>[r/Jai threads (shiMusa, 2021)](https://www.reddit.com/r/Jai/comments/lrjvcy/is_soa_memory_layout_still_a_focus_of_jai/gsqmqbi/)
13. <a id="ref-13"></a>[Why C's typedef Makes Parsing Harder (Jonathan Blow Clips, 2026), at 0:06:30](https://www.youtube.com/watch?v=IMQy_H4FWlI&t=390s)
14. <a id="ref-14"></a>[Programming Language Q\&A, December 2022 (Jonathan Blow, 2022), at 0:23:26](https://www.youtube.com/watch?v=OAIqCpqszVw&t=1406s)
15. <a id="ref-15"></a>[Game Engine Programming: Undo System Improvements 1 (Jonathan Blow, 2018), at 1:43:32](https://www.youtube.com/watch?v=6c7PCy9JAAA&t=6212s)
16. <a id="ref-16"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:51:47](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=3107s)
17. <a id="ref-17"></a>[Deciding Upon Odin's General Declaration Syntax | Handmade Network (unkn)](https://handmade.network/)
18. <a id="ref-18"></a>[Kick out the JAMs (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:12:45](https://www.youtube.com/watch?v=jatkiFy_HMQ&t=765s)
19. <a id="ref-19"></a>[Compiler Cleanups and Restructurings (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:35:31](https://www.youtube.com/watch?v=_YoS6DXR8DU&t=5731s)
20. <a id="ref-20"></a>[Compiler: Attacc the Bacc End (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:00:27](https://www.youtube.com/watch?v=7kprB4ZkP84&t=27s)
21. <a id="ref-21"></a>[Focus: A simple and fast text editor written in Jai (vblanco, 2023)](https://news.ycombinator.com/item?id=37369342)
22. <a id="ref-22"></a>[Finishing + Documenting Compiler Stuff in a Starbucks, Yay (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:56:07](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=6967s)
23. <a id="ref-23"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:57:50](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=10670s)
24. <a id="ref-24"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:22:20](https://www.youtube.com/watch?v=9nx08aBjG5s&t=8540s)
25. <a id="ref-25"></a>[Compiler Work: Cool inline assembly feature... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:48:57](https://www.youtube.com/watch?v=_buMXq9AKfg&t=2937s)
26. <a id="ref-26"></a>[Jonathan Blow sips Golden Monkey and talks gamedev (Wookash Podcast, 2026), at 2:14:31](https://www.youtube.com/watch?v=1blhmslxkWg&t=8071s)
27. <a id="ref-27"></a>[Rewriting the Dependency System (Jonathan Blow, 2015), at 0:40:17](https://www.youtube.com/watch?v=4q0cgjXhhTo&t=2417s)
28. <a id="ref-28"></a>[r/Jai threads (pnarvaja, 2022)](https://www.reddit.com/r/Jai/comments/xrj2qv/questions_about_jai_pt_3/iqitir7/)
29. <a id="ref-29"></a>[How to Make Gems Hover, and stuff. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:44:11](https://www.youtube.com/watch?v=37a5GuliCNg&t=6251s)
30. <a id="ref-30"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:25:36](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=8736s)
31. <a id="ref-31"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:43:59](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=17039s)
32. <a id="ref-32"></a>[r/Jai threads (yanchith, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38mp3/)
33. <a id="ref-33"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:29:35](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1775s)
34. <a id="ref-34"></a>[Livestream: Metaprogramming Use Case: Command-Line Argument Parsing (Jonathan Blow, 2019), at 1:49:50](https://www.youtube.com/watch?v=TwqXTf7VfZk&t=6590s)
35. <a id="ref-35"></a>[Late Night Overhead Map Club (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:05:00](https://www.youtube.com/watch?v=1_xdU-aa8m4&t=3900s)
36. <a id="ref-36"></a>[Compiler, short stream? (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:18:17](https://www.youtube.com/watch?v=HuYK8V_tWjI&t=1097s)
37. <a id="ref-37"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:54:36](https://www.youtube.com/watch?v=hx8laU_uyB4&t=6876s)
38. <a id="ref-38"></a>[Nightpiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:31:03](https://www.youtube.com/watch?v=9Rzw8blgN4s&t=5463s)
39. <a id="ref-39"></a>[Jonathan Blow posts 169548 (Jonathan\_Blow, 2023)](https://x.com/Jonathan_Blow/status/1695482639350907300)
40. <a id="ref-40"></a>[r/Jai threads (s0litar1us, 2024)](https://www.reddit.com/r/Jai/comments/1avpzrd/can_booleans_be_declared_as_0_and_1_instead_of/krc9zlx/)
41. <a id="ref-41"></a>[Crank Session: Let's Make Bytecode Debugger! (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:22:47](https://www.youtube.com/watch?v=RYbTcNPatdc&t=8567s)
42. <a id="ref-42"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:05:01](https://www.youtube.com/watch?v=BFSemTDX9Go&t=301s)
43. <a id="ref-43"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:05:11](https://www.youtube.com/watch?v=BFSemTDX9Go&t=311s)
44. <a id="ref-44"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:05:16](https://www.youtube.com/watch?v=BFSemTDX9Go&t=316s)
45. <a id="ref-45"></a>[Livestream: Metaprogramming Use Case: Command-Line Argument Parsing, part 2 (Jonathan Blow, 2019), at 1:43:24](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=6204s)
46. <a id="ref-46"></a>[Demo: Implicit Polymorphism, Stronger Type\_Info, Identifier Backslashes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:24:54](https://www.youtube.com/watch?v=0eYESiqMUmw&t=1494s)
47. <a id="ref-47"></a>[Stealing ideas from NixOS (Tsoding Daily, 2026), at 0:10:22](https://www.youtube.com/watch?v=JWIregr388Y&t=622s)
48. <a id="ref-48"></a>[Demo: Run-Time (and Compile-Time) Type Information (Jonathan Blow, 2015), at 0:12:34](https://www.youtube.com/watch?v=JoNkttD_MUs&t=754s)
49. <a id="ref-49"></a>[Replacing printf, part 3 (Jonathan Blow, 2015), at 1:39:35](https://www.youtube.com/watch?v=ue5MOTCaqSw&t=5975s)
50. <a id="ref-50"></a>[Stealing ideas from NixOS (Tsoding Daily, 2026), at 0:11:46](https://www.youtube.com/watch?v=JWIregr388Y&t=706s)
51. <a id="ref-51"></a>[Demo: Run-Time (and Compile-Time) Type Information (Jonathan Blow, 2015), at 0:12:48](https://www.youtube.com/watch?v=JoNkttD_MUs&t=768s)
52. <a id="ref-52"></a>[Demo: Implicit Polymorphism, Stronger Type\_Info, Identifier Backslashes (Jonathan Blow, 2017), at 0:20:49](https://www.youtube.com/watch?v=MXNkQ5L4pLo&t=1249s)
53. <a id="ref-53"></a>[Blast Processing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:40:42](https://www.youtube.com/watch?v=ok-4_Ybu150&t=6042s)
54. <a id="ref-54"></a>[Blast Processing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:02:02](https://www.youtube.com/watch?v=ok-4_Ybu150&t=122s)
55. <a id="ref-55"></a>[Demo: Structs with Parameters (Jonathan Blow, 2016), at 0:09:26](https://www.youtube.com/watch?v=2IBr0XZOPsk&t=566s)
56. <a id="ref-56"></a>[Blast Processing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:24:26](https://www.youtube.com/watch?v=ok-4_Ybu150&t=5066s)
57. <a id="ref-57"></a>[r/Jai threads (LA1968, 2026)](https://www.reddit.com/r/Jai/comments/1v1ljmd/optional_chaining_in_jai/)

---

Source: [`docs/spec/types/types.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/types/types.md), published with its references linked.
