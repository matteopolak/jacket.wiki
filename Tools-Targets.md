# Targets and native builds

`jaic` builds for the machine it runs on by default. `-os` and `-cpu` (or `jacket build --target NAME`) pick another one.

## Where programs can run

| Target | Pages |
| --- | --- |
| macOS, Linux and Windows on x86-64 and arm64 | [Windows](Tools-Windows), [toolchain discovery](Tools-Toolchain-discovery) |
| Steam Deck | [Steam Deck](Tools-Steam-Deck) |
| Android on arm64 and x86-64 | [Android](Tools-Android) |
| iPhone, iPad and the iOS simulator | [iOS](https://github.com/matteopolak/jacket/blob/main/docs/targets/ios.md) |
| WebAssembly (WASI, wasm64 and wasm32) | [WebAssembly](Tools-WebAssembly) |
| 32-bit x86 and ARM Linux, big-endian s390x and PowerPC64 Linux (experimental) | [Other targets](Learn-Other-targets) |
| Boards with no operating system: Cortex-M, AArch64, 8-bit AVR (experimental) | [Embedded](Tools-Embedded) |
| The browser, for running programs under the interpreter | [The playground](Tools-Playground) |

`jacket toolchain` lists every target name with the linker, libraries and runner this machine has for it, and `jacket toolchain check` says how to get what is missing ([toolchain discovery](Tools-Toolchain-discovery)).

## Code generators

- **LLVM** writes optimized builds, and every build when you ask with `-backend llvm`.
- **Cranelift** writes unoptimized builds quickly. It hands LLVM any build it cannot write.
- **direct** (`-backend direct`) is jaic's own code generator for unoptimized builds. A build it cannot write fails instead of falling back. It is experimental.

Both Cranelift and LLVM builds carry debug information and keep frame pointers.

## Checking and debugging native programs

- [Sanitizers](Tools-Sanitizers): `-sanitize address,undefined` finds memory errors and out-of-bounds indexes.
- [Debug information](Tools-Debug-information): DWARF on macOS and Linux, CodeView on Windows, for lldb, gdb and the Visual Studio debuggers.
- [Debugger visualizers](Tools-Debugger-visualizers): show Jai values the way Jai writes them. `jacket debugger` prints how to load them.
- [Stack traces](https://github.com/matteopolak/jacket/blob/main/docs/tools/stack-traces.md) on crashes and failed assertions.

## Maintainer pages

How each code generator, the linker step and the C ABI work: [native internals](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/README.md#native-and-browser).

---

Generated from [`docs/targets/README.md`](https://github.com/matteopolak/jacket/blob/main/docs/targets/README.md).
