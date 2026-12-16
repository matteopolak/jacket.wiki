Enum declarations, values, flags and `is_set`.

## Declaration

### Form and members

An enum takes the form of a name, `::`, the keyword `enum`, and a braced list of members. Each member ends with a semicolon, and members are written with the syntax of constant declarations. A member without an explicit value is numbered from the value of the preceding member, and the first member of an enum with no assigned values is zero. An enum's default is the member listed first. The following declaration has three members without explicit values, so they take the values 0, 1 and 2. <sup>[1](https://www.youtube.com/watch?v=YspUkfTY0dY&t=150s "cakez-2024-01-05-i-made-terraria-jai-programming-language, 0:02:30") [2](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=82s "jblow-2018-01-06-demo-enum-flags-unions-anonymous-structs, 0:01:22") [3](https://www.youtube.com/watch?v=wxiAeXGRw5g&t=120s "jblow-2018-01-07-compiler-debugging, 0:02:00") [4](https://www.youtube.com/watch?v=WCo58d1ou78&t=1817s "episode-7-unions-2026-11-24-learning-jai-programming, 0:30:17") [5](https://www.youtube.com/watch?v=DAZ2naafvB4&t=3278s "jblow-stream-2019-01-29-compiler-progress-report-demo, 0:54:38") [6](https://www.youtube.com/watch?v=wgBubNXQlZw&t=4513s "jblow-stream-2020-12-04-programming-oceananigans-8, 1:15:13")</sup>

```jai
Draw_Emitter_Mode :: enum {
    ABOVE_WATER;
    BELOW_WATER;
    OFFSCREEN;
}
```

### Underlying type

An underlying integer type may be written right after the `enum` keyword, as in `enum u8`. An enum's size and type are not determined by its members. An enum declared with a specific size checks whether each member value fits in that many bits. The following declaration sets the underlying type to `u8` and gives two members explicit values. <sup>[1](https://www.youtube.com/watch?v=hx8laU_uyB4&t=16568s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 4:36:08") [2](https://www.youtube.com/watch?v=l9XuWmbfFIM&t=1481s "jblow-stream-2019-09-04-prematurely-optimizing-left-pad-js-l9xuwmbffim, 0:24:41") [3](https://www.youtube.com/watch?v=hQ8G6Kt2HBs&t=2893s "jblow-2017-10-04-compiler-debugging, 0:48:13") [4](https://www.youtube.com/watch?v=PVVXn1KVtts&t=128s "nuno-afonso-2020-01-10-joy-programming-jai-part-4-flow, 0:02:08") [5](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=9155s "jblow-stream-2023-07-06-blowing-off-steam-by-working-stupid-yejcsohslr0, 2:32:35")</sup>

```jai
Invader_Action :: enum u8 {
    FALLING_IN :: 0;
    POST_SPLINING :: 2;
}
```

### Member values

A member may be given an explicit integer value with `::`, and the integer can be hexadecimal, as in `0x2000`. Only integers may serve as member values, and a `u8`-typed expression is refused. A member may refer to an earlier member, while a reference to a later member may create a circular dependency. Inserting a member in the middle of an enum can change the implicit numbers that follow it, and this affects data that is serialized with those numbers. A final member called `NUM_VALUES` can be declared, giving the count of the enum's values. <sup>[1](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=10736s "jblow-stream-2023-07-06-blowing-off-steam-by-working-stupid-yejcsohslr0, 2:58:56") [2](https://www.youtube.com/watch?v=izptPXizzmk&t=2298s "jblow-2018-01-07-bug-fix-program-print-work, 0:38:18") [3](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=8229s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 2:17:09") [4](https://www.youtube.com/watch?v=RkbarAgH0Ek&t=310s "jblow-stream-2019-01-29-compiler-debugging-maybe-optimization-1, 0:05:10") [5](https://www.youtube.com/watch?v=bFY-aOPnqEI&t=5111s "jblow-2018-09-23-game-engine-programming-particle-system-features, 1:25:11") [6](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=11258s "jblow-stream-2021-12-08-new-rewind-ui-streaming-as-long, 3:07:38")</sup>

