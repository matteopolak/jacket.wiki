The `defer` statement and when deferred code runs.

## Syntax

The `defer` keyword is followed by one statement, which does not run where it is written. Any statement can be deferred, including a declaration, and a block can serve as the deferred statement. A deferred block may contain a `for` loop. <sup>[1](https://www.youtube.com/watch?v=yA832ZjouoA&t=2611s "jblow-stream-2019-01-29-big-structural-change-again-compiler-uh, 0:43:31") [2](https://www.youtube.com/watch?v=59lKAlb6cRg&t=1697s "jblow-2016-03-04-demo-code-modification, 0:28:17") [3](https://www.youtube.com/watch?v=XJpDfu7zjYY&t=5645s "jblow-stream-2021-07-28-harvey-dent-can-we-trust-him-xjpdfu7zjyy, 1:34:05") [4](https://www.youtube.com/watch?v=UTqZNujQOlA&t=1473s "jblow-2014-10-31-demo-base-language-compile-time-execution, 0:24:33")</sup>

A deferred statement can also be an expression such as `1 + 8`, or a compound assignment such as `range *= 2`. The example below defers an assignment to `doing_level_init`. <sup>[1](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=3911s "jblow-stream-rescuing-sidney-coleman-from-purgatory-3, 1:05:11") [2](https://www.youtube.com/watch?v=hx8laU_uyB4&t=16724s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 4:38:44") [3](https://www.youtube.com/watch?v=ivB54Rvio1s&t=309s "jblow-stream-2020-01-08-morning-movement-debugging, 0:05:09")</sup>

```jai
defer doing_level_init = false;
```

### Conditional defer

`defer if` applies a condition to the deferred statement, so the statement executes only when the condition holds. The example below defers a conditional call to `reset`. <sup>[1](https://www.youtube.com/watch?v=dC9uD8LzInk&t=1214s "jblow-stream-2023-12-18-game-n-compiler, 0:20:14")</sup>

```jai
defer if do_reset reset(builder);
```

## Scope and exit

The deferred statement runs once the current scope ends, and that scope may be a loop body or a block nested in a function body. `defer` applies at block level, not only at procedure level, so a block does not have to be wrapped in a function to use it. <sup>[1](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1418s "valigo-2026-05-19-world-not-ready-jai, 0:23:38") [2](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1428s "valigo-2026-05-19-world-not-ready-jai, 0:23:48") [3](https://www.reddit.com/r/Jai/comments/1t5qefw/why_jai_wont_have_goto/okew7pz/ "reddit-2026-05-07-why-jai-wont-have-goto-okew7pz") [4](https://www.youtube.com/watch?v=52Tp3wuAuOw&t=1990s "jblow-stream-2018-08-28-compiler-programming-jon-blow-plays-dead, 0:33:10")</sup>

A deferred statement runs when its scope closes by any exit, including an early `return`. Leaving a block runs only those deferred statements that were reached before control left. The top-level scope of a function runs its deferred statements at function exit. <sup>[1](https://www.youtube.com/watch?v=lQ89ewXwMvk&t=2533s "raphael-luba-2026-05-14-compiler-bug-smashing-party-lq89ewxwmvk, 0:42:13") [2](https://www.youtube.com/watch?v=FjsLxRyfUsw&t=3217s "jblow-stream-2019-11-06-chillaxed-compiler-working-stream, 0:53:37") [3](https://www.youtube.com/watch?v=D_3GiEebkaU&t=2214s "jblow-stream-2019-09-04-compiler-cleanups-restructurings-d3gieebkau, 0:36:54")</sup>

### Early return

The deferred statement is executed ahead of the return performed by `or_return`, so a global variable may be changed first. The example below defers an assignment to a global and then uses `or_return`. <sup>[1](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=10290s "valigo-2025-01-17-releasing-else-return-macros-today, 2:51:30")</sup>

```jai
defer global = 420
or_return sad
```

### Loop bodies

Code deferred within a loop body is tied to that body's scope, so it executes once for every pass through the body and not at the end of the enclosing function. A `defer` at the start of a loop body makes the counter advance even when `break` or `continue` leaves the body early. The example below shows that the increment runs after the `print` in each iteration. <sup>[1](https://www.youtube.com/watch?v=D_3GiEebkaU&t=2239s "jblow-stream-2019-09-04-compiler-cleanups-restructurings-d3gieebkau, 0:37:19") [2](https://www.youtube.com/watch?v=PSJO-tM05eU&t=548s "steven-mccauley-2026-11-23-learning-jai-programming-episode-6, 0:09:08") [3](https://www.youtube.com/watch?v=zyq7kNx3SbQ&t=480s "steven-mccauley-2026-11-25-learning-jai-programming-episode-9, 0:08:00") [4](https://www.reddit.com/r/Jai/comments/1cleaxx/question_about_defer_from_a_newbie/l2tkjr2/ "reddit-2024-05-06-question-about-defer-from-newbie-l2tkjr2")</sup>

```jai
i:=0;
while true {
  defer i += 1;
  print("%, ", i);
}
```

## Execution order

Several deferred statements in the same scope run in the reverse of the order in which they were deferred, so the most recently deferred one runs first. Deferred statements of an inner scope run before those of the enclosing scope. <sup>[1](https://www.youtube.com/watch?v=PSJO-tM05eU&t=511s "steven-mccauley-2026-11-23-learning-jai-programming-episode-6, 0:08:31") [2](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=4509s "jblow-stream-2019-09-04-compiler-pro-gramming-bwmv4sox3re, 1:15:09") [3](https://www.youtube.com/watch?v=UTqZNujQOlA&t=1491s "jblow-2014-10-31-demo-base-language-compile-time-execution, 0:24:51") [4](https://www.reddit.com/r/Jai/comments/1cleaxx/question_about_defer_from_a_newbie/l2yf2tj/ "reddit-2024-05-07-question-about-defer-from-newbie-l2yf2tj")</sup>

## Evaluation

Variables referenced by a deferred statement are read at the time that statement executes. A `defer` does not copy the value of a variable when it is scheduled, and a `defer` expression is evaluated at runtime. Deferred code is emitted statically before the return instruction. The `defer` statement adds no runtime overhead. <sup>[1](https://www.youtube.com/watch?v=PSJO-tM05eU&t=1055s "steven-mccauley-2026-11-23-learning-jai-programming-episode-6, 0:17:35") [2](https://www.youtube.com/watch?v=Fl3CV7L6faQ&t=4489s "jblow-2017-01-29-livestream-hotloaded-variable-tweak-file, 1:14:49") [3](https://www.reddit.com/r/Jai/comments/1b5k5w0/questions_on_directives/ktcx9i8/ "reddit-2024-03-04-questions-directives-ktcx9i8") [4](https://www.youtube.com/watch?v=dWGMzx9AF3M&t=6394s "jblow-stream-2023-02-20-golden-monkeyfest-22, 1:46:34") [5](https://www.youtube.com/watch?v=iebyq02019M&t=7907s "jblow-stream-2023-10-11-gang-gang-ice-cream-so-good, 2:11:47")</sup>

## Macros

A plain `defer` inside a macro belongs to the scope of the macro call, and its deferred statements must not run beyond the macro's own scope. The scope modifier attaches to `defer` as `defer,scope(...)`, which takes the `Scope` value `S` and places the deferred statement there, not in the macro's own scope. <sup>[1](https://www.youtube.com/watch?v=S7FvdaMUTdc&t=4628s "tsoding-daily-2026-07-10-making-adaptable-music-player, 1:17:08") [2](https://www.youtube.com/watch?v=mUySSHkBNvQ&t=459s "jblow-stream-2021-05-24-editing-text-files, 0:07:39") [3](https://github.com/kevinw/peel/commit/c94c182cff8c36f127ec5371050f993b85e91075 "corpus-commits-2026-12-04-update-big-jai-version-kevinw-peel") [4](https://github.com/kevinw/jai-gpu/commit/c946c8030449f62adf74638873a2da30dad0e5a4 "corpus-commits-2026-12-04-update-jai-compiler-version-kevinw-jai") [5](https://github.com/focus-editor/focus/commit/c6cf21a8304a0fae5a7d37f0e56964e39dcd26ea "corpus-commits-2026-12-04-update-jai-syntax-highlighting-version-version-focus-editor")</sup>

## Context

`push_context,defer_pop` pushes a context for the operation that follows it. With `defer_pop`, the new context stays in effect until the function ends, and then the previous context is restored. A scope can be named explicitly in `push_context,defer_pop(caller) expr;`, which pops the context when the scope `caller` closes. The example below uses this form with an initializer. <sup>[1](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=8854s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club, 2:27:34") [2](https://github.com/kevinw/peel/commit/c94c182cff8c36f127ec5371050f993b85e91075 "corpus-commits-2026-12-04-update-big-jai-version-kevinw-peel")</sup>

```jai
push_context, defer_pop .{value = 333};
```

## Static if

A `defer` inside a `static if` branch is placed in the surrounding function and runs when that function ends. It does not belong to the scope of the branch. <sup>[1](https://www.youtube.com/watch?v=obk844gskfM&t=8443s "jblow-stream-2020-12-04-compiler-modules-game-making-profiling-happen, 2:20:43") [2](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=15518s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club, 4:18:38")</sup>

## Restrictions

### Placement in macros

A `defer` may appear only in the top-level statement list of a macro, and the compiler rejects a `defer` placed anywhere else in a macro. <sup>[1](https://www.youtube.com/watch?v=ZFjUFMJ0ZxY&t=4501s "jblow-stream-2021-12-16-saturday-night-value-delivery-party, 1:15:01") [2](https://www.youtube.com/watch?v=-36xXarIGlg&t=3439s "jblow-stream-2021-12-19-delivering-value-people-short-stream, 0:57:19")</sup>

### Return

`defer return` is illegal. Placing `return` within the body of a `defer` is also illegal, and the compiler reports it as an error. <sup>[1](https://www.youtube.com/watch?v=D6ajlE5J5aE&t=10150s "jblow-stream-2019-09-04-compiler-pro-gramming-d6ajle5j5ae, 2:49:10") [2](https://www.youtube.com/watch?v=D_3GiEebkaU&t=2293s "jblow-stream-2019-09-04-compiler-cleanups-restructurings-d3gieebkau, 0:38:13") [3](https://www.youtube.com/watch?v=D_3GiEebkaU&t=3121s "jblow-stream-2019-09-04-compiler-cleanups-restructurings-d3gieebkau, 0:52:01")</sup>

---

Generated from [`docs/language/defer.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/defer.md). Fix the source, not this page.
