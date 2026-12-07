`main` and how the compiler picks the entry point.

## Designating the entry point

A program's entry point is the function named `main`, and the compiler searches for functions with that name and tags them as the entry point. The entry point must be declared in global scope, and a function definition for it is written as `main :: ()`. <sup>[1](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=5151s "writing-my-first-2026-11-18-learning-jai-programming-episode-1, 1:25:51") [2](https://www.youtube.com/watch?v=9QE-z0aQheU&t=457s "jblow-2017-01-25-livestream-compiler-refactoring-cleanup, 0:07:37") [3](https://www.youtube.com/watch?v=9QE-z0aQheU&t=1471s "jblow-2017-01-25-livestream-compiler-refactoring-cleanup, 0:24:31") [4](https://www.youtube.com/watch?v=AwbLjR46HkY&t=1653s "tsoding-daily-2022-06-21-trying-jai-language-first-time, 0:27:33")</sup>

## Signature

The entry point takes no arguments and returns no values, and the compiler rejects an entry point that declares arguments. It must not be foreign, polymorphic, or compile-time-only. <sup>[1](https://www.youtube.com/watch?v=7xrskLZe0OY&t=257s "valigo-2026-05-19-world-not-ready-jai, 0:04:17") [2](https://www.youtube.com/watch?v=KHIeP_-Kp00&t=4060s "jblow-2017-07-27-compiler-debugging-message-phase-loop, 1:07:40") [3](https://www.youtube.com/watch?v=9QE-z0aQheU&t=1938s "jblow-2017-01-25-livestream-compiler-refactoring-cleanup, 0:32:18")</sup>

## Restrictions

A procedure named `main` cannot be an intrinsic, and the entry point cannot be marked `compiler`. <sup>[1](https://www.youtube.com/watch?v=KCWVusIztlY&t=2182s "jblow-2019-04-05-compiler-programming-intrinsics-memcpy-memset, 0:36:22") [2](https://www.youtube.com/watch?v=9QE-z0aQheU&t=5383s "jblow-2017-01-25-livestream-compiler-refactoring-cleanup, 1:29:43")</sup>

## Generated entry point

The compiler generates an entry point that calls `main` and halts after `main` returns. An empty entry point name string selects the default entry point. <sup>[1](https://www.youtube.com/watch?v=kslvmVyf8f8&t=572s "tsoding-daily-2021-06-03-what-functions-actually-compile, 0:09:32") [2](https://www.youtube.com/watch?v=9QE-z0aQheU&t=9916s "jblow-2017-01-25-livestream-compiler-refactoring-cleanup, 2:45:16")</sup>

## Missing entry point

Compilation fails when the source has no entry point, even if its compile-time code runs. When the compiler cannot find the entry point procedure, it reports a general error, because there is no source location to attach the error to. <sup>[1](https://www.youtube.com/watch?v=RtXQ5kHOpMo&t=796s "tsoding-daily-2026-04-04-raylib-from-jai, 0:13:16") [2](https://www.youtube.com/watch?v=kslvmVyf8f8&t=6391s "tsoding-daily-2021-06-03-what-functions-actually-compile, 1:46:31")</sup>

---

Generated from [`docs/language/entry-point.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/entry-point.md). Fix the source, not this page.
