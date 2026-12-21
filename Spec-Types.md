Built-in and user-defined types: integers, floats, bool, `any`, optional, aliases and `size_of`.

[Spec](Spec) › [Types](Spec#types) › Types

## Static typing

Constants, variables and expressions each carry a type, which is settled during compilation because Jai is statically typed. A value's type fixes how the value is represented and which operations can be applied to it. Type decisions are made at compile time, not at run time, and every type must be known at compile time. Jai has no type classes.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Types as values

Every type has the type `type`, and `type` itself has the type `type`. Types are first-class values that can be passed by value, including anonymous struct and enum types. Arrays may contain types, and a type such as `s32` can be stored in a variable.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

## Types at run time

A type can be used both at compile time and at run time. At run time, a type value is an integer that identifies one of the compiler's types. Types can be inspected at run time as well as at compile time, and no new types come into existence while the program runs.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

## Literals

Literals have sensible default types. A non-constant literal is allowed only at imperative scope.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

## Type definitions

Types are symbols, and the parser reads them as expressions. The compiler can tell from an expression's position that it names a type, even when that type's definition has not yet been processed. A procedure type may be preceded by [`#type`](Spec-Procedure-declarations-and-bodies#declaration-syntax), which marks the expression as a type and not a function pointer.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

### Named definitions

A type definition places `::` between the name and the type it names. The example below shows `Pid` defined as `u32`.<sup>[\[20\]](#ref-20)</sup>

```jai
Pid :: u32;
```

### Struct types

A struct type is declared as [`struct`](Spec-Structs#declaration) followed by a body in braces that contains its members. The example below shows `Lily_Move_Info` declared with a pointer member `lily` and a `Vector3` member `target_position`.<sup>[\[21\]](#ref-21)</sup>

```jai
Lily_Move_Info :: struct {
    lily: *Lily;
    target_position: Vector3;
}
```

### Anonymous types

Any type may be anonymous, so a type does not need a name. Built-in types are not restricted to structs: procedures, integers, floats, arrays and pointers are also built-in types.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

## Declarations

The type position of a declaration expects a constant type. A variable declared from an instance of a struct takes that struct's type. A type may be computed during compilation, and a variable can then be declared with it.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

## Type identity and aliases

Type checking compares types themselves, not the names attached to them. The language has no nominal typing rule, so a shared name never makes two types equal.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

Type aliases that reach the same underlying type form no separate type during type checking. `S64` is the type that `int` abbreviates. The example below binds `Foo` to `int`, so `Foo` names that type.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup>

```jai
Foo :: int;
```

## Distinct types

A type declared with [`#type, distinct`](Spec-Procedure-declarations-and-bodies#declaration-syntax) is separate from the type it is based on. Numeric literals convert implicitly to such a type, but a value of it does not convert implicitly to or from `u32`. The example below declares `Handle` as a distinct `u32` and assigns the literal `5` to a variable of that type.<sup>[\[32\]](#ref-32)</sup>

```jai
Handle :: #type, distinct u32;
a: Handle = 5;
```

Built-in math operators accept integer literals alongside a distinct integer without a cast. A value that is not a literal does not convert implicitly to a distinct type such as `Handle`, so an explicit cast is required. The example below shows an explicit cast of `b` to `Handle`.<sup>[\[32\]](#ref-32)</sup>

```jai
a = cast(Handle) b;
```

## Implicit conversions

`Velocity3` and `Position3` each convert implicitly to `Vector3`, but neither converts implicitly to the other. `Fully_Pathed` converts implicitly to `Filename`, which converts implicitly to `string`. A value of type `Fully_Pathed` cannot be created by casting the integer `3`. The example below shows `Fully_Pathed` declared with `isa` as a type based on `Filename`.<sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

```jai
Fully_Pathed :: #type, isa Filename;
```

A cast to `Filename` applied to a string literal creates a `Filename` value. The example below shows the string literal `"*/cake"` cast to `Filename` and bound to `name`.<sup>[\[33\]](#ref-33)</sup>

```jai
name := cast(Filename) "*/cake";
```

## Integers

Operands of different integer types may be combined. Integer types widen automatically.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup>

Integer division truncates its result. The minus operator is strict about signedness mismatches between its operands. A value of an unsigned type is never less than zero.<sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup>

Arithmetic overflow checks are enabled, and they can be triggered during compile-time execution. The language specifies which integer operations may wrap; wrapping in those operations is not undefined behavior.<sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup>

## Floating-point numbers

Float constants are written without an `F` suffix. Integer and floating-point types cannot be mixed.<sup>[\[42\]](#ref-42)</sup><sup>[\[34\]](#ref-34)</sup>

A variable, parameter or member declared from an untyped float constant (`x := 1.0;`) is a `float32`. A constant declaration (`X :: 1.0;`) stays untyped and keeps `float64` precision, and a declared type wins. See [untyped float constants](https://github.com/matteopolak/jacket/blob/main/docs/extensions/float-locals.md).

A `0h` bit pattern is not an untyped constant: its digit count gives its type and its bits are kept exactly. 4 digits are a `float16`, 8 a `float32`, 16 a `float64` and 32 a `float128`, so `x := 0h3FF0_0000_0000_0000;` is a `float64`. Other digit counts are an error.

```jai
x := 1.0;           // float32
X :: 0.1;           // untyped: cast(float64) X == 0.1
y: float64 = 1.0;   // float64
```

## Booleans

Boolean AND yields true solely if both operands hold true. Boolean OR yields false solely if both operands are false. Boolean negation flips the value: true becomes false, and false becomes true.<sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup>

Booleans and integers cannot be added together. The compiler rejects `signed` when it is applied to `bool`. A `bool` cannot be initialized directly from the integer literal `0`. The example below shows that rejected initialization.<sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup>

```jai
value : bool = 0;
```

## any

A value whose type is unknown until run time can be stored in `any`. A single `any` can hold a string as well as values of other types. Its type information is stored in `any.type`, and the address of its value is stored in `any.value_pointer`.<sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup>

The compiler treats `any` as a struct with special handling. Any value converts implicitly to `any`, and the first field holds a pointer to type information while the second is an untyped pointer to the data.<sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup>

A procedure parameter of type `any` does not make the procedure polymorphic. The argument is passed as two pointers, one to the data and one to the type information. Code can also construct a pointer to type information and fill it in, even when it matches no type the program knows.<sup>[\[56\]](#ref-56)</sup><sup>[\[57\]](#ref-57)</sup>

In embedded builds without run-time type information, the type information carried by an `any` argument is opaque. Its contents do not disclose which struct it describes or what members that struct has.<sup>[\[58\]](#ref-58)</sup>

## optional

`optional` is not predefined: naming it without a declaration is an unknown identifier. A program can write such a helper itself; given a `Code` argument, it produces a result whose type is the type of that argument. The example below shows the signature of `optional`, whose result type is `code.type`.<sup>[\[59\]](#ref-59)</sup>

```jai
optional :: ($code: Code) -> code.type
```

If the receiver or a member along the access chain is a null pointer, the result is a zeroed value whose type matches the last member. The example below applies `optional` to the access chain `person.address.country.name`.<sup>[\[59\]](#ref-59)</sup>

```jai
optional(person.address.country.name)
```

## size_of

The operand of `size_of` must be a type. Element types have a size fixed at compile time, and that size is used when an element's address is computed.<sup>[\[60\]](#ref-60)</sup><sup>[\[61\]](#ref-61)</sup>

## See also

- [Pointers](Spec-Pointers)
- [Arrays and slices](Spec-Arrays-and-slices)
- [Strings](Spec-Strings)
- [Enums](Spec-Enums)
- [Unions and tagged unions](Spec-Unions-and-tagged-unions)
- [Casts and conversions](Spec-Casts-and-conversions)
- [Type inference](Spec-Type-inference)
- [Type information and reflection](Spec-Type-information-and-reflection)
- [Keyword index](Spec-Keyword-index)
- [Directive index](Spec-Directive-index)
- [Operator index](Spec-Operator-index)
- [Symbol index](Spec-Symbol-index)

## References

1. <a id="ref-1"></a>[Learning Jai Programming – Episode 3 (Data Types, Variables \& Constants, 2026), at 0:04:21](https://www.youtube.com/watch?v=bSoT14x2iZE&t=261s)
2. <a id="ref-2"></a>[Learning Jai Programming – Episode 3 (Data Types, Variables \& Constants, 2026), at 0:01:50](https://www.youtube.com/watch?v=bSoT14x2iZE&t=110s)
3. <a id="ref-3"></a>[Libraries Discussion (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:24:00](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=5040s)
4. <a id="ref-4"></a>[Compiler Work: Cool inline assembly feature... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:48:57](https://www.youtube.com/watch?v=_buMXq9AKfg&t=2937s)
5. <a id="ref-5"></a>[Compiler Debugging (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:12:13](https://www.youtube.com/watch?v=bQOg-Xun38Q&t=733s)
6. <a id="ref-6"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 0:31:25](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1885s)
7. <a id="ref-7"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 0:31:11](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1871s)
8. <a id="ref-8"></a>[Compiler Progress Report + Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:55:42](https://www.youtube.com/watch?v=DAZ2naafvB4&t=3342s)
9. <a id="ref-9"></a>[Bootstrapping my Jai OpenGL loader \[live 2025-02-27\] (Valigo, 2025), at 1:33:01](https://www.youtube.com/watch?v=nP0m1KVsYLQ&t=5581s)
10. <a id="ref-10"></a>[Bootstrapping my Jai OpenGL loader \[live 2025-02-27\] (Valigo, 2025), at 1:33:11](https://www.youtube.com/watch?v=nP0m1KVsYLQ&t=5591s)
11. <a id="ref-11"></a>[Compiler Programming: Tired Stream, just looking at polymorphism and thinking about what to do. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:30:52](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12652s)
12. <a id="ref-12"></a>[Compiler Programming: Tired Stream, just looking at polymorphism and thinking about what to do. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:32:54](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12774s)
13. <a id="ref-13"></a>[r/Jai threads (shiMusa, 2021)](https://www.reddit.com/r/Jai/comments/lrjvcy/is_soa_memory_layout_still_a_focus_of_jai/gsqmqbi/)
14. <a id="ref-14"></a>[Why C's typedef Makes Parsing Harder (Jonathan Blow Clips, 2026), at 0:06:30](https://www.youtube.com/watch?v=IMQy_H4FWlI&t=390s)
15. <a id="ref-15"></a>[VRholio (UNOFFICIAL Jonathan Blow stream archive, 2024), at 1:35:53](https://www.youtube.com/watch?v=bfXC4md50bM&t=5753s)
16. <a id="ref-16"></a>[Compiler, short stream? (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:18:17](https://www.youtube.com/watch?v=HuYK8V_tWjI&t=1097s)
17. <a id="ref-17"></a>[Rewriting the Dependency System (Jonathan Blow, 2015), at 0:40:17](https://www.youtube.com/watch?v=4q0cgjXhhTo&t=2417s)
18. <a id="ref-18"></a>[Jonathan Blow sips Golden Monkey and talks gamedev (Wookash Podcast, 2026), at 2:14:31](https://www.youtube.com/watch?v=1blhmslxkWg&t=8071s)
19. <a id="ref-19"></a>[r/Jai threads (pnarvaja, 2022)](https://www.reddit.com/r/Jai/comments/xrj2qv/questions_about_jai_pt_3/iqitir7/)
20. <a id="ref-20"></a>[Game Engine Programming: Undo System Improvements 1 (Jonathan Blow, 2018), at 1:43:32](https://www.youtube.com/watch?v=6c7PCy9JAAA&t=6212s)
21. <a id="ref-21"></a>[Kick out the JAMs (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:12:45](https://www.youtube.com/watch?v=jatkiFy_HMQ&t=765s)
22. <a id="ref-22"></a>[Compiler: Attacc the Bacc End (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:00:27](https://www.youtube.com/watch?v=7kprB4ZkP84&t=27s)
23. <a id="ref-23"></a>[How to Make Gems Hover, and stuff. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:44:11](https://www.youtube.com/watch?v=37a5GuliCNg&t=6251s)
24. <a id="ref-24"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:51:47](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=3107s)
25. <a id="ref-25"></a>[Compiler Cleanups and Restructurings (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:35:31](https://www.youtube.com/watch?v=_YoS6DXR8DU&t=5731s)
26. <a id="ref-26"></a>[Value. (4) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:29:33](https://www.youtube.com/watch?v=tDTrTUxoSME&t=5373s)
27. <a id="ref-27"></a>[Finishing + Documenting Compiler Stuff in a Starbucks, Yay (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:56:07](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=6967s)
28. <a id="ref-28"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:57:50](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=10670s)
29. <a id="ref-29"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:22:20](https://www.youtube.com/watch?v=9nx08aBjG5s&t=8540s)
30. <a id="ref-30"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:43:59](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=17039s)
31. <a id="ref-31"></a>[Deciding Upon Odin's General Declaration Syntax | Handmade Network (unkn)](https://handmade.network/)
32. <a id="ref-32"></a>[Blast Processing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:40:42](https://www.youtube.com/watch?v=ok-4_Ybu150&t=6042s)
33. <a id="ref-33"></a>[Blast Processing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:02:02](https://www.youtube.com/watch?v=ok-4_Ybu150&t=122s)
34. <a id="ref-34"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:29:35](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1775s)
35. <a id="ref-35"></a>[r/Jai threads (yanchith, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38mp3/)
36. <a id="ref-36"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:29:05](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1745s)
37. <a id="ref-37"></a>[Livestream: Metaprogramming Use Case: Command-Line Argument Parsing (Jonathan Blow, 2019), at 1:49:50](https://www.youtube.com/watch?v=TwqXTf7VfZk&t=6590s)
38. <a id="ref-38"></a>[Late Night Overhead Map Club (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:05:00](https://www.youtube.com/watch?v=1_xdU-aa8m4&t=3900s)
39. <a id="ref-39"></a>[Nightpiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:31:03](https://www.youtube.com/watch?v=9Rzw8blgN4s&t=5463s)
40. <a id="ref-40"></a>[Morning Compiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:39:56](https://www.youtube.com/watch?v=K5874b09sVY&t=2396s)
41. <a id="ref-41"></a>[Jonathan Blow posts 169548 (Jonathan\_Blow, 2023)](https://x.com/Jonathan_Blow/status/1695482639350907300)
42. <a id="ref-42"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:54:36](https://www.youtube.com/watch?v=hx8laU_uyB4&t=6876s)
43. <a id="ref-43"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:05:11](https://www.youtube.com/watch?v=BFSemTDX9Go&t=311s)
44. <a id="ref-44"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:05:16](https://www.youtube.com/watch?v=BFSemTDX9Go&t=316s)
45. <a id="ref-45"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:05:01](https://www.youtube.com/watch?v=BFSemTDX9Go&t=301s)
46. <a id="ref-46"></a>[Livestream: Metaprogramming Use Case: Command-Line Argument Parsing, part 2 (Jonathan Blow, 2019), at 1:43:24](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=6204s)
47. <a id="ref-47"></a>[Crank Session: Let's Make Bytecode Debugger! (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:22:47](https://www.youtube.com/watch?v=RYbTcNPatdc&t=8567s)
48. <a id="ref-48"></a>[r/Jai threads (s0litar1us, 2024)](https://www.reddit.com/r/Jai/comments/1avpzrd/can_booleans_be_declared_as_0_and_1_instead_of/krc9zlx/)
49. <a id="ref-49"></a>[Demo: Implicit Polymorphism, Stronger Type\_Info, Identifier Backslashes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:24:54](https://www.youtube.com/watch?v=0eYESiqMUmw&t=1494s)
50. <a id="ref-50"></a>[Stealing ideas from NixOS (Tsoding Daily, 2026), at 0:10:22](https://www.youtube.com/watch?v=JWIregr388Y&t=622s)
51. <a id="ref-51"></a>[Stealing ideas from NixOS (Tsoding Daily, 2026), at 0:11:46](https://www.youtube.com/watch?v=JWIregr388Y&t=706s)
52. <a id="ref-52"></a>[Replacing printf, part 3 (Jonathan Blow, 2015), at 1:39:35](https://www.youtube.com/watch?v=ue5MOTCaqSw&t=5975s)
53. <a id="ref-53"></a>[Compiler Bug Fixin', maybe String Surgery if we get that far. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:50:50](https://www.youtube.com/watch?v=F98DvzBbZOo&t=3050s)
54. <a id="ref-54"></a>[Demo: Run-Time (and Compile-Time) Type Information (Jonathan Blow, 2015), at 0:12:48](https://www.youtube.com/watch?v=JoNkttD_MUs&t=768s)
55. <a id="ref-55"></a>[Demo: Run-Time (and Compile-Time) Type Information (Jonathan Blow, 2015), at 0:12:34](https://www.youtube.com/watch?v=JoNkttD_MUs&t=754s)
56. <a id="ref-56"></a>[Demo: Implicit Polymorphism, Stronger Type\_Info, Identifier Backslashes (Jonathan Blow, 2017), at 0:20:49](https://www.youtube.com/watch?v=MXNkQ5L4pLo&t=1249s)
57. <a id="ref-57"></a>[Programming Language Q\&A, December 2022 (Jonathan Blow, 2022), at 0:23:26](https://www.youtube.com/watch?v=OAIqCpqszVw&t=1406s)
58. <a id="ref-58"></a>[Demo: Arguments after varargs, array-to-bool, C string ergonomics (Jonathan Blow, 2018), at 0:54:10](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=3250s)
59. <a id="ref-59"></a>[r/Jai threads (LA1968, 2026)](https://www.reddit.com/r/Jai/comments/1v1ljmd/optional_chaining_in_jai/)
60. <a id="ref-60"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:25:36](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=8736s)
61. <a id="ref-61"></a>[Debug then maybe Let's Documenting then SHIP \*\*private\*\* beta! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:01:20](https://www.youtube.com/watch?v=itu8DarE5tU&t=3680s)

---

Generated from [`docs/language/types.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/types.md).
