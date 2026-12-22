What you can do with the Jai compiler, the standard library and the tools in Jacket. Each line names a feature and links to the page that covers it. [Limitations](#limitations) at the end lists what is missing.

New here? [Install Jacket](#installing), then read [the book](Learn).

## The language

- [All of core Jai](https://github.com/matteopolak/jacket/tree/main/docs/spec): types, procedures, structs, enums, unions, arrays, strings, pointers and casts, with the public source of each rule cited.
- [Polymorphism](Specification-Polymorphic-procedures): `$T` parameters, polymorphic structs, [baking arguments](Specification-Baking-arguments) and [`#modify`](Specification-modify) to constrain or rewrite a procedure's types.
- [Macros](Specification-Macros) and [`#code`](Specification-Code-values-and-code): code that runs in its caller's scope, with [`for_expansion`](Specification-for_expansion-and-iterator-macros) for custom loops.
- [The context](Specification-The-context) and [allocators](Specification-Allocators-and-temporary-storage): an implicit per-thread value that carries the allocator, the logger and temporary storage.
- [`defer`](Specification-defer), [`using`](Specification-using), [`or_else` and `or_return`](Specification-or_else-and-or_return), [operator overloading](Specification-Operator-overloading) and [varargs](Specification-Variadic-arguments).
- [`Any` and type info](Specification-Type-information-and-reflection): inspect any type at run time or compile time.
- [Foreign code](Specification-Foreign-procedures-and-C-calls): call C libraries, export procedures and link statically or dynamically.
- [SIMD, intrinsics and `#asm`](Specification-Intrinsics-atomics-and-assembly): `#asm` covers SSE through AVX2, FMA, AES, SHA, F16C, GFNI and common AVX-512, and runs the same on every CPU, in the interpreter and in the browser.
- [Runtime checks](Tools-Diagnostics) for overflow, array bounds, narrowing casts and missed `#complete` cases. A failure prints a call stack and the line.
- [Untyped float constants](https://github.com/matteopolak/jacket/blob/main/docs/extensions/float-locals.md) and [distinct types built from integers](https://github.com/matteopolak/jacket/blob/main/docs/extensions/distinct-from.md).

## Compile-time programming

- [`#run`](Specification-run), [`#insert`](Specification-insert-and-body-text) and [`#if`](Specification-Static-if): compute values, generate code and branch on constants while compiling.
- [The compiler interface](Specification-The-Compiler-module-interface): [metaprograms](Specification-The-metaprogram) with [workspaces](Specification-Workspaces), compiler [messages](Specification-The-compiler-message-loop), [syntax trees](Specification-Syntax-trees-and-code-nodes) and [plugins](Specification-Plugins-and-test-runners).
- [Build programs](Specification-The-build-system): a `build.jai` sets the output, the optimization level and which files make up the program. [Build recipes](Learn-Build-recipes) show the common jobs.
- [Compile-time execution](Specification-Compile-time-execution) can call C libraries, and C can call back into Jai, even from its own threads.
- [Compile-time limits](https://github.com/matteopolak/jacket/blob/main/docs/tools/compile-time-limits.md): a step budget and a deadline stop a runaway `#run`, and `-profile_runs` finds the slow one.
- [Services](https://github.com/matteopolak/jacket/blob/main/docs/extensions/service.md): long-lived helper programs that compile-time code can ask questions.

## The compiler, `jaic`

- [A command line](Tools-jaic-command-line) that builds, type-checks (`-check`) or runs a program in the interpreter (`-interp`). Every flag is in the [reference](Tools-Command-line-reference#compiling).
- [Native builds](Tools-Targets): executables, shared libraries and static libraries for macOS, Linux and Windows on x86-64 and arm64.
- [Code generators](Tools-Targets#code-generators): LLVM for optimized builds, Cranelift for fast unoptimized ones, and an experimental backend of jaic's own, `direct`.
- [Cross compiling](Learn-Other-targets): `-os` and `-cpu` pick the target, and [`jacket toolchain`](Tools-Toolchain-discovery) says what a target still needs.
- [Windows](Tools-Windows): natively with the Microsoft toolchain, or from macOS and Linux with MinGW-w64.
- [Android](Tools-Android): `jacket build --target android` makes a debug-signed APK for arm64 and x86-64.
- [WebAssembly](Tools-WebAssembly): WASI commands in wasm64 or wasm32 that run under node, wasmtime or a browser, with green threads.
- [Experimental targets](Learn-Other-targets): 32-bit x86 and ARM Linux, big-endian s390x and PowerPC64 Linux, and [freestanding boards](Tools-Embedded) (Cortex-M, AArch64, 8-bit AVR).
- [Sanitizers](Tools-Sanitizers): `-sanitize address,undefined` for native builds.
- [Debug information](Tools-Debug-information) for lldb, gdb and the Windows debuggers, and [visualizers](Tools-Debugger-visualizers) that show strings, arrays, `Any` and `Table` as Jai values.
- [Diagnostics](Tools-Diagnostics): code excerpts with labels, notes and suggested fixes, stable codes, and `jacket explain` for the meaning of each.
- [Compiler warnings for unused code](Tools-jailint), with levels you set per project or per line.
- [Stack traces](https://github.com/matteopolak/jacket/blob/main/docs/tools/stack-traces.md) on crashes and failed assertions.
- [Doc comments](https://github.com/matteopolak/jacket/blob/main/docs/tools/doc-comments.md): Markdown above a declaration, shown in the editor and on the docs site.

## The build tool, `jacket`

- [`jacket.toml`](Tools-jacket#jackettoml): one project file that the compiler, formatter, linter and language server share, with typo suggestions for unknown keys.
- [One front door](Tools-jacket): `jacket new`, `build`, `run`, `check`, `fmt`, `lint` and `lsp` work anywhere inside a project.
- [Build profiles](Tools-Build-profiles): `--release` and your own `[profile.*]` tables, also [inside a metaprogram](Tools-Build-profiles-in-a-metaprogram).
- [An output folder](Tools-Output-folder) for everything a build writes, trimmed by `jacket clean`.
- [`jacket test`](Tools-jacket-test): parallel tests with filters, retries, golden-output and compile-fail cases, coverage, and text, JSON or JUnit reports. [Testing chapter](Learn-Testing).
- [`jacket bench`](Tools-jacket-bench): criterion-style benchmarks with saved baselines and regression checks. [Benchmarking chapter](Learn-Benchmarking).
- [`jacket doc`](Tools-jacket-doc): an API reference site with search by name or signature and runnable examples. [Documenting chapter](Learn-Documenting-a-library).
- [`jacket dep`](Tools-Dependencies): git dependencies pinned as submodules, with version ranges, a release-age policy and workspaces of several packages.
- [`jacket migrate`](Tools-jacket-migrate): rewrites older Jai code to the current language.
- [Settings you can inspect](Tools-jacket#jackettoml): `jacket config show` prints the effective settings and where each came from.
- [Targets and boards](Tools-jacket#targets): `[target.NAME]` tables with a runner, and built-in QEMU boards.
- [`jacket upgrade`](Tools-jacket#upgrading) installs the latest release, and an [update notice](Tools-Update-notice) tells you when one exists.
- [Shell completions](Tools-Command-line-reference#shell-completions) for `jacket` and `jaic`.
- [Environment variables](Tools-Environment-variables) and [prerequisites](Tools-Prerequisites), each with the message shown when one is missing.

## Formatting and linting

- [`jaifmt`](Tools-jaifmt): a canonical, idempotent formatter that refuses to write output that would change the program. [Settings](Tools-Format-rules).
- [`jailint`](Tools-jailint): rules that run on the type-checked program for likely bugs, unused code and unidiomatic code, with `--fix`.
- [Lint rules](Tools-Lint-rules): every rule with an example, configurable in `jacket.toml` or silenced with `// jailint: allow(rule)`.
- [Memory-safety checks](Learn-Memory-safety-and-the-linter) for freed, reset and moved memory.

## Editors

- [`jailsp`](Tools-Language-server): a language server with diagnostics, hover, completion with auto-import, go to definition, references, rename, signature help, semantic tokens, inlay hints, code actions, and run and debug lenses on tests and `main`.
- [Macro and `#insert` views](Tools-Language-server): see what macros, `#insert`, `#run` and `#if` expanded to.
- [`jacket.toml` support](Tools-jacket.toml-in-the-editor): completion, hover and checks for the project file.
- [Workspace trust](Tools-Workspace-trust): an untrusted folder never runs its compile-time code.
- [VS Code](Tools-VS-Code), [Neovim](Tools-Neovim), [Emacs](Tools-Emacs), [Zed](Tools-Zed) and [Helix](https://github.com/matteopolak/jacket/blob/main/docs/editors/other-editors.md).
- [The browser playground](Tools-Playground): the compiler and language server in WebAssembly, with [example workspaces](https://github.com/matteopolak/jacket/blob/main/examples/basics/README.md) and a Run button on every documentation example.

## The standard library

- The public modules: Basic, String, Hash_Table, File, Thread, Process, Math, Random, Sort, Compiler, Simp, GetRect, Sound_Player, Iprof, Print_Color, Socket and more, in the [API reference](https://jacket.matteopolak.com).
- [Bindings_Generator](https://github.com/matteopolak/jacket/blob/main/docs/tools/bindings-comments.md): bindings for C, C++ and Objective-C from real headers, with header comments kept as docs.
- [Bundled native libraries](https://github.com/matteopolak/jacket/blob/main/docs/tools/native-libraries.md): stb, lz4, FreeType, HarfBuzz, Dear ImGui, mbedTLS, mimalloc and others ship with releases.
- Memory debugger: leak reports and live-allocation views, enabled by the `MEMORY_DEBUGGER` parameter of `Basic`.

## Extensions

`stdlib/Extensions/` holds modules that only Jacket has, imported as `#import "Extensions/Name";`. [How they are organized](https://github.com/matteopolak/jacket/blob/main/docs/extensions/organization.md) and [the full index](https://github.com/matteopolak/jacket/blob/main/docs/extensions/README.md).

### Files, text and the system

- [`File`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/file.md): files, folders, paths, atomic writes, listings, temp files, memory mapping, locks and disk space.
- [`Text`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/text.md): strict UTF-8, search, split, trim, replace and number parsing.
- [`Unicode`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/unicode.md): normalization and grapheme, word and sentence boundaries.
- [`Text_Buffer`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/text-buffer.md): a piece-table buffer with undo and redo.
- [`Font`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/font.md): font files, FreeType glyphs, HarfBuzz shaping of right-to-left and joined scripts, measuring, scalable SDF glyphs and embedding permissions.
- [`System`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/system.md): environment variables, running programs and capturing their output, host and user name.
- [`Time`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/time.md): civil time, instants, time zones and calendar-aware spans.
- [`Digest`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/digest.md): MD5, SHA-1, SHA-2, CRC, xxHash, HMAC and HKDF.
- [`Hash_Map`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/hash-map.md): a fast SwissTable hash map.
- [`Radix_Sort`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/radix-sort.md): stable linear-time sorting of integers and floats.
- [`Uuid`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/uuid.md): parse, format and generate v3, v4, v5 and v7.
- [`Variant`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/variant.md): a tagged union with named cases.
- [`Assets`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/assets.md): load program files natively or over `fetch` in the playground.

### Data formats

- [`Json`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/json.md): `to_json` and `from_json` generated from your types.
- [`Toml`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/toml.md) and [typed TOML](https://github.com/matteopolak/jacket/blob/main/docs/extensions/toml-typed.md): TOML 1.1 reading and writing.
- [`Csv`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/csv.md): streaming records and typed rows.
- [`Protobuf`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/protobuf.md): types and codecs generated from a `.proto` schema.
- [`Archive`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/archive.md): bounded ZIP and TAR with safe extraction.
- [`Deflate`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/deflate.md): DEFLATE, zlib and gzip.
- [`Regex`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/regex.md): linear-time regular expressions with typed capture groups.
- [`Args`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/args.md): a command-line parser generated at compile time.
- [`Gltf`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/gltf.md): glTF and GLB models.
- [`Vt`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/vt.md): a terminal escape-sequence parser.

### Networking and services

- [`Io`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/io-engine.md): fibers, channels, TCP, files and deadlines over one completion engine, and [`Io_Uring`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/io-uring.md) on Linux.
- [`Tls`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/tls.md): TLS 1.2 and 1.3.
- [`Http`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/http-codec.md): an HTTP/1 codec, [server](https://github.com/matteopolak/jacket/blob/main/docs/extensions/http-server.md), [client](https://github.com/matteopolak/jacket/blob/main/docs/extensions/http-client.md) and [HTTP/2](https://github.com/matteopolak/jacket/blob/main/docs/extensions/http2.md).
- [`WebSocket`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/websocket.md) and [`Grpc`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/grpc.md).
- [`Postgres`](https://github.com/matteopolak/jacket/blob/main/docs/postgres/README.md): a client with [typed queries](https://github.com/matteopolak/jacket/blob/main/docs/postgres/typed-queries.md) checked at compile time, an [ORM](https://github.com/matteopolak/jacket/blob/main/docs/postgres/orm.md), [schema generation](https://github.com/matteopolak/jacket/blob/main/docs/postgres/schema.md), [migrations](https://github.com/matteopolak/jacket/blob/main/docs/postgres/migrations.md) and a [managed throwaway server](https://github.com/matteopolak/jacket/blob/main/docs/postgres/managed.md).
- [`Web`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/web.md): static sites from compile-time templates, which builds the `jacket doc` theme.
- [`Terminal`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/terminal.md): a windowless terminal emulator (VT parser, screen grid, shell on a pseudoterminal) on macOS, Linux and Windows.

### Graphics, games and audio

- [`UI`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/ui.md): native windows with a retained widget tree updated by signals ([how it works](https://github.com/matteopolak/jacket/blob/main/docs/extensions/ui-reactive.md)), and [`Desktop`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/desktop.md) menus, file dialogs and IME.
- [`WebGPU`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/webgpu.md): the `webgpu.h` API natively and in the browser.
- [SDL3](https://github.com/matteopolak/jacket/blob/main/docs/extensions/sdl3.md) and [raylib](https://github.com/matteopolak/jacket/blob/main/docs/extensions/raylib.md), any version, built by `jacket dep`.
- [`Image`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/image.md): decode and encode common formats, resize, crop and rotate.
- [`Linear`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/linear.md), [`Geometry`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/geometry.md) and [`Spatial`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/spatial.md): vector math, shape queries and spatial indexes.
- [`Color`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/color.md), [`Ease`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/ease.md), [`Noise`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/noise.md) and [`Pack`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/pack.md): color spaces, easing and springs, procedural noise, and packed GPU formats.
- [`Audio`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/audio.md): WAV and Ogg Vorbis decoding, buffered playback and an SDL3 device.
- [`SIMD`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/simd.md): portable vector types.

### Memory and performance

- [`Allocators`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/allocators.md): frame arenas, a stack allocator, `Tlsf` and mimalloc, for different jobs.
- [`Iprof_Trace`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/iprof-trace.md): per-frame profiling timelines.

### Testing and tooling

- [`Testing`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/testing.md): `@test` procedures, checks, subtests and a leak-checking allocator.
- [`Fuzz`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/fuzz.md): argument generators and fuzz runners.
- [`Jai_Format`](Tools-jaifmt): the formatter as a library.
- [`Build_Profile`](Tools-Build-profiles-in-a-metaprogram) and [`String_Literal`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/string-literal.md): helpers for build programs and compile-time errors.

### Embedded, WebAssembly and Android

- [`Embedded`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/embedded.md): runtime, memory maps and boards for programs with no operating system.
- [`Android_App`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/android-app.md): an Android native activity's window, assets and log.

## Installing

- [Homebrew, `install.sh`, PowerShell, Scoop and Nix](Tools-Install) for macOS, Linux and Windows on x86-64 and arm64.
- [Releases](Tools-Install): six archives per release with checksums. The VS Code extension and Neovim plugin download the toolchain for you.
- [Community chat](Tools-Community-chat) on Zulip.

## Limitations

- C's 16-byte `long double` exists only as `#jaic_type long_double`. C variadic calls cannot pass it, and under `-interp` C cannot call back into Jai code that takes one.
- WebAssembly builds run threads cooperatively, have no processes and use only pre-opened sockets and directories. They call only the common part of libm (`sin`, `pow` and `fmod` work, `sinh` and `cbrt` do not).
- The 32-bit, big-endian and freestanding targets, the `direct` backend and several audio, terminal and desktop modules are experimental and may change in any release.
- The Windows build of Jacket can't target AVR, s390x or PowerPC64.
- The editor features need a program the compiler can type-check, so a program that does not compile shows fewer of them.
- Every compile parses and checks the modules it imports again; nothing is cached between compiles.

Anything unsupported fails with a compile error and is never silently accepted.

---

Generated from [`docs/features.md`](https://github.com/matteopolak/jacket/blob/main/docs/features.md).
