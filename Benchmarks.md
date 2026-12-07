# Benchmarks

How fast `jaic` compiles on each platform, measured with the published release named in each section.

Each row compiles one program with `jaic`, `check` (parse, type check, run compile-time code, write nothing),
`build` (an unoptimized executable) or `optimized` (`-o`). The numbers are medians over several timed runs
after a warm-up run, with the compiler's own `-timings` report split into stages.
Wall time is the whole process, CPU time is user plus system time of the compiler and what it started,
and peak memory is the largest resident size. Lines per second counts the program's own non-blank, non-comment
source lines. Numbers from different machines are not comparable beyond their order of magnitude.

## Hardware

|  | linux-x64 | windows-x64 |
|---|---:|---:|
| System | Ubuntu 22.04 | Windows 11 Pro 10.0.26300 |
| Architecture | x64 | x64 |
| CPU | Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz | AMD Ryzen 9 6900HS with Radeon Graphics |
| Cores / threads | 4 / 8 | 8 / 16 |
| Memory | 31.3 GiB | 32 GiB |
| Disk | NVMe | NVMe |

## Workloads

| Workload | What it is | Lines | Procedures | Types |
|---|---|---:|---:|---:|
| `hello` | one print statement: process start-up and the fixed cost of a build | 4 | 1 | 0 |
| `gen-2k` | generated program, about 2 thousand lines | 1.9k | 85 | 27 |
| `gen-10k` | generated program, about 10 thousand lines | 9.5k | 476 | 205 |
| `gen-60k` | generated program, about 60 thousand lines | 57.0k | 2.8k | 1.1k |
| `run-loops` | compile-time code that runs long loops | 29 | 4 | 0 |
| `insert-meta` | compile-time code that inserts generated code | 20 | 2 | 0 |
| `polymorph-explosion` | one polymorphic procedure instantiated many times | 31 | 6 | 1 |
| `constant-tables` | large constant tables built at compile time | 30 | 1 | 0 |
| `stdlib-imports` | imports of most of the standard library | 26 | 1 | 0 |

## Overview

Median wall time and peak memory of one compile.

| Workload | Mode | linux-x64 wall | linux-x64 memory | windows-x64 wall | windows-x64 memory |
|---|---|---:|---:|---:|---:|
| `hello` | check | 62.1 ms | 232 MiB | 203 ms | 113 MiB |
| `hello` | build | 118 ms | 296 MiB | 498 ms | 129 MiB |
| `gen-2k` | check | 77.2 ms | 250 MiB | 219 ms | 118 MiB |
| `gen-2k` | build | 139 ms | 310 MiB | 509 ms | 141 MiB |
| `gen-10k` | check | 97.5 ms | 252 MiB | 234 ms | 131 MiB |
| `gen-10k` | build | 185 ms | 350 MiB | 547 ms | 165 MiB |
| `gen-10k` | optimized | 867 ms | 344 MiB | 959 ms | 258 MiB |
| `gen-60k` | check | 225 ms | 335 MiB | 378 ms | 203 MiB |
| `gen-60k` | build | 501 ms | 559 MiB | 805 ms | 287 MiB |
| `run-loops` | check | 1.49 s | 229 MiB | 1.36 s | 112 MiB |
| `run-loops` | build | 1.59 s | 290 MiB | 1.67 s | 126 MiB |
| `insert-meta` | check | 72.3 ms | 236 MiB | 231 ms | 113 MiB |
| `insert-meta` | build | 123 ms | 302 MiB | 534 ms | 132 MiB |
| `polymorph-explosion` | check | 82.4 ms | 250 MiB | 243 ms | 120 MiB |
| `polymorph-explosion` | build | 154 ms | 326 MiB | 578 ms | 145 MiB |
| `constant-tables` | check | 77.2 ms | 237 MiB | 240 ms | 116 MiB |
| `constant-tables` | build | 129 ms | 308 MiB | 529 ms | 134 MiB |
| `stdlib-imports` | check | 72.2 ms | 248 MiB | 222 ms | 121 MiB |
| `stdlib-imports` | build | 129 ms | 329 MiB | 520 ms | 137 MiB |
| `gen-10k` | run-build | 5.6 ms | 2.3 MiB | 305 ms | 6.9 MiB |
| `gen-10k` | run-optimized | 5.6 ms | 1.5 MiB | 155 ms | 6.4 MiB |

## linux-x64

Run on 2026-12-07 with release v0.45.0, 5 timed runs per row after 1 warm-up.

### Time and memory

