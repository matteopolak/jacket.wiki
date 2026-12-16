Targets, cross-compilation and platform selection.

## Compile targets

The compiler can generate x64 machine code directly, or it can emit LLVM intermediate representation and pass it to LLVM for the remaining compilation. Only 64-bit systems are targeted, and 32-bit output is not available. The compiler runs on Linux. <sup>[1](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=708s "nwcpp-northwest-c-2024-10-22-productive-programming-jai-programming-language, 0:11:48") [2](https://www.youtube.com/watch?v=37IfbJ-A21Q&t=11563s "raphael-luba-2026-05-14-artisan-hand-crafts-js-html-slop, 3:12:43") [3](https://www.youtube.com/watch?v=WUdOcgSASJo&t=7336s "jblow-stream-2020-06-22-metaprogramming-further-work-command-line, 2:02:16")</sup>

## Target selection

A custom CPU target may be chosen without changing the operating-system target, which remains the current operating system until set explicitly. Setting the CPU target to `.CUSTOM` in the workspace options makes that workspace a cross-compiling workspace. <sup>[1](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=5116s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 1:25:16") [2](https://www.youtube.com/watch?v=kXGIcqVy5y0&t=3099s "raphael-luba-2023-11-16-jai-compiler-figuring-out-wasm-situation, 0:51:39")</sup>

```jai
options.cpu_target = .CUSTOM;
```

## Cross-compilation

When the target CPU or operating system differs from the host, Jai keeps host compile-time code apart from target runtime code, including user-level libraries. The metaprogram and the main program may import distinct builds of one library, built for different architectures, so sizes and definitions can diverge. <sup>[1](https://www.youtube.com/watch?v=LPdMNsL5MgI&t=334s "jblow-2024-09-16-compiler-q-september-2024, 0:05:34") [2](https://www.youtube.com/watch?v=ZonHa8xvGw8&t=20014s "jblow-stream-2019-09-04-full-stack-parser-combinators-websockets, 5:33:34")</sup>

Each target that differs from the current operating system or CPU gets its own target workspace and a host shadow workspace, so each compiled target has its own pair. The host workspaces are isolated from one another, so a `run host` in one causes no side effects in another. Operations that cannot run in a target workspace, such as certain runs, execute in the host shadow workspace, and their results are copied into the target workspace. <sup>[1](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=15241s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 4:14:01") [2](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=16322s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 4:32:02") [3](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=16335s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 4:32:15") [4](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=15298s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 4:14:58")</sup>

## Platform-dependent code

When only the CPU target is changed while compiling on macOS, OS-dependent code still takes the macOS branches. jaic predefines no byte-order constant; a program that needs one declares it from `CPU`, such as `TARGET_IS_LITTLE_ENDIAN :: CPU == .X64 || CPU == .ARM64;`, and can then require a little-endian target with the assertion below. <sup>[1](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=3180s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 0:53:00") [2](https://www.youtube.com/watch?v=bMMOesLMWXs&t=7889s "jblow-2022-01-18-game-engine-programming-simple-package-format, 2:11:29")</sup>

```jai
#assert(TARGET_IS_LITTLE_ENDIAN);
```

## WebAssembly

Selecting WASM as the operating-system target is accepted, with the CPU target left custom. WASM32 is not a supported target, and WASM64 is the only supported WebAssembly variant: a WASM workspace reports `ARCHITECTURE` as `.WASM64`. Building for WebAssembly requires memory 64 support to be enabled. Struct arguments on WASM follow the System V ABI, whichever platform hosts the compilation. <sup>[1](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=5423s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 1:30:23") [2](https://www.youtube.com/watch?v=jda3wgZxlgA&t=211s "tsoding-daily-2025-01-18-jai-situation-insane, 0:03:31") [3](https://www.youtube.com/watch?v=jda3wgZxlgA&t=221s "tsoding-daily-2025-01-18-jai-situation-insane, 0:03:41") [4](https://www.youtube.com/watch?v=JfadhZh_gE8&t=1923s "raphael-luba-2023-11-16-jai-compiler-figuring-out-wasm-situation-jfadhzhge8, 0:32:03")</sup>

## iOS

Nothing in the compiler blocks an iOS build, but modules are not necessarily prepared for iOS. A Jai function may be exported in a compiled iOS library and called from an iOS app with an integer argument. <sup>[1](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=3122s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 0:52:02") [2](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=2909s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 0:48:29")</sup>

---

Generated from [`docs/language/targets.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/targets.md).
