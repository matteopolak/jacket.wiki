Fixed, resizable and dynamic arrays, slices, bucket arrays and bounds checking.

## Fixed-size arrays

A fixed-size array type has its length between square brackets ahead of the element type. The length may be a compile-time count. Since a fixed-size array knows its own size, no count is needed for it. The declaration below shows a fixed-size array of eight elements. <sup>[1](https://www.youtube.com/watch?v=bfXC4md50bM&t=1666s "jblow-stream-2024-10-05-vrholio, 0:27:46") [2](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=17013s "jblow-stream-2021-12-08-new-rewind-ui-streaming-as-long, 4:43:33") [3](https://www.youtube.com/watch?v=sfOQQpAl0a4&t=2753s "raphael-luba-2023-11-16-jai-compiler-figuring-out-wasm-situation-sfoqqpal0a4, 0:45:53") [4](https://www.youtube.com/watch?v=kh6_9Dp6UMw&t=3009s "jblow-stream-2025-03-05-finishing-reading-this-long-article-then, 0:50:09")</sup>

```jai
splashes: [8] Turbulence_Splash;
```

## Array kinds and type identity

Arrays are either static or dynamic. Two fixed-size arrays belong to the same type only when their lengths match. Array types are kept separate from polymorphic structs, and they are non-polymorphic by default. A multidimensional array occupies a single block of memory. <sup>[1](https://www.youtube.com/watch?v=2HQm_Wxz1lE&t=10219s "jblow-stream-2019-01-29-gam-programmin-1, 2:50:19") [2](https://www.youtube.com/watch?v=Wv1e3Q-q4ng&t=1290s "jblow-stream-2021-03-21-lets-essaying-prepare-expand-more-private, 0:21:30") [3](https://www.youtube.com/watch?v=gTtykZ8IHXQ&t=1845s "jblow-2018-05-29-wrong-turn-part-1, 0:30:45") [4](https://www.youtube.com/watch?v=hx8laU_uyB4&t=7253s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 2:00:53")</sup>

## Array count and truth value

The count of an array has type `s64`. An array used as an `if` condition is true when its count is nonzero, so an empty array is false. <sup>[1](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7yhgr7/ "reddit-2023-02-10-transcript-december-2022-qa-j7yhgr7") [2](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=1600s "valigo-2026-06-16-power-simplicity-jai, 0:26:40")</sup>

## Dynamically sized and unsized arrays

Writing `[..]` before an element type produces a dynamically sized array, and writing `[]` produces an array type whose size is unknown. A value of an unsized array type is stored as a struct holding a pointer to the array data, which adds one level of indirection. The declaration below shows a dynamically sized array of `Single_Move` values. <sup>[1](https://news.ycombinator.com/item?id=37369342 "hn-2023-09-03-focus-simple-fast-text-editor-written-37369342") [2](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=17191s "jblow-stream-2020-06-22-programming-discussion-making-programming, 4:46:31") [3](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=17210s "jblow-stream-2020-06-22-programming-discussion-making-programming, 4:46:50") [4](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=17217s "jblow-stream-2020-06-22-programming-discussion-making-programming, 4:46:57") [5](https://www.youtube.com/watch?v=_tMb7OS2TOU&t=8330s "jblow-2020-04-13-discussion-puzzle-game-movement-systems-sean, 2:18:50")</sup>

```jai
single_moves: [..] Single_Move;
```

A procedure parameter can use `[..]` as well, including behind a pointer. The declaration below shows a parameter that takes a pointer to a dynamically sized array, with `null` as its default. <sup>[1](https://www.youtube.com/watch?v=aHyxcGo-Ipw&t=7166s "jblow-stream-2026-07-08-mirror-beam-stream-maybe-pizza, 1:59:26")</sup>

```jai
dragon_segments: *[..] Dragon_Segment = null
```

## Dynamic arrays

Dynamic arrays belong to the language itself and are not supplied by a library. A dynamic array stores its data, its count, its capacity and its allocator. <sup>[1](https://www.youtube.com/watch?v=omHf0HePl8I&t=235s "absolute-bajoding-2026-11-19-computers-dont-need-line-numbers-humans, 0:03:55") [2](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=1521s "valigo-2026-06-16-power-simplicity-jai, 0:25:21")</sup>

Upon creation, an array takes its allocator from the context and keeps that allocator for later use. Operations performed under another context leave that allocator unchanged. Dynamic arrays require a context allocator. Dynamic arrays are normally released by explicit freeing, although the built-in destructor frees their allocated memory. <sup>[1](https://www.youtube.com/watch?v=12dweiJvMXk&t=5134s "jblow-stream-2019-01-29-compiler-programming-better-procedure-calls-2, 1:25:34") [2](https://www.youtube.com/watch?v=lydpAi40x54&t=6672s "janpaul123-2021-02-10-jp-plays-jai-twitch-stream-2020, 1:51:12") [3](https://www.youtube.com/watch?v=X97gZ-o9Hvc&t=2114s "judah-2025-05-13-jai-sessions-json-parser-from-scratch, 0:35:14") [4](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=3411s "jblow-2018-02-13-demo-arguments-after-varargs-array-bool, 0:56:51") [5](https://www.youtube.com/watch?v=wfG2mCPzIA4&t=232s "jblow-2017-07-10-q-constructors-destructors, 0:03:52")</sup>

Adding elements can reallocate the data, and elements of a resizable array can move, so earlier element pointers may no longer be valid. The built-in automatically resizing array exposes a `size` field that can be assigned directly, and in some cases the programmer is expected to assign it. <sup>[1](https://www.youtube.com/watch?v=kAOYy-AaYHQ&t=1665s "jblow-stream-2020-06-22-programming-player-turning-transaction-system-2, 0:27:45") [2](https://www.youtube.com/watch?v=Qx2-2IZVIN4&t=7950s "karl-zylinski-2025-08-04-watch-odin-programmer-try-jai-live, 2:12:30") [3](https://www.youtube.com/watch?v=sNjQtMURp7g&t=6714s "jblow-stream-2023-01-31-double-tap-ez-clap, 1:51:54")</sup>

## Array views and slices

When a variable has the explicit type `[]int` and is set from an array literal, it may be a non-constant view over read-only memory. Jai has no special notation for building an array view out of another range. The declaration below shows such a variable, initialized from a literal of five integers. <sup>[1](https://www.youtube.com/watch?v=goMRxCarlbg&t=4837s "valigo-2025-10-27-native-desktop-programming-immediate-mode-ui, 1:20:37") [2](https://www.reddit.com/r/Jai/comments/1dh9kri/question_about_code_from_the_way_to_jai_chapter_18/l92vso5/ "reddit-2024-06-17-question-about-code-from-way-jai-l92vso5")</sup>

```jai
numbers: []int = .[1, 3, 5, 7, 9];
```

Mutable and immutable slices are distinct types. A resizable array is automatically converted to an array view, so it can be passed to any procedure that accepts an array view. <sup>[1](https://www.youtube.com/watch?v=yUGvLUPtgXY&t=926s "tsoding-daily-2021-05-23-when-ui-library-bad-offline-stream, 0:15:26") [2](https://www.youtube.com/watch?v=Qx2-2IZVIN4&t=7950s "karl-zylinski-2025-08-04-watch-odin-programmer-try-jai-live, 2:12:30")</sup>

## Subscripting

Square brackets subscript an array, and the result of a subscript has the element type of the array. A subscript parses as a binary operation: the subscripted value appears on the left and the index on the right. Arrays provide an overload of `[]`, and each index operation invokes that operator function. <sup>[1](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=17032s "jblow-stream-2020-06-22-programming-discussion-making-programming, 4:43:52") [2](https://www.youtube.com/watch?v=fIPO4G42wYE&t=3206s "jblow-2024-01-26-discussion-casey-muratori-about-how-easy, 0:53:26") [3](https://www.youtube.com/watch?v=ux3s1IIvNdg&t=2986s "tsoding-daily-2023-08-08-wait-but-whos-debugging-debugger, 0:49:46")</sup>

The `[]` form is reserved for arrays and not for pointers. Subscripting through a pointer is permitted only when the target can be subscripted, and the compiler verifies this. Before overload resolution, the compiler verifies that a subscript is an integer. An attempt to subscript a value that is not an array is reported as an error, as the example below shows. <sup>[1](https://www.reddit.com/r/Jai/comments/y9dcr6/syntax_proposal_for_dereferencing_i_know_the/it6ktvp/ "reddit-2022-10-21-syntax-proposal-dereferencing-i-know-it6ktvp") [2](https://www.youtube.com/watch?v=RWQhXr24vr8&t=33358s "jblow-stream-2019-01-29-christmastream-compiler-programming-1, 9:15:58") [3](https://www.youtube.com/watch?v=y1iH90Q6AS0&t=15146s "jblow-stream-2021-03-21-compiler-programming, 4:12:26") [4](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=1226s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 0:20:26")</sup>

```jai
prev_row :: [100] int; prev_row[0] = 1;
```

## Constant indexing

A constant index into an array is resolved, at compile time, to the element's real value. Type inference is the stage at which this substitution takes place. Obtaining a pointer to a substituted value is an error when that value has no address. <sup>[1](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27458s "jblow-stream-2020-12-03-programming-compiler-stuff-maybe-ship, 7:37:38") [2](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27472s "jblow-stream-2020-12-03-programming-compiler-stuff-maybe-ship, 7:37:52") [3](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27485s "jblow-stream-2020-12-03-programming-compiler-stuff-maybe-ship, 7:38:05")</sup>

## Value semantics

Arrays have value semantics: an assignment duplicates the elements. Passing an array to a procedure copies its data, and the original is not shared. A fixed-size array is not usable as a direct procedure argument. <sup>[1](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=8834s "jblow-stream-rescuing-sidney-coleman-from-purgatory-3, 2:27:14") [2](https://www.youtube.com/watch?v=RIJtKO8Bywc&t=531s "jblow-clips-2026-11-20-jonathan-blow-why-cs-declaration-syntax, 0:08:51") [3](https://www.youtube.com/watch?v=q5k4ZGFBbxw&t=318s "judah-2024-07-03-random-compile-time-bindings-generator-jai, 0:05:18")</sup>

## Element construction and destruction

Each array type keeps its constructor, destructor and initializer as distinct slots. The array itself does not construct or destruct its elements, and element types with complicated destructors must be handled by the programmer. <sup>[1](https://www.youtube.com/watch?v=RWQhXr24vr8&t=8946s "jblow-stream-2019-01-29-christmastream-compiler-programming-1, 2:29:06") [2](https://www.youtube.com/watch?v=KLPEpXZuiqM&t=3768s "jblow-stream-2019-09-04-game-development-do-list-infinity-minus, 1:02:48")</sup>

A global array of struct elements has its constructors called at program start and its destructors called at shutdown. The data member of a global array whose size is not fixed is not constant. <sup>[1](https://www.youtube.com/watch?v=8C6zuDDGU2w&t=3084s "jblow-2017-07-10-constructors-destructors, 0:51:24") [2](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27564s "jblow-stream-2020-12-03-programming-compiler-stuff-maybe-ship, 7:39:24")</sup>

## Bucket arrays

Buckets are obtained one at a time, so element pointers stay valid while the bucket array is modified. A bucket array with capacity 20 places up to 20 items in each bucket, and it does not get resized to take in more. <sup>[1](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=1271s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 0:21:11") [2](https://www.youtube.com/watch?v=HhW5y7M47xc&t=6827s "jblow-stream-2020-01-07-chill-game-programming, 1:53:47")</sup>

A new item is placed in the earliest non-full bucket, at that bucket's lowest free slot. Once a bucket is full, the array no longer lists it among its non-full buckets. When no bucket is non-full, a new bucket is obtained from the base allocator. A bucket array takes its memory from the default allocator unless other allocators are set for it. <sup>[1](https://www.youtube.com/watch?v=COQKyOCAxOQ&t=1397s "jblow-2016-05-21-demo-iterators-overloading-x-polymorphism, 0:23:17") [2](https://www.youtube.com/watch?v=COQKyOCAxOQ&t=1404s "jblow-2016-05-21-demo-iterators-overloading-x-polymorphism, 0:23:24") [3](https://www.youtube.com/watch?v=COQKyOCAxOQ&t=1413s "jblow-2016-05-21-demo-iterators-overloading-x-polymorphism, 0:23:33") [4](https://www.youtube.com/watch?v=HhW5y7M47xc&t=6951s "jblow-stream-2020-01-07-chill-game-programming, 1:55:51")</sup>

## Relative arrays

A relative modifier cannot be applied to a fixed array, since such arrays have no pointer storage. Resizable arrays lack a relative form, and they cannot be used with relative pointers. Array views have relative forms, and relative arrays share the designator used for other relative pointers. <sup>[1](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=6822s "jblow-stream-2022-01-10-delivering-value-people, 1:53:42") [2](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=7514s "jblow-stream-2022-01-10-delivering-value-people, 2:05:14") [3](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=6750s "jblow-stream-2022-01-10-delivering-value-people, 1:52:30") [4](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=6650s "jblow-stream-2022-01-10-delivering-value-people, 1:50:50") [5](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=1504s "jblow-stream-2022-01-10-delivering-value-people, 0:25:04")</sup>

## Bounds checking

Bounds checking is active by default, and array bounds checks occur on all platforms. An index that is statically known to be out of range is reported at compile time. An array literal whose element count is statically known can fail the check at compile time. Indexing an array whose length cannot be determined during compilation fails at run time when the index is out of bounds. <sup>[1](https://www.reddit.com/r/Jai/comments/1rs6z4u/how_would_you_describe_or_compare_jais_complexity/oa53wm4/ "reddit-2026-03-13-how-would-you-describe-compare-jais-oa53wm4") [2](https://www.youtube.com/watch?v=kVC4UmPv6ic&t=30s "jblow-2017-02-07-compiler-debugging-x64-stuff-implicit-cast, 0:00:30") [3](https://www.youtube.com/watch?v=XKf9N3F5LBY&t=5523s "jblow-stream-2019-09-04-4th-compily-compiler-programming-xkf9n3f5lby, 1:32:03") [4](https://www.youtube.com/watch?v=pQSgbvlC0KY&t=11643s "jblow-stream-2020-12-04-compiler-programming-attacc-bacc-end, 3:14:03") [5](https://www.youtube.com/watch?v=pQSgbvlC0KY&t=11650s "jblow-stream-2020-12-04-compiler-programming-attacc-bacc-end, 3:14:10")</sup>

The checks may be disabled, or put into a fatal reporting mode. The array bounds check system cannot be hooked into. <sup>[1](https://www.youtube.com/watch?v=2aUs-F13kf8&t=7454s "jblow-stream-2019-09-04-compiler-pro-gramming-important-safety-features, 2:04:14") [2](https://www.youtube.com/watch?v=LSN9QSaKg34&t=11466s "jblow-stream-2022-07-11-bananas-resurrection, 3:11:06")</sup>

The `noArrayBoundsCheck` directive switches off array bounds checking. Its scope is either a single expression, placed ahead of a subscript, or a whole block. The effect is fixed by source position rather than at run time, so the directive adds no run-time cost. <sup>[1](https://www.youtube.com/watch?v=4h-0Sc2jK88&t=367s "jblow-2015-08-05-demo-bounds-check-here-strings-overloading, 0:06:07") [2](https://www.youtube.com/watch?v=4h-0Sc2jK88&t=728s "jblow-2015-08-05-demo-bounds-check-here-strings-overloading, 0:12:08")</sup>

---

Generated from [`docs/language/arrays.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/arrays.md). Fix the source, not this page.
