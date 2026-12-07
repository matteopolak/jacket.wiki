Declaring a macro, its parameters and arguments, calls and return.

## Declaration

Code that uses a macro must come after the macro's declaration. A variable declared inside a macro can be referred to from another function's scope without a backtick prefix. That variable exists in both the local scope and the other function's scope, and the two are linked, which lets the other function's scope locate it. <sup>[1](https://www.youtube.com/watch?v=n4HzpVrlOwk&t=826s "jblow-clips-2026-09-08-jonathan-blow-who-controls-open-source, 0:13:46") [2](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=7981s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 2:13:01") [3](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=7994s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 2:13:14")</sup>

## Calls

A macro call uses function-call syntax, not a token-level syntax extension. During overload resolution, a macro is matched through an implicit cast to `code`, and the casting distance of that cast sets its priority. <sup>[1](https://www.youtube.com/watch?v=ywtiRIcta-I&t=7426s "jblow-stream-2020-12-03-programming, 2:03:46") [2](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=8823s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 2:27:03")</sup>

## Arguments

Each macro argument is a run of tokens delimited by commas, and it is not a parsed expression. Wrapping an expression in parentheses makes its tokens count as one argument. Macros are polymorphic in their arguments. In a varargs list, every argument has the same type unless the `any` type is used. <sup>[1](https://www.youtube.com/watch?v=ZN4Nk4zHksU&t=5275s "tsoding-daily-2024-01-07-you-dont-need-dom, 1:27:55") [2](https://www.youtube.com/watch?v=ZN4Nk4zHksU&t=5498s "tsoding-daily-2024-01-07-you-dont-need-dom, 1:31:38") [3](https://www.youtube.com/watch?v=ZN4Nk4zHksU&t=5325s "tsoding-daily-2024-01-07-you-dont-need-dom, 1:28:45") [4](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=3745s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 1:02:25") [5](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=4770s "jblow-stream-2019-09-04-compiler-pro-gramming-bwmv4sox3re, 1:19:30")</sup>

## Passing macros to procedures

A macro may be given to a procedure as an argument when the procedure's parameter is compile-time, and the procedure evaluates the macro at that point. Anonymous macros can be supplied this way with values of different types. The following line passes three anonymous macros, applied to an S64, a string and a float 32 value. <sup>[1](https://www.youtube.com/watch?v=IUIGvN_XeKg&t=8305s "jblow-stream-2019-10-01-compiler-programming-better-error-messages, 2:18:25") [2](https://www.reddit.com/r/Jai/comments/wrtjwi/some_new_questions_about_jai/ikxsnux/ "reddit-2022-08-19-some-new-questions-about-jai-ikxsnux") [3](https://www.youtube.com/watch?v=IUIGvN_XeKg&t=8272s "jblow-stream-2019-10-01-compiler-programming-better-error-messages, 2:17:52")</sup>

```jai
macro of 7 and macro of hello and macro of minus 63.234
```

## Return

A `return` inside a macro exits the macro and continues at the calling site, as it does in a function. A return can also be marked so that it exits the enclosing procedure instead. <sup>[1](https://www.youtube.com/watch?v=Qi2leGzE2NI&t=15645s "jblow-stream-2021-11-15-high-bitrate-pro-compiler-streamer, 4:20:45") [2](https://www.youtube.com/watch?v=juXdhS_erNQ&t=9364s "jblow-stream-2021-11-25-compiler-work-sorry-fake-news-marathon, 2:36:04") [3](https://www.youtube.com/watch?v=juXdhS_erNQ&t=9373s "jblow-stream-2021-11-25-compiler-work-sorry-fake-news-marathon, 2:36:13")</sup>

## Placement

A macro call cannot appear inside an `if` statement, because the parser performs that check. Macro calls are likewise unsupported inside a `switch`. <sup>[1](https://www.youtube.com/watch?v=ovcF1veIYqo&t=9211s "jblow-stream-2020-01-08-saturday-compiler-improvement, 2:33:31") [2](https://www.youtube.com/watch?v=hx8laU_uyB4&t=9650s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 2:40:50")</sup>

---

Generated from [`docs/language/macro-calls.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/macro-calls.md). Fix the source, not this page.