## Flag enums

### Flag declaration

An enum declared with `enum_flags` is a flags enum, and its members can be joined with the bitwise OR operator. The keyword may be followed by an underlying integer type, as in `enum_flags u16`, and members are assigned with `::` in the same way as in an enum. Members may be given hexadecimal values, and a member may omit its value. The following declaration defines `All` as the bitwise OR of five members. <sup>[1](https://www.youtube.com/watch?v=UZS406DpsHE&t=10428s "jblow-stream-2022-03-13-ui-situation-uzs406dpshe, 2:53:48") [2](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=10736s "jblow-stream-2023-07-06-blowing-off-steam-by-working-stupid-yejcsohslr0, 2:58:56") [3](https://www.youtube.com/watch?v=GOVgPaLyHE0&t=19730s "valigo-2025-01-18-jai-game-tools-programming-windows-edition, 5:28:50") [4](https://www.youtube.com/watch?v=US8eya3XYiQ&t=6860s "jblow-stream-2026-06-25-delivering-value-people, 1:54:20") [5](https://www.youtube.com/watch?v=XJpDfu7zjYY&t=309s "jblow-stream-2021-07-28-harvey-dent-can-we-trust-him-xjpdfu7zjyy, 0:05:09") [6](https://www.youtube.com/watch?v=gi92IRhON5k&t=3104s "jblow-stream-2022-03-16-packaging-situation-plus-tea, 0:51:44")</sup>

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

When values are assigned automatically in an `enum_flags` declaration, each value is double the one before, so the values are powers of two. The compiler reports an error when automatic assignment follows a value that is not a single flag. Zero converts implicitly to every enum type, whereas other integers need an explicit cast to the flags type. <sup>[1](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=206s "jblow-2018-01-06-demo-enum-flags-unions-anonymous-structs, 0:03:26") [2](https://www.youtube.com/watch?v=DAZ2naafvB4&t=2512s "jblow-stream-2019-01-29-compiler-progress-report-demo, 0:41:52") [3](https://www.youtube.com/watch?v=DAZ2naafvB4&t=2696s "jblow-stream-2019-01-29-compiler-progress-report-demo, 0:44:56") [4](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=436s "jblow-2018-01-06-demo-enum-flags-unions-anonymous-structs, 0:07:16")</sup>

### Printing and tests

Declaring an enum as flags changes how its values are printed. A flags value is printed as the set flags' names separated by `|`. Testing a flags value yields `true` or `false`, so it works as a boolean. <sup>[1](https://www.youtube.com/watch?v=wMiO8c-yN1I&t=8515s "jblow-stream-2022-03-20-animation-file-format, 2:21:55") [2](https://www.youtube.com/watch?v=XJpDfu7zjYY&t=490s "jblow-stream-2021-07-28-harvey-dent-can-we-trust-him-xjpdfu7zjyy, 0:08:10") [3](https://www.youtube.com/watch?v=AHL-HjAbEJQ&t=6457s "jblow-stream-2020-01-08-thanksmorning-game-programming-movement-stuff, 1:47:37")</sup>

## Anonymous enums

An enumeration may be defined for a single variable without a name. Members of an anonymous enum declared inside a struct are visible within that struct's scope. Values of an anonymous enum enter the local scope with no `using` statement needed. An anonymous enum type may be constructed and handed over by value in type-argument position. <sup>[1](https://www.youtube.com/watch?v=kjF_YuLsPqo&t=862s "tsoding-daily-2022-09-19-no-engine-gamedev-how-i-design, 0:14:22") [2](https://www.youtube.com/watch?v=u7twMK0W9Bg&t=5496s "jblow-stream-2019-01-29-compiler-bug-fixin, 1:31:36") [3](https://www.youtube.com/watch?v=u7twMK0W9Bg&t=5622s "jblow-stream-2019-01-29-compiler-bug-fixin, 1:33:42") [4](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=897s "jblow-2018-01-06-demo-enum-flags-unions-anonymous-structs, 0:14:57") [5](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=1038s "jblow-2018-01-06-demo-enum-flags-unions-anonymous-structs, 0:17:18")</sup>

## Member access

### Member references

A member is written with a dot in front of its name, as in `.OFFSCREEN`. When the context makes the enum member clear, the enum type name may be omitted. Enum values are namespaced automatically, so they need no prefix. The body of an enum forms a scope in which every declaration is a constant of that enum type. <sup>[1](https://www.youtube.com/watch?v=x7bFnakoE5A&t=6188s "jblow-stream-2021-03-29-compiler-thread-stuff, 1:43:08") [2](https://www.youtube.com/watch?v=wgBubNXQlZw&t=4534s "jblow-stream-2020-12-04-programming-oceananigans-8, 1:15:34") [3](https://www.youtube.com/watch?v=Ovan3HbYuW8&t=4553s "jblow-stream-2025-02-07-drilling-holes-ocean, 1:15:53") [4](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=7751s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 2:09:11") [5](https://www.youtube.com/watch?v=As5XL0C4rR4&t=3620s "jblow-2023-05-09-improving-invaders, 1:00:20")</sup>

### Unary dot

A unary dot before an enum identifier selects that enum value when the context fixes the enum type. The same form assigns an enum value without a type name. A comparison between an enum value and a specific enum type makes the compiler deduce the enum type of the value, provided the value belongs to that enum. If the enum type can be queried, a leading dot is enough to name the value. The following condition compares `x` with `.INTEGER`. <sup>[1](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=4246s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by, 1:10:46") [2](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38mp3/ "reddit-2025-05-19-why-dont-jai-users-share-their-mt38mp3") [3](https://www.youtube.com/watch?v=l5SQ-NdqWsY&t=2890s "jblow-stream-2023-08-08-compiler, 0:48:10") [4](https://www.youtube.com/watch?v=HiXWDFa8oM8&t=2463s "jblow-stream-2021-03-22-compiler-fixins, 0:41:03") [5](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=7742s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by-kuemxj1hb4, 2:09:02")</sup>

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

An enum value can index an array when its enum type is written fully qualified. The leading-dot form cannot be used as an array index. When the subscript type is an integer, a unary-dot value used as a subscript cannot be resolved, because the enum type is unknown. <sup>[1](https://www.youtube.com/watch?v=FljsIkD3f3I&t=9201s "jblow-stream-2024-11-06-compiler-q-september-2024, 2:33:21") [2](https://www.youtube.com/watch?v=FljsIkD3f3I&t=9206s "jblow-stream-2024-11-06-compiler-q-september-2024, 2:33:26") [3](https://www.youtube.com/watch?v=HiXWDFa8oM8&t=2470s "jblow-stream-2021-03-22-compiler-fixins, 0:41:10")</sup>

## Types and conversions

### Strictness

The representational type of an enum is its loose type, and enum values can be cast to it. A named enum is a strict type; it never converts to another type. Assigning the integer `10` to such an enum is a compile-time type mismatch error. The compiler can detect when one enum's value is used where a different enum is expected. The members of an unnamed enum are loosely typed integers, which lets the compiler infer a type for them when they are stored elsewhere. <sup>[1](https://www.youtube.com/watch?v=UTqZNujQOlA&t=1044s "jblow-2014-10-31-demo-base-language-compile-time-execution, 0:17:24") [2](https://www.youtube.com/watch?v=-UPFH0eWHEI&t=2922s "jblow-2014-12-11-demo-iteration-arrays-uninitialized-values-enums, 0:48:42") [3](https://www.youtube.com/watch?v=AAFkdrP1CHQ&t=7995s "jblow-2017-01-28-livestream-application-programming-menu, 2:13:15") [4](https://www.youtube.com/watch?v=UTqZNujQOlA&t=1030s "jblow-2014-10-31-demo-base-language-compile-time-execution, 0:17:10") [5](https://www.youtube.com/watch?v=-UPFH0eWHEI&t=2943s "jblow-2014-12-11-demo-iteration-arrays-uninitialized-values-enums, 0:49:03")</sup>

### Arithmetic and bool

With autocast, an integer added to an enum value yields the enum value it corresponds to. Without autocast, adding an integer to an enum is normally an error. Enum values do not currently convert to `bool`. <sup>[1](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=125s "jblow-2018-01-06-demo-enum-flags-unions-anonymous-structs, 0:02:05") [2](https://www.youtube.com/watch?v=DAZ2naafvB4&t=2418s "jblow-stream-2019-01-29-compiler-progress-report-demo, 0:40:18") [3](https://www.youtube.com/watch?v=DTU8jtgUq3Y&t=847s "jblow-2017-02-06-game-engine-programming-drop-down-console, 0:14:07")</sup>

## Iteration

The `enum values` form walks over an enumeration's values. An enum may also be iterated over to obtain its numerical values. An array that can be referenced is defined by the enum, so its member names can be printed. <sup>[1](https://www.youtube.com/watch?v=0toGj487cpA&t=1671s "tsoding-daily-2026-11-05-immediate-mode-shortcuts-system, 0:27:51") [2](https://www.youtube.com/watch?v=zyq7kNx3SbQ&t=2280s "steven-mccauley-2026-11-25-learning-jai-programming-episode-9, 0:38:00") [3](https://www.youtube.com/watch?v=CttIYXCUeVY&t=288s "jblow-2015-03-10-arguments-return-values, 0:04:48")</sup>

## Switch

Setting the `switch enum` flag causes unhandled enum cases to be reported. The report still happens when the switch includes a `default` branch. <sup>[1](https://www.youtube.com/watch?v=B2VS_zeuTQ4&t=3721s "tsoding-daily-2023-08-13-new-library-matching-patterns, 1:02:01")</sup>

## Errors

### Ranges

A numeric value that exceeds the capacity of the enum's integer type is reported as an error. Zero is treated as in range by every enum value range check. <sup>[1](https://www.youtube.com/watch?v=l9XuWmbfFIM&t=4838s "jblow-stream-2019-09-04-prematurely-optimizing-left-pad-js-l9xuwmbffim, 1:20:38") [2](https://www.youtube.com/watch?v=mQj2EYmQ7_c&t=2954s "jblow-stream-2020-07-23-programming-compiler-bug-hunt, 0:49:14") [3](https://www.youtube.com/watch?v=kv3vV9Fc1bU&t=4354s "valigo-2025-02-12-jai-enterprizzze-xml-opengl-edition-part, 1:12:34")</sup>

### Invalid values and names

Referring to a member that the enum does not declare is reported as an error. An enum-typed value may hold a number that is not one of its declared members. A value of an enum type that is passed to code can fall outside the declared members. <sup>[1](https://www.youtube.com/watch?v=l5SQ-NdqWsY&t=2890s "jblow-stream-2023-08-08-compiler, 0:48:10") [2](https://www.youtube.com/watch?v=CnFF_G8wvjM&t=3211s "jblow-stream-2020-06-22-programming-compiler-stuff-struct-literals, 0:53:31") [3](https://www.youtube.com/watch?v=-SWTRoDq2SI&t=6578s "jblow-stream-2019-01-29-game-engine-programming-sound-system, 1:49:38")</sup>

### Restrictions

Inside an enum body, `if` statements are allowed, whereas macros are not. Enums nested inside another enum are treated as ill-defined, so the enum parser does not handle them. Members appended to an enum once dependent code is already compiling may produce undecidable results. Enums are not supported as tag unions. <sup>[1](https://www.youtube.com/watch?v=y1iH90Q6AS0&t=6507s "jblow-stream-2021-03-21-compiler-programming, 1:48:27") [2](https://www.youtube.com/watch?v=GJhvmNgJFdQ&t=2825s "jblow-2014-11-12-namespaces-using-part-1, 0:47:05") [3](https://www.youtube.com/watch?v=CnFF_G8wvjM&t=3004s "jblow-stream-2020-06-22-programming-compiler-stuff-struct-literals, 0:50:04") [4](https://www.youtube.com/watch?v=kh6_9Dp6UMw&t=10213s "jblow-stream-2025-03-05-finishing-reading-this-long-article-then, 2:50:13")</sup>

---

Generated from [`docs/language/enums.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/enums.md).
