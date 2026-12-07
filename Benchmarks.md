# Benchmarks

How fast `jaic` compiles, measured on the machines of the people who build it. Each platform has its own
result file in `benchmarks/`; this page is generated from them and is not edited by hand.

Each row compiles one program with `jaic`, `check` (parse, type check, run compile-time code, write nothing),
`build` (an unoptimized executable) or `optimized` (`-o`). The numbers are medians over several timed runs
after a warm-up run, taken from a release build, with the compiler's own `-timings` report split into stages.
Wall time is the whole process, CPU time is user plus system time of the compiler and what it started,
and peak memory is the largest resident size. Lines per second counts the program's own non-blank, non-comment
source lines. Numbers from different machines are not comparable beyond their order of magnitude.

To add or refresh a platform, run `python3 tools/bench/wiki.py record` on it and publish the file with
`wiki.py publish` (see `docs/tools/wiki-benchmarks.md` in the repository).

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
| `hello` | check | 61.9 ms | 226 MiB | 203 ms | 113 MiB |
| `hello` | build | 113 ms | 296 MiB | 498 ms | 129 MiB |
| `gen-2k` | check | 77.2 ms | 248 MiB | 219 ms | 118 MiB |
| `gen-2k` | build | 139 ms | 313 MiB | 509 ms | 141 MiB |
| `gen-10k` | check | 97.7 ms | 256 MiB | 234 ms | 131 MiB |
| `gen-10k` | build | 189 ms | 351 MiB | 547 ms | 165 MiB |
| `gen-10k` | optimized | 852 ms | 340 MiB | 959 ms | 258 MiB |
| `gen-60k` | check | 225 ms | 330 MiB | 378 ms | 203 MiB |
| `gen-60k` | build | 500 ms | 555 MiB | 805 ms | 287 MiB |
| `run-loops` | check | 1.48 s | 236 MiB | 1.36 s | 112 MiB |
| `run-loops` | build | 1.54 s | 291 MiB | 1.67 s | 126 MiB |
| `insert-meta` | check | 72.2 ms | 236 MiB | 231 ms | 113 MiB |
| `insert-meta` | build | 123 ms | 300 MiB | 534 ms | 132 MiB |
| `polymorph-explosion` | check | 82.3 ms | 246 MiB | 243 ms | 120 MiB |
| `polymorph-explosion` | build | 154 ms | 330 MiB | 578 ms | 145 MiB |
| `constant-tables` | check | 77.0 ms | 235 MiB | 240 ms | 116 MiB |
| `constant-tables` | build | 128 ms | 301 MiB | 529 ms | 134 MiB |
| `stdlib-imports` | check | 72.1 ms | 250 MiB | 222 ms | 121 MiB |
| `stdlib-imports` | build | 129 ms | 325 MiB | 520 ms | 137 MiB |
| `gen-10k` | run-build | 5.7 ms | 210 MiB | 305 ms | 6.9 MiB |
| `gen-10k` | run-optimized | 5.7 ms | 210 MiB | 155 ms | 6.4 MiB |

## linux-x64

Run on 2026-12-07 with release v0.45.0, 5 timed runs per row after 1 warm-up.

### Time and memory

| Workload | Mode | Wall | Range | CPU | Peak memory | Executable |
|---|---|---:|---:|---:|---:|---:|
| `hello` | check | 61.9 ms | 56.7-62.0 ms | 178 ms | 226 MiB | - |
| `hello` | build | 113 ms | 108-118 ms | 348 ms | 296 MiB | 538 KiB |
| `gen-2k` | check | 77.2 ms | 77.2-82.5 ms | 206 ms | 248 MiB | - |
| `gen-2k` | build | 139 ms | 138-144 ms | 406 ms | 313 MiB | 875 KiB |
| `gen-10k` | check | 97.7 ms | 92.5-97.9 ms | 224 ms | 256 MiB | - |
| `gen-10k` | build | 189 ms | 185-195 ms | 538 ms | 351 MiB | 1.6 MiB |
| `gen-10k` | optimized | 852 ms | 842-852 ms | 2.26 s | 340 MiB | 641 KiB |
| `gen-60k` | check | 225 ms | 220-225 ms | 417 ms | 330 MiB | - |
| `gen-60k` | build | 500 ms | 498-501 ms | 1.44 s | 555 MiB | 6.7 MiB |
| `run-loops` | check | 1.48 s | 1.48-1.49 s | 1.60 s | 236 MiB | - |
| `run-loops` | build | 1.54 s | 1.53-1.54 s | 1.76 s | 291 MiB | 543 KiB |
| `insert-meta` | check | 72.2 ms | 72.0-77.3 ms | 192 ms | 236 MiB | - |
| `insert-meta` | build | 123 ms | 118-129 ms | 343 ms | 300 MiB | 631 KiB |
| `polymorph-explosion` | check | 82.3 ms | 82.2-82.4 ms | 204 ms | 246 MiB | - |
| `polymorph-explosion` | build | 154 ms | 149-154 ms | 439 ms | 330 MiB | 1.0 MiB |
| `constant-tables` | check | 77.0 ms | 71.9-77.3 ms | 192 ms | 235 MiB | - |
| `constant-tables` | build | 128 ms | 123-128 ms | 361 ms | 301 MiB | 1.2 MiB |
| `stdlib-imports` | check | 72.1 ms | 72.0-77.2 ms | 205 ms | 250 MiB | - |
| `stdlib-imports` | build | 129 ms | 128-134 ms | 383 ms | 325 MiB | 682 KiB |
| `gen-10k` | run-build | 5.7 ms | 5.6-5.7 ms | 1.4 ms | 210 MiB | 1.6 MiB |
| `gen-10k` | run-optimized | 5.7 ms | 5.5-5.8 ms | 730 us | 210 MiB | 641 KiB |

