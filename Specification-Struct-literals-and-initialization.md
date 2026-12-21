[Specification](Specification) › [Structs](Specification#structs) › Struct literals and initialization

Struct and array literals, initializers and default values.

## Declarations

In `while y := f(x)`, the result of `f(x)` is assigned to `y` and is not tested as a boolean condition. The language has no procedural initializers at file scope. A declaration written with `:=` takes its type from its initializer, as in this declaration.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

```jai
duration := -1.0;
```

## Struct literals

### Forms

A struct literal that names its type has the form `Type.{...}`, and the braces hold the field values. Evaluating it produces a new struct value, and the listed values fill its fields. The parser treats the dot as part of a struct literal when a brace follows it, and otherwise as the dot operator. A literal written as `.{}` does not create a scope. A typed literal with positional values, one of them a cast, is shown below.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

```jai
KEYBDINPUT.{0, cast(u16)bind_scan, flags, 0, null}
```

When a declaration fixes the type, the braces need no leading dot. Braces without the dot are also valid on the right of an assignment and as a nested member initializer. They may also be the elements of an array literal.<sup>[\[8\]](#ref-8)</sup>

### Fields

A struct literal may omit the member names, in which case its values are assigned to the members in member order, so each value's position determines its member. Alternatively, a field may be named by a dot placed before its name, followed by its value, and named fields may appear in any order. A literal may assign values to only some members, and each value is stored in its own member's slot. A nested struct field can itself be set by a struct literal.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

### Types

The compiler derives a struct literal's type from the struct type it is paired with, then checks the literal against that type. The syntax does not infer from context whether a literal is meant for `v2` or `v3`. A literal with no written type may be passed as a procedure argument, and the compiler may test it against that procedure's overloads. A struct literal can remain unresolved until its type is bound. Compile-time code cannot inspect the type of an anonymous struct literal.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

### Constant values

When every data value in a struct literal is constant, the literal is a compile-time constant. A literal with nonconstant members is valid only in imperative code. The expression preceding the braces must be constant-evaluable and must designate a type whose members are known during compilation. An expression inside a struct literal cannot be arbitrary.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

### Errors

The rules for naming members in a struct literal are stricter than those for naming procedure parameters. A struct literal that does not match its expected type may be accepted without an error. While type-checking the literal, the compiler cannot decide whether to report that mismatch.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

## Array literals

### Forms

An untyped array literal takes the form `[a, b, c]`, with no leading dot. An untyped literal can initialise a typed constant. The older form `.[a, b, c]` with a leading dot is dropped from newer Jai; jaic still accepts it.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

An array literal can be an element of a typed struct literal, and an array of typed struct literals keeps its type prefix while the struct literals inside it omit the dot. A typed array literal keeps its type before the dot, as in this declaration.<sup>[\[25\]](#ref-25)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[27\]](#ref-27)</sup>

```jai
typelist := string.["url/url", "text/uri-list", "text/plain", "application/octet-stream"];
```

A dynamic array is declared by the `[..]` form. That form takes the element type after the brackets, as in this declaration.<sup>[\[28\]](#ref-28)</sup>

```jai
moves: [..] string;
```

### Elements

Each value in an array literal is a constant of the element type, and array literals are flat, so they cannot recurse into a tree. The compiler derives an array literal's type from its elements by type-checking them, and it type-checks the literal while resolving whether types match. Array literals with non-constant values were unsupported in Jai; jaic accepts them in imperative code. A literal with fewer elements than the required size is an error.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

### Overloads

If several overloads accept arrays and the literal's type does not tell them apart, the compiler may require an explicit type for the literal. An array literal whose first element is a procedure type is parsed correctly. An array literal can stay unresolved until the compiler binds its type.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[18\]](#ref-18)</sup>

## Storage of literals

A struct literal whose address is taken, as in `*Vector4.{}`, gives a pointer to writable storage. Each evaluation of the expression builds a new literal, so a write through the pointer never shows in a later evaluation, and two such expressions never share storage. Array literals are allocated in writable global data, with the compiler setting their base address. They are not kept in the read-only data section.<sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup>

## Default values

### Member defaults

Default values can be given for any of a struct's members, and they may mix [`true`](Specification-Types#booleans) and [`false`](Specification-Types#booleans). Structs with different default values are different types. A member's default is written with `:=` in the struct declaration, and those initial values apply when the struct is initialized, so no separate initialization step is needed.<sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup>

### Initialization

A struct's memory is zeroed by default. Each member is initialized by default unless it is marked uninitialized. A generated initializer sets the declared default values, constants included, when a struct is initialized. A struct initialized with `dummy` takes the struct's default values.<sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup>

A whole struct can be cleared, after which individual members can be assigned values. A value declared with `= ---` is left uninitialized, and no default applies to it, as in this declaration.<sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup>

```jai
component: [2] float = ---;
```

An initializer consists of static values, so evaluating it needs no runtime code. A type initializer can describe data that is copied as a memory block from static data instead of executing arbitrary code. Default initializers assign their struct field on their own whenever the struct is initialized. Pointers are dereferenced automatically inside default initializers.<sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup>

## See also

- [Structs](Specification-Structs)
- [Struct members and access](Specification-Struct-members-and-access)
- [Struct layout and data layout](Specification-Struct-layout-and-data-layout)
- [Constructors and destructors](Specification-Constructors-and-destructors)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:20:26](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=4826s)
2. <a id="ref-2"></a>[Counter-Strike Watch Party (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:48:48](https://www.youtube.com/watch?v=_gjMXkO3v40&t=6528s)
3. <a id="ref-3"></a>[Discussion: Puzzle Game Movement Systems, with Sean Barrett. (Jonathan Blow, 2020), at 2:18:50](https://www.youtube.com/watch?v=_tMb7OS2TOU&t=8330s)
4. <a id="ref-4"></a>[Jai programming - hunting bugs in my gaming tooling \[live 2025-02-02\] (Valigo, 2025), at 3:26:57](https://www.youtube.com/watch?v=6NlSkpkCct0&t=12417s)
5. <a id="ref-5"></a>[Discussion with Casey Muratori about how easy precedence is... (Jonathan Blow, 2024), at 2:25:23](https://www.youtube.com/watch?v=fIPO4G42wYE&t=8723s)
6. <a id="ref-6"></a>[Discussion with Casey Muratori about how easy precedence is... (Jonathan Blow, 2024), at 2:26:24](https://www.youtube.com/watch?v=fIPO4G42wYE&t=8784s)
7. <a id="ref-7"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:31:33](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=9093s)
8. <a id="ref-8"></a>[beta 3 and remove extra dot syntax (Dan Bechard, 2026)](https://github.com/dbechrd/jai-3d/commit/07d0c92655b3402727c5d78b7bbf9c75eb4744be)
9. <a id="ref-9"></a>[Macrodata Refinement (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:22:57](https://www.youtube.com/watch?v=0CU_f43ETD8&t=1377s)
10. <a id="ref-10"></a>[PONG from scratch in JAI #1 (AndreHerman, 2026), at 0:45:40](https://www.youtube.com/watch?v=LZ0GZU7mcwc&t=2740s)
11. <a id="ref-11"></a>[Writing Text Editor (Tsoding Daily, 2021), at 1:11:21](https://www.youtube.com/watch?v=2UY_Am-Q-oI&t=4281s)
12. <a id="ref-12"></a>[Discussion with Casey Muratori about how easy precedence is... (Jonathan Blow, 2024), at 2:25:31](https://www.youtube.com/watch?v=fIPO4G42wYE&t=8731s)
13. <a id="ref-13"></a>[Programming: Compiler Stuff: struct literals? (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:04:55](https://www.youtube.com/watch?v=CnFF_G8wvjM&t=295s)
14. <a id="ref-14"></a>[PONG from scratch in JAI #1 (AndreHerman, 2026), at 0:46:00](https://www.youtube.com/watch?v=LZ0GZU7mcwc&t=2760s)
15. <a id="ref-15"></a>[Harvey Dent, can we trust him? (5) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:54:05](https://www.youtube.com/watch?v=zv-5ws7uZjA&t=17645s)
16. <a id="ref-16"></a>[Harvey Dent, can we trust him? (12) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:03:05](https://www.youtube.com/watch?v=TamWO0cYRzk&t=3785s)
17. <a id="ref-17"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:17:41](https://www.youtube.com/watch?v=TpulrP96Dls&t=8261s)
18. <a id="ref-18"></a>[Delivering Value to the People (also tea) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:42:50](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=9770s)
19. <a id="ref-19"></a>[Webdev in Jai (Tsoding Daily, 2026), at 0:17:38](https://www.youtube.com/watch?v=VNxeSUXz0aE&t=1058s)
20. <a id="ref-20"></a>[Macrodata Refinement (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:22:56](https://www.youtube.com/watch?v=0CU_f43ETD8&t=1376s)
21. <a id="ref-21"></a>[Discussion with Casey Muratori about how easy precedence is... (Jonathan Blow, 2024), at 2:25:43](https://www.youtube.com/watch?v=fIPO4G42wYE&t=8743s)
22. <a id="ref-22"></a>[Refactoring portions of the code generator. (Jonathan Blow, 2019), at 0:29:32](https://www.youtube.com/watch?v=ndRrSGttlus&t=1772s)
23. <a id="ref-23"></a>[Compilerrrrr (UNOFFICIAL Jonathan Blow stream archive, 2026), at 0:04:28](https://www.youtube.com/watch?v=Ay_Ns5XV6Eg&t=268s)
24. <a id="ref-24"></a>[Pressing keys on computer keyboard. (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:06:08](https://www.youtube.com/watch?v=H8-V7KYINBk&t=368s)
25. <a id="ref-25"></a>[Array syntax (yanchith, 2026)](https://github.com/yanchith/editor/commit/56877936ee3ff0e06c9481315d86ae18186e6c8a)
26. <a id="ref-26"></a>[Value. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:37:57](https://www.youtube.com/watch?v=-RgLfd4PuuM&t=9477s)
27. <a id="ref-27"></a>[Bananas: Resurrections (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:21:13](https://www.youtube.com/watch?v=rJ_8Kj_VcqE&t=12073s)
28. <a id="ref-28"></a>[Magical Soda Incantation Cam + pwning boxes (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:51:53](https://www.youtube.com/watch?v=AtxAqgH8JWU&t=6713s)
29. <a id="ref-29"></a>[r/Jai threads (DustinGadal, 2023)](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7yhgr7/)
30. <a id="ref-30"></a>[Compiler, short stream? (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:17:49](https://www.youtube.com/watch?v=HuYK8V_tWjI&t=1069s)
31. <a id="ref-31"></a>[Delivering Value to the People (also tea) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:07:30](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=4050s)
32. <a id="ref-32"></a>[Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:47:34](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=6454s)
33. <a id="ref-33"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:03:56](https://www.youtube.com/watch?v=hx8laU_uyB4&t=11036s)
34. <a id="ref-34"></a>[Delivering Value to the People (also tea) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:24:11](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=8651s)
35. <a id="ref-35"></a>[Making Value for the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:10:40](https://www.youtube.com/watch?v=BdpCscUNxo4&t=11440s)
36. <a id="ref-36"></a>[hywlzx/breakout-jai, game.jai:43](https://github.com/hywlzx/breakout-jai/blob/aa938ca319a45e5d42c3495b01a802fa3e4d4f45/game.jai#L43)
37. <a id="ref-37"></a>[Finishing + Documenting Compiler Stuff in a Starbucks, Yay (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:30:31](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=12631s)
38. <a id="ref-38"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:23:34](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=8614s)
39. <a id="ref-39"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:54:14](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=3254s)
40. <a id="ref-40"></a>[Let's write some silly obvious documentation before bed time (where did today go????) (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:00:03](https://www.youtube.com/watch?v=aErSnexe3zA&t=3603s)
41. <a id="ref-41"></a>[#if JACKASS (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:30:32](https://www.youtube.com/watch?v=JTF41bSQmuE&t=5432s)
42. <a id="ref-42"></a>[Space invaders from scratch - sprite system - part 2 (in JAI) (AndreHerman, 2026), at 0:45:10](https://www.youtube.com/watch?v=SVCtOPtlBkY&t=2710s)
43. <a id="ref-43"></a>[Overhead Mappy (UNOFFICIAL Jonathan Blow stream archive, 2024), at 0:25:04](https://www.youtube.com/watch?v=BGH_37f81v0&t=1504s)
44. <a id="ref-44"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:30:26](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1826s)
45. <a id="ref-45"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 2:14:36](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=8076s)
46. <a id="ref-46"></a>[Constructors, Destructors (Jonathan Blow, 2017), at 0:16:50](https://www.youtube.com/watch?v=8C6zuDDGU2w&t=1010s)
47. <a id="ref-47"></a>[Programming: Ocean Antics (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:30:46](https://www.youtube.com/watch?v=0lzLYyagy20&t=12646s)
48. <a id="ref-48"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:58:18](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=7098s)
49. <a id="ref-49"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:12:54](https://www.youtube.com/watch?v=9nx08aBjG5s&t=7974s)
50. <a id="ref-50"></a>[Making GAINS. (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:32:19](https://www.youtube.com/watch?v=pmhJV0HTvpA&t=12739s)
51. <a id="ref-51"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:12:58](https://www.youtube.com/watch?v=9nx08aBjG5s&t=7978s)
52. <a id="ref-52"></a>[Compiler Progress Report + Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:17:35](https://www.youtube.com/watch?v=DAZ2naafvB4&t=4655s)
53. <a id="ref-53"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:04:36](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=7476s)
54. <a id="ref-54"></a>[Automatic error handling with crazy Jai metaprogramming (Valigo, 2025), at 1:16:25](https://www.youtube.com/watch?v=9k8m5KSc_yE&t=4585s)
55. <a id="ref-55"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 0:03:35](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=215s)

---

Source: [`docs/spec/structs/struct-initialization.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/structs/struct-initialization.md), published with its references linked.
