[Specification](Specification) › [Compile-time execution and metaprogramming](Specification#compile-time-execution-and-metaprogramming) › Directives and notes

Other `#` directives and `@` notes.

## Directives

Each directive is written as a `#` followed by a keyword. Directives take effect during compilation, and a directive can cause a procedure to be executed while the program is compiled.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

## Alignment

A declaration inside a struct body may carry `#align`, which aligns the struct's member fields, measured from the start of the struct. The argument to `#align` must be an integer, and the largest value it accepts is 4096. The example below passes a value greater than that limit.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

```jai
#align 1638234;
```

## Assertions

The `#assert` directive takes a condition. When the condition is false, the compiler rejects the build, and an assertion can appear inside a struct. Generic type parameters can be restricted by an assertion so that a parameter may take only a fixed pair of types. An assertion can compare the type of a value against a pointer type written with [`#type`](Specification-Procedure-declarations-and-bodies#declaration-syntax).<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

## Constructors and destructors

A struct takes one `#constructor` directive, which names the procedure used to construct it. Using a non-constant struct member inside a `#destructor` can produce an error. Returning a local value that has a destructor can cause that destructor to run on the returned local.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

## Compile-time checks

The `#compile_time` directive can be used as a condition that separates code running at compile time from other code. The example below runs its block only when the code is not running at compile time.<sup>[\[18\]](#ref-18)</sup>

```jai
if !#compile_time {
```

## Literal and byte directives

[`#char`](Specification-Lexical-structure#character-literals) expresses a character literal from a quoted string. A `#bytes` directive places the bytes it is given directly into the generated machine code.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

## Declaration directives

### Export and visibility

The `#program_export` directive marks a variable for export from the program. The `global` directive makes procedures public without separate header files or per-procedure visibility tags.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

### Parse and insertion

Using the parse directive yields a declaration inline. With `poke_name`, a binding appears in the target namespace exactly as though a declaration had been written there. `poke_name` also makes an operator overload available to a module that needs it.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

### Overlays and `#as` members

An `overlay` declaration overlays one struct member over another. `#overlay` places the overlaid field at the starting location of the named struct field, and it supports [`using`](Specification-using#statements).<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup>

```jai
#overlay (r) using vec: Vector4;
```

Within a struct, `#as using` declares a `using` member. A `#as` directive on a struct field lets the containing struct be implicitly treated as that field's type, as a `using` member does.<sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup>

```jai
#as using entity: Entity;
```

## Storage directives

The `no_reset` directive places data in an executable data segment that is not cleared, so values written at compile time remain in the runtime executable. Applying `no_reset` to a struct member produces a compiler error.<sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

## Enum completeness

Writing `#complete` before an [`if`](Specification-Control-flow#if-statements) that tests enum cases makes the compiler report an error for every enum value the branches leave out. The form below applies `#complete` to a comparison on `platform`.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup>

```jai
if #complete platform == { ... }
```

## Notes

### Syntax

A note is written as `@` followed by text, which is parsed as a string. The text ends at whitespace, or at a `)`, `]` or `}` that closes no bracket the note opened, so `@hidden)` ends a parameter list. A `(`, `[` or `{` inside the text starts a group that runs to its closing bracket, spaces included: `@note(hello world)` is one note with the text `note(hello world)`. A group must close on its line. `,` and `;` are part of the text: `@Slider,0,1,1` is one note, and `x := 1 @tag;` gives the note `tag;`, so write a space before a `,` or `;` that should end the statement or the list (the `note_ends_with_separator` lint warns). Notes are user-defined and not defined by the compiler.<sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

```jai
@v2
```

### Compile-time meaning

A note has no effect by itself. Metaprograms or runtime programs can search for notes and decide what to do based on them. At compile time, notes can be read through type information or through code structures that expose declarations.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

### Representation

At compile time, a note is represented as a string together with note flags, and those flags are always zero at present. Notes currently have a string structure, and string notes are not strongly typed.<sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup>

### Placement

Notes can be placed on any declaration, including struct members, and the parser recognizes them only in a few specific cases, with declarations as the main case. A note cannot be attached to a block. The parser does not currently accept a note on a function-call argument, and the compiler provides no way to attach notes to arbitrary expressions.<sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup>

### Struct and field notes

A field may carry several notes, and introspection can examine them so that code can act on each one. A struct note is stored as a string in the struct's notes array and is available at compile time. There is no syntax at present for adding notes to a struct that belongs to another file. The example below is an anonymous struct that carries two notes.<sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup>

```jai
struct @Gondar @Rezrov [ z := 42.0; ]
```

### Runtime availability

Notes attached to runtime type information are available at runtime when that type information is exported to the executable. Notes on local stack declarations are not available at runtime, and a note on a procedure declaration is visible only at compile time. Notes used to build runtime data structures are retained for runtime use when the compiler serializes them into the data segment.<sup>[\[56\]](#ref-56)</sup><sup>[\[57\]](#ref-57)</sup><sup>[\[58\]](#ref-58)</sup>

### Serialization

Serialization and deserialization both skip any struct field that carries the `@NoSerialize` note. The example below marks `wave_dir`, of type `Vector3`, as excluded from serialization.<sup>[\[59\]](#ref-59)</sup><sup>[\[60\]](#ref-60)</sup><sup>[\[61\]](#ref-61)</sup>

```jai
wave_dir: Vector3; @NoSerialize
```

## See also

- [Compile-time execution](Specification-Compile-time-execution)
- [Compile-time procedures](Specification-Compile-time-procedures)
- [#run](Specification-run)
- [#insert and body text](Specification-insert-and-body-text)
- [Static if](Specification-Static-if)
- [The metaprogram](Specification-The-metaprogram)
- [Compilation model and the default metaprogram](Specification-Compilation-model-and-the-default-metaprogram)
- [The Compiler module interface](Specification-The-Compiler-module-interface)
- [Plugins and test runners](Specification-Plugins-and-test-runners)
- [The compiler message loop](Specification-The-compiler-message-loop)
- [Workspaces](Specification-Workspaces)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[1. Jai Wednesday - Language Basics (UNOFFICIAL Abner Coimbre, 2019), at 1:08:05](https://www.youtube.com/watch?v=Q-nI_tn8b3M&t=4085s)
2. <a id="ref-2"></a>[r/Jai threads (C4p14in3, 2024)](https://www.reddit.com/r/Jai/comments/1b5k5w0/questions_on_directives/ktavngs/)
3. <a id="ref-3"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:40:09](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=6009s)
4. <a id="ref-4"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:40:17](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=6017s)
5. <a id="ref-5"></a>[Automatic error handling with crazy Jai metaprogramming (Valigo, 2025), at 2:26:21](https://www.youtube.com/watch?v=9k8m5KSc_yE&t=8781s)
6. <a id="ref-6"></a>[Learning Jai Programming (Episode 7 – Unions and Enums, 2026), at 0:09:44](https://www.youtube.com/watch?v=WCo58d1ou78&t=584s)
7. <a id="ref-7"></a>[Compiler Stuff (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:11:41](https://www.youtube.com/watch?v=shLeQC6KCnI&t=15101s)
8. <a id="ref-8"></a>[Compiler Stuff (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:11:49](https://www.youtube.com/watch?v=shLeQC6KCnI&t=15109s)
9. <a id="ref-9"></a>[New Rewind UI (streaming as long as it takes to get it done) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:08:44](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=11324s)
10. <a id="ref-10"></a>[constexpr == fix, #assert fix, #if fix (Jonathan Blow, 2018), at 1:26:46](https://www.youtube.com/watch?v=kHmbabcL-is&t=5206s)
11. <a id="ref-11"></a>[New Rewind UI (streaming as long as it takes to get it done) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 5:51:38](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=21098s)
12. <a id="ref-12"></a>[UI Situation (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:05:04](https://www.youtube.com/watch?v=2TR3N6KxurQ&t=7504s)
13. <a id="ref-13"></a>[Super Stream Sunday: Launcher Box (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:33:36](https://www.youtube.com/watch?v=FduMy4UB9yA&t=9216s)
14. <a id="ref-14"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:36:55](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=2215s)
15. <a id="ref-15"></a>[Serious lambda refactor, part 2 (Jonathan Blow, 2018), at 2:06:36](https://www.youtube.com/watch?v=UN87eFGPODE&t=7596s)
16. <a id="ref-16"></a>[Serious lambda refactor, part 2 (Jonathan Blow, 2018), at 0:25:08](https://www.youtube.com/watch?v=UN87eFGPODE&t=1508s)
17. <a id="ref-17"></a>[Serious lambda refactor, part 2 (Jonathan Blow, 2018), at 0:31:22](https://www.youtube.com/watch?v=UN87eFGPODE&t=1882s)
18. <a id="ref-18"></a>[Treemap Viewer, part 3 (Jonathan Blow, 2023), at 4:44:47](https://www.youtube.com/watch?v=DN6kY5iH8ys&t=17087s)
19. <a id="ref-19"></a>[Game Engine Programming: Console commands, Cool metaprogramming (Jonathan Blow, 2017), at 0:36:49](https://www.youtube.com/watch?v=N2UdveBwWY4&t=2209s)
20. <a id="ref-20"></a>[r/Jai threads (DustinGadal, 2023)](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7yhgr7/)
21. <a id="ref-21"></a>[Release Date Announced! Fun Time Stream. (UNOFFICIAL Jonathan Blow stream archive, 2026), at 0:12:02](https://www.youtube.com/watch?v=y5FLGBioDGw&t=722s)
22. <a id="ref-22"></a>[Demo: Renamers, Static If (Jonathan Blow, 2017), at 0:25:30](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=1530s)
23. <a id="ref-23"></a>[Compiler: Big Structural Changes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:45:53](https://www.youtube.com/watch?v=1PhTtrRfnW8&t=13553s)
24. <a id="ref-24"></a>[r/Jai threads (DustinGadal, 2023), line 248](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/)
25. <a id="ref-25"></a>[Jonathan Blow on Why Jai Rejects Object-Oriented Programming (Jonathan Blow Clips, 2026), at 0:09:11](https://www.youtube.com/watch?v=pnji65P5vCk&t=551s)
26. <a id="ref-26"></a>[Bootstrapping my Jai OpenGL loader \[live 2025-02-27\] (Valigo, 2025), at 1:05:50](https://www.youtube.com/watch?v=nP0m1KVsYLQ&t=3950s)
27. <a id="ref-27"></a>[Compilerino (UNOFFICIAL Jonathan Blow stream archive, 2026), at 0:44:46](https://www.youtube.com/watch?v=Kr4UJDJ6Zic&t=2686s)
28. <a id="ref-28"></a>[r/Jai threads (s0litar1us, 2026)](https://www.reddit.com/r/Jai/comments/1s4srr8/does_jai_have_anything_like_bit_fields_or_bit_sets/od43n5y/)
29. <a id="ref-29"></a>[Value. (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:20:08](https://www.youtube.com/watch?v=hktA9XENKYc&t=4808s)
30. <a id="ref-30"></a>[Late Night Overhead Map Club (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:19:38](https://www.youtube.com/watch?v=1_xdU-aa8m4&t=4778s)
31. <a id="ref-31"></a>[r/Jai threads (s0litar1us, 2025)](https://www.reddit.com/r/Jai/comments/1i2vpg2/how_is_polymorphism_done_in_jai/m7l1h8k/)
32. <a id="ref-32"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:47:25](https://www.youtube.com/watch?v=3GxLxfmMOc0&t=2845s)
33. <a id="ref-33"></a>[Super Morning-O Bros. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:02:06](https://www.youtube.com/watch?v=fkVtnk9Zg88&t=126s)
34. <a id="ref-34"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:42:56](https://www.youtube.com/watch?v=3GxLxfmMOc0&t=2576s)
35. <a id="ref-35"></a>[Learning Jai Programming – Episode 8 | Conditional Statements (Steven McCauley, 2026), at 0:18:03](https://www.youtube.com/watch?v=Fb-a8ZUVxoQ&t=1083s)
36. <a id="ref-36"></a>[Integrating more OpenGL - live Jai programming (Valigo, 2025), at 2:55:25](https://www.youtube.com/watch?v=uuQE4qBPPNw&t=10525s)
37. <a id="ref-37"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:20:30](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=1230s)
38. <a id="ref-38"></a>[r/Jai threads (DustinGadal, 2023)](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ybr10/)
39. <a id="ref-39"></a>[Final Miami Bugsnax (for now???) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:08:40](https://www.youtube.com/watch?v=nP0c0k-7aAM&t=520s)
40. <a id="ref-40"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:58:18](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=10698s)
41. <a id="ref-41"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:47:08](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=2828s)
42. <a id="ref-42"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:58:09](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=10689s)
43. <a id="ref-43"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:09:47](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=4187s)
44. <a id="ref-44"></a>[Final Miami Bugsnax (for now???) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:08:52](https://www.youtube.com/watch?v=nP0c0k-7aAM&t=532s)
45. <a id="ref-45"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:15:01](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=4501s)
46. <a id="ref-46"></a>[Compiler Q\&A, September 2024 (UNOFFICIAL Jonathan Blow stream archive, 2024), at 1:14:24](https://www.youtube.com/watch?v=FljsIkD3f3I&t=4464s)
47. <a id="ref-47"></a>[Programming: More nuggets. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:14:57](https://www.youtube.com/watch?v=jb_pncLuNnM&t=8097s)
48. <a id="ref-48"></a>[Game Engine Programming: Console commands, Cool metaprogramming (Jonathan Blow, 2017), at 3:19:30](https://www.youtube.com/watch?v=N2UdveBwWY4&t=11970s)
49. <a id="ref-49"></a>[Final Miami Bugsnax (for now???) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:03:42](https://www.youtube.com/watch?v=nP0c0k-7aAM&t=222s)
50. <a id="ref-50"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:05:10](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=3910s)
51. <a id="ref-51"></a>[Macrodata Refinement (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:06:16](https://www.youtube.com/watch?v=0CU_f43ETD8&t=7576s)
52. <a id="ref-52"></a>[Learning Jai Programming– Episode 9 | Loops, Reflection \& Type Information (Steven McCauley, 2026), at 0:46:53](https://www.youtube.com/watch?v=zyq7kNx3SbQ&t=2813s)
53. <a id="ref-53"></a>[Learning Jai Programming– Episode 9 | Loops, Reflection \& Type Information (Steven McCauley, 2026), at 0:46:43](https://www.youtube.com/watch?v=zyq7kNx3SbQ&t=2803s)
54. <a id="ref-54"></a>[Livestream: Hotloaded Variable-Tweak File (Jonathan Blow, 2017), at 2:04:16](https://www.youtube.com/watch?v=Fl3CV7L6faQ&t=7456s)
55. <a id="ref-55"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:52:37](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=3157s)
56. <a id="ref-56"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:20:21](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=1221s)
57. <a id="ref-57"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:04:27](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=7467s)
58. <a id="ref-58"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:45:40](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=2740s)
59. <a id="ref-59"></a>[River Diversion stuff (hope I don't get raided by EPA agent Walter Peck) (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:50:04](https://www.youtube.com/watch?v=Dqb2nOGsljw&t=3004s)
60. <a id="ref-60"></a>[Gist 179bc2b9de28ee75d60e698b0d6cc431 (unkn)](https://gist.github.com/179bc2b9de28ee75d60e698b0d6cc431)
61. <a id="ref-61"></a>[Late Night Overhead Map Club (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:18:58](https://www.youtube.com/watch?v=1_xdU-aa8m4&t=8338s)

---

Source: [`docs/spec/compile-time/directives.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/compile-time/directives.md), published with its references linked.
