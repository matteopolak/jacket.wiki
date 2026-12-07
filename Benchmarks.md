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

|  | linux-x64 |
|---|---:|
| System | Ubuntu 22.04 |
| Architecture | x64 |
| CPU | Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz |
| Cores / threads | 4 / 8 |
| Memory | 31.3 GiB |
| Disk | - |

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

| Workload | Mode | linux-x64 wall | linux-x64 memory |
|---|---|---:|---:|
| `hello` | check | 62.0 ms | 231 MiB |
| `hello` | build | 113 ms | 300 MiB |
| `gen-2k` | check | 77.2 ms | 242 MiB |
| `gen-2k` | build | 139 ms | 314 MiB |
| `gen-10k` | check | 92.5 ms | 250 MiB |
| `gen-10k` | build | 185 ms | 352 MiB |
| `gen-10k` | optimized | 862 ms | 336 MiB |
| `gen-60k` | check | 240 ms | 330 MiB |
| `gen-60k` | build | 500 ms | 557 MiB |
| `run-loops` | check | 1.49 s | 232 MiB |
| `run-loops` | build | 1.54 s | 286 MiB |
| `insert-meta` | check | 72.2 ms | 240 MiB |
| `insert-meta` | build | 128 ms | 308 MiB |
| `polymorph-explosion` | check | 82.3 ms | 246 MiB |
| `polymorph-explosion` | build | 149 ms | 326 MiB |
| `constant-tables` | check | 77.2 ms | 237 MiB |
| `constant-tables` | build | 128 ms | 299 MiB |
| `stdlib-imports` | check | 72.0 ms | 252 MiB |
| `stdlib-imports` | build | 128 ms | 321 MiB |
| `gen-10k` | run-build | 5.6 ms | 210 MiB |
| `gen-10k` | run-optimized | 5.6 ms | 210 MiB |

## linux-x64

Run on 2026-12-07 with release v0.45.0, 5 timed runs per row after 1 warm-up.

### Time and memory

| Workload | Mode | Wall | Range | CPU | Peak memory | Executable |
|---|---|---:|---:|---:|---:|---:|
| `hello` | check | 62.0 ms | 61.8-62.1 ms | 181 ms | 231 MiB | - |
| `hello` | build | 113 ms | 109-114 ms | 338 ms | 300 MiB | 538 KiB |
| `gen-2k` | check | 77.2 ms | 77.0-82.0 ms | 208 ms | 242 MiB | - |
| `gen-2k` | build | 139 ms | 139-149 ms | 407 ms | 314 MiB | 875 KiB |
| `gen-10k` | check | 92.5 ms | 92.3-97.7 ms | 220 ms | 250 MiB | - |
| `gen-10k` | build | 185 ms | 184-190 ms | 541 ms | 352 MiB | 1.6 MiB |
| `gen-10k` | optimized | 862 ms | 847-884 ms | 2.29 s | 336 MiB | 641 KiB |
| `gen-60k` | check | 240 ms | 230-246 ms | 443 ms | 330 MiB | - |
| `gen-60k` | build | 500 ms | 496-511 ms | 1.45 s | 557 MiB | 6.7 MiB |
| `run-loops` | check | 1.49 s | 1.48-1.59 s | 1.60 s | 232 MiB | - |
| `run-loops` | build | 1.54 s | 1.53-1.57 s | 1.78 s | 286 MiB | 543 KiB |
| `insert-meta` | check | 72.2 ms | 72.1-82.6 ms | 189 ms | 240 MiB | - |
| `insert-meta` | build | 128 ms | 124-128 ms | 356 ms | 308 MiB | 631 KiB |
| `polymorph-explosion` | check | 82.3 ms | 82.2-87.3 ms | 200 ms | 246 MiB | - |
| `polymorph-explosion` | build | 149 ms | 149-155 ms | 440 ms | 326 MiB | 1.0 MiB |
| `constant-tables` | check | 77.2 ms | 77.0-77.2 ms | 197 ms | 237 MiB | - |
| `constant-tables` | build | 128 ms | 123-130 ms | 358 ms | 299 MiB | 1.2 MiB |
| `stdlib-imports` | check | 72.0 ms | 71.9-77.2 ms | 203 ms | 252 MiB | - |
| `stdlib-imports` | build | 128 ms | 126-129 ms | 376 ms | 321 MiB | 682 KiB |
| `gen-10k` | run-build | 5.6 ms | 5.5-5.7 ms | 1.4 ms | 210 MiB | 1.6 MiB |
| `gen-10k` | run-optimized | 5.6 ms | 5.4-5.7 ms | 753 us | 210 MiB | 641 KiB |

