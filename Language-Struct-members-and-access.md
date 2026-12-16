Members, fields, member access and dereferencing struct pointers.

## Declaration

A member declaration gives the member's name, then a colon, then its type. The line below declares a member named `position` of type `Vector2`. <sup>[1](https://www.youtube.com/watch?v=EijHr5oLxjI&t=960s "andreherman-2026-11-29-space-invaders-from-scratch-jai-part, 0:16:00")</sup>

```jai
position: Vector2
```

A struct may hold members whose types are other structs, and no `using` is needed for this. Members are constructed one after another, following their order of appearance in the struct. <sup>[1](https://www.youtube.com/watch?v=10yQSpqYU6o&t=5523s "jblow-stream-2019-01-29-compiler-programming-trying-ask-where-visual, 1:32:03") [2](https://www.youtube.com/watch?v=wfG2mCPzIA4&t=1110s "jblow-2017-07-10-q-constructors-destructors, 0:18:30")</sup>

## Default values

A struct member, or field, may have a default value, given with `:=` in its declaration. The line below gives the member `first_move` the default value `true`. <sup>[1](https://www.youtube.com/watch?v=OAcE3-LyVBQ&t=14088s "jblow-stream-2020-06-22-compiler-pro-gramming-fixing-problems, 3:54:48") [2](https://www.youtube.com/watch?v=Dqb2nOGsljw&t=3004s "jblow-stream-2022-08-29-river-diversion-stuff-hope-i-dont, 0:50:04") [3](https://www.youtube.com/watch?v=wgBubNXQlZw&t=4589s "jblow-stream-2020-12-04-programming-oceananigans-8, 1:16:29")</sup>

```jai
first_move := true;
```

Struct bodies may contain assignment statements. An assignment to a member written in a struct body normally runs as code, and it can override that member's default value. <sup>[1](https://www.youtube.com/watch?v=X6JC3JC8dyQ&t=4166s "jblow-stream-2019-01-29-compiler-programming-6, 1:09:26") [2](https://www.youtube.com/watch?v=1PhTtrRfnW8&t=1441s "jblow-stream-2019-09-04-compiler-big-structural-changes, 0:24:01")</sup>

## Constant members

A constant member takes no storage in a struct instance; its storage is global, so instances do not hold their own copy of it. A struct whose members are all `const` is accepted without an error. Reading a non-constant member through the struct's name, with no instance, is rejected by the compiler; `type_of(Piece.rank)` is allowed because it asks only for the member's type. <sup>[1](https://www.youtube.com/watch?v=LiraiTbXTPE&t=6085s "jblow-stream-2019-09-04-learning-adts-clojure-transpiled-wasm-aws, 1:41:25") [2](https://www.youtube.com/watch?v=2IBr0XZOPsk&t=3191s "jblow-2016-03-17-demo-structs-parameters, 0:53:11") [3](https://www.youtube.com/watch?v=r36pSmvIIfE&t=3234s "jblow-stream-2019-01-29-super-stream-sunday-compiler-debugging-1, 0:53:54") [4](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=8231s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 2:17:11")</sup>

## Memory layout

Members are laid out in memory following the order in which they are declared. Deleting an unused member can break code that depends on how the struct is arranged in memory. A deprecated member stays in the struct and enlarges it when the program runs. <sup>[1](https://www.youtube.com/watch?v=b7L-TGEosZ8&t=903s "jblow-stream-2019-09-04-compiler-restructuration, 0:15:03") [2](https://www.youtube.com/watch?v=RWQhXr24vr8&t=31208s "jblow-stream-2019-01-29-christmastream-compiler-programming-1, 8:40:08") [3](https://www.youtube.com/watch?v=YzdQge3BG08&t=8881s "jblow-stream-2019-09-04-game-development-do-list-infinity-minus-yzdqge3bg08, 2:28:01")</sup>

A member whose size is zero, such as one of type `void` or a `[0]` array, may occupy no bytes. `#overlay(name)` before a member makes it start at the same offset as the member `name`, so the two share storage; the older `#place` directive is deprecated in its favor. The line below overlays `mi` on `whole`. <sup>[1](https://x.com/Jonathan_Blow/status/2087703915341176917 "x-2026-08-13-2087703915341176917") [2](https://www.youtube.com/watch?v=GOVgPaLyHE0&t=19717s "valigo-2025-01-18-jai-game-tools-programming-windows-edition, 5:28:37")</sup>

```jai
#overlay(whole) mi: u16;
```

## Member access

The dot operator reaches members of a struct held through a pointer as well as members of a struct held directly, and pointers to structs are dereferenced automatically. Struct subscripting takes precedence, so `s.a[b]` subscripts the array field `a` of `s`. A struct's type information lists its members, and each can be reached by its index. Fields of a struct can be iterated over. Accessing a member that the type does not define is an error reported by the compiler. <sup>[1](https://www.youtube.com/watch?v=5lMzqgrzOpw&t=5006s "the-audio-programmer-2023-04-17-chowdsp-coding-livestream-9-jai-real, 1:23:26") [2](https://www.youtube.com/watch?v=aD9gdTr98YU&t=1326s "jblow-stream-2025-02-27-we-have-been-kicking-compiler-butt, 0:22:06") [3](https://www.youtube.com/watch?v=fIPO4G42wYE&t=3335s "jblow-2024-01-26-discussion-casey-muratori-about-how-easy, 0:55:35") [4](https://x.com/Jonathan_Blow/status/1191276319297830913 "x-2019-11-04-1191276319297830913") [5](https://www.youtube.com/watch?v=QIaVIYaxTbA&t=14878s "jblow-stream-2021-08-26-juicing-2, 4:07:58") [6](https://www.youtube.com/watch?v=DN6kY5iH8ys&t=101s "jblow-2023-05-15-treemap-viewer-part-3, 0:01:41")</sup>

## Pointers to structs

A pointer member may refer to a struct whose definition is not complete yet, so two structs can point to each other. Compilation of a procedure waits until the compiler has the definitions for the structs behind its pointers. A struct member access is deferred until the definition of that struct is resolved. <sup>[1](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=2266s "jblow-stream-2021-11-01-delivering-value-people-also-tea, 0:37:46") [2](https://www.youtube.com/watch?v=qxFXX4prrYk&t=1326s "jblow-2017-02-04-livestream-compiler-debugging, 0:22:06") [3](https://www.youtube.com/watch?v=FCbUV8oSDgI&t=680s "jblow-2017-06-05-q-temporary-storage-expandable-context, 0:11:20")</sup>

## Using

Applying `using` to a substruct member lets that substruct's fields be referred to alongside the other members of the enclosing struct. Jai has no private struct fields as a language feature. A `using` that brings in a member whose name is already in use is a compile-time error. At top-level scope, a struct declared with `using` places its members into that scope, where procedures may read them as globals. <sup>[1](https://www.youtube.com/watch?v=sNjQtMURp7g&t=6845s "jblow-stream-2023-01-31-double-tap-ez-clap, 1:54:05") [2](https://www.youtube.com/watch?v=sNjQtMURp7g&t=7043s "jblow-stream-2023-01-31-double-tap-ez-clap, 1:57:23") [3](https://www.youtube.com/watch?v=VUvYxlHDWV0&t=1314s "jblow-stream-2019-01-29-game-engine-programming-compile-time-checks, 0:21:54") [4](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=11610s "jblow-stream-2022-10-21-finishing-documenting-compiler-stuff-starbucks, 3:13:30")</sup>

---

Generated from [`docs/language/struct-members.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/struct-members.md).
