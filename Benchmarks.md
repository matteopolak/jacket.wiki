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
| jaic | [main@b3fdbe472](https://github.com/matteopolak/jacket/commit/b3fdbe472d2a0a5809e74488e90c884a04dbe556) | [main@2ff309984](https://github.com/matteopolak/jacket/commit/2ff309984c68846a080ab9629433d06e61c58429) |
| Recorded | 2026-12-08 | 2026-12-08 |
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
| `hello` | check | none | **66.9 ms** | 199 ms |
| `hello` | build | llvm | **128 ms** | 667 ms |
| `hello` | build | cranelift | **118 ms** | 648 ms |
| `focus` | check | none | failed | 3.34 s |
| `focus` | build | llvm | failed | 4.79 s |
| `focus` | optimized | llvm | failed | 10.9 s |
| `forbear` | check | none | 307 ms | skipped |
| `forbear` | build | llvm | 465 ms | skipped |
| `forbear` | build | cranelift | 440 ms | skipped |
| `jails` | check | none | **149 ms** | 312 ms |
| `jails` | build | llvm | **352 ms** | 984 ms |
| `jails` | build | cranelift | **297 ms** | 891 ms |
| `jails` | optimized | llvm | **1.46 s** | 1.73 s |
| `jaison-tests` | check | none | **97.6 ms** | 236 ms |
| `jaison-tests` | build | llvm | **205 ms** | 834 ms |
| `jaison-tests` | build | cranelift | **183 ms** | 798 ms |
| `jaison-tests` | optimized | llvm | **1.12 s** | 1.54 s |

### CPU time

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **188 ms** | 203 ms |
| `hello` | build | llvm | **351 ms** | 906 ms |
| `hello` | build | cranelift | **348 ms** | 906 ms |
| `focus` | check | none | failed | 3.62 s |
| `focus` | build | llvm | failed | 10.2 s |
| `focus` | optimized | llvm | failed | 28.5 s |
| `forbear` | check | none | 624 ms | skipped |
| `forbear` | build | llvm | 1.07 s | skipped |
| `forbear` | build | cranelift | 895 ms | skipped |
| `jails` | check | none | **291 ms** | 391 ms |
| `jails` | build | llvm | **1.37 s** | 2.42 s |
| `jails` | build | cranelift | **773 ms** | 1.39 s |
| `jails` | optimized | llvm | 6.90 s | **5.97 s** |
| `jaison-tests` | check | none | **226 ms** | 250 ms |
| `jaison-tests` | build | llvm | **691 ms** | 1.44 s |
| `jaison-tests` | build | cranelift | **500 ms** | 1.36 s |
| `jaison-tests` | optimized | llvm | **2.21 s** | 2.50 s |

### Peak memory

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | 235 MiB | **112 MiB** |
| `hello` | build | llvm | 269 MiB | **156 MiB** |
| `hello` | build | cranelift | 298 MiB | **124 MiB** |
| `focus` | check | none | failed | 679 MiB |
| `focus` | build | llvm | failed | 1.10 GiB |
| `focus` | optimized | llvm | failed | 1.23 GiB |
| `forbear` | check | none | 576 MiB | skipped |
| `forbear` | build | llvm | 639 MiB | skipped |
| `forbear` | build | cranelift | 653 MiB | skipped |
| `jails` | check | none | 291 MiB | **152 MiB** |
| `jails` | build | llvm | 362 MiB | **306 MiB** |
| `jails` | build | cranelift | 417 MiB | **190 MiB** |
| `jails` | optimized | llvm | 425 MiB | **366 MiB** |
| `jaison-tests` | check | none | 256 MiB | **123 MiB** |
| `jaison-tests` | build | llvm | 316 MiB | **225 MiB** |
| `jaison-tests` | build | cranelift | 349 MiB | **147 MiB** |
| `jaison-tests` | optimized | llvm | 327 MiB | **219 MiB** |

### Front end

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **54.3 ms** | 113 ms |
| `hello` | build | llvm | **55.4 ms** | 113 ms |
| `hello` | build | cranelift | **55.1 ms** | 116 ms |
| `focus` | check | none | failed | 3.07 s |
| `focus` | build | llvm | failed | 4.50 s |
| `focus` | optimized | llvm | failed | 10.6 s |
| `forbear` | check | none | 282 ms | skipped |
| `forbear` | build | llvm | 433 ms | skipped |
| `forbear` | build | cranelift | 406 ms | skipped |
| `jails` | check | none | **133 ms** | 218 ms |
| `jails` | build | llvm | **133 ms** | 223 ms |
| `jails` | build | cranelift | **133 ms** | 232 ms |
| `jails` | optimized | llvm | **137 ms** | 231 ms |
| `jaison-tests` | check | none | **84.2 ms** | 145 ms |
| `jaison-tests` | build | llvm | **83.8 ms** | 148 ms |
| `jaison-tests` | build | cranelift | **84.8 ms** | 148 ms |
| `jaison-tests` | optimized | llvm | **85.5 ms** | 152 ms |

### Compile-time execution

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | 321 us | **304 us** |
| `hello` | build | llvm | 317 us | **296 us** |
| `hello` | build | cranelift | 311 us | **307 us** |
| `focus` | check | none | failed | 132 ms |
| `focus` | build | llvm | failed | 133 ms |
| `focus` | optimized | llvm | failed | 69.9 ms |
| `forbear` | check | none | 10.2 ms | skipped |
| `forbear` | build | llvm | 10.0 ms | skipped |
| `forbear` | build | cranelift | 10.9 ms | skipped |
| `jails` | check | none | 5.8 ms | **4.7 ms** |
| `jails` | build | llvm | 5.6 ms | **4.8 ms** |
| `jails` | build | cranelift | 5.7 ms | **4.9 ms** |
| `jails` | optimized | llvm | 5.9 ms | **5.4 ms** |
| `jaison-tests` | check | none | 3.3 ms | **2.7 ms** |
| `jaison-tests` | build | llvm | 3.4 ms | **2.8 ms** |
| `jaison-tests` | build | cranelift | 3.3 ms | **2.8 ms** |
| `jaison-tests` | optimized | llvm | **3.4 ms** | 4.0 ms |

### Code generation

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **0 us** | **0 us** |
| `hello` | build | llvm | 34.9 ms | **28.2 ms** |
| `hello` | build | cranelift | 24.8 ms | **10.1 ms** |
| `focus` | check | none | failed | 0 us |
| `focus` | build | llvm | failed | 539 ms |
| `focus` | optimized | llvm | failed | 7.02 s |
| `forbear` | check | none | 0 us | skipped |
| `forbear` | build | llvm | 59.5 ms | skipped |
| `forbear` | build | cranelift | 38.6 ms | skipped |
| `jails` | check | none | **0 us** | **0 us** |
| `jails` | build | llvm | 144 ms | **122 ms** |
| `jails` | build | cranelift | 88.0 ms | **52.0 ms** |
| `jails` | optimized | llvm | 1.27 s | **919 ms** |
| `jaison-tests` | check | none | **0 us** | **0 us** |
| `jaison-tests` | build | llvm | 68.5 ms | **44.3 ms** |
| `jaison-tests` | build | cranelift | 47.6 ms | **22.4 ms** |
| `jaison-tests` | optimized | llvm | 992 ms | **828 ms** |

### Link

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **0 us** | **0 us** |
| `hello` | build | llvm | **22.2 ms** | 427 ms |
| `hello` | build | cranelift | **22.5 ms** | 430 ms |
| `focus` | check | none | failed | 0 us |
| `focus` | build | llvm | failed | 0 us |
| `focus` | optimized | llvm | failed | 0 us |
| `forbear` | check | none | 0 us | skipped |
| `forbear` | build | llvm | 86.3 ms | skipped |
| `forbear` | build | cranelift | 80.4 ms | skipped |
| `jails` | check | none | **0 us** | **0 us** |
| `jails` | build | llvm | **50.4 ms** | 510 ms |
| `jails` | build | cranelift | **50.7 ms** | 500 ms |
| `jails` | optimized | llvm | **30.9 ms** | 450 ms |
| `jaison-tests` | check | none | **0 us** | **0 us** |
| `jaison-tests` | build | llvm | **32.0 ms** | 536 ms |
| `jaison-tests` | build | cranelift | **31.2 ms** | 527 ms |
| `jaison-tests` | optimized | llvm | **23.9 ms** | 453 ms |

### Source lines per second

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **60** | 20 |
| `hello` | build | llvm | **31** | 6 |
| `hello` | build | cranelift | **34** | 6 |
| `focus` | check | none | failed | 28.6k |
| `focus` | build | llvm | failed | 20.0k |
| `focus` | optimized | llvm | failed | 8.8k |
| `forbear` | check | none | 40.2k | skipped |
| `forbear` | build | llvm | 26.6k | skipped |
| `forbear` | build | cranelift | 28.1k | skipped |
| `jails` | check | none | **70.5k** | 33.5k |
| `jails` | build | llvm | **29.7k** | 10.6k |
| `jails` | build | cranelift | **35.3k** | 11.8k |
| `jails` | optimized | llvm | **7.2k** | 6.1k |
| `jaison-tests` | check | none | **17.4k** | 7.2k |
| `jaison-tests` | build | llvm | **8.3k** | 2.0k |
| `jaison-tests` | build | cranelift | **9.3k** | 2.1k |
| `jaison-tests` | optimized | llvm | **1.5k** | 1.1k |

### Front end lines per second

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **74** | 35 |
| `hello` | build | llvm | **72** | 35 |
| `hello` | build | cranelift | **73** | 35 |
| `focus` | check | none | failed | 31.2k |
| `focus` | build | llvm | failed | 21.3k |
| `focus` | optimized | llvm | failed | 9.0k |
| `forbear` | check | none | 43.8k | skipped |
| `forbear` | build | llvm | 28.5k | skipped |
| `forbear` | build | cranelift | 30.4k | skipped |
| `jails` | check | none | **78.6k** | 48.0k |
| `jails` | build | llvm | **79.0k** | 46.9k |
| `jails` | build | cranelift | **78.5k** | 45.2k |
| `jails` | optimized | llvm | **76.6k** | 45.4k |
| `jaison-tests` | check | none | **20.2k** | 11.7k |
| `jaison-tests` | build | llvm | **20.3k** | 11.5k |
| `jaison-tests` | build | cranelift | **20.1k** | 11.5k |
| `jaison-tests` | optimized | llvm | **19.9k** | 11.2k |

### Executable size

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | build | llvm | 381 KiB | **227 KiB** |
| `hello` | build | cranelift | 534 KiB | **332 KiB** |
| `jails` | build | llvm | 2.5 MiB | **1.4 MiB** |
| `jails` | build | cranelift | 3.4 MiB | **2.1 MiB** |
| `jails` | optimized | llvm | 1.7 MiB | **532 KiB** |
| `jaison-tests` | build | llvm | 1.1 MiB | **648 KiB** |
| `jaison-tests` | build | cranelift | 1.5 MiB | **922 KiB** |
| `jaison-tests` | optimized | llvm | 791 KiB | **292 KiB** |

## Running

### Run time

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `ray-tracer` | build | llvm | **1.78 s** | 2.77 s |
| `ray-tracer` | build | cranelift | **2.05 s** | 2.82 s |
| `ray-tracer` | optimized | llvm | **1.24 s** | 2.16 s |
| `hashlife-tests` | build | llvm | **4.94 s** | 5.34 s |
| `hashlife-tests` | build | cranelift | 6.79 s | **5.42 s** |
| `hashlife-tests` | optimized | llvm | 708 ms | **529 ms** |
| `hashlife-acorn` | build | llvm | **3.99 s** | 5.68 s |
| `hashlife-acorn` | build | cranelift | **4.30 s** | 5.66 s |
| `hashlife-acorn` | optimized | llvm | **3.21 s** | 4.80 s |
| `jai-crypto-run` | build | llvm | **616 ms** | 618 ms |
| `jai-crypto-run` | build | cranelift | 911 ms | **717 ms** |
| `jai-crypto-run` | optimized | llvm | 143 ms | **141 ms** |
| `jai-xml-run` | build | llvm | **3.68 s** | 4.45 s |
| `jai-xml-run` | build | cranelift | 4.71 s | **4.12 s** |
| `jai-xml-run` | optimized | llvm | **1.43 s** | 1.56 s |
| `jaison-run` | build | llvm | **3.71 s** | 4.13 s |
| `jaison-run` | build | cranelift | 5.13 s | **4.03 s** |
| `jaison-run` | optimized | llvm | 1.23 s | **1.10 s** |

### CPU time

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `ray-tracer` | build | llvm | **1.77 s** | 2.75 s |
| `ray-tracer` | build | cranelift | **2.04 s** | 2.80 s |
| `ray-tracer` | optimized | llvm | **1.23 s** | 2.14 s |
| `hashlife-tests` | build | llvm | **4.93 s** | 5.30 s |
| `hashlife-tests` | build | cranelift | 6.78 s | **5.36 s** |
| `hashlife-tests` | optimized | llvm | 697 ms | **484 ms** |
| `hashlife-acorn` | build | llvm | **3.15 s** | 4.84 s |
| `hashlife-acorn` | build | cranelift | **3.47 s** | 4.80 s |
| `hashlife-acorn` | optimized | llvm | **2.37 s** | 3.98 s |
| `jai-crypto-run` | build | llvm | 615 ms | **594 ms** |
| `jai-crypto-run` | build | cranelift | 907 ms | **703 ms** |
| `jai-crypto-run` | optimized | llvm | 140 ms | **125 ms** |
| `jai-xml-run` | build | llvm | **3.67 s** | 4.42 s |
| `jai-xml-run` | build | cranelift | 4.70 s | **4.08 s** |
| `jai-xml-run` | optimized | llvm | **1.43 s** | 1.55 s |
| `jaison-run` | build | llvm | **3.70 s** | 4.09 s |
| `jaison-run` | build | cranelift | 5.13 s | **4.00 s** |
| `jaison-run` | optimized | llvm | 1.22 s | **1.08 s** |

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

- linux-x64, `focus/check`: failed, exit 1: modules/Linux_Display/GL.jai:31:51: error[no-member]: enum `Procedure_Flags` has no member `IS_ELSEWHERE`
- linux-x64, `focus/build/llvm`: failed, exit 1: modules/Linux_Display/GL.jai:31:51: error[no-member]: enum `Procedure_Flags` has no member `IS_ELSEWHERE`
- linux-x64, `focus/build/cranelift`: failed, exit 1: modules/Linux_Display/GL.jai:31:51: error[no-member]: enum `Procedure_Flags` has no member `IS_ELSEWHERE`
- linux-x64, `focus/optimized/llvm`: failed, exit 1: modules/Linux_Display/GL.jai:31:51: error[no-member]: enum `Procedure_Flags` has no member `IS_ELSEWHERE`
- windows-x64, `forbear/check`: skipped, setup needs ar, which is not installed
- windows-x64, `forbear/build/llvm`: skipped, setup needs ar, which is not installed
- windows-x64, `forbear/build/cranelift`: skipped, setup needs ar, which is not installed
- windows-x64, `focus/build/cranelift`: written by llvm, not by the code generator asked for
