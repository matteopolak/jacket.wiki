`#foreign` procedures, `#c_call` and calling conventions.

## Foreign libraries

### Library directives

The `#library` directive names a library shipped with the code, while `#system_library` names a library installed separately on the system. A system library is declared by writing `#system_library` followed by the library name in quotes. <sup>[1](https://www.youtube.com/watch?v=rtzoDHc3PWw&t=7619s "jblow-stream-2019-01-29-compiler-programming-7, 2:06:59") [2](https://www.youtube.com/watch?v=rtzoDHc3PWw&t=7645s "jblow-stream-2019-01-29-compiler-programming-7, 2:07:25") [3](https://github.com/4iwen/jai-glfw "4iwen/jai-glfw")</sup>

```jai
dsound :: #system_library "dsound";
```

`#foreign_library` and `#foreign_system_library` are older spellings of the same directives. They still compile, with a warning. <sup>[1](https://www.youtube.com/watch?v=rtzoDHc3PWw&t=7619s "jblow-stream-2019-01-29-compiler-programming-7, 2:06:59")</sup>

The `#library` directive, like `load` and `run`, is legal only at top level. Using `#library` inside a struct produces an error. <sup>[1](https://www.youtube.com/watch?v=HH-8W_Tmogg&t=3917s "jblow-stream-2019-01-29-compiler-debugging-simplification-3, 1:05:17")</sup>

## Foreign procedures

### Declaring foreign procedures

A procedure declaration can end with `#foreign` followed by a foreign library name, and such a procedure is foreign. A procedure declared with `#foreign` can be implemented in C. A procedure can name a system library declared with `#foreign_system_library` as its foreign library. When a call to a foreign procedure fails, the compiler identifies the call as a foreign procedure call and reports the procedure involved. <sup>[1](https://www.youtube.com/watch?v=dKqujbVGvFM&t=6445s "jblow-stream-2019-01-29-super-stream-sunday-compiler-debugging-2, 1:47:25") [2](https://www.youtube.com/watch?v=z-BShQ92aiw&t=6263s "jblow-2018-02-05-super-stream-sunday-more-compiler-debugging, 1:44:23") [3](https://www.youtube.com/watch?v=4MBXWFfGYpo&t=2672s "jblow-stream-2022-07-31-value-go-brrrrrrr, 0:44:32") [4](https://www.youtube.com/watch?v=sRafcBpkH0o&t=6825s "jblow-stream-2019-01-29-compiler-programming-better-procedure-calls, 1:53:45")</sup>

## C calls

### Calling convention

A function declaration sets the calling convention, and that convention determines how the function is called. A Jai procedure can be declared callable with the C calling convention so that languages supporting it can call it, and a custom calling convention is allowed. In error messages that print a procedure type, the compiler shows `#c_call` for such a procedure. The `#c_call` notation follows the return type in a procedure declaration. <sup>[1](https://www.youtube.com/watch?v=6zQzNpjgbAY&t=877s "jblow-clips-2026-10-17-why-linux-binaries-are-hard-distribute, 0:14:37") [2](https://x.com/Jonathan_Blow/status/1319002963801743360 "x-2020-10-21-1319002963801743360") [3](https://www.youtube.com/watch?v=QIaVIYaxTbA&t=551s "jblow-stream-2021-08-26-juicing-2, 0:09:11") [4](https://www.youtube.com/watch?v=iKFXywDL5og&t=9008s "jblow-stream-2021-07-31-harvey-dent-can-we-trust-him-ikfxywdl5og, 2:30:08") [5](https://www.youtube.com/watch?v=GOVgPaLyHE0&t=19816s "valigo-2025-01-18-jai-game-tools-programming-windows-edition, 5:30:16")</sup>

```jai
mapping_setting_hook_proc :: (n_code: s32, wparam: WPARAM, lparam: LPARAM) > s64 #c_call {
```

### Backends

The compiler's C call interface handles several calling conventions, including System V and Windows. The LLVM backend and the x64 backend use different calling conventions, so DLL calls between code compiled by the two backends are incompatible. <sup>[1](https://www.youtube.com/watch?v=3GlpyYpWaTk&t=6384s "jblow-stream-2022-08-12-grindy-compiler-backend-cleanup, 1:46:24") [2](https://www.youtube.com/watch?v=6zQzNpjgbAY&t=919s "jblow-clips-2026-10-17-why-linux-binaries-are-hard-distribute, 0:15:19")</sup>

### Passing and returning values

A non-struct value of eight bytes or less is passed by value in registers. A struct or any value larger than eight bytes is passed in a register that holds a pointer to it. On Windows, the compiler aligns the copy it makes of a struct argument to a `#c_call` function to 16 bytes. On System V, the compiler does not create an extra stack copy of such a struct argument. The C calling convention supports only one return value, so a foreign procedure cannot return multiple values. <sup>[1](https://www.youtube.com/watch?v=ZFjUFMJ0ZxY&t=4439s "jblow-stream-2021-12-16-saturday-night-value-delivery-party, 1:13:59") [2](https://www.youtube.com/watch?v=ZFjUFMJ0ZxY&t=4454s "jblow-stream-2021-12-16-saturday-night-value-delivery-party, 1:14:14") [3](https://www.youtube.com/watch?v=-36xXarIGlg&t=3439s "jblow-stream-2021-12-19-delivering-value-people-short-stream, 0:57:19") [4](https://www.youtube.com/watch?v=UN87eFGPODE&t=4442s "jblow-2018-05-27-serious-lambda-refactor-part-2, 1:14:02")</sup>

### Procedure arguments

The compiler prevents C procedures and procedures in other languages from modifying struct arguments or other big arguments. In a C procedure, `vars` can only be the last argument. When a procedure argument must be native, supplying a procedure that uses the C calling convention is a type mismatch. The compiler accepts a `#c_call` procedure that is declared only as an argument of another procedure, without an ABI error. <sup>[1](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=15281s "jblow-stream-rescuing-sidney-coleman-from-purgatory-3, 4:14:41") [2](https://www.youtube.com/watch?v=IAHkiJZmr7k&t=2492s "jblow-stream-2021-04-28-compilerino, 0:41:32") [3](https://www.youtube.com/watch?v=dZ61jRlGSNU&t=7685s "jblow-stream-2021-07-29-harvey-dent-can-we-trust-him, 2:08:05") [4](https://www.youtube.com/watch?v=3GxLxfmMOc0&t=2092s "jblow-stream-2022-11-01-delivering-value-people, 0:34:52")</sup>

### Context

A `#c_call` procedure does not accept the hidden context pointer that Jai procedures require. Using `foreign` disables context passing. A callback entered through the C calling convention has no context, so a context must be pushed before calling a function that does not use that convention. A `#c_call` procedure cannot call a native procedure without using `push_context`. <sup>[1](https://www.youtube.com/watch?v=sFW7OSHOwiA&t=6376s "tsoding-daily-2026-05-27-i-rewrote-my-entire-project-jai, 1:46:16") [2](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=1901s "jblow-stream-2020-07-23-compiler-lets-documenting-2, 0:31:41") [3](https://www.youtube.com/watch?v=m5GhHQ8WLEc&t=3301s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one-m5ghhq8wlec, 0:55:01") [4](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=16782s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club, 4:39:42")</sup>

## Compile-time calls

The compiler supports compile-time calls to non-`#foreign` `#c_call` functions that take or return structs. The compiler reports an error for a compile-time call to a foreign procedure imported through `#library` when no dynamic library is provided. <sup>[1](https://www.youtube.com/watch?v=RtXQ5kHOpMo&t=7807s "tsoding-daily-2026-04-04-raylib-from-jai, 2:10:07") [2](https://www.youtube.com/watch?v=6caP-hXX0tU&t=9223s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 2:33:43") [3](https://www.youtube.com/watch?v=-36xXarIGlg&t=3439s "jblow-stream-2021-12-19-delivering-value-people-short-stream, 0:57:19")</sup>

---

Generated from [`docs/language/foreign.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/foreign.md). Fix the source, not this page.
