# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-15 23:43 UTC (commit `42f090441`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-15](https://github.com/matteopolak/jacket/actions/runs/49450838501) | scripting interpreter (LLVM-free WebAssembly), replay fuzz regressions, jaic on Windows x64 (MSVC, graphics), jaic on Windows arm64 (MSVC, graphics), stdlib runtime tests (windows-arm64, 1/2) and 16 more |
| determinism | failed | [2026-12-15](https://github.com/matteopolak/jacket/actions/runs/49458573483) | determinism (ubuntu-24.04, 2/3), determinism (ubuntu-24.04, 1/3) |
| differential | failed | [2026-12-14](https://github.com/matteopolak/jacket/actions/runs/49400046706) | differential (ubuntu-24.04), metamorphic (1/4), metamorphic (3/4), metamorphic (4/4), metamorphic (2/4) |
| fuzzing | failed | [2026-12-15](https://github.com/matteopolak/jacket/actions/runs/49672672895) | fuzz lsp_typing, fuzz jailint_fix, fuzz stdlib group 4, fuzz stdlib group 7, fuzz stdlib group 3 and 5 more |
| fuzzing (weekly) | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49024464181) | fuzz interp (AddressSanitizer), corpus coverage of lsp_workspace, corpus coverage of generated, corpus coverage of metaprogram, corpus coverage of lsp_typing |
| sanitizers | failed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49153607131) | address (ubuntu-24.04), miri |
| upstream corpus | failed | [2026-12-15](https://github.com/matteopolak/jacket/actions/runs/49672095711) | corpus (macos-15, shard 3/4), corpus (macos-15, shard 1/4), corpus (macos-15, shard 4/4), corpus (ubuntu-24.04, shard 1/4), corpus (ubuntu-24.04, shard 2/4) and 3 more |
| discover upstreams | passed | [2026-12-15](https://github.com/matteopolak/jacket/actions/runs/49442969055) |  |
| lsp-compare | passed | [2026-12-14](https://github.com/matteopolak/jacket/actions/runs/49399617082) |  |
| mutants | passed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49009935382) |  |
| rust coverage | passed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49154663070) |  |
| websocket interop | passed | [2026-12-14](https://github.com/matteopolak/jacket/actions/runs/49379045735) |  |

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
| imgui | `5319d1cff` | `3741ecb17` |
| rpmalloc | `e4393ff85` | `135082e56` |
| curl | `curl-8_23_0` | `curl-8_24_0` |
| vulkan_headers | `v1.4.363` | `v1.4.371` |
| x11 | `libX11-1.8.12` | `libX11-1.8.14` |
| xorgproto | `xorgproto-2024.1` | `xorgproto-2026.1` |
| libevdev | `libevdev-1.13.4` | `libevdev-1.14.0` |
| dxc-sdk | `v1.8.2505` | `v1.10.2611` |

## Corpus updates

672 followed repositories (49 more held at a consumer's submodule commit): 3 moved, 3 with changed pinned files, 0 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [creikey/fastcord](https://github.com/creikey/fastcord) | 37 | 112 | 2026-12-15 | [compare](https://github.com/creikey/fastcord/compare/e8dc321c0c0d...9e626f9c22fb) |
| [4iwen/raytracing](https://github.com/4iwen/raytracing) | 3 | 9 | 2026-12-15 | [compare](https://github.com/4iwen/raytracing/compare/508424909679...3ec4366cab89) |
| [Stuart-Mouse/jai-code-format](https://github.com/Stuart-Mouse/jai-code-format) | 2 | 3 | 2026-12-15 | [compare](https://github.com/Stuart-Mouse/jai-code-format/compare/3c4f05b6a77d...a88408dfdd09) |

## New repositories

Found by the `discover upstreams` run of 2026-12-15 (partial: GitHub's rate limit ended the code search early): 8 public Jai repositories the corpus does not pin ([how to add them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#adding-projects)).

| Repository | Stars | Last push | .jai files |
| --- | --- | --- | --- |
| [MarkRebane/learn-jai-docs](https://github.com/MarkRebane/learn-jai-docs) | 0 | 2026-12-14 | 8 |
| [DemonKingSwarn/rtx-term](https://github.com/DemonKingSwarn/rtx-term) | 0 | 2026-12-14 | 8 |
| [AkifSahn/jaiui](https://github.com/AkifSahn/jaiui) | 0 | 2026-12-14 | 3 |
| [Thoq-jar/qai](https://github.com/Thoq-jar/qai) | 0 | 2026-12-13 | 10 |
| [jai-toolbox/index_pool](https://github.com/jai-toolbox/index_pool) | 0 | 2026-12-12 | 1 |
| [mattiebw/Tremble](https://github.com/mattiebw/Tremble) | 0 | 2026-12-09 | 38 |
| [Mano-Liaoyan/jai](https://github.com/Mano-Liaoyan/jai) | 0 | 2026-12-08 | 51 |
| [aceinetx/jai-zig-cc](https://github.com/aceinetx/jai-zig-cc) | 0 | 2026-11-27 | 3 |
