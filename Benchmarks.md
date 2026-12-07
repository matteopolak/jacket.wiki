# Benchmarks

How fast `jaic` compiles real Jai projects and how fast the programs it builds run, on each platform a maintainer has
recorded. Every number is the median of several timed runs after a warm-up run, measured with the published release
named in the hardware table. The programs come from public Jai projects.

A compile row builds a project with `jaic`: `check` parses, type checks and runs compile-time code and writes
nothing; `build` writes an unoptimized executable; `optimized` is `build` with `-o`. A run row runs an executable
that `jaic` built once; its mode says which build. Builds and runs are timed once for each code generator the
release has (`-backend`); a check generates no code, so its backend is `none`.

Wall time is the whole process. CPU time is user plus system time of the process and what it started. Memory is the
largest resident size. Every table has a row per program, mode and backend and a column per platform, and the best
value of a row is bold when more than one platform has one: the lowest time, memory or size, the highest
throughput. Platforms differ in hardware, so a column compares machines as much as compilers.

## Hardware

|  | linux-x64 | windows-x64 |
|---|---:|---:|
| System | Ubuntu 22.04 | Windows 11 Pro 10.0.26300 |
| Architecture | x64 | x64 |
| CPU | Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz | AMD Ryzen 9 6900HS with Radeon Graphics |
| Cores / threads | 4 / 8 | 8 / 16 |
| Memory | 31.3 GiB | 32 GiB |
| Disk | NVMe | NVMe |
| jaic release | v0.45.0 | v0.45.0 |
| Recorded | 2026-12-07 | 2026-12-07 |
| Timed runs | 5 after 1 warm-up | 5 after 1 warm-up |

## Programs

