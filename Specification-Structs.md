[Specification](Specification) › [Structs](Specification#structs) › Structs

Struct declarations, members, nesting, pointers to structs and comparison.

## Declaration

A struct type is introduced by a name, then `::`, then the keyword `struct`, followed by a braced body that holds the members. Structs take compile-time arguments. A semicolon after a struct declaration is accepted and has no effect. The word `struct` cannot serve as a variable name.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

## Members

Each member is written as a name, a colon, a type, and a semicolon. Several members of one type can be declared in a single declaration by separating their names with commas. The following struct has one member, `slides`, whose type is an array of pointers to `Slide`.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

```jai
Slideshow :: struct {
    slides: [] *Slide;
}
```

A struct has no private or protected members. Structs hold data and have no methods. A procedure declared in a struct body is a constant in the struct's scope: it is called as `Counter.double(4)`, takes no storage in an instance and gets no implicit `this`. Jai has no class construct separate from structs.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Pointers to structs

A member may have a pointer type, which is written with `*` before the type name. Applying a dereference to a pointer to a struct gives the struct value that the pointer refers to.<sup>[\[7\]](#ref-7)</sup><sup>[\[12\]](#ref-12)</sup>

## Nested and recursive structs

A struct may hold other structs as members, and one of its fields can be a pointer that points at the struct's own type. A struct cannot contain itself by value, because such a struct would have infinite size, so value recursion is not supported. A struct also cannot be declared inside itself, so an anonymous struct member that holds the outer type by value is rejected too.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

## Default values and initializers

A member may be declared with an inferred initializer, using `:=` in place of a type. A struct may also give its members default values. Running a struct's initializer also initializes the structs nested within it. The following line declares a member with an inferred initializer whose value is `-1.0`.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

```jai
sleep_countdown := -1.0;
```

## Struct values

A struct value can be declared with a struct name as its type. A struct value may be built with a literal that starts with a dot and lists values by position, which sets the struct's members from those values. The following literal supplies two positional values, the first of which is a call expression.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

```jai
.{lerp(line.x0, line.x1, t), line.y}
```

## Struct types and identity

Each struct declaration introduces a distinct struct type of its own, so two declarations with the same members are different types. Two struct types with the same name and members, declared in different modules, are also different types. Two struct types are compatible only if they are one and the same type. Struct descriptions written separately are not the same type by default, even if they look alike.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

## Anonymous structs

A struct type can be written with no name attached, and a variable can take such a type directly. A generated struct can be given a type through type inference even when that type cannot be named in the source. A struct is a first-class value, and it may exist unattached to any declaration.<sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

The names of an anonymous struct placed in another scope become visible in that scope through [`using`](Specification-using#statements). A variable declared inside an anonymous struct belongs to that struct, and its name is linked into the enclosing struct. A struct converts implicitly to the anonymous member it holds.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

## Struct scope and body

Declaring a struct sets up a scope. The struct itself stands for data that may come to exist, not for data already present in the program. A name declared at the top level can be used inside a struct declaration as if it were declared there. Because struct bodies have no fixed order, members may refer to one another freely.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup>

## Statements in a struct body

Statements in a struct body may assign to members without declaring anything. A `static if` is also accepted as a statement in a struct scope. An [`assert`](Specification-Control-flow#assert) may appear inside a struct. Within a struct declaration, an [`if`](Specification-Control-flow#if-statements) branch decides which members are added or removed. It is an error when an assignment inside a struct declaration refers to a variable, because the value must be constant.<sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup>

## Modifying structs

Adding members to a struct that already exists is not permitted: declaring the same name again is an error. At present, a metaprogram is unable to alter what a struct body contains.<sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

## Empty structs

Empty struct declarations are allowed. An empty struct reference can be neither dereferenced nor used to produce an address.<sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

## Non-instantiable structs

A struct that cannot be instantiated, such as a polymorphic struct named without its arguments, is rejected when a variable of it is declared.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup>

## Comparison

Applying `==` to a struct or to an array is reported as an error by the compiler, so equality comparison with `==` is not supported for structs or arrays at present.<sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup>

## Type information

A struct's type information also lists its constant members, flagged `.CONSTANT`. The `type info struct` form lists a struct's members with their names and types. The type information structures stand for every type a program can express, and no new types can be made while the program runs. Unless it is stored in its own data, a struct carries no type information.<sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup>

## See also

- [Struct members and access](Specification-Struct-members-and-access)
- [Struct literals and initialization](Specification-Struct-literals-and-initialization)
- [Struct layout and data layout](Specification-Struct-layout-and-data-layout)
- [Constructors and destructors](Specification-Constructors-and-destructors)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[I Made Terraria In JAI (Programming Language) (Cakez, 2024), at 0:02:41](https://www.youtube.com/watch?v=YspUkfTY0dY&t=161s)
2. <a id="ref-2"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:16:20](https://www.youtube.com/watch?v=US8eya3XYiQ&t=4580s)
3. <a id="ref-3"></a>[Q\&A: enum\_flags, unions, anonymous structs (Jonathan Blow, 2018), at 0:10:43](https://www.youtube.com/watch?v=TZYfMzh3hTQ&t=643s)
4. <a id="ref-4"></a>[Late Night Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:16:17](https://www.youtube.com/watch?v=RqpU14TBDHM&t=977s)
5. <a id="ref-5"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:06:06](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=366s)
6. <a id="ref-6"></a>[Editing Text Files (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:51:49](https://www.youtube.com/watch?v=eGAFLhOEH48&t=3109s)
7. <a id="ref-7"></a>[Slideshow Program, part 2: Input Handling, File Format, Text and Background Colors (Jonathan Blow, 2017), at 0:03:17](https://www.youtube.com/watch?v=H-QUTUyje1k&t=197s)
8. <a id="ref-8"></a>[Treemap Viewer, part 3 (Jonathan Blow, 2023), at 3:33:00](https://www.youtube.com/watch?v=DN6kY5iH8ys&t=12780s)
9. <a id="ref-9"></a>[The Joy of Programming in Jai - Part 6: Complex Types (Nuno Afonso, 2020), at 0:04:07](https://www.youtube.com/watch?v=x_WxWBoZ-IE&t=247s)
10. <a id="ref-10"></a>[ChowDSP Coding Livestream #5 (Plugin Development with Jai) (The Audio Programmer, 2023), at 0:08:38](https://www.youtube.com/watch?v=Vv_mqSe2dnQ&t=518s)
11. <a id="ref-11"></a>[Game Engine Programming: Editor UI Work 2, Animation Tweaks 1 (Jonathan Blow, 2018), at 1:51:08](https://www.youtube.com/watch?v=vUtIM9k7CLg&t=6668s)
12. <a id="ref-12"></a>[Learning Jai Programming (Episode 7 – Unions and Enums, 2026), at 0:07:01](https://www.youtube.com/watch?v=WCo58d1ou78&t=421s)
13. <a id="ref-13"></a>[Compiler: Let's Documenting! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:28:21](https://www.youtube.com/watch?v=cmvLQWdukh0&t=5301s)
14. <a id="ref-14"></a>[Learning Jai Programming – Episode 6 | Structs, Pointers, Linked Lists \& #as (Steven McCauley, 2026), at 0:58:23](https://www.youtube.com/watch?v=PSJO-tM05eU&t=3503s)
15. <a id="ref-15"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:22:37](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=4957s)
16. <a id="ref-16"></a>[Compiler Cleanups and Restructurings (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:25:07](https://www.youtube.com/watch?v=_YoS6DXR8DU&t=8707s)
17. <a id="ref-17"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:31:59](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=9119s)
18. <a id="ref-18"></a>[Compiler: Let's Documenting! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:28:24](https://www.youtube.com/watch?v=cmvLQWdukh0&t=5304s)
19. <a id="ref-19"></a>[River Diversion stuff (hope I don't get raided by EPA agent Walter Peck) (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:14:16](https://www.youtube.com/watch?v=Dqb2nOGsljw&t=8056s)
20. <a id="ref-20"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:11:55](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=4315s)
21. <a id="ref-21"></a>[Demo: Iteration and arrays, uninitialized values, enums (Jonathan Blow, 2014), at 0:12:49](https://www.youtube.com/watch?v=-UPFH0eWHEI&t=769s)
22. <a id="ref-22"></a>[Improving Invaders (part 1) (Jonathan Blow, 2023), at 2:34:57](https://www.youtube.com/watch?v=As5XL0C4rR4&t=9297s)
23. <a id="ref-23"></a>[#if JACKASS (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:30:22](https://www.youtube.com/watch?v=JTF41bSQmuE&t=5422s)
24. <a id="ref-24"></a>[Morning Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:33:12](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=1992s)
25. <a id="ref-25"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:50:02](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=6602s)
26. <a id="ref-26"></a>[Compiler Progress Report + Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:54:03](https://www.youtube.com/watch?v=DAZ2naafvB4&t=3243s)
27. <a id="ref-27"></a>[Demo: enum\_flags, unions, anonymous structs (Jonathan Blow, 2018), at 0:15:39](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=939s)
28. <a id="ref-28"></a>[Demo: enum\_flags, unions, anonymous structs (Jonathan Blow, 2018), at 0:23:48](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=1428s)
29. <a id="ref-29"></a>[Livestream: Metaprogramming Use Case: Command-Line Argument Parsing, part 2 (Jonathan Blow, 2019), at 0:17:07](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=1027s)
30. <a id="ref-30"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:48:40](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=2920s)
31. <a id="ref-31"></a>[Compiler Cleanups and Restructurings (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:05:35](https://www.youtube.com/watch?v=wMj36Y8yu_k&t=335s)
32. <a id="ref-32"></a>[Jonathan Blow sips Golden Monkey and talks gamedev (Wookash Podcast, 2026), at 2:10:55](https://www.youtube.com/watch?v=1blhmslxkWg&t=7855s)
33. <a id="ref-33"></a>[Data-Oriented Demo: SOA, composition (Jonathan Blow, 2015), at 0:33:19](https://www.youtube.com/watch?v=ZHqFrNyLlpA&t=1999s)
34. <a id="ref-34"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:11:51](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=7911s)
35. <a id="ref-35"></a>[Programming Language Beta Q\&A, January 2023 (Jonathan Blow, 2023), at 0:16:25](https://www.youtube.com/watch?v=TtHS9sZwvL4&t=985s)
36. <a id="ref-36"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:18:44](https://www.youtube.com/watch?v=5B0q3yi2jzY&t=4724s)
37. <a id="ref-37"></a>[constexpr == fix, #assert fix, #if fix (Jonathan Blow, 2018), at 1:05:32](https://www.youtube.com/watch?v=kHmbabcL-is&t=3932s)
38. <a id="ref-38"></a>[Compiler Programming (6) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:30:40](https://www.youtube.com/watch?v=X6JC3JC8dyQ&t=5440s)
39. <a id="ref-39"></a>[Focus: A simple and fast text editor written in Jai (vblanco, 2023)](https://news.ycombinator.com/item?id=37368898)
40. <a id="ref-40"></a>[Night Time Compiler Crash Fixes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:19:07](https://www.youtube.com/watch?v=2DoZXOuuTXw&t=1147s)
41. <a id="ref-41"></a>[Compiler Pro Gramming: Pipeline Cleanup Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:40:27](https://www.youtube.com/watch?v=B_qyPi2UygA&t=6027s)
42. <a id="ref-42"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 8:32:24](https://www.youtube.com/watch?v=RWQhXr24vr8&t=30744s)
43. <a id="ref-43"></a>[What if Web was Just Simplier (Tsoding Daily, 2025), at 1:15:47](https://www.youtube.com/watch?v=5YSj7mAAQQ0&t=4547s)
44. <a id="ref-44"></a>[Making The Thing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:54:54](https://www.youtube.com/watch?v=1vzyU37VKFc&t=6894s)
45. <a id="ref-45"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:34:41](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=5681s)
46. <a id="ref-46"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:43:56](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=6236s)
47. <a id="ref-47"></a>[Late Night Compiler Fixprovements (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:45:39](https://www.youtube.com/watch?v=nnEyR5DleQs&t=6339s)
48. <a id="ref-48"></a>[Morning Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:59:44](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=10784s)
49. <a id="ref-49"></a>[Metaprogramming: SOA Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:20:31](https://www.youtube.com/watch?v=NUjsvUaB9jo&t=8431s)
50. <a id="ref-50"></a>[Systems programming On Linux with Jai, test runner edition (Valigo, 2025), at 2:25:56](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=8756s)
51. <a id="ref-51"></a>[Q\&A: Implicit Polymorphism, Stronger Type\_Info, Identifier Backslashes (Jonathan Blow, 2017), at 0:06:53](https://www.youtube.com/watch?v=-8yGl7jT8xM&t=413s)
52. <a id="ref-52"></a>[r/Jai threads (rehemiau, 2020)](https://www.reddit.com/r/Jai/comments/g9c0hb/compiler_lets_documenting/fpwit8r/)

---

Source: [`docs/spec/structs/structs.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/structs/structs.md), published with its references linked.
