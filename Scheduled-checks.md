# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-16 04:29 UTC (commit `1b9bed306`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-16](https://github.com/matteopolak/jacket/actions/runs/49703674285) | VS Code extension, scripting interpreter (LLVM-free WebAssembly), cross-build x64 2/3 (Linux, MinGW-w64), third-party projects (linux-x64), cross-build x64 1/3 (Linux, MinGW-w64) and 63 more |
| differential | failed | [2026-12-16](https://github.com/matteopolak/jacket/actions/runs/49686656272) | metamorphic (2/4), metamorphic (4/4), metamorphic (3/4), metamorphic (1/4) |
| fuzzing | failed | [2026-12-15](https://github.com/matteopolak/jacket/actions/runs/49672672895) | fuzz lsp_typing, fuzz jailint_fix, fuzz stdlib group 4, fuzz stdlib group 7, fuzz stdlib group 3 and 5 more |
| fuzzing (weekly) | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49024464181) | fuzz interp (AddressSanitizer), corpus coverage of lsp_workspace, corpus coverage of generated, corpus coverage of metaprogram, corpus coverage of lsp_typing |
| sanitizers | failed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49153607131) | address (ubuntu-24.04), miri |
| upstream corpus | failed | [2026-12-15](https://github.com/matteopolak/jacket/actions/runs/49672095711) | corpus (macos-15, shard 3/4), corpus (macos-15, shard 1/4), corpus (macos-15, shard 4/4), corpus (ubuntu-24.04, shard 1/4), corpus (ubuntu-24.04, shard 2/4) and 3 more |
| determinism | passed | [2026-12-16](https://github.com/matteopolak/jacket/actions/runs/49706395845) |  |
| discover upstreams | passed | [2026-12-16](https://github.com/matteopolak/jacket/actions/runs/49701513465) |  |
| lsp-compare | passed | [2026-12-16](https://github.com/matteopolak/jacket/actions/runs/49686522767) |  |
| mutants | passed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49009935382) |  |
| rust coverage | passed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49154663070) |  |
| websocket interop | passed | [2026-12-15](https://github.com/matteopolak/jacket/actions/runs/49677035145) |  |

## Tool pins

These pins are behind the latest stable upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/tools/pin-updates.md)):

| Pin | Pinned | Latest | File |
| --- | --- | --- | --- |
| rust | `nightly-2026-11-13` | stable 1.100.1 (2026-11-27) | `rust-toolchain.toml` |

## Header sources

These sources of the generated bindings have a newer upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/tools/native-bindings.md#header-sources)):

| Source | Pinned | Latest |
| --- | --- | --- |
| sdl3 | `release-3.4.18` | `release-3.4.22` |
| sdl2-runtime-headers | `release-2.32.70` | `release-2.32.76` |
| lz4 | `v1.10.0` | `v1.11.1` |
| stb | `2c980bb59` | `21866938d` |
| meshoptimizer | `9e1f07b15` | `67a14bf48` |
| mojoshader | `cf2661bcb` | `d4b40d877` |
| freetype | `0a0221a13` | `d9f34d598` |
| imgui | `5319d1cff` | `23d6ea121` |
| rpmalloc | `e4393ff85` | `135082e56` |
| curl | `curl-8_23_0` | `curl-8_24_0` |
| vulkan_headers | `v1.4.363` | `v1.4.371` |
| x11 | `libX11-1.8.12` | `libX11-1.8.14` |
| xorgproto | `xorgproto-2024.1` | `xorgproto-2026.1` |
| libevdev | `libevdev-1.13.4` | `libevdev-1.14.0` |
| dxc-sdk | `v1.8.2505` | `v1.10.2611` |

## Corpus updates

672 followed repositories (49 more held at a consumer's submodule commit): 5 moved, 5 with changed pinned files, 0 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [Stuart-Mouse/jai-utils](https://github.com/Stuart-Mouse/jai-utils) | 1 | 1 | 2026-12-16 | [compare](https://github.com/Stuart-Mouse/jai-utils/compare/db30bd1bf1b5...589d4f39898e) |
| [TraceMyers/Ack](https://github.com/TraceMyers/Ack) | 2 | 19 | 2026-12-16 | [compare](https://github.com/TraceMyers/Ack/compare/d3397b8902c1...8fad92f9e914) |
| [creikey/fastcord](https://github.com/creikey/fastcord) | 56 | 148 | 2026-12-16 | [compare](https://github.com/creikey/fastcord/compare/e8dc321c0c0d...34c4a6b33572) |
| [4iwen/raytracing](https://github.com/4iwen/raytracing) | 3 | 9 | 2026-12-15 | [compare](https://github.com/4iwen/raytracing/compare/508424909679...3ec4366cab89) |
| [Stuart-Mouse/jai-code-format](https://github.com/Stuart-Mouse/jai-code-format) | 2 | 3 | 2026-12-15 | [compare](https://github.com/Stuart-Mouse/jai-code-format/compare/3c4f05b6a77d...a88408dfdd09) |

## New repositories

Found by the `discover upstreams` run of 2026-12-16 (partial: GitHub's rate limit ended the code search early): 4 public Jai repositories the corpus does not pin ([how to add them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#adding-projects)).

| Repository | Stars | Last push | .jai files |
| --- | --- | --- | --- |
| [qiekn/advent-of-code](https://github.com/qiekn/advent-of-code) | 0 | 2026-12-15 | 2 |
| [aceinetx/dinojair](https://github.com/aceinetx/dinojair) | 0 | 2026-12-15 | 1 |
| [DemonKingSwarn/smoothlife](https://github.com/DemonKingSwarn/smoothlife) | 0 | 2026-12-15 | 1 |
| [MarkRebane/learn-jai-docs](https://github.com/MarkRebane/learn-jai-docs) | 0 | 2026-12-14 | 8 |
