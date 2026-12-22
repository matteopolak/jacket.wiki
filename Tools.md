# Tools

`jacket` is the one command for the toolchain: it fronts the compiler (`jaic`), the linter (`jailint`), the formatter (`jaifmt`) and the language server (`jailsp`), and adds projects, tests, benchmarks and documentation. Each page lists a command's flags from its own `--help`.

## The toolchain

- [Features](Tools-Features): What you can do with the Jai compiler, the standard library and the tools in Jacket.
- [Install](Tools-Install): Every release contains `jaic`, `jacket`, `jailsp`, `jailint` and `jaifmt` with the standard library, for macOS (arm64, Intel), Linux (x86-64, arm64) and Windows (x86-64, arm64).
- [Prerequisites](Tools-Prerequisites): The programs and folders that `jacket`, `jaic`, `jaifmt`, `jailint` and `jailsp` need on your machine, and the message each command prints when one is missing.
- [jacket](Tools-jacket): `jacket` is the front door to the toolchain.
- [jaic command line](Tools-jaic-command-line): `jaic` is the compiler.
- [Diagnostics](Tools-Diagnostics): Every message from `jaic`, `jailint`, `jaifmt` and `jailsp` has the same shape: a headline with a code, the place in your source, notes that say why, and a help line that says what to try.
- [jacket test](Tools-jacket-test): `jacket test` is the test runner for Jai projects.
- [jacket bench](Tools-jacket-bench): `jacket bench` runs the procedures that have a `@bench` note.
- [jacket doc](Tools-jacket-doc): `jacket doc` writes the API reference for a Jai library as a static website.
- [jacket migrate](Tools-jacket-migrate): `jacket migrate` rewrites code written for an older Jai so it compiles with the current language.
- [Dependencies](Tools-Dependencies): `jacket dep` manages the modules your project uses as git submodules under `modules/`, and the [C libraries jacket builds](#libraries-jacket-builds).
- [Build profiles](Tools-Build-profiles): A build profile is a named set of compiler settings.
- [Build profiles in a metaprogram](Tools-Build-profiles-in-a-metaprogram): `#import "Extensions/Build_Profile"` holds the build's settings (the profile that `jacket build --release` chose, or jaic's own flags) and the procedures build programs need: applying the settings...
- [Output folder](Tools-Output-folder): Every jacket command that writes files for a project writes them into one folder.
- [Update notice](Tools-Update-notice): `jacket` and `jailsp` tell you when a newer release exists.
- [Playground](Tools-Playground): The playground at https://jacket.matteopolak.com/playground compiles and runs Jai in your browser.

## Targets

- [Targets](Tools-Targets): `jaic` builds for the machine it runs on by default.
- [Windows](Tools-Windows): `jaic` writes Windows executables, DLLs and static libraries for x86-64 and arm64: natively on a Windows host with the Microsoft toolchain, or cross-compiled from macOS and Linux with MinGW-w64.
- [Android](Tools-Android): `jaic` builds for Android on arm64 (`aarch64-linux-android`) and x86-64 (`x86_64-linux-android`).
- [Steam Deck](Tools-Steam-Deck): The Steam Deck is an x86-64 Linux machine, so `jacket build` for Linux is the build.
- [WebAssembly](Tools-WebAssembly): `jaic` compiles a program to a WebAssembly module: LLVM generates wasm64 (Memory64) or wasm32 code and `wasm-ld` links it.
- [Embedded](Tools-Embedded): A freestanding target has no operating system: `Operating_System_Tag.NONE`, a triple such as `aarch64-none-elf`, no libc, no threads and no system entry point.
- [Toolchain discovery](Tools-Toolchain-discovery): Cross and bare-metal builds need tools beyond `jaic`: a linker for the target, the target's C library (a sysroot) for hosted targets, and the compiler builtins for freestanding ones.
- [Sanitizers](Tools-Sanitizers): `jaic -sanitize address,undefined` instruments a native build with AddressSanitizer and the UBSan checks that exist at the LLVM IR level, and links the matching runtime.
- [Debug information](Tools-Debug-information): `jaic` emits DWARF (CodeView for `-windows-msvc` triples), so lldb and gdb can debug compiled Jai: breakpoints by `file.jai:line` or procedure name, stepping, backtraces with Jai names, and locals...
- [Debugger visualizers](Tools-Debugger-visualizers): The visualizers make LLDB, GDB, Visual Studio, WinDbg and cdb show Jai values the way Jai writes them: `string` as text, arrays as their elements, `Any` as `(type) value`, `Type` as the type's name...

## Formatting and linting

- [jaifmt](Tools-jaifmt): `jaifmt` formats Jai source.
- [Format rules](Tools-Format-rules): Every change `jaifmt` (and `jacket fmt`) makes, with the code before and after.
- [jailint](Tools-jailint): `jailint` reports mistakes and unidiomatic code in Jai programs and fixes the ones it safely can.
- [Lint rules](Tools-Lint-rules): The 113 rules `jailint` and `jaic` check, by category.

## Editors

- [Language server](Tools-Language-server): `jailsp` is the Jai language server.
- [VS Code](Tools-VS-Code): The Visual Studio Code extension (ID `matteopolak.jacket`) gives VS Code Jai support.
- [Neovim](Tools-Neovim): `editors/nvim/` is the Neovim 0.11+ plugin for Jai.
- [Emacs](Tools-Emacs): `editors/emacs/` is the Emacs 29+ package for Jai.
- [Zed](Tools-Zed): [jacket-zed](https://github.com/matteopolak/jacket-zed) is the Zed extension for Jai.
- [Workspace trust](Tools-Workspace-trust): `jailsp` has an untrusted mode, so opening a folder you don't trust never runs its code.
- [jacket.toml in the editor](Tools-jacket.toml-in-the-editor): `jailsp` checks an open `jacket.toml`, completes its keys and paths, describes them on hover and shows where each dependency is pinned.

## Reference

- [Command-line reference](Tools-Command-line-reference): `jacket` is the one command for the toolchain: it fronts the compiler (`jaic`), the linter (`jailint`), the formatter (`jaifmt`) and the language server (`jailsp`), and adds projects, tests...
- [Environment variables](Tools-Environment-variables): The Jacket tools read environment variables for a few jobs: pointing at a standard library or a native library folder, tuning a build, handing a setting from one tool to another, and following common...
- [Community chat](Tools-Community-chat): The project chat is a Zulip organization at https://jacket.zulipchat.com.
