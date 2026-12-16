Procedures and types of the `Compiler` module available to a metaprogram.

## Code retrieval

`compiler_get_code()` may be given an optional second argument, which supplies the scope that is copied into the returned `Code`. <sup>[1](https://www.youtube.com/watch?v=cZURS_OuS4I&t=4634s "jblow-stream-2021-07-11-someday-we-will-have-created-enough, 1:17:14")</sup>

## Reporting

`compiler_report(message, loc, mode)` reports a problem at `loc`, which is the call site by default. The mode is a `Report`: `ERROR` (the default) fails the build, `ERROR_CONTINUABLE` fails it but lets the reporting code go on, and `WARNING` and `INFO` only print. A second form takes a file name, line and character instead of a location. <sup>[1](https://www.youtube.com/watch?v=Os-igsUdn_g&t=4126s "kevin-finn-2021-08-02-building-rspec-style-testing-dsl-jai, 1:08:46") [2](https://www.youtube.com/watch?v=Nd8d3rdRRYA&t=7246s "jblow-stream-2019-01-29-compiler-work-improving-recent-error-message, 2:00:46") [3](https://www.youtube.com/watch?v=sFW7OSHOwiA&t=14458s "tsoding-daily-2026-05-27-i-rewrote-my-entire-project-jai, 4:00:58")</sup>

## Compiler availability

The compiler can be used as a library while code runs at compile time, but it is not available to code that runs at runtime. A call to `compiler_report` made at runtime stops the program with an error, because the compiler's routines may be called only from inside the compiler. <sup>[1](https://www.youtube.com/watch?v=vBa6wKvzsYo&t=9048s "valigo-2025-02-27-opengl-loader-library-jai-from-scratch, 2:30:48") [2](https://www.youtube.com/watch?v=_MbyhVwSvjU&t=5325s "jblow-stream-2021-03-22-metaprogram-stuff, 1:28:45")</sup>

---

Generated from [`docs/language/compiler-interface.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/compiler-interface.md).
