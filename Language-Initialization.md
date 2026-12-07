Default initialization, initializers, `---` and zero values.

## Default initialization

Variables are initialized by default unless a declaration states otherwise. A variable is zero-initialized when it is declared, and every element of a struct is set to zero. A null pointer marks a pointer as unavailable. When a structure is zero-initialized, its pointer members are set to null. <sup>[1](https://www.youtube.com/watch?v=dOOSZt8gU9k&t=6660s "jblow-stream-2023-06-09-compilerrrrrr, 1:51:00") [2](https://www.youtube.com/watch?v=LZ0GZU7mcwc&t=3167s "andreherman-2026-11-18-pong-from-scratch-jai-1, 0:52:47") [3](https://www.youtube.com/watch?v=ZUWICLjAiH0&t=1370s "valigo-2026-04-20-why-uninitialized-variables-are-so-extremely, 0:22:50") [4](https://www.youtube.com/watch?v=ZLJzykUVN10&t=1838s "tsoding-daily-2023-10-01-compiler-all-you-need-refactoring-without, 0:30:38")</sup>

## Uninitialized declarations

A declaration whose initializer is `---` is explicitly uninitialized. Clearing its memory is skipped. The declaration therefore has no default value, and a zero shown in its memory does not mean the language set it to zero. An uninitialized value cannot be destructed safely. When an array element holds a copy, that element must be destructed before another value is written over it. <sup>[1](https://www.youtube.com/watch?v=wWTon5J2uhs&t=5105s "jblow-2014-11-09-default-values-explicit-uninitialization-part-1, 1:25:05") [2](https://www.youtube.com/watch?v=bSoT14x2iZE&t=2404s "data-types-variables-2026-11-20-learning-jai-programming-episode-3, 0:40:04") [3](https://www.youtube.com/watch?v=1b6dWlmc6pA&t=3703s "jblow-stream-2019-09-04-compiler-progress-report, 1:01:43")</sup>

## Initializers

`initializer_of` is a compiler query kind, and the compiler creates each such query on the fly instead of finding it declared in a source file. For a struct, `#initializer_of` yields a procedure that supplies default values. When that procedure is called for a primitive type, it supplies no default, and in particular no value such as `false`. Generated initializers place zero into each gap in a struct. <sup>[1](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=8066s "valigo-2025-01-17-releasing-else-return-macros-today, 2:14:26") [2](https://www.youtube.com/watch?v=cA0qzsnmiQE&t=2584s "valigo-2024-12-28-epic-metaprogramming-maybe-wrapping-it-up, 0:43:04") [3](https://www.youtube.com/watch?v=cA0qzsnmiQE&t=2598s "valigo-2024-12-28-epic-metaprogramming-maybe-wrapping-it-up, 0:43:18") [4](https://www.youtube.com/watch?v=gOza1FoTMqo&t=797s "jblow-stream-2026-04-24-deleting-code-very-short-stream-before, 0:13:17")</sup>

## Non-zero initialization data

A struct marked with non-zero init data skips its initializer whenever all of its contents are zero. A struct that carries no non-zero initialization content takes the zeroing path. <sup>[1](https://www.youtube.com/watch?v=u7twMK0W9Bg&t=8376s "jblow-stream-2019-01-29-compiler-bug-fixin, 2:19:36") [2](https://www.youtube.com/watch?v=A3qFlth_Y8I&t=3421s "jblow-stream-2019-10-01-dank-compiler-improvement-memes, 0:57:01")</sup>

## Global initialization

Outside an imperative scope, a non-constant declaration accepts only a constant initial value. The compiler determines how to initialize a global value after type checking. Loading an executable runs its initialization code in an order that is not arbitrary. <sup>[1](https://www.youtube.com/watch?v=z-BShQ92aiw&t=274s "jblow-2018-02-05-super-stream-sunday-more-compiler-debugging, 0:04:34") [2](https://www.youtube.com/watch?v=z-BShQ92aiw&t=543s "jblow-2018-02-05-super-stream-sunday-more-compiler-debugging, 0:09:03") [3](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=9486s "jblow-stream-2021-07-21-discussion-about-notes, 2:38:06")</sup>

## Inline initialization

Initialization logic can be written in line. The default initial values of a stack-allocated value are spelled out in code. <sup>[1](https://www.youtube.com/watch?v=TH9VCN6UkyQ&t=2910s "jblow-2014-09-19-ideas-about-new-programming-language-games, 0:48:30") [2](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=1817s "jblow-2018-01-06-demo-enum-flags-unions-anonymous-structs, 0:30:17")</sup>

---

Generated from [`docs/language/initialization.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/initialization.md). Fix the source, not this page.
