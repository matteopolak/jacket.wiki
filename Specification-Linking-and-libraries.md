[Specification](Specification) › [Modules and building](Specification#modules-and-building) › Linking and libraries

Linking, static and dynamic libraries and the C runtime.

## Linking

The compiler performs linking itself but still needs interfaces to external libraries. It can be told not to link using `#no_link`, which leaves the linking step to the program. In principle, a program that makes no C calls would not require the linker at compile time, but this path is not implemented.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

### Executable form

By default the compiler produces a dynamic executable. It can also produce statically linked executables.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Libraries

Libraries and DLLs can be produced by the compiler, and a Jai library may be invoked from C code. A program can load dynamic link libraries while it runs.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

### Compile-time library use

While compiling, the compiler can load a DLL, invoke one of its functions, and use the returned value to initialize a constant. Invoking a library routine during compilation requires dynamic and static builds of that library.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

### Unshared libraries

Each unshared library has its own state and its own procedures, and the compiler is aware of them. The compiler rejects, at compile time, a struct that is incompatible with an unshared library procedure.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Custom link commands

A custom link command takes over from the default linking and fully controls the link step. An external metaprogram is required to use one.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

When no custom link command is given, default linking is used, and the compiler has no knowledge of where Visual Studio library folders are located. With a custom link command providing the linking, programs compile without needing Visual Studio folders.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

A custom link step can place binary data into a chosen section, after which the program can look up the symbol at runtime. The compiler provides no means for a user program to signal that its custom link commands are done.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

## See also

- [Imports, loads and file scopes](Specification-Imports-loads-and-file-scopes)
- [The build system](Specification-The-build-system)
- [Targets and platforms](Specification-Targets-and-platforms)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:34:41](https://www.youtube.com/watch?v=RWQhXr24vr8&t=16481s)
2. <a id="ref-2"></a>[Compiler go brrrrrrrr (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:25:10](https://www.youtube.com/watch?v=URmcUFvQE7c&t=12310s)
3. <a id="ref-3"></a>[Perf. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:28:01](https://www.youtube.com/watch?v=D2uW_NcmXYE&t=8881s)
4. <a id="ref-4"></a>[OpenGL loader library for Jai from scratch part 11? \[live 2025-02-26\] (Valigo, 2025), at 0:40:10](https://www.youtube.com/watch?v=vBa6wKvzsYo&t=2410s)
5. <a id="ref-5"></a>[OpenGL loader library for Jai from scratch part 11? \[live 2025-02-26\] (Valigo, 2025), at 0:41:40](https://www.youtube.com/watch?v=vBa6wKvzsYo&t=2500s)
6. <a id="ref-6"></a>[r/Jai threads (long\_march, 2019)](https://www.reddit.com/r/Jai/comments/cih2i2/compiler_progress_report_july_2019/ev5dseo/)
7. <a id="ref-7"></a>[Super Stream Sunday: Compiler Debugging (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:23:09](https://www.youtube.com/watch?v=r36pSmvIIfE&t=8589s)
8. <a id="ref-8"></a>[Raylib from Jai (Tsoding Daily, 2026), at 2:10:32](https://www.youtube.com/watch?v=RtXQ5kHOpMo&t=7832s)
9. <a id="ref-9"></a>[Raylib from Jai (Tsoding Daily, 2026), at 0:28:40](https://www.youtube.com/watch?v=RtXQ5kHOpMo&t=1720s)
10. <a id="ref-10"></a>[Demo: Renamers, Static If (Jonathan Blow, 2017), at 1:08:04](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=4084s)
11. <a id="ref-11"></a>[Demo: Renamers, Static If (Jonathan Blow, 2017), at 1:08:00](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=4080s)
12. <a id="ref-12"></a>[High Bitrate Pro Compiler Streamer (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:38:41](https://www.youtube.com/watch?v=Qi2leGzE2NI&t=2321s)
13. <a id="ref-13"></a>[High Bitrate Pro Compiler Streamer (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:40:04](https://www.youtube.com/watch?v=Qi2leGzE2NI&t=2404s)
14. <a id="ref-14"></a>[Compiler Programming \& Jon Blow plays Dead Cells (UNOFFICIAL Jonathan Blow stream archive, 2018), at 0:10:10](https://www.youtube.com/watch?v=52Tp3wuAuOw&t=610s)
15. <a id="ref-15"></a>[Compiler Programming \& Jon Blow plays Dead Cells (UNOFFICIAL Jonathan Blow stream archive, 2018), at 0:10:03](https://www.youtube.com/watch?v=52Tp3wuAuOw&t=603s)
16. <a id="ref-16"></a>[Modern C++ (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:36:25](https://www.youtube.com/watch?v=HkVSTjWZXIU&t=16585s)
17. <a id="ref-17"></a>[Short pre workday livestream custom link command message (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:35:51](https://www.youtube.com/watch?v=8C7zHWchkxo&t=2151s)

---

Source: [`docs/spec/modules/linking.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/modules/linking.md), published with its references linked.