| Workload | Mode | Wall | Range | CPU | Peak memory | Executable |
|---|---|---:|---:|---:|---:|---:|
| `hello` | check | 62.1 ms | 61.9-67.2 ms | 184 ms | 232 MiB | - |
| `hello` | build | 118 ms | 108-221 ms | 350 ms | 296 MiB | 538 KiB |
| `gen-2k` | check | 77.2 ms | 77.1-87.6 ms | 206 ms | 250 MiB | - |
| `gen-2k` | build | 139 ms | 138-196 ms | 399 ms | 310 MiB | 875 KiB |
| `gen-10k` | check | 97.5 ms | 92.3-97.6 ms | 218 ms | 252 MiB | - |
| `gen-10k` | build | 185 ms | 184-189 ms | 528 ms | 350 MiB | 1.6 MiB |
| `gen-10k` | optimized | 867 ms | 861-867 ms | 2.30 s | 344 MiB | 641 KiB |
| `gen-60k` | check | 225 ms | 219-230 ms | 414 ms | 335 MiB | - |
| `gen-60k` | build | 501 ms | 495-508 ms | 1.45 s | 559 MiB | 6.7 MiB |
| `run-loops` | check | 1.49 s | 1.48-1.49 s | 1.60 s | 229 MiB | - |
| `run-loops` | build | 1.59 s | 1.53-1.66 s | 1.81 s | 290 MiB | 543 KiB |
| `insert-meta` | check | 72.3 ms | 72.1-77.2 ms | 189 ms | 236 MiB | - |
| `insert-meta` | build | 123 ms | 119-134 ms | 352 ms | 302 MiB | 631 KiB |
| `polymorph-explosion` | check | 82.4 ms | 82.3-82.6 ms | 201 ms | 250 MiB | - |
| `polymorph-explosion` | build | 154 ms | 149-155 ms | 430 ms | 326 MiB | 1.0 MiB |
| `constant-tables` | check | 77.2 ms | 77.0-77.3 ms | 197 ms | 237 MiB | - |
| `constant-tables` | build | 129 ms | 127-129 ms | 367 ms | 308 MiB | 1.2 MiB |
| `stdlib-imports` | check | 72.2 ms | 72.1-77.3 ms | 201 ms | 248 MiB | - |
| `stdlib-imports` | build | 129 ms | 128-134 ms | 380 ms | 329 MiB | 682 KiB |
| `gen-10k` | run-build | 5.6 ms | 5.6-5.7 ms | 1.2 ms | 2.3 MiB | 1.6 MiB |
| `gen-10k` | run-optimized | 5.6 ms | 5.5-5.7 ms | 584 us | 1.5 MiB | 641 KiB |

### Compile stages

Median seconds per stage of `jaic -timings`. Compile-time execution can overlap code generation of programs that build other programs, so stages may add up to more than the wall time.

| Workload | Mode | Front end | Compile-time execution | Codegen | Link | Other |
|---|---|---:|---:|---:|---:|---:|
| `hello` | check | 54.5 ms | 336 us | 0 us | 0 us | 7.2 ms |
| `hello` | build | 62.7 ms | 390 us | 24.7 ms | 22.4 ms | 8.0 ms |
| `gen-2k` | check | 68.6 ms | 2.6 ms | 0 us | 0 us | 6.3 ms |
| `gen-2k` | build | 67.6 ms | 2.7 ms | 35.2 ms | 25.5 ms | 11.1 ms |
| `gen-10k` | check | 85.0 ms | 2.6 ms | 0 us | 0 us | 7.5 ms |
| `gen-10k` | build | 85.0 ms | 2.6 ms | 54.5 ms | 32.9 ms | 11.2 ms |
| `gen-10k` | optimized | 88.4 ms | 2.6 ms | 736 ms | 23.8 ms | 11.8 ms |
| `gen-60k` | check | 215 ms | 3.0 ms | 0 us | 0 us | 5.5 ms |
| `gen-60k` | build | 217 ms | 3.4 ms | 176 ms | 87.0 ms | 16.8 ms |
| `run-loops` | check | 1.14 s | 342 ms | 0 us | 0 us | 8.6 ms |
| `run-loops` | build | 1.19 s | 343 ms | 25.4 ms | 22.3 ms | 9.9 ms |
| `insert-meta` | check | 64.0 ms | 442 us | 0 us | 0 us | 7.8 ms |
| `insert-meta` | build | 64.6 ms | 412 us | 27.2 ms | 23.5 ms | 10.8 ms |
| `polymorph-explosion` | check | 72.8 ms | 1.9 ms | 0 us | 0 us | 7.7 ms |
| `polymorph-explosion` | build | 74.1 ms | 1.8 ms | 39.8 ms | 26.1 ms | 10.5 ms |
| `constant-tables` | check | 58.7 ms | 10.8 ms | 0 us | 0 us | 7.7 ms |
| `constant-tables` | build | 57.6 ms | 10.5 ms | 27.2 ms | 23.5 ms | 8.4 ms |
| `stdlib-imports` | check | 64.3 ms | 2.5 ms | 0 us | 0 us | 5.7 ms |
| `stdlib-imports` | build | 65.3 ms | 2.5 ms | 29.6 ms | 23.4 ms | 8.2 ms |
| `gen-10k` | run-build | - | - | - | - | - |
| `gen-10k` | run-optimized | - | - | - | - | - |

