Struct declarations, members, nesting, pointers to structs and comparison.

## Declaration

A struct type is introduced by a name, then `::`, then the keyword `struct`, followed by a braced body that holds the members. Structs take compile-time arguments. A semicolon after a struct declaration is accepted and has no effect. The word `struct` cannot serve as a variable name. <sup>[1](https://www.youtube.com/watch?v=YspUkfTY0dY&t=161s "cakez-2024-01-05-i-made-terraria-jai-programming-language, 0:02:41") [2](https://www.youtube.com/watch?v=US8eya3XYiQ&t=4580s "jblow-stream-2026-06-25-delivering-value-people, 1:16:20") [3](https://www.youtube.com/watch?v=TZYfMzh3hTQ&t=643s "jblow-2018-01-06-q-enum-flags-unions-anonymous-structs, 0:10:43") [4](https://www.youtube.com/watch?v=RqpU14TBDHM&t=977s "jblow-stream-2019-01-29-late-night-pro-gramming, 0:16:17") [5](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=366s "jblow-stream-2019-01-29-compiler-work-using-improvements-fc8hxrfms2i, 0:06:06") [6](https://www.youtube.com/watch?v=eGAFLhOEH48&t=3109s "jblow-stream-2021-06-07-editing-text-files-2, 0:51:49")</sup>

## Members

Each member is written as a name, a colon, a type, and a semicolon. Several members of one type can be declared in a single declaration by separating their names with commas. The following struct has one member, `slides`, whose type is an array of pointers to `Slide`. <sup>[1](https://www.youtube.com/watch?v=H-QUTUyje1k&t=197s "jblow-2017-08-04-slideshow-program-part-2-input-handling, 0:03:17") [2](https://www.youtube.com/watch?v=DN6kY5iH8ys&t=12780s "jblow-2023-05-15-treemap-viewer-part-3, 3:33:00")</sup>

```jai
Slideshow :: struct {
    slides: [] *Slide;
}
```

A struct has no private or protected members. Structs hold data and have no methods. A procedure declared in a struct body is a constant in the struct's scope: it is called as `Counter.double(4)`, takes no storage in an instance and gets no implicit `this`. Jai has no class construct separate from structs. <sup>[1](https://www.youtube.com/watch?v=x_WxWBoZ-IE&t=247s "nuno-afonso-2020-01-10-joy-programming-jai-part-6-complex, 0:04:07") [2](https://www.youtube.com/watch?v=Vv_mqSe2dnQ&t=518s "the-audio-programmer-2023-03-01-chowdsp-coding-livestream-5-plugin-development, 0:08:38") [3](https://www.youtube.com/watch?v=vUtIM9k7CLg&t=6668s "jblow-2018-02-12-game-engine-programming-editor-ui-work, 1:51:08")</sup>

## Pointers to structs

A member may have a pointer type, which is written with `*` before the type name. Applying a dereference to a pointer to a struct gives the struct value that the pointer refers to. <sup>[1](https://www.youtube.com/watch?v=H-QUTUyje1k&t=197s "jblow-2017-08-04-slideshow-program-part-2-input-handling, 0:03:17") [2](https://www.youtube.com/watch?v=WCo58d1ou78&t=421s "episode-7-unions-2026-11-24-learning-jai-programming, 0:07:01")</sup>

## Nested and recursive structs

A struct may hold other structs as members, and one of its fields can be a pointer that points at the struct's own type. A struct cannot contain itself by value, because such a struct would have infinite size, so value recursion is not supported. A struct also cannot be declared inside itself, so an anonymous struct member that holds the outer type by value is rejected too. <sup>[1](https://www.youtube.com/watch?v=cmvLQWdukh0&t=5301s "jblow-stream-2020-06-22-compiler-lets-documenting, 1:28:21") [2](https://www.youtube.com/watch?v=PSJO-tM05eU&t=3503s "steven-mccauley-2026-11-23-learning-jai-programming-episode-6, 0:58:23") [3](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=4957s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club, 1:22:37") [4](https://www.youtube.com/watch?v=_YoS6DXR8DU&t=8707s "jblow-stream-2019-09-04-compiler-cleanups-restructurings, 2:25:07")</sup>

## Default values and initializers

A member may be declared with an inferred initializer, using `:=` in place of a type. A struct may also give its members default values. Running a struct's initializer also initializes the structs nested within it. The following line declares a member with an inferred initializer whose value is `-1.0`. <sup>[1](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=9119s "jblow-stream-2023-07-06-blowing-off-steam-by-working-stupid-yejcsohslr0, 2:31:59") [2](https://www.youtube.com/watch?v=cmvLQWdukh0&t=5304s "jblow-stream-2020-06-22-compiler-lets-documenting, 1:28:24") [3](https://www.youtube.com/watch?v=Dqb2nOGsljw&t=8056s "jblow-stream-2022-08-29-river-diversion-stuff-hope-i-dont, 2:14:16") [4](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=4315s "jblow-stream-2019-01-29-demo-constructors-destructors, 1:11:55")</sup>

```jai
sleep_countdown := -1.0;
```

## Struct values

A struct value can be declared with a struct name as its type. A struct value may be built with a literal that starts with a dot and lists values by position, which sets the struct's members from those values. The following literal supplies two positional values, the first of which is a call expression. <sup>[1](https://www.youtube.com/watch?v=-UPFH0eWHEI&t=769s "jblow-2014-12-11-demo-iteration-arrays-uninitialized-values-enums, 0:12:49") [2](https://www.youtube.com/watch?v=As5XL0C4rR4&t=9297s "jblow-2023-05-09-improving-invaders, 2:34:57")</sup>

```jai
.{lerp(line.x0, line.x1, t), line.y}
```

## Struct types and identity

Each struct declaration introduces a distinct struct type of its own, so two declarations with the same members are different types. Two struct types with the same name and members, declared in different modules, are also different types. Two struct types are compatible only if they are one and the same type. Struct descriptions written separately are not the same type by default, even if they look alike. <sup>[1](https://www.youtube.com/watch?v=JTF41bSQmuE&t=5422s "jblow-stream-2021-11-22-if-jackass, 1:30:22") [2](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=1992s "jblow-stream-2021-03-21-morning-compiler-programming, 0:33:12") [3](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=6602s "jblow-stream-2021-07-21-discussion-about-notes, 1:50:02")</sup>

## Anonymous structs

A struct type can be written with no name attached, and a variable can take such a type directly. A generated struct can be given a type through type inference even when that type cannot be named in the source. A struct is a first-class value, and it may exist unattached to any declaration. <sup>[1](https://www.youtube.com/watch?v=DAZ2naafvB4&t=3243s "jblow-stream-2019-01-29-compiler-progress-report-demo, 0:54:03") [2](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=939s "jblow-2018-01-06-demo-enum-flags-unions-anonymous-structs, 0:15:39") [3](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=1428s "jblow-2018-01-06-demo-enum-flags-unions-anonymous-structs, 0:23:48") [4](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=1027s "jblow-2019-10-31-livestream-metaprogramming-use-case-command-line, 0:17:07") [5](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=2920s "jblow-stream-2021-07-21-discussion-about-notes, 0:48:40")</sup>

The names of an anonymous struct placed in another scope become visible in that scope through `using`. A variable declared inside an anonymous struct belongs to that struct, and its name is linked into the enclosing struct. A struct converts implicitly to the anonymous member it holds. <sup>[1](https://www.youtube.com/watch?v=wMj36Y8yu_k&t=335s "jblow-stream-2019-09-04-compiler-cleanups-restructurings-wmj36y8yuk, 0:05:35") [2](https://www.youtube.com/watch?v=1blhmslxkWg&t=7855s "wookash-podcast-2026-01-24-jonathan-blow-sips-golden-monkey-talks, 2:10:55") [3](https://www.youtube.com/watch?v=ZHqFrNyLlpA&t=1999s "jblow-2015-01-21-data-oriented-demo-soa-composition, 0:33:19")</sup>

## Struct scope and body

Declaring a struct sets up a scope. The struct itself stands for data that may come to exist, not for data already present in the program. A name declared at the top level can be used inside a struct declaration as if it were declared there. Because struct bodies have no fixed order, members may refer to one another freely. <sup>[1](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=7911s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 2:11:51") [2](https://www.youtube.com/watch?v=TtHS9sZwvL4&t=985s "jblow-2023-01-29-programming-language-q-january-2023, 0:16:25") [3](https://www.youtube.com/watch?v=5B0q3yi2jzY&t=4724s "jblow-stream-2019-01-29-compiler-bug-fixin-5b0q3yi2jzy, 1:18:44")</sup>

## Statements in a struct body

Statements in a struct body may assign to members without declaring anything. A `static if` is also accepted as a statement in a struct scope. An `assert` may appear inside a struct. Within a struct declaration, an `if` branch decides which members are added or removed. It is an error when an assignment inside a struct declaration refers to a variable, because the value must be constant. <sup>[1](https://www.youtube.com/watch?v=kHmbabcL-is&t=3932s "jblow-2018-01-13-constexpr-fix-assert-fix-if-fix, 1:05:32") [2](https://www.youtube.com/watch?v=X6JC3JC8dyQ&t=5440s "jblow-stream-2019-01-29-compiler-programming-6, 1:30:40") [3](https://news.ycombinator.com/item?id=37368898 "hn-2023-09-03-focus-simple-fast-text-editor-written-37368898") [4](https://www.youtube.com/watch?v=2DoZXOuuTXw&t=1147s "jblow-stream-2019-01-29-night-time-compiler-crash-fixes, 0:19:07")</sup>

## Modifying structs

Adding members to a struct that already exists is not permitted: declaring the same name again is an error. At present, a metaprogram is unable to alter what a struct body contains. <sup>[1](https://www.youtube.com/watch?v=B_qyPi2UygA&t=6027s "jblow-stream-2020-07-23-compiler-pro-gramming-pipeline-cleanup-stuff, 1:40:27") [2](https://www.youtube.com/watch?v=RWQhXr24vr8&t=30744s "jblow-stream-2019-01-29-christmastream-compiler-programming-1, 8:32:24")</sup>

## Empty structs

Empty struct declarations are allowed. An empty struct reference can be neither dereferenced nor used to produce an address. <sup>[1](https://www.youtube.com/watch?v=5YSj7mAAQQ0&t=4547s "tsoding-daily-2025-02-14-what-if-web-was-just-simplier, 1:15:47") [2](https://www.youtube.com/watch?v=1vzyU37VKFc&t=6894s "jblow-stream-2021-07-02-making-thing, 1:54:54")</sup>

## Non-instantiable structs

A struct that cannot be instantiated, such as a polymorphic struct named without its arguments, is rejected when a variable of it is declared. <sup>[1](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=5681s "jblow-stream-2019-01-29-compiler-work-using-improvements-fc8hxrfms2i, 1:34:41") [2](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=6236s "jblow-stream-2019-01-29-compiler-work-using-improvements-fc8hxrfms2i, 1:43:56")</sup>

## Comparison

Applying `==` to a struct or to an array is reported as an error by the compiler, so equality comparison with `==` is not supported for structs or arrays at present. <sup>[1](https://www.youtube.com/watch?v=nnEyR5DleQs&t=6339s "jblow-stream-2021-11-13-late-night-compiler-fixprovements, 1:45:39") [2](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=10784s "jblow-stream-2021-03-21-morning-compiler-programming, 2:59:44")</sup>

## Type information

A struct's type information also lists its constant members, flagged `.CONSTANT`. The `type info struct` form lists a struct's members with their names and types. The type information structures stand for every type a program can express, and no new types can be made while the program runs. Unless it is stored in its own data, a struct carries no type information. <sup>[1](https://www.youtube.com/watch?v=NUjsvUaB9jo&t=8431s "jblow-stream-2020-06-22-metaprogramming-soa-stuff, 2:20:31") [2](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=8756s "valigo-2025-11-05-systems-programming-linux-jai-test-runner, 2:25:56") [3](https://www.youtube.com/watch?v=-8yGl7jT8xM&t=413s "jblow-2017-07-23-q-implicit-polymorphism-stronger-type-info, 0:06:53") [4](https://www.reddit.com/r/Jai/comments/g9c0hb/compiler_lets_documenting/fpwit8r/ "reddit-2020-05-08-compiler-lets-documenting-fpwit8r")</sup>

---

Generated from [`docs/language/structs.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/structs.md).