### Compile stages

Median seconds per stage of `jaic -timings`. Compile-time execution can overlap code generation of programs that build other programs, so stages may add up to more than the wall time.

| Workload | Mode | Front end | Compile-time execution | Codegen | Link | Other |
|---|---|---:|---:|---:|---:|---:|
| `hello` | check | 52.9 ms | 317 us | 0 us | 0 us | 8.5 ms |
| `hello` | build | 55.6 ms | 318 us | 25.8 ms | 22.2 ms | 9.3 ms |
| `gen-2k` | check | 68.1 ms | 2.7 ms | 0 us | 0 us | 7.1 ms |
| `gen-2k` | build | 67.7 ms | 2.6 ms | 34.5 ms | 25.5 ms | 7.7 ms |
| `gen-10k` | check | 85.7 ms | 2.6 ms | 0 us | 0 us | 7.3 ms |
| `gen-10k` | build | 85.6 ms | 2.6 ms | 55.3 ms | 32.9 ms | 12.3 ms |
| `gen-10k` | optimized | 88.1 ms | 2.7 ms | 724 ms | 23.7 ms | 12.4 ms |
| `gen-60k` | check | 214 ms | 3.0 ms | 0 us | 0 us | 6.5 ms |
| `gen-60k` | build | 218 ms | 3.1 ms | 174 ms | 86.5 ms | 17.5 ms |
| `run-loops` | check | 1.13 s | 341 ms | 0 us | 0 us | 6.9 ms |
| `run-loops` | build | 1.14 s | 342 ms | 25.1 ms | 22.1 ms | 9.2 ms |
| `insert-meta` | check | 64.5 ms | 436 us | 0 us | 0 us | 8.1 ms |
| `insert-meta` | build | 65.3 ms | 425 us | 25.6 ms | 23.3 ms | 6.3 ms |
| `polymorph-explosion` | check | 72.8 ms | 1.8 ms | 0 us | 0 us | 7.7 ms |
| `polymorph-explosion` | build | 75.0 ms | 1.6 ms | 39.6 ms | 25.8 ms | 10.3 ms |
| `constant-tables` | check | 57.9 ms | 10.6 ms | 0 us | 0 us | 7.3 ms |
| `constant-tables` | build | 58.9 ms | 10.5 ms | 26.8 ms | 23.4 ms | 7.8 ms |
| `stdlib-imports` | check | 65.1 ms | 2.5 ms | 0 us | 0 us | 4.9 ms |
| `stdlib-imports` | build | 65.4 ms | 2.5 ms | 30.9 ms | 23.5 ms | 10.1 ms |
| `gen-10k` | run-build | - | - | - | - | - |
| `gen-10k` | run-optimized | - | - | - | - | - |

### Throughput

Source lines per second through each stage and through the whole compile, and the IR instructions handed to code generation.

| Workload | Mode | Front end lines/s | Codegen lines/s | Overall lines/s | IR instructions |
|---|---|---:|---:|---:|---:|
| `hello` | check | 76 | - | 65 | - |
| `hello` | build | 72 | 155 | 35 | 28.4k |
| `gen-2k` | check | 27.7k | - | 24.5k | - |
| `gen-2k` | build | 27.9k | 54.7k | 13.6k | 52.0k |
| `gen-10k` | check | 111k | - | 97.3k | - |
| `gen-10k` | build | 111k | 172k | 50.2k | 116k |
| `gen-10k` | optimized | 108k | 13.1k | 11.2k | 95.2k |
| `gen-60k` | check | 266k | - | 254k | - |
| `gen-60k` | build | 261k | 327k | 114k | 521k |
| `run-loops` | check | 26 | - | 20 | - |
| `run-loops` | build | 26 | 1.2k | 19 | 28.6k |
| `insert-meta` | check | 310 | - | 277 | - |
| `insert-meta` | build | 306 | 783 | 163 | 32.9k |
| `polymorph-explosion` | check | 426 | - | 377 | - |
| `polymorph-explosion` | build | 413 | 783 | 201 | 54.3k |
| `constant-tables` | check | 518 | - | 390 | - |
| `constant-tables` | build | 510 | 1.1k | 234 | 28.6k |
| `stdlib-imports` | check | 399 | - | 360 | - |
| `stdlib-imports` | build | 398 | 842 | 202 | 36.1k |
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