### Throughput

Source lines per second through each stage and through the whole compile, and the IR instructions handed to code generation.

| Workload | Mode | Front end lines/s | Codegen lines/s | Overall lines/s | IR instructions |
|---|---|---:|---:|---:|---:|
| `hello` | check | 73 | - | 64 | - |
| `hello` | build | 64 | 162 | 34 | 28.4k |
| `gen-2k` | check | 27.5k | - | 24.5k | - |
| `gen-2k` | build | 27.9k | 53.7k | 13.6k | 52.0k |
| `gen-10k` | check | 112k | - | 97.5k | - |
| `gen-10k` | build | 112k | 174k | 51.4k | 116k |
| `gen-10k` | optimized | 107k | 12.9k | 11.0k | 95.2k |
| `gen-60k` | check | 265k | - | 254k | - |
| `gen-60k` | build | 263k | 323k | 114k | 521k |
| `run-loops` | check | 26 | - | 20 | - |
| `run-loops` | build | 24 | 1.1k | 18 | 28.6k |
| `insert-meta` | check | 312 | - | 276 | - |
| `insert-meta` | build | 310 | 735 | 162 | 32.9k |
| `polymorph-explosion` | check | 426 | - | 376 | - |
| `polymorph-explosion` | build | 418 | 778 | 202 | 54.3k |
| `constant-tables` | check | 511 | - | 388 | - |
| `constant-tables` | build | 521 | 1.1k | 233 | 28.6k |
| `stdlib-imports` | check | 405 | - | 360 | - |
| `stdlib-imports` | build | 398 | 877 | 202 | 36.1k |
| `gen-10k` | run-build | - | - | 1.7M | - |
| `gen-10k` | run-optimized | - | - | 1.7M | - |

## windows-x64

Run on 2026-12-07 with release v0.45.0, 5 timed runs per row after 1 warm-up.

### Time and memory

| Workload | Mode | Wall | Range | CPU | Peak memory | Executable |
|---|---|---:|---:|---:|---:|---:|
| `hello` | check | 203 ms | 200-207 ms | 203 ms | 113 MiB | - |
| `hello` | build | 498 ms | 495-508 ms | 625 ms | 129 MiB | 336 KiB |
| `gen-2k` | check | 219 ms | 212-229 ms | 234 ms | 118 MiB | - |
| `gen-2k` | build | 509 ms | 508-523 ms | 688 ms | 141 MiB | 550 KiB |
| `gen-10k` | check | 234 ms | 233-245 ms | 250 ms | 131 MiB | - |
| `gen-10k` | build | 547 ms | 541-552 ms | 828 ms | 165 MiB | 1.1 MiB |
| `gen-10k` | optimized | 959 ms | 955 ms-1.02 s | 2.41 s | 258 MiB | 180 KiB |
| `gen-60k` | check | 378 ms | 376-385 ms | 453 ms | 203 MiB | - |
| `gen-60k` | build | 805 ms | 800-818 ms | 1.56 s | 287 MiB | 4.5 MiB |
| `run-loops` | check | 1.36 s | 1.31-1.44 s | 1.36 s | 112 MiB | - |
| `run-loops` | build | 1.67 s | 1.65-1.90 s | 1.86 s | 126 MiB | 338 KiB |
| `insert-meta` | check | 231 ms | 223-236 ms | 266 ms | 113 MiB | - |
| `insert-meta` | build | 534 ms | 530-538 ms | 656 ms | 132 MiB | 398 KiB |
| `polymorph-explosion` | check | 243 ms | 234-246 ms | 266 ms | 120 MiB | - |
| `polymorph-explosion` | build | 578 ms | 567-582 ms | 844 ms | 145 MiB | 652 KiB |
| `constant-tables` | check | 240 ms | 230-243 ms | 250 ms | 116 MiB | - |
| `constant-tables` | build | 529 ms | 516 ms-1.46 s | 641 ms | 134 MiB | 1.0 MiB |
| `stdlib-imports` | check | 222 ms | 216-233 ms | 266 ms | 121 MiB | - |
| `stdlib-imports` | build | 520 ms | 505-536 ms | 688 ms | 137 MiB | 422 KiB |
| `gen-10k` | run-build | 305 ms | 301-321 ms | 15.6 ms | 6.9 MiB | 1.1 MiB |
| `gen-10k` | run-optimized | 155 ms | 148-157 ms | 15.6 ms | 6.4 MiB | 180 KiB |

