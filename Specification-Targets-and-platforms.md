[Specification](Specification) › [Modules and building](Specification#modules-and-building) › Targets and platforms

Targets, cross-compilation and platform selection.

## Compile targets

The compiler can generate x64 machine code directly, or it can emit LLVM intermediate representation and pass it to LLVM for the remaining compilation. Only 64-bit systems are targeted, and 32-bit output is not available. The compiler runs on Linux.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

## Target selection

A custom CPU target may be chosen without changing the operating-system target, which remains the current operating system until set explicitly. Setting the CPU target to `.CUSTOM` in the workspace options makes that workspace a cross-compiling workspace.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

```jai
options.cpu_target = .CUSTOM;
```

## Cross-compilation

When the target CPU or operating system differs from the host, Jai keeps host compile-time code apart from target runtime code, including user-level libraries. The metaprogram and the main program may import distinct builds of one library, built for different architectures, so sizes and definitions can diverge.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

Each target that differs from the current operating system or CPU gets its own target workspace and a host shadow workspace, so each compiled target has its own pair. The host workspaces are isolated from one another, so a `run host` in one causes no side effects in another. Operations that cannot run in a target workspace, such as certain runs, execute in the host shadow workspace, and their results are copied into the target workspace.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Platform-dependent code

When only the CPU target is changed while compiling on macOS, OS-dependent code still takes the macOS branches. jaic predefines no byte-order constant; a program that needs one declares it from `CPU`, such as `TARGET_IS_LITTLE_ENDIAN :: CPU == .X64 || CPU == .ARM64;`, and can then require a little-endian target with the assertion below.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

```jai
#assert(TARGET_IS_LITTLE_ENDIAN);
```

## WebAssembly

Selecting WASM as the operating-system target is accepted, with the CPU target left custom. WASM32 is not a supported target, and WASM64 is the only supported WebAssembly variant: a WASM workspace reports `ARCHITECTURE` as `.WASM64`. Building for WebAssembly requires memory 64 support to be enabled. Struct arguments on WASM follow the System V ABI, whichever platform hosts the compilation.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

## iOS

Nothing in the compiler blocks an iOS build, but modules are not necessarily prepared for iOS. A Jai function may be exported in a compiled iOS library and called from an iOS app with an integer argument.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

## See also

- [Imports, loads and file scopes](Specification-Imports-loads-and-file-scopes)
- [The build system](Specification-The-build-system)
- [Linking and libraries](Specification-Linking-and-libraries)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Productive Programming with the JAI Programming Language (NWCPP - Northwest C++ Users Group, 2024), at 0:11:48](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=708s)
2. <a id="ref-2"></a>[Artisan, hand-crafts JS + HTML slop! 🌸 Then maybe some compiler bug smashing... (Raphael Luba, 2026), at 3:12:43](https://www.youtube.com/watch?v=37IfbJ-A21Q&t=11563s)
3. <a id="ref-3"></a>[Metaprogramming: Further work on command line arguments module. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:02:16](https://www.youtube.com/watch?v=WUdOcgSASJo&t=7336s)
4. <a id="ref-4"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 1:25:16](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=5116s)
5. <a id="ref-5"></a>[Jai compiler: figuring out the WASM situation. (Raphael Luba, 2023), at 0:51:39](https://www.youtube.com/watch?v=kXGIcqVy5y0&t=3099s)
6. <a id="ref-6"></a>[Compiler Q\&A, September 2024 (Jonathan Blow, 2024), at 0:05:34](https://www.youtube.com/watch?v=LPdMNsL5MgI&t=334s)
7. <a id="ref-7"></a>[Full Stack Parser Combinators with WebSockets and Bootstrap 4 (UNOFFICIAL Jonathan Blow stream archive, 2019), at 5:33:34](https://www.youtube.com/watch?v=ZonHa8xvGw8&t=20014s)
8. <a id="ref-8"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 4:14:01](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=15241s)
9. <a id="ref-9"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 4:32:02](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=16322s)
10. <a id="ref-10"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 4:32:15](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=16335s)
11. <a id="ref-11"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 4:14:58](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=15298s)
12. <a id="ref-12"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 0:53:00](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=3180s)
13. <a id="ref-13"></a>[Game Engine Programming: A Simple Package Format (Jonathan Blow, 2022), at 2:11:29](https://www.youtube.com/watch?v=bMMOesLMWXs&t=7889s)
14. <a id="ref-14"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 1:30:23](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=5423s)
15. <a id="ref-15"></a>[The Jai situation is insane! (Tsoding Daily, 2025), at 0:03:31](https://www.youtube.com/watch?v=jda3wgZxlgA&t=211s)
16. <a id="ref-16"></a>[The Jai situation is insane! (Tsoding Daily, 2025), at 0:03:41](https://www.youtube.com/watch?v=jda3wgZxlgA&t=221s)
17. <a id="ref-17"></a>[Jai compiler: figuring out the WASM situation #4. (Raphael Luba, 2023), at 0:32:03](https://www.youtube.com/watch?v=JfadhZh_gE8&t=1923s)
18. <a id="ref-18"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 0:52:02](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=3122s)
19. <a id="ref-19"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 0:48:29](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=2909s)

---

Source: [`docs/spec/modules/targets.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/modules/targets.md), published with its references linked.