| Program | Kind | What it is | Source | Lines | Procedures | Types |
|---|---|---|---|---:|---:|---:|
| `hello` | start-up | one print statement: process start-up and the fixed cost of a build | - | 4 | 1 | 0 |
| `focus` | compile | a code editor with its own UI and renderer | [focus-editor/focus](https://github.com/focus-editor/focus) | 95.7k | 4.2k | 1.9k |
| `forbear` | compile | a UI library and its playground app | [gabrielmfern/forbear](https://github.com/gabrielmfern/forbear) | 12.4k | 85 | 565 |
| `jails` | compile | a language server for Jai | [SogoCZE/Jails](https://github.com/SogoCZE/Jails) | 10.5k | 420 | 241 |
| `jaison-tests` | compile | the test suite of a JSON library | [rluba/jaison](https://github.com/rluba/jaison) | 1.7k | 69 | 20 |
| `ray-tracer` | run | a ray tracer that prints a 1080-pixel-wide image as text | [4iwen/raytracing](https://github.com/4iwen/raytracing) | 77 | 5 | 1 |
| `hashlife-tests` | run | the self-checks of a Game of Life engine (random soups, pattern files) | [danieltan1517/game_of_life_hashlife](https://github.com/danieltan1517/game_of_life_hashlife) | 1.6k | 81 | 6 |
| `hashlife-acorn` | run | the same engine stepping the Acorn pattern for 600 frames | [danieltan1517/game_of_life_hashlife](https://github.com/danieltan1517/game_of_life_hashlife) | 1.6k | 81 | 6 |
| `jai-crypto-run` | run | SHA-2 and MD5 over a generated buffer | [smari/jai-crypto](https://github.com/smari/jai-crypto) | 412 | 31 | 0 |
| `jai-xml-run` | run | parsing and writing a generated XML document | [smari/jai-xml](https://github.com/smari/jai-xml) | 1.4k | 87 | 13 |
| `jaison-run` | run | parsing and writing a generated JSON document | [rluba/jaison](https://github.com/rluba/jaison) | 1.7k | 70 | 21 |

## Compiling

Compile-time execution can overlap code generation, so the stages of a build can add up to more than its wall time.

### Wall time

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **67.0 ms** | 255 ms |
| `hello` | build | llvm | **128 ms** | 786 ms |
| `hello` | build | cranelift | **118 ms** | 770 ms |
| `focus` | check | none | failed | 3.84 s |
| `forbear` | check | none | 306 ms | skipped |
| `forbear` | build | llvm | 465 ms | skipped |
| `forbear` | build | cranelift | 434 ms | skipped |
| `jails` | check | none | **164 ms** | 366 ms |
| `jails` | build | llvm | **353 ms** | 1.07 s |
| `jails` | optimized | llvm | **1.52 s** | 1.85 s |
| `jaison-tests` | check | none | **108 ms** | 289 ms |
| `jaison-tests` | build | llvm | **205 ms** | 918 ms |
| `jaison-tests` | build | cranelift | **179 ms** | 889 ms |
| `jaison-tests` | optimized | llvm | **1.12 s** | 1.69 s |

### CPU time

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **186 ms** | 234 ms |
| `hello` | build | llvm | **339 ms** | 1.03 s |
| `hello` | build | cranelift | **354 ms** | 1.02 s |
| `focus` | check | none | failed | 4.08 s |
| `forbear` | check | none | 613 ms | skipped |
| `forbear` | build | llvm | 1.07 s | skipped |
| `forbear` | build | cranelift | 899 ms | skipped |
| `jails` | check | none | **310 ms** | 375 ms |
| `jails` | build | llvm | **1.37 s** | 2.36 s |
| `jails` | optimized | llvm | 6.65 s | **6.22 s** |
| `jaison-tests` | check | none | **243 ms** | 266 ms |
| `jaison-tests` | build | llvm | **691 ms** | 1.47 s |
| `jaison-tests` | build | cranelift | **475 ms** | 1.03 s |
| `jaison-tests` | optimized | llvm | **2.20 s** | 2.53 s |

### Peak memory

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | 232 MiB | **111 MiB** |
| `hello` | build | llvm | 270 MiB | **158 MiB** |
| `hello` | build | cranelift | 298 MiB | **126 MiB** |
| `focus` | check | none | failed | 681 MiB |
| `forbear` | check | none | 570 MiB | skipped |
| `forbear` | build | llvm | 636 MiB | skipped |
| `forbear` | build | cranelift | 663 MiB | skipped |
| `jails` | check | none | 285 MiB | **151 MiB** |
| `jails` | build | llvm | 366 MiB | **307 MiB** |
| `jails` | optimized | llvm | 428 MiB | **367 MiB** |
| `jaison-tests` | check | none | 263 MiB | **124 MiB** |
| `jaison-tests` | build | llvm | 318 MiB | **225 MiB** |
| `jaison-tests` | build | cranelift | 355 MiB | **147 MiB** |
| `jaison-tests` | optimized | llvm | 330 MiB | **217 MiB** |

### Front end

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **54.0 ms** | 117 ms |
| `hello` | build | llvm | **55.6 ms** | 121 ms |
| `hello` | build | cranelift | **56.1 ms** | 121 ms |
| `focus` | check | none | failed | 3.50 s |
| `forbear` | check | none | 277 ms | skipped |
| `forbear` | build | llvm | 432 ms | skipped |
| `forbear` | build | cranelift | 403 ms | skipped |
| `jails` | check | none | **144 ms** | 221 ms |
| `jails` | build | llvm | **135 ms** | 234 ms |
| `jails` | optimized | llvm | **134 ms** | 238 ms |
| `jaison-tests` | check | none | **91.7 ms** | 150 ms |
| `jaison-tests` | build | llvm | **84.2 ms** | 155 ms |
| `jaison-tests` | build | cranelift | **85.1 ms** | 155 ms |
| `jaison-tests` | optimized | llvm | **86.0 ms** | 159 ms |

### Compile-time execution

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | 327 us | **304 us** |
| `hello` | build | llvm | 314 us | **306 us** |
| `hello` | build | cranelift | 312 us | **311 us** |
| `focus` | check | none | failed | 148 ms |
| `forbear` | check | none | 10.0 ms | skipped |
| `forbear` | build | llvm | 9.7 ms | skipped |
| `forbear` | build | cranelift | 9.8 ms | skipped |
| `jails` | check | none | 6.0 ms | **4.9 ms** |
| `jails` | build | llvm | 5.7 ms | **5.1 ms** |
| `jails` | optimized | llvm | **5.7 ms** | 6.1 ms |
| `jaison-tests` | check | none | 3.7 ms | **2.9 ms** |
| `jaison-tests` | build | llvm | 3.2 ms | **3.0 ms** |
| `jaison-tests` | build | cranelift | 3.3 ms | **3.0 ms** |
| `jaison-tests` | optimized | llvm | **3.3 ms** | 3.9 ms |

### Code generation

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **0 us** | **0 us** |
| `hello` | build | llvm | 34.1 ms | **28.5 ms** |
| `hello` | build | cranelift | 26.2 ms | **10.2 ms** |
| `focus` | check | none | failed | 0 us |
| `forbear` | check | none | 0 us | skipped |
| `forbear` | build | llvm | 60.0 ms | skipped |
| `forbear` | build | cranelift | 39.6 ms | skipped |
| `jails` | check | none | **0 us** | **0 us** |
| `jails` | build | llvm | 143 ms | **127 ms** |
| `jails` | optimized | llvm | 1.33 s | **972 ms** |
| `jaison-tests` | check | none | **0 us** | **0 us** |
| `jaison-tests` | build | llvm | 68.1 ms | **46.0 ms** |
| `jaison-tests` | build | cranelift | 44.7 ms | **22.7 ms** |
| `jaison-tests` | optimized | llvm | 988 ms | **877 ms** |

### Link

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **0 us** | **0 us** |
| `hello` | build | llvm | **22.1 ms** | 483 ms |
| `hello` | build | cranelift | **22.3 ms** | 492 ms |
| `focus` | check | none | failed | 0 us |
| `forbear` | check | none | 0 us | skipped |
| `forbear` | build | llvm | 86.4 ms | skipped |
| `forbear` | build | cranelift | 80.9 ms | skipped |
| `jails` | check | none | **0 us** | **0 us** |
| `jails` | build | llvm | **51.0 ms** | 546 ms |
| `jails` | optimized | llvm | **31.0 ms** | 485 ms |
| `jaison-tests` | check | none | **0 us** | **0 us** |
| `jaison-tests` | build | llvm | **31.9 ms** | 554 ms |
| `jaison-tests` | build | cranelift | **31.1 ms** | 562 ms |
| `jaison-tests` | optimized | llvm | **23.8 ms** | 497 ms |

### Source lines per second

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **60** | 16 |
| `hello` | build | llvm | **31** | 5 |
| `hello` | build | cranelift | **34** | 5 |
| `focus` | check | none | failed | 24.9k |
| `forbear` | check | none | 40.3k | skipped |
| `forbear` | build | llvm | 26.6k | skipped |
| `forbear` | build | cranelift | 28.4k | skipped |
| `jails` | check | none | **64.0k** | 28.6k |
| `jails` | build | llvm | **29.7k** | 9.8k |
| `jails` | optimized | llvm | **6.9k** | 5.7k |
| `jaison-tests` | check | none | **15.8k** | 5.9k |
| `jaison-tests` | build | llvm | **8.3k** | 1.9k |
| `jaison-tests` | build | cranelift | **9.5k** | 1.9k |
| `jaison-tests` | optimized | llvm | **1.5k** | 1.0k |

### Front end lines per second

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **74** | 34 |
| `hello` | build | llvm | **72** | 33 |
| `hello` | build | cranelift | **71** | 33 |
| `focus` | check | none | failed | 27.4k |
| `forbear` | check | none | 44.5k | skipped |
| `forbear` | build | llvm | 28.6k | skipped |
| `forbear` | build | cranelift | 30.6k | skipped |
| `jails` | check | none | **72.6k** | 47.4k |
| `jails` | build | llvm | **77.7k** | 44.7k |
| `jails` | optimized | llvm | **78.4k** | 43.9k |
| `jaison-tests` | check | none | **18.6k** | 11.3k |
| `jaison-tests` | build | llvm | **20.2k** | 11.0k |
| `jaison-tests` | build | cranelift | **20.0k** | 11.0k |
| `jaison-tests` | optimized | llvm | **19.8k** | 10.7k |

### Executable size

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | build | llvm | 385 KiB | **233 KiB** |
| `hello` | build | cranelift | 538 KiB | **336 KiB** |
| `jails` | build | llvm | 2.5 MiB | **1.4 MiB** |
| `jails` | optimized | llvm | 1.7 MiB | **540 KiB** |
| `jaison-tests` | build | llvm | 1.2 MiB | **662 KiB** |
| `jaison-tests` | build | cranelift | 1.5 MiB | **930 KiB** |
| `jaison-tests` | optimized | llvm | 792 KiB | **293 KiB** |

## Running

### Run time

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `ray-tracer` | build | llvm | **1.76 s** | 2.80 s |
| `ray-tracer` | build | cranelift | **2.06 s** | 2.87 s |
| `ray-tracer` | optimized | llvm | **1.24 s** | 2.19 s |
| `hashlife-tests` | build | llvm | **4.97 s** | 5.54 s |
| `hashlife-tests` | build | cranelift | 6.78 s | **5.60 s** |
| `hashlife-tests` | optimized | llvm | 703 ms | **581 ms** |
| `hashlife-acorn` | build | llvm | **3.99 s** | 5.89 s |
| `hashlife-acorn` | build | cranelift | **4.30 s** | 5.78 s |
| `hashlife-acorn` | optimized | llvm | **3.22 s** | 5.01 s |
| `jai-crypto-run` | build | llvm | **616 ms** | 686 ms |
| `jai-crypto-run` | build | cranelift | 906 ms | **791 ms** |
| `jai-crypto-run` | optimized | llvm | **143 ms** | 194 ms |
| `jai-xml-run` | build | llvm | **3.71 s** | 4.68 s |
| `jai-xml-run` | build | cranelift | 4.79 s | **4.24 s** |
| `jai-xml-run` | optimized | llvm | **1.40 s** | 1.64 s |
| `jaison-run` | build | llvm | **3.71 s** | 4.14 s |
| `jaison-run` | build | cranelift | 5.13 s | **4.18 s** |
| `jaison-run` | optimized | llvm | 1.23 s | **1.19 s** |

### CPU time

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `ray-tracer` | build | llvm | **1.76 s** | 2.72 s |
| `ray-tracer` | build | cranelift | **2.05 s** | 2.80 s |
| `ray-tracer` | optimized | llvm | **1.24 s** | 2.12 s |
| `hashlife-tests` | build | llvm | **4.97 s** | 5.39 s |
| `hashlife-tests` | build | cranelift | 6.77 s | **5.50 s** |
| `hashlife-tests` | optimized | llvm | 697 ms | **469 ms** |
| `hashlife-acorn` | build | llvm | **3.15 s** | 4.92 s |
| `hashlife-acorn` | build | cranelift | **3.46 s** | 4.88 s |
| `hashlife-acorn` | optimized | llvm | **2.38 s** | 4.02 s |
| `jai-crypto-run` | build | llvm | 612 ms | **609 ms** |
| `jai-crypto-run` | build | cranelift | 901 ms | **719 ms** |
| `jai-crypto-run` | optimized | llvm | 140 ms | **125 ms** |
| `jai-xml-run` | build | llvm | **3.70 s** | 4.55 s |
| `jai-xml-run` | build | cranelift | 4.79 s | **4.16 s** |
| `jai-xml-run` | optimized | llvm | **1.40 s** | 1.56 s |
| `jaison-run` | build | llvm | **3.71 s** | 4.08 s |
| `jaison-run` | build | cranelift | 5.13 s | **4.09 s** |
| `jaison-run` | optimized | llvm | 1.22 s | **1.11 s** |

### Peak memory

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `ray-tracer` | build | llvm | **2.1 MiB** | 6.7 MiB |
| `ray-tracer` | build | cranelift | **2.1 MiB** | 6.7 MiB |
| `ray-tracer` | optimized | llvm | **2.1 MiB** | 6.7 MiB |
| `hashlife-tests` | build | llvm | 35 MiB | **33 MiB** |
| `hashlife-tests` | build | cranelift | 35 MiB | **33 MiB** |
| `hashlife-tests` | optimized | llvm | 34 MiB | **32 MiB** |
| `hashlife-acorn` | build | llvm | **56 MiB** | 60 MiB |
| `hashlife-acorn` | build | cranelift | **56 MiB** | 60 MiB |
| `hashlife-acorn` | optimized | llvm | **55 MiB** | 59 MiB |
| `jai-crypto-run` | build | llvm | **17 MiB** | 22 MiB |
| `jai-crypto-run` | build | cranelift | **17 MiB** | 22 MiB |
| `jai-crypto-run` | optimized | llvm | **17 MiB** | 21 MiB |
| `jai-xml-run` | build | llvm | **206 MiB** | 208 MiB |
| `jai-xml-run` | build | cranelift | **206 MiB** | 208 MiB |
| `jai-xml-run` | optimized | llvm | **205 MiB** | 207 MiB |
| `jaison-run` | build | llvm | **935 MiB** | 956 MiB |
| `jaison-run` | build | cranelift | **936 MiB** | 956 MiB |
| `jaison-run` | optimized | llvm | **935 MiB** | 955 MiB |

### Executable size

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `ray-tracer` | build | llvm | 403 KiB | **242 KiB** |
| `ray-tracer` | build | cranelift | 563 KiB | **354 KiB** |
| `ray-tracer` | optimized | llvm | 355 KiB | **114 KiB** |
| `hashlife-tests` | build | llvm | 707 KiB | **420 KiB** |
| `hashlife-tests` | build | cranelift | 960 KiB | **612 KiB** |
| `hashlife-tests` | optimized | llvm | 580 KiB | **184 KiB** |
| `hashlife-acorn` | build | llvm | 607 KiB | **358 KiB** |
| `hashlife-acorn` | build | cranelift | 829 KiB | **519 KiB** |
| `hashlife-acorn` | optimized | llvm | 474 KiB | **140 KiB** |
| `jai-crypto-run` | build | llvm | 423 KiB | **257 KiB** |
| `jai-crypto-run` | build | cranelift | 594 KiB | **372 KiB** |
| `jai-crypto-run` | optimized | llvm | 367 KiB | **118 KiB** |
| `jai-xml-run` | build | llvm | 572 KiB | **331 KiB** |
| `jai-xml-run` | build | cranelift | 792 KiB | **496 KiB** |
| `jai-xml-run` | optimized | llvm | 445 KiB | **139 KiB** |
| `jaison-run` | build | llvm | 744 KiB | **440 KiB** |
| `jaison-run` | build | cranelift | 1021 KiB | **644 KiB** |
| `jaison-run` | optimized | llvm | 629 KiB | **214 KiB** |

## Not recorded

- linux-x64, `focus/check`: failed, exit 1: modules/File_Async/io_uring.jai:60:45: error[unknown-identifier]: unknown identifier `User_Data`
- linux-x64, `focus/build/llvm`: failed, exit 1: modules/File_Async/io_uring.jai:60:45: error[unknown-identifier]: unknown identifier `User_Data`
- linux-x64, `focus/build/cranelift`: failed, exit 1: modules/File_Async/io_uring.jai:60:45: error[unknown-identifier]: unknown identifier `User_Data`
- linux-x64, `focus/optimized/llvm`: failed, exit 1: modules/Linux_Display/timers.jai:21:42: error[no-member]: type `s32` has no member `CLOCK_MONOTONIC`
- windows-x64, `focus/build/llvm`: failed, exit 1: <path>\bench-compile-m53qius8\sources\focus-editor--focus\first.jai:389:13: error[metaprogram-report]: Error: Link s | compiler_report(tprint("Error: Link step failed! (Exit code: %)", result.exit_code));
- windows-x64, `focus/build/cranelift`: failed, exit 1: <path>\bench-compile-m53qius8\sources\focus-editor--focus\first.jai:389:13: error[metaprogram-report]: Error: Link s | compiler_report(tprint("Error: Link step failed! (Exit code: %)", result.exit_code));
- windows-x64, `focus/optimized/llvm`: failed, exit 1: <path>\bench-compile-oo4fbvwo\sources\focus-editor--focus\first.jai:389:13: error[metaprogram-report]: Error: Link s | compiler_report(tprint("Error: Link step failed! (Exit code: %)", result.exit_code));
- windows-x64, `forbear/check`: skipped, setup needs ar, clang, sh, which are not installed
- windows-x64, `forbear/build/llvm`: skipped, setup needs ar, clang, sh, which are not installed
- windows-x64, `forbear/build/cranelift`: skipped, setup needs ar, clang, sh, which are not installed
- linux-x64, `jails/build/cranelift`: written by llvm, not by the code generator asked for
- windows-x64, `jails/build/cranelift`: written by llvm, not by the code generator asked for
