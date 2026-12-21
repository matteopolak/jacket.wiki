[Specification](Specification) › [Types](Specification#types) › Enums

Enum declarations, values, flags and `is_set`.

## Declaration

### Form and members

An enum takes the form of a name, `::`, the keyword `enum`, and a braced list of members. Each member ends with a semicolon, and members are written with the syntax of constant declarations. A member without an explicit value is numbered from the value of the preceding member, and the first member of an enum with no assigned values is zero. An enum's default is the member listed first. The following declaration has three members without explicit values, so they take the values 0, 1 and 2.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

```jai
Draw_Emitter_Mode :: enum {
    ABOVE_WATER;
    BELOW_WATER;
    OFFSCREEN;
}
```

### Underlying type

An underlying integer type may be written right after the `enum` keyword, as in `enum u8`. An enum's size and type are not determined by its members. An enum declared with a specific size checks whether each member value fits in that many bits. The following declaration sets the underlying type to `u8` and gives two members explicit values.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

```jai
Invader_Action :: enum u8 {
    FALLING_IN :: 0;
    POST_SPLINING :: 2;
}
```

### Member values

A member may be given an explicit integer value with `::`, and the integer can be hexadecimal, as in `0x2000`. Only integers may serve as member values, and a `u8`-typed expression is refused. A member may refer to an earlier member, while a reference to a later member may create a circular dependency. Inserting a member in the middle of an enum can change the implicit numbers that follow it, and this affects data that is serialized with those numbers. A final member called `NUM_VALUES` can be declared, giving the count of the enum's values.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

## Flag enums

### Flag declaration

An enum declared with `enum_flags` is a flags enum, and its members can be joined with the bitwise OR operator. The keyword may be followed by an underlying integer type, as in `enum_flags u16`, and members are assigned with `::` in the same way as in an enum. Members may be given hexadecimal values, and a member may omit its value. The following declaration defines `All` as the bitwise OR of five members.<sup>[\[18\]](#ref-18)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

```jai
Shading_Flag :: enum_flags s32 {
    Emissive :: 1;
    Ambient :: 2;
    Direct :: 4;
    Diffuse :: 8;
    Specular :: 16;
    All :: Emissive | Ambient | Direct | Diffuse | Specular;
}
```

### Automatic values

When values are assigned automatically in an `enum_flags` declaration, each value is double the one before, so the values are powers of two. The compiler reports an error when automatic assignment follows a value that is not a single flag. Zero converts implicitly to every enum type, whereas other integers need an explicit cast to the flags type.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

### Printing and tests

Declaring an enum as flags changes how its values are printed. A flags value is printed as the set flags' names separated by `|`. Testing a flags value yields [`true`](Specification-Types#booleans) or [`false`](Specification-Types#booleans), so it works as a boolean.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup>

## Anonymous enums

An enumeration may be defined for a single variable without a name. Members of an anonymous enum declared inside a struct are visible within that struct's scope. Values of an anonymous enum enter the local scope with no [`using`](Specification-using#statements) statement needed. An anonymous enum type may be constructed and handed over by value in type-argument position.<sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

## Member access

### Member references

A member is written with a dot in front of its name, as in `.OFFSCREEN`. When the context makes the enum member clear, the enum type name may be omitted. Enum values are namespaced automatically, so they need no prefix. The body of an enum forms a scope in which every declaration is a constant of that enum type.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

### Unary dot

A unary dot before an enum identifier selects that enum value when the context fixes the enum type. The same form assigns an enum value without a type name. A comparison between an enum value and a specific enum type makes the compiler deduce the enum type of the value, provided the value belongs to that enum. If the enum type can be queried, a leading dot is enough to name the value. The following condition compares `x` with `.INTEGER`.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

```jai
if x == .INTEGER then { ... }
```

### Bare member names

Where the context fixes the enum type, a member can also be written without the dot. A bare name is a member only when nothing in scope has that name: a local, parameter, global, constant or import of the same spelling keeps its meaning. It works wherever `.NAME` does with a known enum type, including flag enums:

```jai
Cursor :: enum { ARROW; IBEAM; WAIT; }
Access :: enum_flags { READ; WRITE; }

set :: (c: Cursor, a: Access = READ) { }

main :: () {
    c: Cursor = ARROW;             // the declaration's type is `Cursor`
    set(IBEAM, READ | WRITE);      // arguments, defaults, overloads
    if c == WAIT { }               // comparisons and `case` labels
    cursors := Cursor.[ARROW, IBEAM];

    ARROW := Cursor.WAIT;          // from here `ARROW` is this variable
}
```

A name that is a member of no enum the context allows stays an unknown identifier. When it is a member of another enum in scope, the error says which one.

### Array indices

An enum value can index an array when its enum type is written fully qualified. The leading-dot form cannot be used as an array index. When the subscript type is an integer, a unary-dot value used as a subscript cannot be resolved, because the enum type is unknown.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup>

## Types and conversions

### Strictness

The representational type of an enum is its loose type, and enum values can be cast to it. A named enum is a strict type; it never converts to another type. Assigning the integer `10` to such an enum is a compile-time type mismatch error. The compiler can detect when one enum's value is used where a different enum is expected. The members of an unnamed enum are loosely typed integers, which lets the compiler infer a type for them when they are stored elsewhere.<sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup>

### Arithmetic and bool

With autocast, an integer added to an enum value yields the enum value it corresponds to. Without autocast, adding an integer to an enum is normally an error. Enum values do not currently convert to `bool`.<sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup>

## Iteration

The `enum values` form walks over an enumeration's values. An enum may also be iterated over to obtain its numerical values. An array that can be referenced is defined by the enum, so its member names can be printed.<sup>[\[56\]](#ref-56)</sup><sup>[\[57\]](#ref-57)</sup><sup>[\[58\]](#ref-58)</sup>

## Switch

Setting the `switch enum` flag causes unhandled enum cases to be reported. The report still happens when the switch includes a `default` branch.<sup>[\[59\]](#ref-59)</sup>

## Errors

### Ranges

A numeric value that exceeds the capacity of the enum's integer type is reported as an error. Zero is treated as in range by every enum value range check.<sup>[\[60\]](#ref-60)</sup><sup>[\[61\]](#ref-61)</sup><sup>[\[62\]](#ref-62)</sup>

### Invalid values and names

Referring to a member that the enum does not declare is reported as an error. An enum-typed value may hold a number that is not one of its declared members. A value of an enum type that is passed to code can fall outside the declared members.<sup>[\[42\]](#ref-42)</sup><sup>[\[63\]](#ref-63)</sup><sup>[\[64\]](#ref-64)</sup>

### Restrictions

Inside an enum body, a static [`#if`](Specification-Static-if#definition) is allowed, whereas macros are not. Enums nested inside another enum are treated as ill-defined, so the enum parser does not handle them. Members appended to an enum once dependent code is already compiling may produce undecidable results. Enums are not supported as tag unions.<sup>[\[65\]](#ref-65)</sup><sup>[\[66\]](#ref-66)</sup><sup>[\[67\]](#ref-67)</sup><sup>[\[68\]](#ref-68)</sup>

## See also

- [Types](Specification-Types)
- [Pointers](Specification-Pointers)
- [Arrays and slices](Specification-Arrays-and-slices)
- [Strings](Specification-Strings)
- [Unions and tagged unions](Specification-Unions-and-tagged-unions)
- [Casts and conversions](Specification-Casts-and-conversions)
- [Type inference](Specification-Type-inference)
- [Type information and reflection](Specification-Type-information-and-reflection)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[I Made Terraria In JAI (Programming Language) (Cakez, 2024), at 0:02:30](https://www.youtube.com/watch?v=YspUkfTY0dY&t=150s)
2. <a id="ref-2"></a>[Demo: enum\_flags, unions, anonymous structs (Jonathan Blow, 2018), at 0:01:22](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=82s)
3. <a id="ref-3"></a>[Compiler Debugging (Jonathan Blow, 2018), at 0:02:00](https://www.youtube.com/watch?v=wxiAeXGRw5g&t=120s)
4. <a id="ref-4"></a>[Learning Jai Programming (Episode 7 – Unions and Enums, 2026), at 0:30:17](https://www.youtube.com/watch?v=WCo58d1ou78&t=1817s)
5. <a id="ref-5"></a>[Compiler Progress Report + Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:54:38](https://www.youtube.com/watch?v=DAZ2naafvB4&t=3278s)
6. <a id="ref-6"></a>[Programming: Oceananigans (8) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:15:13](https://www.youtube.com/watch?v=wgBubNXQlZw&t=4513s)
7. <a id="ref-7"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:36:08](https://www.youtube.com/watch?v=hx8laU_uyB4&t=16568s)
8. <a id="ref-8"></a>[Prematurely optimizing left pad js (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:24:41](https://www.youtube.com/watch?v=l9XuWmbfFIM&t=1481s)
9. <a id="ref-9"></a>[Compiler Debugging (Jonathan Blow, 2017), at 0:48:13](https://www.youtube.com/watch?v=hQ8G6Kt2HBs&t=2893s)
10. <a id="ref-10"></a>[The Joy of Programming in Jai - Part 4: Flow Control (Nuno Afonso, 2020), at 0:02:08](https://www.youtube.com/watch?v=PVVXn1KVtts&t=128s)
11. <a id="ref-11"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:32:35](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=9155s)
12. <a id="ref-12"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:58:56](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=10736s)
13. <a id="ref-13"></a>[Bug Fix / Program\_Print work (Jonathan Blow, 2018), at 0:38:18](https://www.youtube.com/watch?v=izptPXizzmk&t=2298s)
14. <a id="ref-14"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:17:09](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=8229s)
15. <a id="ref-15"></a>[Compiler Debugging, maybe Optimization (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:05:10](https://www.youtube.com/watch?v=RkbarAgH0Ek&t=310s)
16. <a id="ref-16"></a>[Game Engine Programming: Particle System Features (Jonathan Blow, 2018), at 1:25:11](https://www.youtube.com/watch?v=bFY-aOPnqEI&t=5111s)
17. <a id="ref-17"></a>[New Rewind UI (streaming as long as it takes to get it done) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:07:38](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=11258s)
18. <a id="ref-18"></a>[UI Situation (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:53:48](https://www.youtube.com/watch?v=UZS406DpsHE&t=10428s)
19. <a id="ref-19"></a>[Jai game tools programming, Windows edition \[took a massive W\] (Valigo, 2025), at 5:28:50](https://www.youtube.com/watch?v=GOVgPaLyHE0&t=19730s)
20. <a id="ref-20"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:54:20](https://www.youtube.com/watch?v=US8eya3XYiQ&t=6860s)
21. <a id="ref-21"></a>[Harvey Dent, can we trust him? (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:05:09](https://www.youtube.com/watch?v=XJpDfu7zjYY&t=309s)
22. <a id="ref-22"></a>[Packaging Situation, plus Tea (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:51:44](https://www.youtube.com/watch?v=gi92IRhON5k&t=3104s)
23. <a id="ref-23"></a>[Demo: enum\_flags, unions, anonymous structs (Jonathan Blow, 2018), at 0:03:26](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=206s)
24. <a id="ref-24"></a>[Compiler Progress Report + Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:41:52](https://www.youtube.com/watch?v=DAZ2naafvB4&t=2512s)
25. <a id="ref-25"></a>[Compiler Progress Report + Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:44:56](https://www.youtube.com/watch?v=DAZ2naafvB4&t=2696s)
26. <a id="ref-26"></a>[Demo: enum\_flags, unions, anonymous structs (Jonathan Blow, 2018), at 0:07:16](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=436s)
27. <a id="ref-27"></a>[Animation File Format (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:21:55](https://www.youtube.com/watch?v=wMiO8c-yN1I&t=8515s)
28. <a id="ref-28"></a>[Harvey Dent, can we trust him? (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:08:10](https://www.youtube.com/watch?v=XJpDfu7zjYY&t=490s)
29. <a id="ref-29"></a>[Thanksmorning Game Programming: Movement Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:47:37](https://www.youtube.com/watch?v=AHL-HjAbEJQ&t=6457s)
30. <a id="ref-30"></a>[No Engine GameDev. How I Design Tutorials. (Tsoding Daily, 2022), at 0:14:22](https://www.youtube.com/watch?v=kjF_YuLsPqo&t=862s)
31. <a id="ref-31"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:31:36](https://www.youtube.com/watch?v=u7twMK0W9Bg&t=5496s)
32. <a id="ref-32"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:33:42](https://www.youtube.com/watch?v=u7twMK0W9Bg&t=5622s)
33. <a id="ref-33"></a>[Demo: enum\_flags, unions, anonymous structs (Jonathan Blow, 2018), at 0:14:57](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=897s)
34. <a id="ref-34"></a>[Demo: enum\_flags, unions, anonymous structs (Jonathan Blow, 2018), at 0:17:18](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=1038s)
35. <a id="ref-35"></a>[Compiler / Thread Stuff (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:43:08](https://www.youtube.com/watch?v=x7bFnakoE5A&t=6188s)
36. <a id="ref-36"></a>[Programming: Oceananigans (8) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:15:34](https://www.youtube.com/watch?v=wgBubNXQlZw&t=4534s)
37. <a id="ref-37"></a>[Drilling Holes in the Ocean (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:15:53](https://www.youtube.com/watch?v=Ovan3HbYuW8&t=4553s)
38. <a id="ref-38"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:09:11](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=7751s)
39. <a id="ref-39"></a>[Improving Invaders (part 1) (Jonathan Blow, 2023), at 1:00:20](https://www.youtube.com/watch?v=As5XL0C4rR4&t=3620s)
40. <a id="ref-40"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:10:46](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=4246s)
41. <a id="ref-41"></a>[r/Jai threads (yanchith, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38mp3/)
42. <a id="ref-42"></a>[Compiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:48:10](https://www.youtube.com/watch?v=l5SQ-NdqWsY&t=2890s)
43. <a id="ref-43"></a>[Compiler Fixins (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:41:03](https://www.youtube.com/watch?v=HiXWDFa8oM8&t=2463s)
44. <a id="ref-44"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:09:02](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=7742s)
45. <a id="ref-45"></a>[Compiler Q\&A, September 2024 (UNOFFICIAL Jonathan Blow stream archive, 2024), at 2:33:21](https://www.youtube.com/watch?v=FljsIkD3f3I&t=9201s)
46. <a id="ref-46"></a>[Compiler Q\&A, September 2024 (UNOFFICIAL Jonathan Blow stream archive, 2024), at 2:33:26](https://www.youtube.com/watch?v=FljsIkD3f3I&t=9206s)
47. <a id="ref-47"></a>[Compiler Fixins (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:41:10](https://www.youtube.com/watch?v=HiXWDFa8oM8&t=2470s)
48. <a id="ref-48"></a>[Demo: Base language, compile-time execution (Jonathan Blow, 2014), at 0:17:24](https://www.youtube.com/watch?v=UTqZNujQOlA&t=1044s)
49. <a id="ref-49"></a>[Demo: Iteration and arrays, uninitialized values, enums (Jonathan Blow, 2014), at 0:48:42](https://www.youtube.com/watch?v=-UPFH0eWHEI&t=2922s)
50. <a id="ref-50"></a>[Livestream: Application Programming: Menu (Jonathan Blow, 2017), at 2:13:15](https://www.youtube.com/watch?v=AAFkdrP1CHQ&t=7995s)
51. <a id="ref-51"></a>[Demo: Base language, compile-time execution (Jonathan Blow, 2014), at 0:17:10](https://www.youtube.com/watch?v=UTqZNujQOlA&t=1030s)
52. <a id="ref-52"></a>[Demo: Iteration and arrays, uninitialized values, enums (Jonathan Blow, 2014), at 0:49:03](https://www.youtube.com/watch?v=-UPFH0eWHEI&t=2943s)
53. <a id="ref-53"></a>[Demo: enum\_flags, unions, anonymous structs (Jonathan Blow, 2018), at 0:02:05](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=125s)
54. <a id="ref-54"></a>[Compiler Progress Report + Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:40:18](https://www.youtube.com/watch?v=DAZ2naafvB4&t=2418s)
55. <a id="ref-55"></a>[Game Engine Programming: Drop-Down Console, part 5 (Jonathan Blow, 2017), at 0:14:07](https://www.youtube.com/watch?v=DTU8jtgUq3Y&t=847s)
56. <a id="ref-56"></a>[Immediate Mode Shortcuts System (Tsoding Daily, 2026), at 0:27:51](https://www.youtube.com/watch?v=0toGj487cpA&t=1671s)
57. <a id="ref-57"></a>[Learning Jai Programming– Episode 9 | Loops, Reflection \& Type Information (Steven McCauley, 2026), at 0:38:00](https://www.youtube.com/watch?v=zyq7kNx3SbQ&t=2280s)
58. <a id="ref-58"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:04:48](https://www.youtube.com/watch?v=CttIYXCUeVY&t=288s)
59. <a id="ref-59"></a>[New Library for Matching Patterns (Tsoding Daily, 2023), at 1:02:01](https://www.youtube.com/watch?v=B2VS_zeuTQ4&t=3721s)
60. <a id="ref-60"></a>[Prematurely optimizing left pad js (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:20:38](https://www.youtube.com/watch?v=l9XuWmbfFIM&t=4838s)
61. <a id="ref-61"></a>[Programming: Compiler Bug Hunt (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:49:14](https://www.youtube.com/watch?v=mQj2EYmQ7_c&t=2954s)
62. <a id="ref-62"></a>[Jai enterprizzze xml opengl edition part 3 \[live 2025-02-11\] (Valigo, 2025), at 1:12:34](https://www.youtube.com/watch?v=kv3vV9Fc1bU&t=4354s)
63. <a id="ref-63"></a>[Programming: Compiler Stuff: struct literals? (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:53:31](https://www.youtube.com/watch?v=CnFF_G8wvjM&t=3211s)
64. <a id="ref-64"></a>[Game Engine Programming Sound System Improvements (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:49:38](https://www.youtube.com/watch?v=-SWTRoDq2SI&t=6578s)
65. <a id="ref-65"></a>[Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:48:27](https://www.youtube.com/watch?v=y1iH90Q6AS0&t=6507s)
66. <a id="ref-66"></a>[Namespaces, using (Part 1) (Jonathan Blow, 2014), at 0:47:05](https://www.youtube.com/watch?v=GJhvmNgJFdQ&t=2825s)
67. <a id="ref-67"></a>[Programming: Compiler Stuff: struct literals? (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:50:04](https://www.youtube.com/watch?v=CnFF_G8wvjM&t=3004s)
68. <a id="ref-68"></a>[Finishing reading this long article ... then working on water stuff a bit. (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:50:13](https://www.youtube.com/watch?v=kh6_9Dp6UMw&t=10213s)

---

Source: [`docs/spec/types/enums.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/types/enums.md), published with its references linked.
