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
| `forbear` | compile | a UI library and its playground app | [gabrielmfern/forbear](https://github.com/gabrielmfern/forbear) | - | - | - |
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
| `hello` | check | none | **62.1 ms** | 255 ms |
| `hello` | build | none | 118 ms | - |
| `hello` | build | llvm | - | 786 ms |
| `hello` | build | cranelift | - | 770 ms |
| `focus` | check | none | - | 3.84 s |
| `jails` | check | none | - | 366 ms |
| `jails` | build | llvm | - | 1.07 s |
| `jails` | optimized | llvm | - | 1.85 s |
| `jaison-tests` | check | none | - | 289 ms |
| `jaison-tests` | build | llvm | - | 918 ms |
| `jaison-tests` | build | cranelift | - | 889 ms |
| `jaison-tests` | optimized | llvm | - | 1.69 s |
| `constant-tables` | build | none | 129 ms | - |
| `constant-tables` | check | none | 77.2 ms | - |
| `gen-10k` | build | none | 185 ms | - |
| `gen-10k` | check | none | 97.5 ms | - |
| `gen-10k` | optimized | none | 867 ms | - |
| `gen-2k` | build | none | 139 ms | - |
| `gen-2k` | check | none | 77.2 ms | - |
| `gen-60k` | build | none | 501 ms | - |
| `gen-60k` | check | none | 225 ms | - |
| `insert-meta` | build | none | 123 ms | - |
| `insert-meta` | check | none | 72.3 ms | - |
| `polymorph-explosion` | build | none | 154 ms | - |
| `polymorph-explosion` | check | none | 82.4 ms | - |
| `run-loops` | build | none | 1.59 s | - |
| `run-loops` | check | none | 1.49 s | - |
| `stdlib-imports` | build | none | 129 ms | - |
| `stdlib-imports` | check | none | 72.2 ms | - |

### CPU time

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **184 ms** | 234 ms |
| `hello` | build | none | 350 ms | - |
| `hello` | build | llvm | - | 1.03 s |
| `hello` | build | cranelift | - | 1.02 s |
| `focus` | check | none | - | 4.08 s |
| `jails` | check | none | - | 375 ms |
| `jails` | build | llvm | - | 2.36 s |
| `jails` | optimized | llvm | - | 6.22 s |
| `jaison-tests` | check | none | - | 266 ms |
| `jaison-tests` | build | llvm | - | 1.47 s |
| `jaison-tests` | build | cranelift | - | 1.03 s |
| `jaison-tests` | optimized | llvm | - | 2.53 s |
| `constant-tables` | build | none | 367 ms | - |
| `constant-tables` | check | none | 197 ms | - |
| `gen-10k` | build | none | 528 ms | - |
| `gen-10k` | check | none | 218 ms | - |
| `gen-10k` | optimized | none | 2.30 s | - |
| `gen-2k` | build | none | 399 ms | - |
| `gen-2k` | check | none | 206 ms | - |
| `gen-60k` | build | none | 1.45 s | - |
| `gen-60k` | check | none | 414 ms | - |
| `insert-meta` | build | none | 352 ms | - |
| `insert-meta` | check | none | 189 ms | - |
| `polymorph-explosion` | build | none | 430 ms | - |
| `polymorph-explosion` | check | none | 201 ms | - |
| `run-loops` | build | none | 1.81 s | - |
| `run-loops` | check | none | 1.60 s | - |
| `stdlib-imports` | build | none | 380 ms | - |
| `stdlib-imports` | check | none | 201 ms | - |

### Peak memory

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | 232 MiB | **111 MiB** |
| `hello` | build | none | 296 MiB | - |
| `hello` | build | llvm | - | 158 MiB |
| `hello` | build | cranelift | - | 126 MiB |
| `focus` | check | none | - | 681 MiB |
| `jails` | check | none | - | 151 MiB |
| `jails` | build | llvm | - | 307 MiB |
| `jails` | optimized | llvm | - | 367 MiB |
| `jaison-tests` | check | none | - | 124 MiB |
| `jaison-tests` | build | llvm | - | 225 MiB |
| `jaison-tests` | build | cranelift | - | 147 MiB |
| `jaison-tests` | optimized | llvm | - | 217 MiB |
| `constant-tables` | build | none | 308 MiB | - |
| `constant-tables` | check | none | 237 MiB | - |
| `gen-10k` | build | none | 350 MiB | - |
| `gen-10k` | check | none | 252 MiB | - |
| `gen-10k` | optimized | none | 344 MiB | - |
| `gen-2k` | build | none | 310 MiB | - |
| `gen-2k` | check | none | 250 MiB | - |
| `gen-60k` | build | none | 559 MiB | - |
| `gen-60k` | check | none | 335 MiB | - |
| `insert-meta` | build | none | 302 MiB | - |
| `insert-meta` | check | none | 236 MiB | - |
| `polymorph-explosion` | build | none | 326 MiB | - |
| `polymorph-explosion` | check | none | 250 MiB | - |
| `run-loops` | build | none | 290 MiB | - |
| `run-loops` | check | none | 229 MiB | - |
| `stdlib-imports` | build | none | 329 MiB | - |
| `stdlib-imports` | check | none | 248 MiB | - |

### Front end

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **54.5 ms** | 117 ms |
| `hello` | build | none | 62.7 ms | - |
| `hello` | build | llvm | - | 121 ms |
| `hello` | build | cranelift | - | 121 ms |
| `focus` | check | none | - | 3.50 s |
| `jails` | check | none | - | 221 ms |
| `jails` | build | llvm | - | 234 ms |
| `jails` | optimized | llvm | - | 238 ms |
| `jaison-tests` | check | none | - | 150 ms |
| `jaison-tests` | build | llvm | - | 155 ms |
| `jaison-tests` | build | cranelift | - | 155 ms |
| `jaison-tests` | optimized | llvm | - | 159 ms |
| `constant-tables` | build | none | 57.6 ms | - |
| `constant-tables` | check | none | 58.7 ms | - |
| `gen-10k` | build | none | 85.0 ms | - |
| `gen-10k` | check | none | 85.0 ms | - |
| `gen-10k` | optimized | none | 88.4 ms | - |
| `gen-2k` | build | none | 67.6 ms | - |
| `gen-2k` | check | none | 68.6 ms | - |
| `gen-60k` | build | none | 217 ms | - |
| `gen-60k` | check | none | 215 ms | - |
| `insert-meta` | build | none | 64.6 ms | - |
| `insert-meta` | check | none | 64.0 ms | - |
| `polymorph-explosion` | build | none | 74.1 ms | - |
| `polymorph-explosion` | check | none | 72.8 ms | - |
| `run-loops` | build | none | 1.19 s | - |
| `run-loops` | check | none | 1.14 s | - |
| `stdlib-imports` | build | none | 65.3 ms | - |
| `stdlib-imports` | check | none | 64.3 ms | - |

### Compile-time execution

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | 336 us | **304 us** |
| `hello` | build | none | 390 us | - |
| `hello` | build | llvm | - | 306 us |
| `hello` | build | cranelift | - | 311 us |
| `focus` | check | none | - | 148 ms |
| `jails` | check | none | - | 4.9 ms |
| `jails` | build | llvm | - | 5.1 ms |
| `jails` | optimized | llvm | - | 6.1 ms |
| `jaison-tests` | check | none | - | 2.9 ms |
| `jaison-tests` | build | llvm | - | 3.0 ms |
| `jaison-tests` | build | cranelift | - | 3.0 ms |
| `jaison-tests` | optimized | llvm | - | 3.9 ms |
| `constant-tables` | build | none | 10.5 ms | - |
| `constant-tables` | check | none | 10.8 ms | - |
| `gen-10k` | build | none | 2.6 ms | - |
| `gen-10k` | check | none | 2.6 ms | - |
| `gen-10k` | optimized | none | 2.6 ms | - |
| `gen-2k` | build | none | 2.7 ms | - |
| `gen-2k` | check | none | 2.6 ms | - |
| `gen-60k` | build | none | 3.4 ms | - |
| `gen-60k` | check | none | 3.0 ms | - |
| `insert-meta` | build | none | 412 us | - |
| `insert-meta` | check | none | 442 us | - |
| `polymorph-explosion` | build | none | 1.8 ms | - |
| `polymorph-explosion` | check | none | 1.9 ms | - |
| `run-loops` | build | none | 343 ms | - |
| `run-loops` | check | none | 342 ms | - |
| `stdlib-imports` | build | none | 2.5 ms | - |
| `stdlib-imports` | check | none | 2.5 ms | - |

### Code generation

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **0 us** | **0 us** |
| `hello` | build | none | 24.7 ms | - |
| `hello` | build | llvm | - | 28.5 ms |
| `hello` | build | cranelift | - | 10.2 ms |
| `focus` | check | none | - | 0 us |
| `jails` | check | none | - | 0 us |
| `jails` | build | llvm | - | 127 ms |
| `jails` | optimized | llvm | - | 972 ms |
| `jaison-tests` | check | none | - | 0 us |
| `jaison-tests` | build | llvm | - | 46.0 ms |
| `jaison-tests` | build | cranelift | - | 22.7 ms |
| `jaison-tests` | optimized | llvm | - | 877 ms |
| `constant-tables` | build | none | 27.2 ms | - |
| `constant-tables` | check | none | 0 us | - |
| `gen-10k` | build | none | 54.5 ms | - |
| `gen-10k` | check | none | 0 us | - |
| `gen-10k` | optimized | none | 736 ms | - |
| `gen-2k` | build | none | 35.2 ms | - |
| `gen-2k` | check | none | 0 us | - |
| `gen-60k` | build | none | 176 ms | - |
| `gen-60k` | check | none | 0 us | - |
| `insert-meta` | build | none | 27.2 ms | - |
| `insert-meta` | check | none | 0 us | - |
| `polymorph-explosion` | build | none | 39.8 ms | - |
| `polymorph-explosion` | check | none | 0 us | - |
| `run-loops` | build | none | 25.4 ms | - |
| `run-loops` | check | none | 0 us | - |
| `stdlib-imports` | build | none | 29.6 ms | - |
| `stdlib-imports` | check | none | 0 us | - |

### Link

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **0 us** | **0 us** |
| `hello` | build | none | 22.4 ms | - |
| `hello` | build | llvm | - | 483 ms |
| `hello` | build | cranelift | - | 492 ms |
| `focus` | check | none | - | 0 us |
| `jails` | check | none | - | 0 us |
| `jails` | build | llvm | - | 546 ms |
| `jails` | optimized | llvm | - | 485 ms |
| `jaison-tests` | check | none | - | 0 us |
| `jaison-tests` | build | llvm | - | 554 ms |
| `jaison-tests` | build | cranelift | - | 562 ms |
| `jaison-tests` | optimized | llvm | - | 497 ms |
| `constant-tables` | build | none | 23.5 ms | - |
| `constant-tables` | check | none | 0 us | - |
| `gen-10k` | build | none | 32.9 ms | - |
| `gen-10k` | check | none | 0 us | - |
| `gen-10k` | optimized | none | 23.8 ms | - |
| `gen-2k` | build | none | 25.5 ms | - |
| `gen-2k` | check | none | 0 us | - |
| `gen-60k` | build | none | 87.0 ms | - |
| `gen-60k` | check | none | 0 us | - |
| `insert-meta` | build | none | 23.5 ms | - |
| `insert-meta` | check | none | 0 us | - |
| `polymorph-explosion` | build | none | 26.1 ms | - |
| `polymorph-explosion` | check | none | 0 us | - |
| `run-loops` | build | none | 22.3 ms | - |
| `run-loops` | check | none | 0 us | - |
| `stdlib-imports` | build | none | 23.4 ms | - |
| `stdlib-imports` | check | none | 0 us | - |

### Source lines per second

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **64** | 16 |
| `hello` | build | none | 34 | - |
| `hello` | build | llvm | - | 5 |
| `hello` | build | cranelift | - | 5 |
| `focus` | check | none | - | 24.9k |
| `jails` | check | none | - | 28.6k |
| `jails` | build | llvm | - | 9.8k |
| `jails` | optimized | llvm | - | 5.7k |
| `jaison-tests` | check | none | - | 5.9k |
| `jaison-tests` | build | llvm | - | 1.9k |
| `jaison-tests` | build | cranelift | - | 1.9k |
| `jaison-tests` | optimized | llvm | - | 1.0k |
| `constant-tables` | build | none | 233 | - |
| `constant-tables` | check | none | 388 | - |
| `gen-10k` | build | none | 51.4k | - |
| `gen-10k` | check | none | 97.5k | - |
| `gen-10k` | optimized | none | 11.0k | - |
| `gen-2k` | build | none | 13.6k | - |
| `gen-2k` | check | none | 24.5k | - |
| `gen-60k` | build | none | 114k | - |
| `gen-60k` | check | none | 254k | - |
| `insert-meta` | build | none | 162 | - |
| `insert-meta` | check | none | 276 | - |
| `polymorph-explosion` | build | none | 202 | - |
| `polymorph-explosion` | check | none | 376 | - |
| `run-loops` | build | none | 18 | - |
| `run-loops` | check | none | 20 | - |
| `stdlib-imports` | build | none | 202 | - |
| `stdlib-imports` | check | none | 360 | - |

### Front end lines per second

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | check | none | **73** | 34 |
| `hello` | build | none | 64 | - |
| `hello` | build | llvm | - | 33 |
| `hello` | build | cranelift | - | 33 |
| `focus` | check | none | - | 27.4k |
| `jails` | check | none | - | 47.4k |
| `jails` | build | llvm | - | 44.7k |
| `jails` | optimized | llvm | - | 43.9k |
| `jaison-tests` | check | none | - | 11.3k |
| `jaison-tests` | build | llvm | - | 11.0k |
| `jaison-tests` | build | cranelift | - | 11.0k |
| `jaison-tests` | optimized | llvm | - | 10.7k |
| `constant-tables` | build | none | 521 | - |
| `constant-tables` | check | none | 511 | - |
| `gen-10k` | build | none | 112k | - |
| `gen-10k` | check | none | 112k | - |
| `gen-10k` | optimized | none | 107k | - |
| `gen-2k` | build | none | 27.9k | - |
| `gen-2k` | check | none | 27.5k | - |
| `gen-60k` | build | none | 263k | - |
| `gen-60k` | check | none | 265k | - |
| `insert-meta` | build | none | 310 | - |
| `insert-meta` | check | none | 312 | - |
| `polymorph-explosion` | build | none | 418 | - |
| `polymorph-explosion` | check | none | 426 | - |
| `run-loops` | build | none | 24 | - |
| `run-loops` | check | none | 26 | - |
| `stdlib-imports` | build | none | 398 | - |
| `stdlib-imports` | check | none | 405 | - |

### Executable size

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `hello` | build | none | 538 KiB | - |
| `hello` | build | llvm | - | 233 KiB |
| `hello` | build | cranelift | - | 336 KiB |
| `jails` | build | llvm | - | 1.4 MiB |
| `jails` | optimized | llvm | - | 540 KiB |
| `jaison-tests` | build | llvm | - | 662 KiB |
| `jaison-tests` | build | cranelift | - | 930 KiB |
| `jaison-tests` | optimized | llvm | - | 293 KiB |
| `constant-tables` | build | none | 1.2 MiB | - |
| `gen-10k` | build | none | 1.6 MiB | - |
| `gen-10k` | optimized | none | 641 KiB | - |
| `gen-2k` | build | none | 875 KiB | - |
| `gen-60k` | build | none | 6.7 MiB | - |
| `insert-meta` | build | none | 631 KiB | - |
| `polymorph-explosion` | build | none | 1.0 MiB | - |
| `run-loops` | build | none | 543 KiB | - |
| `stdlib-imports` | build | none | 682 KiB | - |

## Running

### Run time

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `ray-tracer` | build | llvm | - | 2.80 s |
| `ray-tracer` | build | cranelift | - | 2.87 s |
| `ray-tracer` | optimized | llvm | - | 2.19 s |
| `hashlife-tests` | build | llvm | - | 5.54 s |
| `hashlife-tests` | build | cranelift | - | 5.60 s |
| `hashlife-tests` | optimized | llvm | - | 581 ms |
| `hashlife-acorn` | build | llvm | - | 5.89 s |
| `hashlife-acorn` | build | cranelift | - | 5.78 s |
| `hashlife-acorn` | optimized | llvm | - | 5.01 s |
| `jai-crypto-run` | build | llvm | - | 686 ms |
| `jai-crypto-run` | build | cranelift | - | 791 ms |
| `jai-crypto-run` | optimized | llvm | - | 194 ms |
| `jai-xml-run` | build | llvm | - | 4.68 s |
| `jai-xml-run` | build | cranelift | - | 4.24 s |
| `jai-xml-run` | optimized | llvm | - | 1.64 s |
| `jaison-run` | build | llvm | - | 4.14 s |
| `jaison-run` | build | cranelift | - | 4.18 s |
| `jaison-run` | optimized | llvm | - | 1.19 s |
| `gen-10k` | build | none | 5.6 ms | - |
| `gen-10k` | optimized | none | 5.6 ms | - |

### CPU time

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `ray-tracer` | build | llvm | - | 2.72 s |
| `ray-tracer` | build | cranelift | - | 2.80 s |
| `ray-tracer` | optimized | llvm | - | 2.12 s |
| `hashlife-tests` | build | llvm | - | 5.39 s |
| `hashlife-tests` | build | cranelift | - | 5.50 s |
| `hashlife-tests` | optimized | llvm | - | 469 ms |
| `hashlife-acorn` | build | llvm | - | 4.92 s |
| `hashlife-acorn` | build | cranelift | - | 4.88 s |
| `hashlife-acorn` | optimized | llvm | - | 4.02 s |
| `jai-crypto-run` | build | llvm | - | 609 ms |
| `jai-crypto-run` | build | cranelift | - | 719 ms |
| `jai-crypto-run` | optimized | llvm | - | 125 ms |
| `jai-xml-run` | build | llvm | - | 4.55 s |
| `jai-xml-run` | build | cranelift | - | 4.16 s |
| `jai-xml-run` | optimized | llvm | - | 1.56 s |
| `jaison-run` | build | llvm | - | 4.08 s |
| `jaison-run` | build | cranelift | - | 4.09 s |
| `jaison-run` | optimized | llvm | - | 1.11 s |
| `gen-10k` | build | none | 1.2 ms | - |
| `gen-10k` | optimized | none | 584 us | - |

### Peak memory

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `ray-tracer` | build | llvm | - | 6.7 MiB |
| `ray-tracer` | build | cranelift | - | 6.7 MiB |
| `ray-tracer` | optimized | llvm | - | 6.7 MiB |
| `hashlife-tests` | build | llvm | - | 33 MiB |
| `hashlife-tests` | build | cranelift | - | 33 MiB |
| `hashlife-tests` | optimized | llvm | - | 32 MiB |
| `hashlife-acorn` | build | llvm | - | 60 MiB |
| `hashlife-acorn` | build | cranelift | - | 60 MiB |
| `hashlife-acorn` | optimized | llvm | - | 59 MiB |
| `jai-crypto-run` | build | llvm | - | 22 MiB |
| `jai-crypto-run` | build | cranelift | - | 22 MiB |
| `jai-crypto-run` | optimized | llvm | - | 21 MiB |
| `jai-xml-run` | build | llvm | - | 208 MiB |
| `jai-xml-run` | build | cranelift | - | 208 MiB |
| `jai-xml-run` | optimized | llvm | - | 207 MiB |
| `jaison-run` | build | llvm | - | 956 MiB |
| `jaison-run` | build | cranelift | - | 956 MiB |
| `jaison-run` | optimized | llvm | - | 955 MiB |
| `gen-10k` | build | none | 2.3 MiB | - |
| `gen-10k` | optimized | none | 1.5 MiB | - |

### Executable size

| Program | Mode | Backend | linux-x64 | windows-x64 |
|---|---|---|---:|---:|
| `ray-tracer` | build | llvm | - | 242 KiB |
| `ray-tracer` | build | cranelift | - | 354 KiB |
| `ray-tracer` | optimized | llvm | - | 114 KiB |
| `hashlife-tests` | build | llvm | - | 420 KiB |
| `hashlife-tests` | build | cranelift | - | 612 KiB |
| `hashlife-tests` | optimized | llvm | - | 184 KiB |
| `hashlife-acorn` | build | llvm | - | 358 KiB |
| `hashlife-acorn` | build | cranelift | - | 519 KiB |
| `hashlife-acorn` | optimized | llvm | - | 140 KiB |
| `jai-crypto-run` | build | llvm | - | 257 KiB |
| `jai-crypto-run` | build | cranelift | - | 372 KiB |
| `jai-crypto-run` | optimized | llvm | - | 118 KiB |
| `jai-xml-run` | build | llvm | - | 331 KiB |
| `jai-xml-run` | build | cranelift | - | 496 KiB |
| `jai-xml-run` | optimized | llvm | - | 139 KiB |
| `jaison-run` | build | llvm | - | 440 KiB |
| `jaison-run` | build | cranelift | - | 644 KiB |
| `jaison-run` | optimized | llvm | - | 214 KiB |
| `gen-10k` | build | none | 1.6 MiB | - |
| `gen-10k` | optimized | none | 641 KiB | - |

## Not recorded

- windows-x64, `focus/build/llvm`: failed, exit 1: <path>\bench-compile-m53qius8\sources\focus-editor--focus\first.jai:389:13: error[metaprogram-report]: Error: Link s | compiler_report(tprint("Error: Link step failed! (Exit code: %)", result.exit_code));
- windows-x64, `focus/build/cranelift`: failed, exit 1: <path>\bench-compile-m53qius8\sources\focus-editor--focus\first.jai:389:13: error[metaprogram-report]: Error: Link s | compiler_report(tprint("Error: Link step failed! (Exit code: %)", result.exit_code));
- windows-x64, `focus/optimized/llvm`: failed, exit 1: <path>\bench-compile-oo4fbvwo\sources\focus-editor--focus\first.jai:389:13: error[metaprogram-report]: Error: Link s | compiler_report(tprint("Error: Link step failed! (Exit code: %)", result.exit_code));
- windows-x64, `forbear/check`: skipped, setup needs ar, clang, sh, which are not installed
- windows-x64, `forbear/build/llvm`: skipped, setup needs ar, clang, sh, which are not installed
- windows-x64, `forbear/build/cranelift`: skipped, setup needs ar, clang, sh, which are not installed
- windows-x64, `jails/build/cranelift`: written by llvm, not by the code generator asked for