### Compile stages

Median seconds per stage of `jaic -timings`. Compile-time execution can overlap code generation of programs that build other programs, so stages may add up to more than the wall time.

| Workload | Mode | Front end | Compile-time execution | Codegen | Link | Other |
|---|---|---:|---:|---:|---:|---:|
| `hello` | check | 113 ms | 324 us | 0 us | 0 us | 89.8 ms |
| `hello` | build | 114 ms | 315 us | 10.0 ms | 278 ms | 96.5 ms |
| `gen-2k` | check | 125 ms | 2.4 ms | 0 us | 0 us | 91.3 ms |
| `gen-2k` | build | 120 ms | 2.3 ms | 16.0 ms | 275 ms | 96.9 ms |
| `gen-10k` | check | 142 ms | 2.3 ms | 0 us | 0 us | 89.6 ms |
| `gen-10k` | build | 142 ms | 2.3 ms | 28.6 ms | 276 ms | 98.0 ms |
| `gen-10k` | optimized | 146 ms | 3.2 ms | 429 ms | 276 ms | 108 ms |
| `gen-60k` | check | 280 ms | 2.7 ms | 0 us | 0 us | 95.0 ms |
| `gen-60k` | build | 284 ms | 2.7 ms | 114 ms | 296 ms | 111 ms |
| `run-loops` | check | 1.02 s | 252 ms | 0 us | 0 us | 87.1 ms |
| `run-loops` | build | 1.04 s | 246 ms | 11.0 ms | 273 ms | 95.9 ms |
| `insert-meta` | check | 135 ms | 428 us | 0 us | 0 us | 95.5 ms |
| `insert-meta` | build | 132 ms | 428 us | 12.2 ms | 289 ms | 100 ms |
| `polymorph-explosion` | check | 145 ms | 1.7 ms | 0 us | 0 us | 95.4 ms |
| `polymorph-explosion` | build | 147 ms | 1.6 ms | 22.2 ms | 295 ms | 106 ms |
| `constant-tables` | check | 127 ms | 11.5 ms | 0 us | 0 us | 98.5 ms |
| `constant-tables` | build | 118 ms | 11.1 ms | 10.3 ms | 283 ms | 102 ms |
| `stdlib-imports` | check | 130 ms | 2.3 ms | 0 us | 0 us | 88.9 ms |
| `stdlib-imports` | build | 125 ms | 2.3 ms | 13.4 ms | 280 ms | 96.2 ms |
| `gen-10k` | run-build | - | - | - | - | - |
| `gen-10k` | run-optimized | - | - | - | - | - |

### Throughput

Source lines per second through each stage and through the whole compile, and the IR instructions handed to code generation.

| Workload | Mode | Front end lines/s | Codegen lines/s | Overall lines/s | IR instructions |
|---|---|---:|---:|---:|---:|
| `hello` | check | 35 | - | 20 | - |
| `hello` | build | 35 | 400 | 8 | 29.4k |
| `gen-2k` | check | 15.1k | - | 8.6k | - |
| `gen-2k` | build | 15.8k | 118k | 3.7k | 53.1k |
| `gen-10k` | check | 66.9k | - | 40.5k | - |
| `gen-10k` | build | 67.0k | 332k | 17.4k | 117k |
| `gen-10k` | optimized | 65.2k | 22.2k | 9.9k | 96.2k |
| `gen-60k` | check | 203k | - | 151k | - |
| `gen-60k` | build | 201k | 501k | 70.8k | 522k |
| `run-loops` | check | 28 | - | 21 | - |
| `run-loops` | build | 28 | 2.6k | 17 | 29.7k |
| `insert-meta` | check | 148 | - | 86 | - |
| `insert-meta` | build | 151 | 1.6k | 38 | 34.0k |
| `polymorph-explosion` | check | 214 | - | 128 | - |
| `polymorph-explosion` | build | 211 | 1.4k | 54 | 55.3k |
| `constant-tables` | check | 236 | - | 125 | - |
| `constant-tables` | build | 254 | 2.9k | 57 | 29.7k |
| `stdlib-imports` | check | 199 | - | 117 | - |
| `stdlib-imports` | build | 208 | 1.9k | 50 | 37.1k |
| `gen-10k` | run-build | - | - | 31.2k | - |
| `gen-10k` | run-optimized | - | - | 61.5k | - |
