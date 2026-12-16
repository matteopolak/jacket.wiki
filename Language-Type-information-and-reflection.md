`Type_Info`, `type_of`, runtime type information and reflection.

## Type info records

Type info is a reduced form of a compiler type, made available to programs with implementation internals removed. Its layout is independent of how the compiler represents types internally. Each type info value is a struct whose contents describe one type. <sup>[1](https://www.youtube.com/watch?v=vMVGH2c_AVs&t=12323s "jblow-2017-06-27-compiler-programming-polymorphism-cleanup-3, 3:25:23") [2](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12790s "jblow-stream-2019-01-29-compiler-programming-tired-stream-just-looking, 3:33:10") [3](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12813s "jblow-stream-2019-01-29-compiler-programming-tired-stream-just-looking, 3:33:33")</sup>

The compiler keeps one type info record for each type, and type info pointers are guaranteed to be unique. Equal types therefore share a type info pointer. A user can write a type info struct by hand, and doing so creates no new type. <sup>[1](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=10221s "jblow-stream-2021-07-21-discussion-about-notes, 2:50:21") [2](https://www.youtube.com/watch?v=JoNkttD_MUs&t=651s "jblow-2015-02-12-demo-run-time-compile-time-type, 0:10:51") [3](https://www.youtube.com/watch?v=vMVGH2c_AVs&t=12336s "jblow-2017-06-27-compiler-programming-polymorphism-cleanup-3, 3:25:36")</sup>

The enum tag in a type info value identifies a general category of the type, but it is not a complete description. Types with no more specific type info subtype, such as `type` and `void`, yield a type info value that carries the tag. <sup>[1](https://www.youtube.com/watch?v=JoNkttD_MUs&t=242s "jblow-2015-02-12-demo-run-time-compile-time-type, 0:04:02") [2](https://www.youtube.com/watch?v=0eYESiqMUmw&t=1366s "jblow-stream-2019-01-29-demo-implicit-polymorphism-stronger-type-info, 0:22:46")</sup>

### Contents

Each type info struct gives a type together with that type's runtime size. A struct's runtime size can be unset while compilation is unfinished. Type info for a struct includes information about every field. It also includes the entities that the struct and its members point to, recursively. <sup>[1](https://www.youtube.com/watch?v=sG0BMBdTW8M&t=1657s "valigo-2025-11-07-jai-you-dont-need-python, 0:27:37") [2](https://www.youtube.com/watch?v=Mxai0P3rUDk&t=1894s "tsoding-daily-2026-01-20-type-reflections-jai, 0:31:34") [3](https://www.youtube.com/watch?v=sG0BMBdTW8M&t=1628s "valigo-2025-11-07-jai-you-dont-need-python, 0:27:08") [4](https://www.youtube.com/watch?v=rq_jQ8FwmZE&t=4414s "jblow-stream-2023-02-18-compiler-q-people, 1:13:34")</sup>

Integer type info records whether an integer type is signed. A struct's type info holds pointers to the struct's member functions. A procedure's type info refers to the type info of its argument types. <sup>[1](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=8959s "jblow-stream-2020-06-22-programming-discussion-making-programming, 2:29:19") [2](https://www.youtube.com/watch?v=LiraiTbXTPE&t=6624s "jblow-stream-2019-09-04-learning-adts-clojure-transpiled-wasm-aws, 1:50:24") [3](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=16154s "jblow-stream-2020-06-22-programming-discussion-making-programming, 4:29:14")</sup>

Type info is kept apart from a procedure's compiled instructions, and no direct link joins them. Each syntax tree node that a metaprogram can see carries type info that gives its result type. <sup>[1](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=16320s "jblow-stream-2020-06-22-programming-discussion-making-programming, 4:32:00") [2](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=8936s "jblow-stream-2020-06-22-programming-discussion-making-programming, 2:28:56")</sup>

## Obtaining type info

### The type_info operator

`type_info` gives the narrowest subtype that fits the inspected type, so a pointer yields `type_info pointer`. For a struct, `type_info` returns a `Type_Info_Struct`, which casts implicitly to `Type_Info`. `type_info` also applies to named types. The example below obtains the type info for `Filename` and reads its `variant_of` field. <sup>[1](https://www.youtube.com/watch?v=0eYESiqMUmw&t=1278s "jblow-stream-2019-01-29-demo-implicit-polymorphism-stronger-type-info, 0:21:18") [2](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=3498s "jblow-stream-2021-07-21-discussion-about-notes, 0:58:18") [3](https://www.youtube.com/watch?v=ok-4_Ybu150&t=6000s "jblow-stream-2021-11-27-blast-processing, 1:40:00")</sup>

```jai
f := type_info(Filename);
print(f is %\n, f.variant_of);
```

### Casts to Type_Info

A constant type can be cast to a pointer to `Type_Info`. The example below casts the constant `T` to that pointer type and assigns the result to `ti`. <sup>[1](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=15231s "valigo-2025-11-23-opengl-work-will-continue-until-morale, 4:13:51")</sup>

```jai
ti := T.(*Type_Info);
```

Constant casts are permitted on `Type_Info` substructs. A cast of a type into `Type_Info`, or into any other pointer type, requires the struct to be complete first, after which the compiler returns a pointer to the compile-time info. Casting `void` into `Type_Info` is rejected with an error stating it cannot be cast. A zero-valued `type` converted into `Type_Info` is meant to produce `type void`. <sup>[1](https://www.youtube.com/watch?v=TpulrP96Dls&t=2379s "jblow-stream-2025-02-26-delivering-value-people, 0:39:39") [2](https://www.youtube.com/watch?v=fLhpH8knoP0&t=7187s "jblow-stream-2023-01-31-compilermans, 1:59:47") [3](https://www.youtube.com/watch?v=70ZvcvevU24&t=4416s "jblow-stream-2026-06-24-delivering-value-people, 1:13:36") [4](https://www.youtube.com/watch?v=70ZvcvevU24&t=4049s "jblow-stream-2026-06-24-delivering-value-people, 1:07:29")</sup>

### The type_of operator

`type_of` yields the type of a value. In a declaration, it can refer to the type of an argument, which makes a return type depend on that argument's type. The line below applies `type_of` to an argument named `array`. <sup>[1](https://www.youtube.com/watch?v=bSoT14x2iZE&t=1172s "data-types-variables-2026-11-20-learning-jai-programming-episode-3, 0:19:32") [2](https://www.youtube.com/watch?v=8fl8Xo7AGG4&t=330s "jblow-2018-05-27-compiler-refactoring-removing-bad-thing-about, 0:05:30")</sup>

```jai
type_of array
```

A struct field declaration can use `type_of` to derive the field's type from another expression. The declaration below gives `mode` the type of `Flow_Updater.mode`. <sup>[1](https://www.youtube.com/watch?v=Dqb2nOGsljw&t=3004s "jblow-stream-2022-08-29-river-diversion-stuff-hope-i-dont, 0:50:04")</sup>

```jai
mode: type_of(Flow_Updater.mode) = .FLOWING_FORWARD;
```

## Reflection

Reflection lets a program examine types and walk through their members. At compile time, Jai can inspect types, create new ones, analyze them, and generate code from them. Reflection through type info structs is available at runtime and at compile time. <sup>[1](https://news.ycombinator.com/item?id=37368898 "hn-2023-09-03-focus-simple-fast-text-editor-written-37368898") [2](https://www.youtube.com/watch?v=DMuahT5Ae08&t=497s "tsoding-daily-2026-06-30-my-approach-parsing-command-line-arguments, 0:08:17") [3](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1070s "valigo-2026-05-19-world-not-ready-jai, 0:17:50")</sup>

For a struct type `T`, `type_info(T)` makes the `members` field available. `type_info` takes a type, not a value, so the type info of a value is `type_info(type_of(value))`; jaic has no `type_info_of`. That pointer, cast to `Type_Info_Struct`, gives access to the struct's type info. When metaprogramming requests the type of an expression, the compiler requires that type info exist for it. <sup>[1](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=765s "jblow-2019-10-31-livestream-metaprogramming-use-case-command-line, 0:12:45") [2](https://www.youtube.com/watch?v=1iuy05XQ4IA&t=1112s "jblow-2015-05-08-replacing-printf-part-2, 0:18:32") [3](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=2826s "jblow-stream-2019-01-29-compiler-debugging-simplification-programming, 0:47:06")</sup>

## Runtime type info

### Types at runtime

No type is constructed while a program executes. The types of values are settled during compilation, and every type a program can express is recorded in the type info table. Struct type info is stored in that table. <sup>[1](https://www.youtube.com/watch?v=0eYESiqMUmw&t=2063s "jblow-stream-2019-01-29-demo-implicit-polymorphism-stronger-type-info, 0:34:23") [2](https://www.youtube.com/watch?v=lcF-HzlFYKE&t=2804s "jblow-2020-03-30-q-making-programming-language-parsers-etc, 0:46:44") [3](https://www.youtube.com/watch?v=lF1fR0CaGns&t=15411s "jblow-stream-2019-01-29-compiler-programming-splitting-atom-table-remove, 4:16:51")</sup>

### Availability

Type info exists at compile time, and some of it remains accessible while the program runs. Whatever can be done with type info at runtime is also possible at compile time. <sup>[1](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1912s "steven-mccauley-2026-11-22-learning-jai-programming-episode-5, 0:31:52") [2](https://www.youtube.com/watch?v=JoNkttD_MUs&t=2223s "jblow-2015-02-12-demo-run-time-compile-time-type, 0:37:03") [3](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=2412s "steven-mccauley-2026-11-22-learning-jai-programming-episode-5, 0:40:12")</sup>

The executable can embed type info for runtime use, and the same records can serve compile time and runtime. Runtime type information can describe values passed to procedures with type-safe variable arguments. Some compile-time values cannot be reached through `Type_Info`. <sup>[1](https://www.youtube.com/watch?v=JWIregr388Y&t=713s "tsoding-daily-2026-06-11-stealing-ideas-from-nixos, 0:11:53") [2](https://www.youtube.com/watch?v=NXt-qH-rLJo&t=126s "absolute-bajoding-2026-11-13-jai-already-better-than-c, 0:02:06") [3](https://www.youtube.com/watch?v=yXhYU74yVfY&t=243s "jblow-2015-05-06-replacing-printf, 0:04:03") [4](https://www.youtube.com/watch?v=Mxai0P3rUDk&t=3462s "tsoding-daily-2026-01-20-type-reflections-jai, 0:57:42")</sup>

### Storage in the executable

At the close of compilation, the compiler writes type info into the executable. Addresses held in the segment that stores type info are resolved while linking, so they are usable as soon as execution starts. The segment opens with a table of references to type info records, and the variable-length records follow that table immediately. <sup>[1](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=16094s "jblow-stream-2020-06-22-programming-discussion-making-programming, 4:28:14") [2](https://www.youtube.com/watch?v=lcF-HzlFYKE&t=2904s "jblow-2020-03-30-q-making-programming-language-parsers-etc, 0:48:24") [3](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=16117s "jblow-stream-2020-06-22-programming-discussion-making-programming, 4:28:37")</sup>

Entries of the runtime type table are chosen from the compile-time table, keeping those that could be used while the program runs. When type info is exported, only the types the program references are included, together with the types those references point to recursively. The binary also contains the type info that is queried, along with the type info reachable from it. <sup>[1](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=1938s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by-kuemxj1hb4, 0:32:18") [2](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ybhgn/ "reddit-2023-02-10-transcript-december-2022-qa-j7ybhgn") [3](https://www.youtube.com/watch?v=BdpCscUNxo4&t=5697s "jblow-stream-2022-01-01-making-value-people, 1:34:57")</sup>

### Omission and export

Type info can be omitted from the executable while types keep working. `Type_Info` is exported to the executable by default, and the compiler can be configured not to export it. Type info can be removed from the runtime program, but it cannot be stripped at compile time. <sup>[1](https://www.youtube.com/watch?v=hWzga7_44dE&t=6145s "jblow-stream-2019-01-29-compiler-programming-5, 1:42:25") [2](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=2706s "jblow-stream-2021-07-21-discussion-about-notes, 0:45:06") [3](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=6000s "jblow-stream-2021-07-21-discussion-about-notes, 1:40:00") [4](https://www.youtube.com/watch?v=JoNkttD_MUs&t=519s "jblow-2015-02-12-demo-run-time-compile-time-type, 0:08:39") [5](https://www.youtube.com/watch?v=WUdOcgSASJo&t=1428s "jblow-stream-2020-06-22-metaprogramming-further-work-command-line, 0:23:48")</sup>

## Build options

When the `runtime_storageless_type_info` setting is on, a `Type` is essentially a numeric quantity rather than a reference to a Type_Info record. The setting also removes type information, so many features are unavailable. For embedded targets, a build can be set to reserve no space for runtime type information. <sup>[1](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/ "reddit-2023-02-10-transcript-december-2022-qa-10yion6-l1, 142") [2](https://www.youtube.com/watch?v=ue5MOTCaqSw&t=6903s "jblow-2015-05-08-replacing-printf-part-3, 1:55:03")</sup>

With runtime type info generation disabled, or with type info switched off in embedded mode, type info exists only during compilation and occupies no place in the data segment. <sup>[1](https://www.youtube.com/watch?v=vMVGH2c_AVs&t=12323s "jblow-2017-06-27-compiler-programming-polymorphism-cleanup-3, 3:25:23") [2](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12637s "jblow-stream-2019-01-29-compiler-programming-tired-stream-just-looking, 3:30:37")</sup>

## Size and diagnostics

Type info adds to the size of the finished program. The compiler reports when a struct generates a large amount of type info, and `#type_info_no_size_complaint` disables that report. Marking a struct's members with `#type_info_none` removes nearly all of their Type_Info data when that information is unneeded. <sup>[1](https://www.youtube.com/watch?v=RWQhXr24vr8&t=18139s "jblow-stream-2019-01-29-christmastream-compiler-programming-1, 5:02:19") [2](https://www.youtube.com/watch?v=Il_s0jLlLxE&t=1052s "jblow-stream-2020-12-03-programming-kompiler-kode-klean-up, 0:17:32") [3](https://www.youtube.com/watch?v=QIaVIYaxTbA&t=4544s "jblow-stream-2021-08-26-juicing-2, 1:15:44") [4](https://www.youtube.com/watch?v=TamWO0cYRzk&t=6122s "jblow-stream-2021-08-04-harvey-dent-can-we-trust-him, 1:42:02")</sup>

## Errors

A pointer to type info that a user constructs may not correspond to any type the program knows. Values of type info that code outside the compiler produces are invalid. A pointer to type info that has no storage cannot be dereferenced. <sup>[1](https://www.youtube.com/watch?v=rq_jQ8FwmZE&t=1884s "jblow-stream-2023-02-18-compiler-q-people, 0:31:24") [2](https://www.youtube.com/watch?v=q5k4ZGFBbxw&t=1718s "judah-2024-07-03-random-compile-time-bindings-generator-jai, 0:28:38") [3](https://www.youtube.com/watch?v=JoNkttD_MUs&t=2115s "jblow-2015-02-12-demo-run-time-compile-time-type, 0:35:15")</sup>

Requesting type info that was omitted is a compile-time error. An error raised while generating type info is meant to halt processing that follows it. <sup>[1](https://www.youtube.com/watch?v=hWzga7_44dE&t=6145s "jblow-stream-2019-01-29-compiler-programming-5, 1:42:25") [2](https://www.youtube.com/watch?v=r36pSmvIIfE&t=10988s "jblow-stream-2019-01-29-super-stream-sunday-compiler-debugging-1, 3:03:08")</sup>

Applying `members` to type info that does not describe a struct is a compile-time error, since that type info has no such field. A non-constant struct member cannot be read through the struct's name unless an instance is supplied, and the compiler reports the attempt; `type_of(Flow_Updater.mode)` is allowed because it asks only for the member's type. <sup>[1](https://www.youtube.com/watch?v=WUdOcgSASJo&t=1244s "jblow-stream-2020-06-22-metaprogramming-further-work-command-line, 0:20:44") [2](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=12942s "jblow-stream-2019-01-29-compiler-work-using-improvements-fc8hxrfms2i, 3:35:42")</sup>

---

Generated from [`docs/language/type-info.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/type-info.md).
