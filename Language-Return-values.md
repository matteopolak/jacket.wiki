Return values, multiple returns, named returns and `#must`.

## Return types

A function must state its return type or types in its signature, after `->`. A return type can be given as a compile-time value marked by a leading `$`, as in `-> $32`. A procedure whose result is a type can serve as the type of a variable only if it is evaluated at compile time or is polymorphic, which makes the type known during compilation. <sup>[1](https://www.reddit.com/r/Jai/comments/1dvh6c2/does_jai_support_return_type_inference/lbqw915/ "reddit-2024-07-05-does-jai-support-return-type-inference-lbqw915") [2](https://www.youtube.com/watch?v=wgBubNXQlZw&t=4554s "jblow-stream-2020-12-04-programming-oceananigans-8, 1:15:54") [3](https://www.youtube.com/watch?v=5vf5z51xWPI&t=4853s "jblow-stream-2021-07-04-aggro-situation, 1:20:53") [4](https://www.youtube.com/watch?v=mM1FmeUwBTQ&t=11078s "jblow-stream-2021-03-22-compiler-fixnado, 3:04:38")</sup>

A variable that receives a return value takes the type of that value. A struct may be a return type, and a struct returned by value is copied shallowly. A procedure may return an array whose length is fixed at compile time. A procedure declared with `-> float` returns a `float`. <sup>[1](https://www.youtube.com/watch?v=Q-nI_tn8b3M&t=2257s "unofficial-abner-coimbre-2019-01-11-1-jai-wednesday-language-basics, 0:37:37") [2](https://www.youtube.com/watch?v=q5k4ZGFBbxw&t=2811s "judah-2024-07-03-random-compile-time-bindings-generator-jai, 0:46:51") [3](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38sf7/ "reddit-2025-05-19-why-dont-jai-users-share-their-mt38sf7") [4](https://www.youtube.com/watch?v=r36pSmvIIfE&t=8881s "jblow-stream-2019-01-29-super-stream-sunday-compiler-debugging-1, 2:28:01") [5](https://www.youtube.com/watch?v=kAOYy-AaYHQ&t=5988s "jblow-stream-2020-06-22-programming-player-turning-transaction-system-2, 1:39:48")</sup>

## Multiple return values

A procedure can return several values. Its return list can be a parenthesized list of types, as in `-> (int, int)`, or a comma-separated list of types without parentheses. Any number of values may be returned, each with its own type, although an extremely large count may make the compiler fail. The example below shows the comma-separated form with an `int` and a `bool`. <sup>[1](https://www.reddit.com/r/Jai/comments/uvzi0g/some_questions_about_jai/i9os9wj/ "reddit-2022-05-23-some-questions-about-jai-i9os9wj") [2](https://www.reddit.com/r/Jai/comments/icnlcz/nonnull_pointers/g2wkok6/ "reddit-2020-08-26-nonnull-pointers-g2wkok6") [3](https://www.youtube.com/watch?v=kh6_9Dp6UMw&t=3013s "jblow-stream-2025-03-05-finishing-reading-this-long-article-then, 0:50:13") [4](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=917s "jblow-2015-04-01-polymorphic-procedures-part-1, 0:15:17") [5](https://www.youtube.com/watch?v=CttIYXCUeVY&t=1713s "jblow-2015-03-10-arguments-return-values, 0:28:33") [6](https://www.youtube.com/watch?v=1vTvy6X2Q90&t=4602s "jblow-stream-2019-09-04-building-flatpaks-cmake-ninja-graalvm-docker, 1:16:42")</sup>

```jai
some_func :: () -> int, bool { ... }
```

A call can assign its returned values to several variables in one declaration, with each value going to its own variable, not packed into a tuple. The example below declares three variables from one call. <sup>[1](https://www.youtube.com/watch?v=3vk4-6YxGLg&t=297s "jblow-stream-2025-11-27-fast-travel, 0:04:57") [2](https://www.youtube.com/watch?v=cZURS_OuS4I&t=1691s "jblow-stream-2021-07-11-someday-we-will-have-created-enough, 0:28:11") [3](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2070s "jblow-2015-03-10-arguments-return-values, 0:34:30")</sup>

```jai
screen_center, room_x0, room_x1 := get_camera_target_position_for_single_subroom(manager, hero_position);
```

A caller may ignore some returned values and is not required to unpack every one. A caller can examine only as many values as it needs, and it can use only the first return value. <sup>[1](https://www.youtube.com/watch?v=7tCZrpB9iwA&t=2904s "tsoding-daily-2026-09-28-implemented-subtitles, 0:48:24") [2](https://www.youtube.com/watch?v=cZURS_OuS4I&t=1676s "jblow-stream-2021-07-11-someday-we-will-have-created-enough, 0:27:56") [3](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ybd7v/ "reddit-2023-02-10-transcript-december-2022-qa-j7ybd7v")</sup>

A call that returns several values can be an argument of another call, and it supplies only its first value, as a single argument. The other values are not spread over the parameters that follow, so a call that is the whole argument list is an error when the callee has a second parameter without a default, and relaying several returned values through successive functions is not supported. A struct can carry them across the functions instead. The example below gives such a call as the whole argument list of `f`, which takes two parameters. <sup>[1](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ybd7v/ "reddit-2023-02-10-transcript-december-2022-qa-j7ybd7v") [2](https://www.youtube.com/watch?v=cZURS_OuS4I&t=1890s "jblow-stream-2021-07-11-someday-we-will-have-created-enough, 0:31:30") [3](https://www.youtube.com/watch?v=cZURS_OuS4I&t=1940s "jblow-stream-2021-07-11-someday-we-will-have-created-enough, 0:32:20") [4](https://github.com/lucasmeijer/once-campfire-jai/blob/b0952a20541fadda3ac0eb7991e9d75acca25799/tests/richtext_corpus_test.jai#L476 "lucasmeijer/once-campfire-jai, tests/richtext_corpus_test.jai:476")</sup>

```jai
f(one_two());
```

## Named return values

The return list may name each returned value, separated by commas, and the body assigns those values by name. Return values can also be declared without names. A named return value may have a default value, and a return value with a default may be omitted. Array literals and types may appear in default values in argument and return declarations. The example below gives two of its three named return values a default of `0`. <sup>[1](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=197s "valigo-2024-12-28-metaprogramming-jai-implementing-odins-return-as, 0:03:17") [2](https://www.youtube.com/watch?v=7EewJ3jrsbE&t=3040s "jblow-stream-2023-09-07-late-night-tired-sokoban-error-log, 0:50:40") [3](https://www.youtube.com/watch?v=oEpziD4shUM&t=4174s "jblow-stream-2025-04-19-ball-passing-oepzid4shum, 1:09:34") [4](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=6383s "jblow-2019-10-31-livestream-metaprogramming-use-case-command-line, 1:46:23") [5](https://www.youtube.com/watch?v=B8LP7c-EaJw&t=5338s "jblow-stream-cutting-down-trees, 1:28:58") [6](https://www.youtube.com/watch?v=RBBtsXBCAVI&t=1952s "jblow-stream-2020-07-23-programming-lets-compiler-fixing-problems, 0:32:32")</sup>

```jai
get_screen_index :: (manager: *Entity_Manager, position: Vector3) -> (screen_index: s32, screen_1: s32 = 0, screen_j: s32 = 0)
```

A name in a return list can be assigned in the body, and `return` can also pick a slot by name, as in `return (success = true, value = 3)`. A name that the return list does not have is an error. A named return value that the body does not assign keeps its starting value when the procedure returns early. For a named return value of an entity type, that starting value is `null`. <sup>[1](https://www.youtube.com/watch?v=CttIYXCUeVY&t=3231s "jblow-2015-03-10-arguments-return-values, 0:53:51") [2](https://www.youtube.com/watch?v=CttIYXCUeVY&t=3147s "jblow-2015-03-10-arguments-return-values, 0:52:27")</sup>

## Return statements

A `return` with no expression ends the enclosing procedure. A procedure with a single return value may use `return` to hand back that value directly. A procedure with several return values accepts a bare `return` when each of them is named. <sup>[1](https://www.youtube.com/watch?v=k8tTHY_LOys&t=5088s "jblow-stream-2025-03-29-buying-melania-coin, 1:24:48") [2](https://www.youtube.com/watch?v=CttIYXCUeVY&t=3374s "jblow-2015-03-10-arguments-return-values, 0:56:14") [3](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=485s "valigo-2024-12-28-metaprogramming-jai-implementing-odins-return-as, 0:08:05") [4](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=810s "valigo-2024-12-28-metaprogramming-jai-implementing-odins-return-as, 0:13:30")</sup>

Parentheses around a return list are optional, but a procedure with several return values needs them to disambiguate when it is passed as an argument. Returning an l-value is done by returning a pointer to the value. <sup>[1](https://www.youtube.com/watch?v=CttIYXCUeVY&t=1744s "jblow-2015-03-10-arguments-return-values, 0:29:04") [2](https://www.youtube.com/watch?v=lR1g2Q98zrU&t=1995s "jblow-stream-2020-12-04-more-kompilerkleanup, 0:33:15")</sup>

## Returns in macros

Within an `#expand` macro, `return,invoker` exits the procedure in which the macro was called. The modifier `invoker` is accepted on `return`, and the statement may serve as the body of a postfix `if`. A return value follows the modifier, as in `return,invoker false;`, and several values may follow it. <sup>[1](https://github.com/kevinw/sgpu/commit/c01791b51fff6d7bdab65927f440cec5f871ed0d "corpus-commits-2026-12-04-fixes-jai-version-kevinw-sgpu") [2](https://github.com/focus-editor/focus/commit/c6cf21a8304a0fae5a7d37f0e56964e39dcd26ea "corpus-commits-2026-12-04-update-jai-syntax-highlighting-version-version-focus-editor") [3](https://github.com/rluba/hyperserve/commit/f8a0a2e15950a05a7b1f890f100b9f260470c0b9 "corpus-commits-2026-12-03-updates-version-rluba-hyperserve") [4](https://github.com/dbechrd/jai-3d/commit/07d0c92655b3402727c5d78b7bbf9c75eb4744be "corpus-commits-2026-12-04-3-remove-extra-dot-syntax-dbechrd-jai")</sup>

## #must

The `#must` directive sets a flag on a declaration, marking it as one that must be received. Applied to a procedure, it prevents callers from ignoring its return values: a call to that procedure that does not use them makes the compiler report the discarded values. <sup>[1](https://www.youtube.com/watch?v=yO6vyTKXBoE&t=1022s "jblow-stream-2019-01-29-compiler-bug-fixin-yo6vytkxboe, 0:17:02") [2](https://www.youtube.com/watch?v=Q-nI_tn8b3M&t=2464s "unofficial-abner-coimbre-2019-01-11-1-jai-wednesday-language-basics, 0:41:04") [3](https://www.youtube.com/watch?v=CttIYXCUeVY&t=3638s "jblow-2015-03-10-arguments-return-values, 1:00:38")</sup>

### Declaration

In a procedure declaration, `#must` is written after the return list. The example below shows a procedure with a named return value marked `#must`. <sup>[1](https://www.youtube.com/watch?v=4Jv2zjoTvWk&t=16920s "valigo-2025-01-19-jai-game-tools-programming-windows-taskbar, 4:42:00")</sup>

```jai
platform_init :: (window: HWND) -> success: bool #must {
```

### Argument passing

A procedure declared with `#must` can be passed as an argument for a compile-time constant parameter of function type. The example below passes `add3`, which is declared with `#must`, to `foo`. <sup>[1](https://www.reddit.com/r/Jai/comments/wrtjwi/some_new_questions_about_jai/il2z0dj/ "reddit-2022-08-20-some-new-questions-about-jai-il2z0dj")</sup>

```jai
foo :: ($f : (u32)->u32, a : u32) -> u32 { return f(f(a)); }
add3 :: (a : u32) -> u32 #must { return a + 3; }
foo(add3, 0)
```

### Checking

Enforcement of `#must` takes place during code generation rather than during typechecking. Source that breaks the rule temporarily, such as during macro argument passing, is accepted, while generated output that breaks it is an error. The compiler also checks `#must` on the return values of macro expansions. A call to a `#must` procedure from inside `#ifx` does not produce an incorrect error. <sup>[1](https://www.youtube.com/watch?v=_buMXq9AKfg&t=3449s "jblow-stream-2025-02-25-compiler-work-cool-inline-assembly-feature-bumxq9akfg, 0:57:29") [2](https://www.youtube.com/watch?v=2a0LbqdZzd4&t=7504s "jblow-stream-delivering-value-people, 2:05:04")</sup>

## Return errors

Omitting a required return value from a return statement is an error, and a return statement that gives a value in a procedure with no return values is also an error. Requesting more values from a call than the procedure provides is reported as an error. When a procedure declared to return `s32` produces a `float` value, the compiler reports a number mismatch. <sup>[1](https://www.youtube.com/watch?v=hx8laU_uyB4&t=15002s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 4:10:02") [2](https://www.youtube.com/watch?v=30z_kF-sCP8&t=988s "jblow-stream-2022-07-18-line-must-be-drawn-here, 0:16:28") [3](https://www.youtube.com/watch?v=Aw6P0qYyZE0&t=12037s "jblow-stream-2022-03-13-ui-situation, 3:20:37") [4](https://www.youtube.com/watch?v=5vf5z51xWPI&t=5306s "jblow-stream-2021-07-04-aggro-situation, 1:28:26") [5](https://www.youtube.com/watch?v=2wBWC1FsueQ&t=4138s "jblow-stream-2025-03-19-overtime-contingency-protocol, 1:08:58")</sup>

Return paths are checked recursively, with every branch of each `if` statement examined. The compiler warns when any branch fails to return, and it also warns about statements that follow a return in the same block. <sup>[1](https://www.youtube.com/watch?v=KY8v1dtzImA&t=6300s "jblow-stream-2025-07-14-compiler-game-programming, 1:45:00") [2](https://www.youtube.com/watch?v=uc-P30LS1e8&t=7232s "jblow-stream-2021-05-04-editing-text-files-3, 2:00:32") [3](https://www.youtube.com/watch?v=d3AqE1Z49o4&t=16424s "jblow-stream-2020-12-04-compiler-lets-do-math-functions-then, 4:33:44")</sup>

A compound declaration that takes two values from a procedure is an error once that procedure is changed to return one value. The compiler does not reuse the single value for both declarations. <sup>[1](https://www.youtube.com/watch?v=Qi2leGzE2NI&t=13335s "jblow-stream-2021-11-15-high-bitrate-pro-compiler-streamer, 3:42:15")</sup>

---

Generated from [`docs/language/returns.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/returns.md).
