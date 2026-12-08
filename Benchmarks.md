# Benchmarks

How fast `jaic` compiles real Jai projects and how fast the programs it builds run, on each platform a maintainer has
recorded. Every number is the median of several timed runs after a warm-up run, measured with the `jaic` build
named in the hardware table, a release or a commit of `main`, built with the release profile. The programs come
from public Jai projects.

A compile row builds a project with `jaic`: `check` parses, type checks and runs compile-time code and writes
nothing; `build` writes an unoptimized executable; `optimized` is `build` with `-o`. A run row runs an executable
that `jaic` built once; its mode says which build. Builds and runs are timed once for each code generator the
build has (`-backend`); a check generates no code, so its backend is `none`.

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
| jaic | [main@2ff309984](https://github.com/matteopolak/jacket/commit/2ff309984c68846a080ab9629433d06e61c58429) | [main@ca1f9e635](https://github.com/matteopolak/jacket/commit/ca1f9e635ee0584c4f8ff7e9ce98b3b03bfde2c3) |
| Recorded | 2026-12-08 | 2026-12-07 |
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
| `hello` | check | none | **72.0 ms** | 211 ms |
| `hello` | build | llvm | **128 ms** | 670 ms |
| `hello` | build | cranelift | **118 ms** | 649 ms |
| `focus` | check | none | failed | 3.57 s |
| `focus` | build | llvm | failed | 5.06 s |
| `focus` | optimized | llvm | failed | 11.3 s |
| `forbear` | check | none | 307 ms | skipped |
| `forbear` | build | llvm | 470 ms | skipped |
| `forbear` | build | cranelift | 445 ms | skipped |
| `jails` | check | none | **154 ms** | 311 ms |
| `jails` | build | llvm | **353 ms** | 970 ms |
| `jails` | optimized | llvm | **1.53 s** | 1.68 s |
| `jaison-tests` | check | none | **103 ms** | 235 ms |
| `jaison-tests` | build | llvm | **205 ms** | 841 ms |
| `jaison-tests` | build | cranelift | **185 ms** | 801 ms |
| `jaison-tests` | optimized | llvm | **1.17 s** | 1.58 s |

### CPU time

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **195 ms** | 219 ms |
| `hello` | build | llvm | **351 ms** | 1.02 s |
| `hello` | build | cranelift | **361 ms** | 859 ms |
| `focus` | check | none | failed | 3.89 s |
| `focus` | build | llvm | failed | 10.5 s |
| `focus` | optimized | llvm | failed | 28.8 s |
| `forbear` | check | none | 617 ms | skipped |
| `forbear` | build | llvm | 1.08 s | skipped |
| `forbear` | build | cranelift | 902 ms | skipped |
| `jails` | check | none | **288 ms** | 391 ms |
| `jails` | build | llvm | **1.38 s** | 2.50 s |
| `jails` | optimized | llvm | 6.80 s | **5.97 s** |
| `jaison-tests` | check | none | **233 ms** | 266 ms |
| `jaison-tests` | build | llvm | **696 ms** | 1.44 s |
| `jaison-tests` | build | cranelift | **499 ms** | 1.20 s |
| `jaison-tests` | optimized | llvm | **2.31 s** | 2.58 s |

### Peak memory

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | 229 MiB | **111 MiB** |
| `hello` | build | llvm | 263 MiB | **158 MiB** |
| `hello` | build | cranelift | 296 MiB | **125 MiB** |
| `focus` | check | none | failed | 682 MiB |
| `focus` | build | llvm | failed | 1.10 GiB |
| `focus` | optimized | llvm | failed | 1.23 GiB |
| `forbear` | check | none | 568 MiB | skipped |
| `forbear` | build | llvm | 640 MiB | skipped |
| `forbear` | build | cranelift | 663 MiB | skipped |
| `jails` | check | none | 286 MiB | **149 MiB** |
| `jails` | build | llvm | 365 MiB | **305 MiB** |
| `jails` | optimized | llvm | 425 MiB | **369 MiB** |
| `jaison-tests` | check | none | 258 MiB | **122 MiB** |
| `jaison-tests` | build | llvm | 313 MiB | **225 MiB** |
| `jaison-tests` | build | cranelift | 350 MiB | **148 MiB** |
| `jaison-tests` | optimized | llvm | 330 MiB | **217 MiB** |

### Front end

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **57.5 ms** | 119 ms |
| `hello` | build | llvm | **56.1 ms** | 115 ms |
| `hello` | build | cranelift | **55.2 ms** | 115 ms |
| `focus` | check | none | failed | 3.29 s |
| `focus` | build | llvm | failed | 4.76 s |
| `focus` | optimized | llvm | failed | 10.8 s |
| `forbear` | check | none | 280 ms | skipped |
| `forbear` | build | llvm | 437 ms | skipped |
| `forbear` | build | cranelift | 412 ms | skipped |
| `jails` | check | none | **134 ms** | 218 ms |
| `jails` | build | llvm | **136 ms** | 221 ms |
| `jails` | optimized | llvm | **135 ms** | 227 ms |
| `jaison-tests` | check | none | **85.8 ms** | 147 ms |
| `jaison-tests` | build | llvm | **84.8 ms** | 150 ms |
| `jaison-tests` | build | cranelift | **85.3 ms** | 148 ms |
| `jaison-tests` | optimized | llvm | **93.1 ms** | 152 ms |

### Compile-time execution

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | 351 us | **331 us** |
| `hello` | build | llvm | 331 us | **312 us** |
| `hello` | build | cranelift | 338 us | **300 us** |
| `focus` | check | none | failed | 141 ms |
| `focus` | build | llvm | failed | 142 ms |
| `focus` | optimized | llvm | failed | 76.5 ms |
| `forbear` | check | none | 10.3 ms | skipped |
| `forbear` | build | llvm | 10.1 ms | skipped |
| `forbear` | build | cranelift | 10.3 ms | skipped |
| `jails` | check | none | 5.9 ms | **4.8 ms** |
| `jails` | build | llvm | 5.8 ms | **4.9 ms** |
| `jails` | optimized | llvm | 5.8 ms | **5.6 ms** |
| `jaison-tests` | check | none | 3.3 ms | **2.8 ms** |
| `jaison-tests` | build | llvm | 3.4 ms | **2.9 ms** |
| `jaison-tests` | build | cranelift | 3.4 ms | **2.9 ms** |
| `jaison-tests` | optimized | llvm | **3.7 ms** | 4.2 ms |

### Code generation

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **0 us** | **0 us** |
| `hello` | build | llvm | 34.0 ms | **28.6 ms** |
| `hello` | build | cranelift | 26.8 ms | **10.8 ms** |
| `focus` | check | none | failed | 0 us |
| `focus` | build | llvm | failed | 530 ms |
| `focus` | optimized | llvm | failed | 7.06 s |
| `forbear` | check | none | 0 us | skipped |
| `forbear` | build | llvm | 66.3 ms | skipped |
| `forbear` | build | cranelift | 41.1 ms | skipped |
| `jails` | check | none | **0 us** | **0 us** |
| `jails` | build | llvm | 144 ms | **115 ms** |
| `jails` | optimized | llvm | 1.33 s | **891 ms** |
| `jaison-tests` | check | none | **0 us** | **0 us** |
| `jaison-tests` | build | llvm | 69.2 ms | **45.8 ms** |
| `jaison-tests` | build | cranelift | 48.0 ms | **22.0 ms** |
| `jaison-tests` | optimized | llvm | 1.02 s | **861 ms** |

### Link

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **0 us** | **0 us** |
| `hello` | build | llvm | **22.1 ms** | 424 ms |
| `hello` | build | cranelift | **22.3 ms** | 434 ms |
| `focus` | check | none | failed | 0 us |
| `focus` | build | llvm | failed | 0 us |
| `focus` | optimized | llvm | failed | 0 us |
| `forbear` | check | none | 0 us | skipped |
| `forbear` | build | llvm | 85.3 ms | skipped |
| `forbear` | build | cranelift | 81.4 ms | skipped |
| `jails` | check | none | **0 us** | **0 us** |
| `jails` | build | llvm | **50.6 ms** | 514 ms |
| `jails` | optimized | llvm | **30.8 ms** | 439 ms |
| `jaison-tests` | check | none | **0 us** | **0 us** |
| `jaison-tests` | build | llvm | **31.8 ms** | 535 ms |
| `jaison-tests` | build | cranelift | **31.3 ms** | 531 ms |
| `jaison-tests` | optimized | llvm | **23.8 ms** | 459 ms |

### Source lines per second

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **56** | 19 |
| `hello` | build | llvm | **31** | 6 |
| `hello` | build | cranelift | **34** | 6 |
| `focus` | check | none | failed | 26.8k |
| `focus` | build | llvm | failed | 18.9k |
| `focus` | optimized | llvm | failed | 8.5k |
| `forbear` | check | none | 40.2k | skipped |
| `forbear` | build | llvm | 26.3k | skipped |
| `forbear` | build | cranelift | 27.8k | skipped |
| `jails` | check | none | **68.2k** | 33.7k |
| `jails` | build | llvm | **29.7k** | 10.8k |
| `jails` | optimized | llvm | **6.8k** | 6.2k |
| `jaison-tests` | check | none | **16.6k** | 7.2k |
| `jaison-tests` | build | llvm | **8.3k** | 2.0k |
| `jaison-tests` | build | cranelift | **9.2k** | 2.1k |
| `jaison-tests` | optimized | llvm | **1.4k** | 1.1k |

### Front end lines per second

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **70** | 34 |
| `hello` | build | llvm | **71** | 35 |
| `hello` | build | cranelift | **72** | 35 |
| `focus` | check | none | failed | 29.1k |
| `focus` | build | llvm | failed | 20.1k |
| `focus` | optimized | llvm | failed | 8.8k |
| `forbear` | check | none | 44.1k | skipped |
| `forbear` | build | llvm | 28.3k | skipped |
| `forbear` | build | cranelift | 30.0k | skipped |
| `jails` | check | none | **78.4k** | 48.2k |
| `jails` | build | llvm | **77.3k** | 47.4k |
| `jails` | optimized | llvm | **77.6k** | 46.2k |
| `jaison-tests` | check | none | **19.8k** | 11.6k |
| `jaison-tests` | build | llvm | **20.1k** | 11.3k |
| `jaison-tests` | build | cranelift | **20.0k** | 11.5k |
| `jaison-tests` | optimized | llvm | **18.3k** | 11.2k |

### Executable size

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | build | llvm | 381 KiB | **227 KiB** |
| `hello` | build | cranelift | 534 KiB | **332 KiB** |
| `jails` | build | llvm | 2.5 MiB | **1.4 MiB** |
| `jails` | optimized | llvm | 1.7 MiB | **532 KiB** |
| `jaison-tests` | build | llvm | 1.1 MiB | **648 KiB** |
| `jaison-tests` | build | cranelift | 1.5 MiB | **922 KiB** |
| `jaison-tests` | optimized | llvm | 791 KiB | **292 KiB** |

## Running

### Run time

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `ray-tracer` | build | llvm | **1.77 s** | 2.69 s |
| `ray-tracer` | build | cranelift | **2.05 s** | 2.78 s |
| `ray-tracer` | optimized | llvm | **1.24 s** | 2.13 s |
| `hashlife-tests` | build | llvm | **4.95 s** | 5.41 s |
| `hashlife-tests` | build | cranelift | 6.78 s | **5.44 s** |
| `hashlife-tests` | optimized | llvm | 708 ms | **520 ms** |
| `hashlife-acorn` | build | llvm | **4.00 s** | 5.67 s |
| `hashlife-acorn` | build | cranelift | **4.32 s** | 5.53 s |
| `hashlife-acorn` | optimized | llvm | **3.21 s** | 4.79 s |
| `jai-crypto-run` | build | llvm | **616 ms** | 647 ms |
| `jai-crypto-run` | build | cranelift | 906 ms | **723 ms** |
| `jai-crypto-run` | optimized | llvm | 143 ms | **143 ms** |
| `jai-xml-run` | build | llvm | **3.68 s** | 4.44 s |
| `jai-xml-run` | build | cranelift | 4.77 s | **4.13 s** |
| `jai-xml-run` | optimized | llvm | **1.38 s** | 1.55 s |
| `jaison-run` | build | llvm | **3.69 s** | 4.13 s |
| `jaison-run` | build | cranelift | 5.13 s | **4.04 s** |
| `jaison-run` | optimized | llvm | 1.23 s | **1.09 s** |

### CPU time

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `ray-tracer` | build | llvm | **1.76 s** | 2.66 s |
| `ray-tracer` | build | cranelift | **2.04 s** | 2.75 s |
| `ray-tracer` | optimized | llvm | **1.23 s** | 2.11 s |
| `hashlife-tests` | build | llvm | **4.93 s** | 5.36 s |
| `hashlife-tests` | build | cranelift | 6.76 s | **5.39 s** |
| `hashlife-tests` | optimized | llvm | 697 ms | **469 ms** |
| `hashlife-acorn` | build | llvm | **3.17 s** | 4.84 s |
| `hashlife-acorn` | build | cranelift | **3.48 s** | 4.69 s |
| `hashlife-acorn` | optimized | llvm | **2.37 s** | 3.95 s |
| `jai-crypto-run` | build | llvm | **610 ms** | 625 ms |
| `jai-crypto-run` | build | cranelift | 901 ms | **719 ms** |
| `jai-crypto-run` | optimized | llvm | 139 ms | **125 ms** |
| `jai-xml-run` | build | llvm | **3.68 s** | 4.41 s |
| `jai-xml-run` | build | cranelift | 4.77 s | **4.11 s** |
| `jai-xml-run` | optimized | llvm | **1.37 s** | 1.53 s |
| `jaison-run` | build | llvm | **3.69 s** | 4.09 s |
| `jaison-run` | build | cranelift | 5.12 s | **4.00 s** |
| `jaison-run` | optimized | llvm | 1.23 s | **1.06 s** |

### Peak memory

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `ray-tracer` | build | llvm | **2.1 MiB** | 6.8 MiB |
| `ray-tracer` | build | cranelift | **2.0 MiB** | 6.8 MiB |
| `ray-tracer` | optimized | llvm | **2.0 MiB** | 6.8 MiB |
| `hashlife-tests` | build | llvm | 35 MiB | **33 MiB** |
| `hashlife-tests` | build | cranelift | 35 MiB | **33 MiB** |
| `hashlife-tests` | optimized | llvm | 34 MiB | **33 MiB** |
| `hashlife-acorn` | build | llvm | **56 MiB** | 60 MiB |
| `hashlife-acorn` | build | cranelift | **56 MiB** | 60 MiB |
| `hashlife-acorn` | optimized | llvm | **55 MiB** | 60 MiB |
| `jai-crypto-run` | build | llvm | **17 MiB** | 22 MiB |
| `jai-crypto-run` | build | cranelift | **17 MiB** | 22 MiB |
| `jai-crypto-run` | optimized | llvm | **17 MiB** | 22 MiB |
| `jai-xml-run` | build | llvm | **206 MiB** | 208 MiB |
| `jai-xml-run` | build | cranelift | **206 MiB** | 208 MiB |
| `jai-xml-run` | optimized | llvm | **205 MiB** | 207 MiB |
| `jaison-run` | build | llvm | **935 MiB** | 956 MiB |
| `jaison-run` | build | cranelift | **936 MiB** | 956 MiB |
| `jaison-run` | optimized | llvm | **935 MiB** | 956 MiB |

### Executable size

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `ray-tracer` | build | llvm | 399 KiB | **236 KiB** |
| `ray-tracer` | build | cranelift | 563 KiB | **351 KiB** |
| `ray-tracer` | optimized | llvm | 355 KiB | **114 KiB** |
| `hashlife-tests` | build | llvm | 703 KiB | **410 KiB** |
| `hashlife-tests` | build | cranelift | 956 KiB | **606 KiB** |
| `hashlife-tests` | optimized | llvm | 576 KiB | **184 KiB** |
| `hashlife-acorn` | build | llvm | 605 KiB | **348 KiB** |
| `hashlife-acorn` | build | cranelift | 825 KiB | **514 KiB** |
| `hashlife-acorn` | optimized | llvm | 469 KiB | **139 KiB** |
| `jai-crypto-run` | build | llvm | 419 KiB | **251 KiB** |
| `jai-crypto-run` | build | cranelift | 589 KiB | **368 KiB** |
| `jai-crypto-run` | optimized | llvm | 366 KiB | **118 KiB** |
| `jai-xml-run` | build | llvm | 566 KiB | **324 KiB** |
| `jai-xml-run` | build | cranelift | 787 KiB | **492 KiB** |
| `jai-xml-run` | optimized | llvm | 445 KiB | **138 KiB** |
| `jaison-run` | build | llvm | 735 KiB | **430 KiB** |
| `jaison-run` | build | cranelift | 1016 KiB | **638 KiB** |
| `jaison-run` | optimized | llvm | 629 KiB | **213 KiB** |

## Not recorded

- linux-x64, `focus/check`: failed, exit 1: modules/Linux_Display/ld_xcb.jai:1094:52: error[call-mismatch]: in call to `New`: no parameter named `initialize`
- linux-x64, `focus/build/llvm`: failed, exit 1: modules/Linux_Display/ld_xcb.jai:1094:52: error[call-mismatch]: in call to `New`: no parameter named `initialize`
- linux-x64, `focus/build/cranelift`: failed, exit 1: modules/Linux_Display/ld_xcb.jai:1094:52: error[call-mismatch]: in call to `New`: no parameter named `initialize`
- linux-x64, `focus/optimized/llvm`: failed, exit 1: modules/Linux_Display/ld_xcb.jai:1094:52: error[call-mismatch]: in call to `New`: no parameter named `initialize`
- linux-x64, `jails/build/cranelift`: failed, exit 101: error[internal-error]: internal compiler error: i128 args/return values not supported unless LLVM ABI extensions are enabled
- windows-x64, `forbear/check`: skipped, setup needs ar, which is not installed
- windows-x64, `forbear/build/llvm`: skipped, setup needs ar, which is not installed
- windows-x64, `forbear/build/cranelift`: skipped, setup needs ar, which is not installed
- windows-x64, `focus/build/cranelift`: written by llvm, not by the code generator asked for
- windows-x64, `jails/build/cranelift`: written by llvm, not by the code generator asked for
