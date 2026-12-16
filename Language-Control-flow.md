`if`, `ifx`, `switch`, `while`, `goto`, `break`, `continue` and `assert`.

## if statements

An `if` condition does not need parentheses. A block may be empty. The parser rejects an `if` that has neither a `then` body nor an `else` body, even when a semicolon follows it (jaic does not yet: see `negative/control-flow-if-without-body`). The body of an `if` may be a single statement written without braces. <sup>[1](https://www.youtube.com/watch?v=QIaVIYaxTbA&t=13152s "jblow-stream-2021-08-26-juicing-2, 3:39:12") [2](https://www.youtube.com/watch?v=7EewJ3jrsbE&t=3045s "jblow-stream-2023-09-07-late-night-tired-sokoban-error-log, 0:50:45") [3](https://www.youtube.com/watch?v=AHnz1dwBPrE&t=979s "jblow-stream-2021-03-21-lets-improve-compiler, 0:16:19") [4](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=15281s "jblow-stream-rescuing-sidney-coleman-from-purgatory-3, 4:14:41")</sup>

Stacked conditions are allowed syntactically, and when conditions are stacked, only the first one is checked. The `then` keyword may introduce a single statement as the body of a condition. <sup>[1](https://www.youtube.com/watch?v=K319-Msy7uI&t=4124s "tsoding-daily-2022-12-10-coding-rope-secret-language-you-have, 1:08:44") [2](https://www.youtube.com/watch?v=K319-Msy7uI&t=4120s "tsoding-daily-2022-12-10-coding-rope-secret-language-you-have, 1:08:40") [3](https://www.reddit.com/r/Jai/comments/1uszgkf/another_jai_ls_formatter_syntaxhighlight/owsutbo/ "reddit-2026-07-10-another-jai-ls-formatter-syntaxhighlight-owsutbo")</sup>

```jai
if x then y;
```

An `if` condition cannot contain a declaration. The braces of an `if` open a scope, so a name declared inside is gone after it. The implicit conversion to `bool` applies only to the condition of an `if`, where an array is converted to `bool`, and no other position performs it. <sup>[1](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ycska/ "reddit-2023-02-10-transcript-december-2022-qa-j7ycska") [2](https://www.youtube.com/watch?v=OAIqCpqszVw&t=7023s "jblow-2022-12-21-programming-language-q-december-2022, 1:57:03") [3](https://www.youtube.com/watch?v=yke7obG0lQU&t=11545s "jblow-stream-2021-11-30-documentapalooza-day-2, 3:12:25") [4](https://www.youtube.com/watch?v=mEXk8gnX2u0&t=1125s "jblow-stream-2019-01-29-compiler-demo, 0:18:45") [5](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=465s "jblow-2018-02-13-demo-arguments-after-varargs-array-bool, 0:07:45")</sup>

The language distinguishes a runtime `if` from a compile-time `if`. The condition of an `if`/`else` may be evaluated at runtime. The `if x == { case ... }` form matches integers, strings, enums, booleans, arrays and floating-point values. <sup>[1](https://www.youtube.com/watch?v=e6crOMC9WCE&t=1190s "software-unscripted-2025-11-15-jonathan-blow-programming-language-design, 0:19:50") [2](https://www.youtube.com/watch?v=_zT7FfgDCSI&t=11244s "valigo-2025-10-25-native-desktop-programming-immediate-mode-ui, 3:07:24") [3](https://www.youtube.com/watch?v=Fb-a8ZUVxoQ&t=1023s "steven-mccauley-2026-11-25-learning-jai-programming-episode-8, 0:17:03")</sup>

## if expressions

`if` is a statement and cannot be used as an expression: `x := if flag then 1 else 2;` is an error. The expression form is `ifx`, below. Each branch of an `ifx` may hold several statements, and its final statement has to produce a value. <sup>[1](https://www.youtube.com/watch?v=Gfx7e8WQKCk&t=8944s "tsoding-daily-2024-12-10-jai-ready-production, 2:29:04") [2](https://www.youtube.com/watch?v=juXdhS_erNQ&t=5439s "jblow-stream-2021-11-25-compiler-work-sorry-fake-news-marathon, 1:30:39") [3](https://www.youtube.com/watch?v=Fb-a8ZUVxoQ&t=606s "steven-mccauley-2026-11-25-learning-jai-programming-episode-8, 0:10:06")</sup>

The `then` and `else` branches of an `ifx` must have matching types. The `else` clause is optional, and without it the expression gives the default value for the type of its `then` branch. <sup>[1](https://www.youtube.com/watch?v=0lzLYyagy20&t=13880s "jblow-stream-2020-07-23-programming-ocean-antics, 3:51:20") [2](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=11937s "jblow-stream-2021-11-21-changing-laws-universe, 3:18:57") [3](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=11942s "jblow-stream-2021-11-21-changing-laws-universe, 3:19:02")</sup>

## ifx

`ifx` is the expression form of a conditional, and it works like a ternary operator. Its clauses are introduced by `then` and `else`. Its value may be used directly, with no variable receiving the result. <sup>[1](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=7867s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 2:11:07") [2](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=7984s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 2:13:04")</sup>

An `ifx` may omit `then`, in which case the condition's value is the result of the `then` branch. An `ifx` may also be written as a condition followed by `else` and an expression, and that expression is selected when the condition is false. When an `ifx` has an `else`, only the selected branch is evaluated, and the result is that branch's value. <sup>[1](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=8119s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 2:15:19") [2](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=7640s "jblow-stream-2023-07-12-treemap-viewer-part-3, 2:07:20") [3](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=13449s "jblow-stream-2021-11-21-changing-laws-universe, 3:44:09")</sup>

```jai
group_fraction := cast(float) (new_fill_weight / ifx root_weight else 1);
```

Both branch expressions of an `ifx` have to agree in type, and implicit casts are inserted where required. When the branches are blocks, the final statement of each one supplies that block's result. <sup>[1](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=7885s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 2:11:25") [2](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=8017s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 2:13:37") [3](https://www.youtube.com/watch?v=eHbTD8_-2ak&t=5274s "jblow-stream-2023-02-03-chai-lattes-all-day, 1:27:54")</sup>

An `ifx` written as a statement whose block bodies end in statements, such as assignments, runs as an `if` and gives no value. <sup>[1](https://github.com/mimhufford/adventofcode/blob/773bc0b0c30a1882e289b512b67b46598b478464/2019/18.jai#L14 "mimhufford/adventofcode, 2019/18.jai:14")</sup>

The `else` part of an `ifx` may be left out. When the condition is false in that case, the `ifx` returns the default value of its `then` expression's type. <sup>[1](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=13428s "jblow-stream-2021-11-21-changing-laws-universe, 3:43:48") [2](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=13637s "jblow-stream-2021-11-21-changing-laws-universe, 3:47:17") [3](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=13440s "jblow-stream-2021-11-21-changing-laws-universe, 3:44:00")</sup>

```jai
value := ifx do_it then 24;
```

## switch

A `case` clause consists of the keyword `case` and a value. A case body holds statements up to the next `case` or the end of the enclosing block. Writing `case x` opens its own scope, with no braces required. When a case scope ends, its destructors and deferred statements run, and constructions take place when the scope opens. <sup>[1](https://www.youtube.com/watch?v=K319-Msy7uI&t=3950s "tsoding-daily-2022-12-10-coding-rope-secret-language-you-have, 1:05:50") [2](https://www.youtube.com/watch?v=Q-nI_tn8b3M&t=3514s "unofficial-abner-coimbre-2019-01-11-1-jai-wednesday-language-basics, 0:58:34") [3](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=9056s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 2:30:56") [4](https://www.youtube.com/watch?v=yJukJS81o-k&t=944s "jblow-2017-05-27-demo-switch-location, 0:15:44")</sup>

Switch cases break by default, so execution does not continue into the next case. The `through` directive makes a case fall through to the following case. <sup>[1](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=886s "valigo-2026-06-16-power-simplicity-jai, 0:14:46")</sup>

Case values must be known at compile time, and a case label cannot use the value of a runtime variable. The condition of a `switch` is evaluated even when the `switch` has no cases. A conditional marked `complete` must handle every case of its enum, or the compiler reports an error. <sup>[1](https://www.youtube.com/watch?v=_zT7FfgDCSI&t=11235s "valigo-2025-10-25-native-desktop-programming-immediate-mode-ui, 3:07:15") [2](https://www.youtube.com/watch?v=HXC5ufZf5wc&t=158s "jblow-2017-05-27-q-switch-location, 0:02:38") [3](https://www.youtube.com/watch?v=hktA9XENKYc&t=4769s "jblow-stream-2026-02-05-value, 1:19:29") [4](https://www.youtube.com/watch?v=s05rmOp5Hfg&t=9780s "jblow-stream-2020-12-04-lets-debug-gameplay-maybe-more-profile, 2:43:00")</sup>

## while loops

A `while` condition may be a declaration, and the loop continues as long as the initializer yields a value, including integer results instead of booleans. The language has no do-while loop: `do { ... } while cond;` is an error. <sup>[1](https://www.youtube.com/watch?v=_gjMXkO3v40&t=4624s "jblow-stream-2022-08-03-counter-strike-watch-party, 1:17:04") [2](https://www.youtube.com/watch?v=bW_Y5D5Mm9M&t=6649s "tsoding-daily-2026-10-31-last-audio-library-youll-need, 1:50:49")</sup>

A variable declared this way can be used with other named loop control, such as `continue`. A variable declared this way can name the loop so that `break` exits it. <sup>[1](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ycx8x/ "reddit-2023-02-10-transcript-december-2022-qa-j7ycx8x") [2](https://www.youtube.com/watch?v=_gjMXkO3v40&t=410s "jblow-stream-2022-08-03-counter-strike-watch-party, 0:06:50")</sup>

```jai
while x := f(5) {
    break x;
}
```

## break and continue

A `break` is valid only within a loop. Without a label, `break` exits the innermost enclosing loop. A labeled `break` names the loop to exit, and it can exit an enclosing loop. <sup>[1](https://www.youtube.com/watch?v=c0y6oym1U_Y&t=10993s "jblow-stream-2020-01-07-metaprogramming-stuff-2, 3:03:13") [2](https://www.youtube.com/watch?v=16F0PAWNVxo&t=18419s "jblow-stream-2019-09-04-compiler-pro-gramming, 5:06:59") [3](https://www.youtube.com/watch?v=16F0PAWNVxo&t=18382s "jblow-stream-2019-09-04-compiler-pro-gramming, 5:06:22") [4](https://www.youtube.com/watch?v=zyq7kNx3SbQ&t=543s "steven-mccauley-2026-11-25-learning-jai-programming-episode-9, 0:09:03") [5](https://www.youtube.com/watch?v=IUIGvN_XeKg&t=13442s "jblow-stream-2019-10-01-compiler-programming-better-error-messages, 3:44:02") [6](https://www.reddit.com/r/Jai/comments/1t5qefw/why_jai_wont_have_goto/okc0vbv/ "reddit-2026-05-06-why-jai-wont-have-goto-okc0vbv")</sup>

```jai
for x: xs_array {

  for y: ys_array {

    break x; //breaks from top array
  }
}
```

`continue` skips what remains of the current iteration and advances to the next one. A `continue` may take a loop label, which selects the enclosing loop that continues. <sup>[1](https://www.youtube.com/watch?v=US8eya3XYiQ&t=4575s "jblow-stream-2026-06-25-delivering-value-people, 1:16:15") [2](https://www.youtube.com/watch?v=US8eya3XYiQ&t=4577s "jblow-stream-2026-06-25-delivering-value-people, 1:16:17")</sup>

```jai
continue single;
```

## goto

The language has no `goto` statement. Uses of `goto` from C code have no equivalent construct in the language. <sup>[1](https://www.youtube.com/watch?v=Fb-a8ZUVxoQ&t=124s "steven-mccauley-2026-11-25-learning-jai-programming-episode-8, 0:02:04") [2](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=7273s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club, 2:01:13") [3](https://www.youtube.com/watch?v=eEHqCZpYtOE&t=5213s "tsoding-daily-2025-01-02-what-do-you-need-select-poll, 1:26:53") [4](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=6463s "jblow-2019-10-31-livestream-metaprogramming-use-case-command-line, 1:47:43")</sup>

## assert

`assert` is declared by the `Basic` module as a macro (`#expand`), so it can take an optional message and format arguments, and it records the caller's location. <sup>[1](https://www.youtube.com/watch?v=trovE-5Z_cI&t=6312s "jblow-stream-2019-01-29-compiler-work, 1:45:12") [2](https://www.youtube.com/watch?v=X6JC3JC8dyQ&t=3293s "jblow-stream-2019-01-29-compiler-programming-6, 0:54:53") [3](https://www.youtube.com/watch?v=ZhQF7QqeKN4&t=1153s "jblow-2015-09-28-livestream-asynchronous-ogg-decompression-adpcm, 0:19:13")</sup>

`assert` expects a `bool` argument. Passing a `*Entity` value to it is reported as a mismatching-indirection error. When an assertion fails, execution halts, and the report gives the source position and, inside nested calls, a call stack. <sup>[1](https://www.youtube.com/watch?v=xamT3Z0N2mM&t=4570s "jblow-stream-2022-03-18-undo-situation, 1:16:10") [2](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=7777s "jblow-stream-2023-07-12-treemap-viewer-part-3, 2:09:37")</sup>

### Compile-time assertions

Inside a function body, a compile-time assertion may verify a property of a struct. When a compile-time assertion fails, the compiler reports an error and names it a compile-time assertion failure. <sup>[1](https://www.youtube.com/watch?v=vCw5mqZzjFk&t=5898s "jblow-stream-2021-12-24-late-night-chill-compiler-stream, 1:38:18") [2](https://www.youtube.com/watch?v=fLFe_Lk80ZQ&t=19186s "jblow-stream-2021-03-26-animation-export-plugin, 5:19:46") [3](https://www.youtube.com/watch?v=gwwHZflJ13o&t=9645s "jblow-stream-2020-12-03-programming-compiler-stuff-not-enough-sleep, 2:40:45")</sup>

---

Generated from [`docs/language/control-flow.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/control-flow.md).
