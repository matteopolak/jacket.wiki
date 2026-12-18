The implicit `context`, `push_context` and `#add_context`.

## The implicit context

The context is passed to every procedure as a hidden argument, and it is the first parameter in the parameter list. A caller does not name the context when it calls a procedure. A procedure reached through a C call routine requires a context before it can execute. <sup>[1](https://www.youtube.com/watch?v=oa5hJ4bTCoc&t=1380s "valentin-ignatev-2026-04-16-ai-jai-future-programming, 0:23:00") [2](https://www.reddit.com/r/Jai/comments/1o81cfx/do_you_know_how_the_implicit_context_is/njtvsry/ "reddit-2025-10-16-do-you-know-how-implicit-context-njtvsry") [3](https://www.youtube.com/watch?v=VWx1Fc--Ljw&t=1314s "jblow-stream-2020-07-23-compiler-lets-documenting, 0:21:54") [4](https://www.youtube.com/watch?v=sj9sVRwCkmE&t=2513s "gabriel-miranda-2026-11-02-making-ui-library-from-scratch-using, 0:41:53") [5](https://www.youtube.com/watch?v=sj9sVRwCkmE&t=2209s "gabriel-miranda-2026-11-02-making-ui-library-from-scratch-using, 0:36:49")</sup>

Callers pass the context by reference, so its data is not copied at each call, and a change a callee makes to the context can be seen by the caller. A context may be stored at any location, and the code using it holds only a pointer. <sup>[1](https://www.youtube.com/watch?v=0KkW_Zo_pDc&t=118s "jblow-2015-05-21-q-implicit-context, 0:01:58") [2](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=4809s "jblow-stream-2020-07-23-compiler-lets-documenting-2, 1:20:09")</sup>

A procedure changes the context by writing to one of its members or by pushing a new context. A member change is visible to procedures called afterward and persists after the procedure returns. A callee may place information in the context for its caller to read. <sup>[1](https://www.youtube.com/watch?v=VWx1Fc--Ljw&t=1634s "jblow-stream-2020-07-23-compiler-lets-documenting, 0:27:14") [2](https://www.youtube.com/watch?v=VWx1Fc--Ljw&t=2556s "jblow-stream-2020-07-23-compiler-lets-documenting, 0:42:36") [3](https://www.youtube.com/watch?v=sj9sVRwCkmE&t=2241s "gabriel-miranda-2026-11-02-making-ui-library-from-scratch-using, 0:37:21") [4](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=530s "jblow-stream-2019-01-29-libraries-discussion, 0:08:50")</sup>

## Representation

The context itself is a structure held in memory, and code handles it through a pointer. The compiler stores that pointer outside thread-local storage and does not reserve R15 to hold it. Which register carries the context pointer is implementation-defined and differs by architecture. <sup>[1](https://www.reddit.com/r/Jai/comments/1o81cfx/do_you_know_how_the_implicit_context_is/njruci1/ "reddit-2025-10-16-do-you-know-how-implicit-context-njruci1") [2](https://www.youtube.com/watch?v=tNTrc-DG9ug&t=6682s "jblow-stream-2023-06-28-programming-language-user-q, 1:51:22") [3](https://www.youtube.com/watch?v=8D8oQu46O7s&t=6891s "jblow-stream-2019-01-29-compiler-programming-2, 1:54:51") [4](https://www.youtube.com/watch?v=9MDGVqOeVIE&t=6750s "jblow-stream-2019-01-29-compiler-programming-more-polymorphism-cleanup, 1:52:30") [5](https://www.youtube.com/watch?v=9MDGVqOeVIE&t=6706s "jblow-stream-2019-01-29-compiler-programming-more-polymorphism-cleanup, 1:51:46")</sup>

## Context members

The context begins with the members of `Context_Base`, and procedures may append further members to it. A custom context starts with the base context fields at its beginning. The compiler implements `context` itself, and the standard library does not. The base struct is available throughout the whole program. <sup>[1](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=2670s "jblow-stream-2020-07-23-compiler-lets-documenting-2, 0:44:30") [2](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=9712s "valigo-2025-10-19-test-runner-from-scratch-advanced, 2:41:52") [3](https://www.youtube.com/watch?v=VWx1Fc--Ljw&t=1557s "jblow-stream-2020-07-23-compiler-lets-documenting, 0:25:57") [4](https://www.youtube.com/watch?v=SSVHWrYG974&t=95s "jblow-2017-06-05-demo-temporary-storage-expandable-context, 0:01:35")</sup>

The base context holds a stack trace, a thread identifier, the allocation procedures, the logging and assertion procedures, and temporary storage. Some of these fields determine how allocation and logging behave. `Context_Base` holds a pointer to `Temporary_Storage`, and that pointer can be redirected to another storage object of the same kind. <sup>[1](https://www.youtube.com/watch?v=VWx1Fc--Ljw&t=1490s "jblow-stream-2020-07-23-compiler-lets-documenting, 0:24:50") [2](https://www.youtube.com/watch?v=sv4EtIBt1gI&t=32s "nuno-afonso-2020-01-29-joy-programming-jai-part-10-contexts, 0:00:32") [3](https://www.youtube.com/watch?v=VWx1Fc--Ljw&t=2283s "jblow-stream-2020-07-23-compiler-lets-documenting, 0:38:03") [4](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ycipk/ "reddit-2023-02-10-transcript-december-2022-qa-j7ycipk")</sup>

Every function that accepts a context knows the context type at compile time. Two pushed contexts can hold different values in their fields while sharing one type and one set of fields. <sup>[1](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=9583s "valigo-2025-10-19-test-runner-from-scratch-advanced, 2:39:43") [2](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=9677s "valigo-2025-10-19-test-runner-from-scratch-advanced, 2:41:17")</sup>

## Adding members with `#add_context`

The directive takes a declaration, and that declaration enters the context unchanged. Arbitrary statements may also follow it. The following adds a member named `epic_fail` of type `Test_Report` to the context. <sup>[1](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=2734s "jblow-stream-2020-07-23-compiler-lets-documenting-2, 0:45:34") [2](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=8956s "jblow-stream-2022-10-21-finishing-documenting-compiler-stuff-starbucks, 2:29:16") [3](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=3691s "valigo-2025-11-05-systems-programming-linux-jai-test-runner, 1:01:31")</sup>

```jai
#add_context epic_fail: Test_Report;
```

A declaration that carries an initial value makes the member hold that value from the start. The following adds a member `value` initialized to 42. <sup>[1](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=8845s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club, 2:27:25")</sup>

```jai
#add_context value := 42;
```

Declarations from `#add_context` are processed before any function is compiled. Once the compiler has settled what the context contains, the context is locked and no member can be inserted into it. If the context does not compile, the program cannot proceed. <sup>[1](https://www.youtube.com/watch?v=_HpGJeJowiY&t=3566s "jblow-stream-2022-01-14-dangerous-threads-crew-starring-casey-white, 0:59:26") [2](https://www.youtube.com/watch?v=B_qyPi2UygA&t=6604s "jblow-stream-2020-07-23-compiler-pro-gramming-pipeline-cleanup-stuff, 1:50:04")</sup>

The main program and every module it uses may add members to the context. The compiler adds the base context as its first `add context` operation. <sup>[1](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=2770s "jblow-stream-2020-07-23-compiler-lets-documenting-2, 0:46:10") [2](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=9830s "valigo-2025-10-19-test-runner-from-scratch-advanced, 2:43:50")</sup>

The members `#add_context` adds follow the base ones in alphabetical order of their names, so the layout of `Context` depends only on which members exist, not on the order modules are imported or loaded. A host program and a dynamic library built in a separate compile that add the same members agree on every offset, and can pass `context` across the boundary. A member declared after compile-time code has already used the context goes after the others, so the offsets of the earlier members hold; in that case the layout also depends on when the member loaded.

## Initialization

Code that the compiler runs when the program begins sets the context up. Setup of a context happens before the context is first used, and teardown happens after that use ends. Temporary storage for a new context is set up before `push_context` is called. <sup>[1](https://www.youtube.com/watch?v=trovE-5Z_cI&t=14186s "jblow-stream-2019-01-29-compiler-work, 3:56:26") [2](https://www.youtube.com/watch?v=hVQqePQSBRI&t=1550s "tsoding-daily-2021-02-19-simulating-computer-cellular-automata-day-4, 0:25:50") [3](https://www.youtube.com/watch?v=5lMzqgrzOpw&t=7273s "the-audio-programmer-2023-04-17-chowdsp-coding-livestream-9-jai-real, 2:01:13")</sup>

## The `context` keyword

`context` is a keyword that denotes the global data record and cannot be used as an ordinary identifier. The compiler rejects a struct literal that assigns a value to `context`. At global scope the keyword has no meaning. <sup>[1](https://www.youtube.com/watch?v=hktA9XENKYc&t=2610s "jblow-stream-2026-02-05-value, 0:43:30") [2](https://www.youtube.com/watch?v=VdCVyB9QESI&t=1502s "jblow-stream-2025-07-24-maybe-few-chill-compiler-things-i, 0:25:02")</sup>

Using `context` in a construct that has no context is a compile error. Taking the address of something reached through `context` is an error in a scope where that operation is meaningless, such as global scope. <sup>[1](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=15801s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club, 4:23:21") [2](https://www.youtube.com/watch?v=VdCVyB9QESI&t=3225s "jblow-stream-2025-07-24-maybe-few-chill-compiler-things-i, 0:53:45")</sup>

## Pushing a context

`push_context` makes the given context current. A context passed to it is taken by value. The pushed context is in effect inside the braces that follow, and when that scope closes, the prior context becomes current again. <sup>[1](https://www.youtube.com/watch?v=tNTrc-DG9ug&t=6690s "jblow-stream-2023-06-28-programming-language-user-q, 1:51:30") [2](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=4723s "jblow-stream-2020-07-23-compiler-lets-documenting-2, 1:18:43") [3](https://www.youtube.com/watch?v=sFW7OSHOwiA&t=6405s "tsoding-daily-2026-05-27-i-rewrote-my-entire-project-jai, 1:46:45")</sup>

A `#context` scope makes the selected context the global context while the scope lasts, and it applies on that thread. A custom context may hold members that are set before it is pushed. Code in the pushed scope can read such a member through the context rather than through a global variable. The following sets `current_level_set` on `new_context` and then pushes it. <sup>[1](https://www.youtube.com/watch?v=knNx4iNdduQ&t=6156s "jblow-2017-11-27-game-engine-programming-turn-based-game, 1:42:36") [2](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=3002s "nwcpp-northwest-c-2024-10-22-productive-programming-jai-programming-language, 0:50:02")</sup>

```jai
new_context.current_level_set = editor_level_set
push_context new_context
```

Copying the context, modifying the copy and then pushing the copy leaves subsequent code unaffected. A procedure may push a new context, and that context is popped automatically. <sup>[1](https://www.youtube.com/watch?v=ELRGR5A-MHw&t=643s "context-free-2022-08-01-context-dynamic-scope-lisp-jai-odin, 0:10:43") [2](https://www.youtube.com/watch?v=ELRGR5A-MHw&t=632s "context-free-2022-08-01-context-dynamic-scope-lisp-jai-odin, 0:10:32")</sup>

`push_context` is written with a block, `push_context ctx { ... }`, or as `push_context,defer_pop ctx;`, which keeps the context until the end of the enclosing block. A bare `push_context ctx;` is a compile error. <sup>[1](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=13740s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club, 3:49:00")</sup>

## Allocators

Procedures use `context.allocator` as their default allocator, and that allocator may be overridden while the program runs. The standard memory allocator obtains memory by calling `context.allocator`, and programs may request memory from `context.allocator` directly. <sup>[1](https://www.youtube.com/watch?v=4O5DT1TEDYQ&t=11221s "jblow-stream-2021-03-21-lets-documenting-about-memory-management, 3:07:01") [2](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=1279s "jblow-stream-2020-07-23-compiler-lets-documenting-2, 0:21:19") [3](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=1377s "jblow-stream-2020-07-23-compiler-lets-documenting-2, 0:22:57")</sup>

The compiler accepts `context.allocator` as the default value of a function argument, as a special case. Arrays whose size is dynamic draw their memory from `context.allocator`, and so do string allocations. The allocator field of the context determines which allocator external libraries employ for dynamic memory. <sup>[1](https://www.youtube.com/watch?v=cOoOuIsVGsk&t=2854s "jblow-stream-2023-05-13-highlight-compiler-q-plus-chai-ice, 0:47:34") [2](https://www.youtube.com/watch?v=pg_Wk2GBZDw&t=2854s "jblow-2023-03-14-compiler-q-march-4-2023, 0:47:34") [3](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=2488s "nwcpp-northwest-c-2024-10-22-productive-programming-jai-programming-language, 0:41:28") [4](https://www.youtube.com/watch?v=goMRxCarlbg&t=3364s "valigo-2025-10-27-native-desktop-programming-immediate-mode-ui, 0:56:04") [5](https://www.youtube.com/watch?v=5lMzqgrzOpw&t=1110s "the-audio-programmer-2023-04-17-chowdsp-coding-livestream-9-jai-real, 0:18:30")</sup>

If no allocator is named explicitly, allocation uses the contextual allocator when one is set, and otherwise the system's default allocator is used. A thread that receives a logging context while its allocator is null allocates through the system allocator. <sup>[1](https://www.youtube.com/watch?v=ciGQCP6HgqI&t=2710s "jblow-2015-05-21-demo-implicit-context, 0:45:10") [2](https://www.youtube.com/watch?v=0KkW_Zo_pDc&t=291s "jblow-2015-05-21-q-implicit-context, 0:04:51")</sup>

An allocator placed in the context reaches every procedure called beneath it, library code included. The allocator can be replaced by exchanging `context.allocator` for another. A context change can temporarily substitute an allocator or logger for a portion of the program. <sup>[1](https://www.youtube.com/watch?v=lydpAi40x54&t=5275s "janpaul123-2021-02-10-jp-plays-jai-twitch-stream-2020, 1:27:55") [2](https://www.youtube.com/watch?v=ciGQCP6HgqI&t=1096s "jblow-2015-05-21-demo-implicit-context, 0:18:16") [3](https://www.youtube.com/watch?v=IdpD5QIVOKQ&t=4015s "lambdaconf-2025-07-09-jonathan-blow-jai-demo-design-explanation, 1:06:55") [4](https://www.youtube.com/watch?v=f9VZpoRsq_Q&t=10371s "jblow-stream-2025-03-17-documentholio, 2:52:51")</sup>

Within the scope of a pushed context, default allocation uses the allocator held by that context. Custom procedures may be substituted for the procedure pointers held in the context, so code that never anticipated allocator substitution still receives the substituted allocator. Custom allocators may be placed into the context, and the temporary allocator may be changed. Wrapping a library call in a context that uses the temporary allocator sends its allocations to temporary storage. <sup>[1](https://www.youtube.com/watch?v=5lMzqgrzOpw&t=3932s "the-audio-programmer-2023-04-17-chowdsp-coding-livestream-9-jai-real, 1:05:32") [2](https://www.youtube.com/watch?v=SSVHWrYG974&t=116s "jblow-2017-06-05-demo-temporary-storage-expandable-context, 0:01:56") [3](https://www.youtube.com/watch?v=Wp9XD5FKZ2c&t=10089s "jblow-2020-12-06-q-programming-language-users, 2:48:09") [4](https://www.youtube.com/watch?v=FCbUV8oSDgI&t=1615s "jblow-2017-06-05-q-temporary-storage-expandable-context, 0:26:55")</sup>

## Threads

Each thread owns a separate context, and a context is not designed to be shared between threads. A thread receives its context as a pointer. Reading context data is thread-safe. <sup>[1](https://www.youtube.com/watch?v=VWx1Fc--Ljw&t=1324s "jblow-stream-2020-07-23-compiler-lets-documenting, 0:22:04") [2](https://www.youtube.com/watch?v=Vv6_FgeoGOk&t=725s "raphael-luba-2025-07-30-smashing-bugs-compiler, 0:12:05") [3](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=6054s "valigo-2025-10-19-test-runner-from-scratch-advanced, 1:40:54") [4](https://www.youtube.com/watch?v=8PknIuByV2k&t=1637s "jblow-stream-2023-03-30-highlight-programming-language-q, 0:27:17") [5](https://www.youtube.com/watch?v=uGQ2sajAvvg&t=589s "jblow-clips-2026-11-27-jonathan-blow-how-closures-should-work, 0:09:49")</sup>

The context behaves as thread-local without using operating-system thread-local storage. The temporary allocator keeps its per-thread data in the context instead. <sup>[1](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=7807s "valigo-2025-10-19-test-runner-from-scratch-advanced, 2:10:07") [2](https://www.youtube.com/watch?v=hFl7IyxbuE4&t=4282s "valigo-2025-11-13-opengl-bindings-from-scratch-jai, 1:11:22")</sup>

---

Generated from [`docs/language/context.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/context.md).