### Compile stages

Median seconds per stage of `jaic -timings`. Compile-time execution can overlap code generation of programs that build other programs, so stages may add up to more than the wall time.

| Workload | Mode | Front end | Compile-time execution | Codegen | Link | Other |
|---|---|---:|---:|---:|---:|---:|
| `hello` | check | 54.5 ms | 320 us | 0 us | 0 us | 7.1 ms |
| `hello` | build | 54.8 ms | 335 us | 25.5 ms | 22.4 ms | 7.9 ms |
| `gen-2k` | check | 68.4 ms | 2.6 ms | 0 us | 0 us | 6.8 ms |
| `gen-2k` | build | 68.8 ms | 2.6 ms | 35.5 ms | 25.5 ms | 8.2 ms |
| `gen-10k` | check | 85.2 ms | 2.6 ms | 0 us | 0 us | 6.0 ms |
| `gen-10k` | build | 86.0 ms | 2.7 ms | 55.5 ms | 32.9 ms | 9.1 ms |
| `gen-10k` | optimized | 86.6 ms | 2.6 ms | 736 ms | 23.4 ms | 14.7 ms |
| `gen-60k` | check | 228 ms | 3.4 ms | 0 us | 0 us | 8.1 ms |
| `gen-60k` | build | 220 ms | 3.0 ms | 175 ms | 86.1 ms | 18.6 ms |
| `run-loops` | check | 1.14 s | 342 ms | 0 us | 0 us | 6.9 ms |
| `run-loops` | build | 1.14 s | 342 ms | 27.6 ms | 22.1 ms | 10.4 ms |
| `insert-meta` | check | 65.1 ms | 436 us | 0 us | 0 us | 8.1 ms |
| `insert-meta` | build | 66.0 ms | 437 us | 27.1 ms | 23.2 ms | 9.9 ms |
| `polymorph-explosion` | check | 73.0 ms | 1.8 ms | 0 us | 0 us | 7.8 ms |
| `polymorph-explosion` | build | 73.6 ms | 1.7 ms | 40.6 ms | 25.8 ms | 9.8 ms |
| `constant-tables` | check | 58.8 ms | 10.6 ms | 0 us | 0 us | 7.7 ms |
| `constant-tables` | build | 57.7 ms | 10.5 ms | 26.8 ms | 23.4 ms | 9.4 ms |
| `stdlib-imports` | check | 64.5 ms | 2.5 ms | 0 us | 0 us | 5.2 ms |
| `stdlib-imports` | build | 64.6 ms | 2.5 ms | 29.5 ms | 23.4 ms | 7.8 ms |
| `gen-10k` | run-build | - | - | - | - | - |
| `gen-10k` | run-optimized | - | - | - | - | - |

### Throughput

Source lines per second through each stage and through the whole compile, and the IR instructions handed to code generation.

| Workload | Mode | Front end lines/s | Codegen lines/s | Overall lines/s | IR instructions |
|---|---|---:|---:|---:|---:|
| `hello` | check | 73 | - | 65 | - |
| `hello` | build | 73 | 157 | 35 | 28.4k |
| `gen-2k` | check | 27.6k | - | 24.5k | - |
| `gen-2k` | build | 27.5k | 53.2k | 13.6k | 52.0k |
| `gen-10k` | check | 112k | - | 103k | - |
| `gen-10k` | build | 111k | 171k | 51.4k | 116k |
| `gen-10k` | optimized | 110k | 12.9k | 11.0k | 95.2k |
| `gen-60k` | check | 250k | - | 237k | - |
| `gen-60k` | build | 259k | 326k | 114k | 521k |
| `run-loops` | check | 26 | - | 20 | - |
| `run-loops` | build | 26 | 1.1k | 19 | 28.6k |
| `insert-meta` | check | 307 | - | 277 | - |
| `insert-meta` | build | 303 | 737 | 156 | 32.9k |
| `polymorph-explosion` | check | 424 | - | 377 | - |
| `polymorph-explosion` | build | 421 | 763 | 208 | 54.3k |
| `constant-tables` | check | 510 | - | 389 | - |
| `constant-tables` | build | 520 | 1.1k | 234 | 28.6k |
| `stdlib-imports` | check | 403 | - | 361 | - |
| `stdlib-imports` | build | 402 | 882 | 202 | 36.1k |
| `gen-10k` | run-build | - | - | 1.7M | - |
| `gen-10k` | run-optimized | - | - | 1.7M | - |
