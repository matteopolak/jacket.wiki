[Specification](Specification) › [Foreign code and low-level](Specification#foreign-code-and-low-level) › Foreign procedures and C calls

`#foreign` procedures, `#c_call` and calling conventions.

## Foreign libraries

### Library directives

The `#library` directive names a library shipped with the code, while `#system_library` names a library installed separately on the system. A system library is declared by writing `#system_library` followed by the library name in quotes.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

```jai
dsound :: #system_library "dsound";
```

`#foreign_library` and `#foreign_system_library` are older spellings of the same directives. They still compile, with a warning.<sup>[\[1\]](#ref-1)</sup>

The `#library` directive, like `load` and `run`, is legal only at top level. Using `#library` inside a struct produces an error.<sup>[\[4\]](#ref-4)</sup>

## Foreign procedures

### Declaring foreign procedures

A procedure declaration can end with `#foreign` followed by a foreign library name, and such a procedure is foreign. A procedure declared with `#foreign` can be implemented in C. A procedure can name a system library declared with `#foreign_system_library` as its foreign library. When a call to a foreign procedure fails, the compiler identifies the call as a foreign procedure call and reports the procedure involved.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

## C calls

### Calling convention

A function declaration sets the calling convention, and that convention determines how the function is called. A Jai procedure can be declared callable with the C calling convention so that languages supporting it can call it, and a custom calling convention is allowed. In error messages that print a procedure type, the compiler shows `#c_call` for such a procedure. The `#c_call` notation follows the return type in a procedure declaration.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

```jai
mapping_setting_hook_proc :: (n_code: s32, wparam: WPARAM, lparam: LPARAM) > s64 #c_call {
```

### Backends

The compiler's C call interface handles several calling conventions, including System V and Windows. The LLVM backend and the x64 backend use different calling conventions, so DLL calls between code compiled by the two backends are incompatible.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

### Passing and returning values

A non-struct value of eight bytes or less is passed by value in registers. A struct or any value larger than eight bytes is passed in a register that holds a pointer to it. On Windows, the compiler aligns the copy it makes of a struct argument to a `#c_call` function to 16 bytes. On System V, the compiler does not create an extra stack copy of such a struct argument. The C calling convention supports only one return value, so a foreign procedure cannot return multiple values.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

### Procedure arguments

The compiler prevents C procedures and procedures in other languages from modifying struct arguments or other big arguments. In a C procedure, `vars` can only be the last argument. When a procedure argument must be native, supplying a procedure that uses the C calling convention is a type mismatch. The compiler accepts a `#c_call` procedure that is declared only as an argument of another procedure, without an ABI error.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

### Context

A `#c_call` procedure does not accept the hidden context pointer that Jai procedures require. Using `foreign` disables context passing. A callback entered through the C calling convention has no context, so a context must be pushed before calling a function that does not use that convention. A `#c_call` procedure cannot call a native procedure without using [`push_context`](Specification-The-context#pushing-a-context).<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup>

## Compile-time calls

The compiler supports compile-time calls to non-`#foreign` `#c_call` functions that take or return structs. The compiler reports an error for a compile-time call to a foreign procedure imported through `#library` when no dynamic library is provided.<sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[18\]](#ref-18)</sup>

## See also

- [Intrinsics, atomics and assembly](Specification-Intrinsics-atomics-and-assembly)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Compiler Programming (7) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:06:59](https://www.youtube.com/watch?v=rtzoDHc3PWw&t=7619s)
2. <a id="ref-2"></a>[Compiler Programming (7) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:07:25](https://www.youtube.com/watch?v=rtzoDHc3PWw&t=7645s)
3. <a id="ref-3"></a>[4iwen/jai-glfw](https://github.com/4iwen/jai-glfw)
4. <a id="ref-4"></a>[Compiler Debugging and Simplification (3) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:05:17](https://www.youtube.com/watch?v=HH-8W_Tmogg&t=3917s)
5. <a id="ref-5"></a>[Super Stream Sunday: Compiler Debugging (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:47:25](https://www.youtube.com/watch?v=dKqujbVGvFM&t=6445s)
6. <a id="ref-6"></a>[Super Stream Sunday: More Compiler Debugging, Launcher Box 1 (retry) (Jonathan Blow, 2018), at 1:44:23](https://www.youtube.com/watch?v=z-BShQ92aiw&t=6263s)
7. <a id="ref-7"></a>[Value go brrrrrrr (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:44:32](https://www.youtube.com/watch?v=4MBXWFfGYpo&t=2672s)
8. <a id="ref-8"></a>[Compiler Programming: Better Procedure Calls (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:53:45](https://www.youtube.com/watch?v=sRafcBpkH0o&t=6825s)
9. <a id="ref-9"></a>[Why Linux Binaries Are Hard to Distribute (Jonathan Blow Clips, 2026), at 0:14:37](https://www.youtube.com/watch?v=6zQzNpjgbAY&t=877s)
10. <a id="ref-10"></a>[Jonathan Blow posts 131900 (Jonathan\_Blow, 2020)](https://x.com/Jonathan_Blow/status/1319002963801743360)
11. <a id="ref-11"></a>[Juicing... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:09:11](https://www.youtube.com/watch?v=QIaVIYaxTbA&t=551s)
12. <a id="ref-12"></a>[Harvey Dent, can we trust him? (10) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:30:08](https://www.youtube.com/watch?v=iKFXywDL5og&t=9008s)
13. <a id="ref-13"></a>[Jai game tools programming, Windows edition \[took a massive W\] (Valigo, 2025), at 5:30:16](https://www.youtube.com/watch?v=GOVgPaLyHE0&t=19816s)
14. <a id="ref-14"></a>[Grindy Compiler Backend Cleanup (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:46:24](https://www.youtube.com/watch?v=3GlpyYpWaTk&t=6384s)
15. <a id="ref-15"></a>[Why Linux Binaries Are Hard to Distribute (Jonathan Blow Clips, 2026), at 0:15:19](https://www.youtube.com/watch?v=6zQzNpjgbAY&t=919s)
16. <a id="ref-16"></a>[Saturday Night Value Delivery Party (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:13:59](https://www.youtube.com/watch?v=ZFjUFMJ0ZxY&t=4439s)
17. <a id="ref-17"></a>[Saturday Night Value Delivery Party (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:14:14](https://www.youtube.com/watch?v=ZFjUFMJ0ZxY&t=4454s)
18. <a id="ref-18"></a>[Delivering Value to the People (short stream) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:57:19](https://www.youtube.com/watch?v=-36xXarIGlg&t=3439s)
19. <a id="ref-19"></a>[Serious lambda refactor, part 2 (Jonathan Blow, 2018), at 1:14:02](https://www.youtube.com/watch?v=UN87eFGPODE&t=4442s)
20. <a id="ref-20"></a>[Rescuing Sidney Coleman from Purgatory (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:14:41](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=15281s)
21. <a id="ref-21"></a>[Compilerino (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:41:32](https://www.youtube.com/watch?v=IAHkiJZmr7k&t=2492s)
22. <a id="ref-22"></a>[Harvey Dent, can we trust him? (4) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:08:05](https://www.youtube.com/watch?v=dZ61jRlGSNU&t=7685s)
23. <a id="ref-23"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:34:52](https://www.youtube.com/watch?v=3GxLxfmMOc0&t=2092s)
24. <a id="ref-24"></a>[I rewrote my entire project in Jai (Tsoding Daily, 2026), at 1:46:16](https://www.youtube.com/watch?v=sFW7OSHOwiA&t=6376s)
25. <a id="ref-25"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:31:41](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=1901s)
26. <a id="ref-26"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:55:01](https://www.youtube.com/watch?v=m5GhHQ8WLEc&t=3301s)
27. <a id="ref-27"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 4:39:42](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=16782s)
28. <a id="ref-28"></a>[Raylib from Jai (Tsoding Daily, 2026), at 2:10:07](https://www.youtube.com/watch?v=RtXQ5kHOpMo&t=7807s)
29. <a id="ref-29"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:33:43](https://www.youtube.com/watch?v=6caP-hXX0tU&t=9223s)

---

Source: [`docs/spec/foreign/foreign.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/foreign/foreign.md), published with its references linked.
