[Specification](Specification) › [Statements and control flow](Specification#statements-and-control-flow) › defer

The `defer` statement and when deferred code runs.

## Syntax

The `defer` keyword is followed by one statement, which does not run where it is written. Any statement can be deferred, including a declaration, and a block can serve as the deferred statement. A deferred block may contain a [`for`](Specification-for-loops-and-for_expansion#loop-form) loop.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

A deferred statement can also be an expression such as `1 + 8`, or a compound assignment such as `range *= 2`. The example below defers an assignment to `doing_level_init`.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

```jai
defer doing_level_init = false;
```

A deferred statement can also be an [`if`](Specification-Control-flow#if-statements) statement, since `if` is an ordinary statement and has no separate form with `defer`. The example below defers an `if` statement that calls `reset` when `do_reset` holds.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

```jai
defer if do_reset reset(builder);
```

## Scope and exit

The deferred statement runs once the current scope ends, and that scope may be a loop body or a block nested in a function body. `defer` applies at block level, not only at procedure level, so a block does not have to be wrapped in a function to use it.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

A deferred statement runs when its scope closes by any exit, including an early [`return`](Specification-Return-values#return-statements). Leaving a block runs only those deferred statements that were reached before control left. The top-level scope of a function runs its deferred statements at function exit.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

### Early return

The deferred statement is executed ahead of the return performed by [`or_return`](Specification-or_else-and-or_return#or_return), so a global variable may be changed first. The example below defers an assignment to a global and then uses `or_return`.<sup>[\[17\]](#ref-17)</sup>

```jai
defer global = 420
or_return sad
```

### Loop bodies

Code deferred within a loop body is tied to that body's scope, so it executes once for every pass through the body and not at the end of the enclosing function. A `defer` at the start of a loop body makes the counter advance even when [`break`](Specification-Control-flow#break-and-continue) or [`continue`](Specification-Control-flow#break-and-continue) leaves the body early. The example below shows that the increment runs after the `print` in each iteration.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

```jai
i:=0;
while true {
  defer i += 1;
  print("%, ", i);
}
```

## Execution order

Several deferred statements in the same scope run in the reverse of the order in which they were deferred, so the most recently deferred one runs first. Deferred statements of an inner scope run before those of the enclosing scope.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

## Evaluation

Variables referenced by a deferred statement are read at the time that statement executes. A `defer` does not copy the value of a variable when it is scheduled, and a `defer` expression is evaluated at runtime. Deferred code is emitted statically before the return instruction. The `defer` statement adds no runtime overhead.<sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

## Macros

A plain `defer` inside a macro belongs to the scope of the macro call, and its deferred statements must not run beyond the macro's own scope. The scope modifier attaches to `defer` as `defer,scope(...)`, which takes the `Scope` value `S` and places the deferred statement there, not in the macro's own scope.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup>

## Context

`push_context,defer_pop` pushes a context for the operation that follows it. With `defer_pop`, the new context stays in effect until the function ends, and then the previous context is restored. A scope can be named explicitly in `push_context,defer_pop(caller) expr;`, which pops the context when the scope `caller` closes. The example below uses this form with an initializer.<sup>[\[36\]](#ref-36)</sup><sup>[\[33\]](#ref-33)</sup>

```jai
push_context, defer_pop .{value = 333};
```

## Static if

A `defer` inside a `static if` branch is placed in the surrounding function and runs when that function ends. It does not belong to the scope of the branch.<sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup>

## Restrictions

### Placement in macros

A `defer` may appear only in the top-level statement list of a macro, and the compiler rejects a `defer` placed anywhere else in a macro.<sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup>

### Return

`defer return` is illegal. Placing [`return`](Specification-Return-values#return-statements) within the body of a `defer` is also illegal, and the compiler reports it as an error.<sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup>

## See also

- [Control flow](Specification-Control-flow)
- [for loops and for_expansion](Specification-for-loops-and-for_expansion)
- [for_expansion and iterator macros](Specification-for_expansion-and-iterator-macros)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Big structural change again on the compiler ... uh oh!!! (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:43:31](https://www.youtube.com/watch?v=yA832ZjouoA&t=2611s)
2. <a id="ref-2"></a>[Demo: Code Modification (Jonathan Blow, 2016), at 0:28:17](https://www.youtube.com/watch?v=59lKAlb6cRg&t=1697s)
3. <a id="ref-3"></a>[Harvey Dent, can we trust him? (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:34:05](https://www.youtube.com/watch?v=XJpDfu7zjYY&t=5645s)
4. <a id="ref-4"></a>[Demo: Base language, compile-time execution (Jonathan Blow, 2014), at 0:24:33](https://www.youtube.com/watch?v=UTqZNujQOlA&t=1473s)
5. <a id="ref-5"></a>[Rescuing Sidney Coleman from Purgatory (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:05:11](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=3911s)
6. <a id="ref-6"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:38:44](https://www.youtube.com/watch?v=hx8laU_uyB4&t=16724s)
7. <a id="ref-7"></a>[Morning Movement Debugging (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:05:09](https://www.youtube.com/watch?v=ivB54Rvio1s&t=309s)
8. <a id="ref-8"></a>[Programming: Oceananigans (8) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:07:03](https://www.youtube.com/watch?v=wgBubNXQlZw&t=4023s)
9. <a id="ref-9"></a>[Game 'n' Compiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:20:14](https://www.youtube.com/watch?v=dC9uD8LzInk&t=1214s)
10. <a id="ref-10"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:23:38](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1418s)
11. <a id="ref-11"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:23:48](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1428s)
12. <a id="ref-12"></a>[r/Jai threads (chivvii, 2026)](https://www.reddit.com/r/Jai/comments/1t5qefw/why_jai_wont_have_goto/okew7pz/)
13. <a id="ref-13"></a>[Compiler Programming \& Jon Blow plays Dead Cells (UNOFFICIAL Jonathan Blow stream archive, 2018), at 0:33:10](https://www.youtube.com/watch?v=52Tp3wuAuOw&t=1990s)
14. <a id="ref-14"></a>[Compiler bug smashing party! 🐞🔨 (Raphael Luba, 2026), at 0:42:13](https://www.youtube.com/watch?v=lQ89ewXwMvk&t=2533s)
15. <a id="ref-15"></a>[Chillaxed Compiler Working Stream (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:53:37](https://www.youtube.com/watch?v=FjsLxRyfUsw&t=3217s)
16. <a id="ref-16"></a>[Compiler Cleanups and Restructurings (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:36:54](https://www.youtube.com/watch?v=D_3GiEebkaU&t=2214s)
17. <a id="ref-17"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 2:51:30](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=10290s)
18. <a id="ref-18"></a>[Compiler Cleanups and Restructurings (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:37:19](https://www.youtube.com/watch?v=D_3GiEebkaU&t=2239s)
19. <a id="ref-19"></a>[Learning Jai Programming – Episode 6 | Structs, Pointers, Linked Lists \& #as (Steven McCauley, 2026), at 0:09:08](https://www.youtube.com/watch?v=PSJO-tM05eU&t=548s)
20. <a id="ref-20"></a>[Learning Jai Programming– Episode 9 | Loops, Reflection \& Type Information (Steven McCauley, 2026), at 0:08:00](https://www.youtube.com/watch?v=zyq7kNx3SbQ&t=480s)
21. <a id="ref-21"></a>[r/Jai threads (Kanelbull3, 2024)](https://www.reddit.com/r/Jai/comments/1cleaxx/question_about_defer_from_a_newbie/l2tkjr2/)
22. <a id="ref-22"></a>[Learning Jai Programming – Episode 6 | Structs, Pointers, Linked Lists \& #as (Steven McCauley, 2026), at 0:08:31](https://www.youtube.com/watch?v=PSJO-tM05eU&t=511s)
23. <a id="ref-23"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:15:09](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=4509s)
24. <a id="ref-24"></a>[Demo: Base language, compile-time execution (Jonathan Blow, 2014), at 0:24:51](https://www.youtube.com/watch?v=UTqZNujQOlA&t=1491s)
25. <a id="ref-25"></a>[r/Jai threads (DustinGadal, 2024)](https://www.reddit.com/r/Jai/comments/1cleaxx/question_about_defer_from_a_newbie/l2yf2tj/)
26. <a id="ref-26"></a>[Learning Jai Programming – Episode 6 | Structs, Pointers, Linked Lists \& #as (Steven McCauley, 2026), at 0:17:35](https://www.youtube.com/watch?v=PSJO-tM05eU&t=1055s)
27. <a id="ref-27"></a>[Livestream: Hotloaded Variable-Tweak File (Jonathan Blow, 2017), at 1:14:49](https://www.youtube.com/watch?v=Fl3CV7L6faQ&t=4489s)
28. <a id="ref-28"></a>[r/Jai threads (C4p14in3, 2024)](https://www.reddit.com/r/Jai/comments/1b5k5w0/questions_on_directives/ktcx9i8/)
29. <a id="ref-29"></a>[Golden Monkeyfest '22 (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:46:34](https://www.youtube.com/watch?v=dWGMzx9AF3M&t=6394s)
30. <a id="ref-30"></a>[Gang gang! Ice cream so good! (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:11:47](https://www.youtube.com/watch?v=iebyq02019M&t=7907s)
31. <a id="ref-31"></a>[Making Adaptable Music Player (Tsoding Daily, 2026), at 1:17:08](https://www.youtube.com/watch?v=S7FvdaMUTdc&t=4628s)
32. <a id="ref-32"></a>[Editing Text Files (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:07:39](https://www.youtube.com/watch?v=mUySSHkBNvQ&t=459s)
33. <a id="ref-33"></a>[update for big jai beta \<version\> (Kevin Watters, 2026)](https://github.com/kevinw/peel/commit/c94c182cff8c36f127ec5371050f993b85e91075)
34. <a id="ref-34"></a>[Update for jai compiler beta \<version\> (Kevin Watters, 2026)](https://github.com/kevinw/jai-gpu/commit/c946c8030449f62adf74638873a2da30dad0e5a4)
35. <a id="ref-35"></a>[Update jai syntax highlighting for version \<version\> (unknown, 2026)](https://github.com/focus-editor/focus/commit/c6cf21a8304a0fae5a7d37f0e56964e39dcd26ea)
36. <a id="ref-36"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:27:34](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=8854s)
37. <a id="ref-37"></a>[Compiler Modules+Game: Making Profiling Happen Again (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:20:43](https://www.youtube.com/watch?v=obk844gskfM&t=8443s)
38. <a id="ref-38"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 4:18:38](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=15518s)
39. <a id="ref-39"></a>[Saturday Night Value Delivery Party (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:15:01](https://www.youtube.com/watch?v=ZFjUFMJ0ZxY&t=4501s)
40. <a id="ref-40"></a>[Delivering Value to the People (short stream) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:57:19](https://www.youtube.com/watch?v=-36xXarIGlg&t=3439s)
41. <a id="ref-41"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:49:10](https://www.youtube.com/watch?v=D6ajlE5J5aE&t=10150s)
42. <a id="ref-42"></a>[Compiler Cleanups and Restructurings (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:38:13](https://www.youtube.com/watch?v=D_3GiEebkaU&t=2293s)
43. <a id="ref-43"></a>[Compiler Cleanups and Restructurings (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:52:01](https://www.youtube.com/watch?v=D_3GiEebkaU&t=3121s)

---

Source: [`docs/spec/statements/defer.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/statements/defer.md), published with its references linked.
