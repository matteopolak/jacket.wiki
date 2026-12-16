# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-16 21:03 UTC (commit `78b849d1d`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-16](https://github.com/matteopolak/jacket/actions/runs/49861738744) | scripting interpreter (LLVM-free WebAssembly), native tests under ASan and UBSan (ubuntu-24.04, 1/4), native tests under ASan and UBSan (macos-15, 1/2, O0), native tests under ASan and UBSan (macos-15, 2/2, O0), native tests under ASan and UBSan (ubuntu-24.04, 4/4) and 14 more |
| determinism | failed | [2026-12-16](https://github.com/matteopolak/jacket/actions/runs/49868111082) | determinism (ubuntu-24.04, 1/3), determinism (ubuntu-24.04, 3/3), determinism (ubuntu-24.04, 2/3) |
| differential | failed | [2026-12-16](https://github.com/matteopolak/jacket/actions/runs/49835586291) | metamorphic (2/4), metamorphic (3/4) |
| fuzzing | failed | [2026-12-16](https://github.com/matteopolak/jacket/actions/runs/49820588875) | fuzz lsp_typing, fuzz lsp_workspace, fuzz stdlib group 2, fuzz stdlib group 4, fuzz stdlib group 3 and 5 more |
| fuzzing (weekly) | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49024464181) | fuzz interp (AddressSanitizer), corpus coverage of lsp_workspace, corpus coverage of generated, corpus coverage of metaprogram, corpus coverage of lsp_typing |
| lsp-compare | failed | [2026-12-16](https://github.com/matteopolak/jacket/actions/runs/49835457421) | whole projects |
| sanitizers | failed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49153607131) | address (ubuntu-24.04), miri |
| upstream corpus | failed | [2026-12-16](https://github.com/matteopolak/jacket/actions/runs/49820129032) | corpus (macos-15, shard 2/4), corpus (ubuntu-24.04, shard 2/4), corpus (ubuntu-24.04, shard 3/4), corpus (macos-15, shard 3/4), corpus (macos-15, shard 4/4) and 3 more |
| discover upstreams | passed | [2026-12-16](https://github.com/matteopolak/jacket/actions/runs/49857985076) |  |
| mutants | passed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49009935382) |  |
| rust coverage | passed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49154663070) |  |
| websocket interop | passed | [2026-12-16](https://github.com/matteopolak/jacket/actions/runs/49824553798) |  |

## Tool pins

These pins are behind the latest stable upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/tools/pin-updates.md)):

| Pin | Pinned | Latest | File |
| --- | --- | --- | --- |
| rust | `nightly-2026-11-13` | stable 1.100.1 (2026-11-27) | `rust-toolchain.toml` |

## Header sources

These sources of the generated bindings have a newer upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/tools/native-bindings.md#header-sources)):

| Source | Pinned | Latest |
| --- | --- | --- |
| imgui | `23d6ea121` | `8dde37568` |

## Corpus updates

672 followed repositories (49 more held at a consumer's submodule commit): 9 moved, 9 with changed pinned files, 0 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [creikey/fastcord](https://github.com/creikey/fastcord) | 66 | 167 | 2026-12-16 | [compare](https://github.com/creikey/fastcord/compare/e8dc321c0c0d...5f8f2db4ab7a) |
| [4iwen/raytracing](https://github.com/4iwen/raytracing) | 0 | unknown | 2026-12-16 | [compare](https://github.com/4iwen/raytracing/compare/508424909679...ea8038e8f905) |
| [mimhufford/AdventOfCode](https://github.com/mimhufford/AdventOfCode) | 13 | 3 | 2026-12-16 | [compare](https://github.com/mimhufford/AdventOfCode/compare/51d8592991d5...1b2b45b004b9) |
| [DavidColson/UI](https://github.com/DavidColson/UI) | 1 | 1 | 2026-12-16 | [compare](https://github.com/DavidColson/UI/compare/6ad0acc74992...b3cb0dd047e0) |
| [yanchith/editor](https://github.com/yanchith/editor) | 1 | 1 | 2026-12-16 | [compare](https://github.com/yanchith/editor/compare/adfaa1d41e6f...49634d73f393) |
| [gabrielmfern/forbear](https://github.com/gabrielmfern/forbear) | 12 | 14 | 2026-12-16 | [compare](https://github.com/gabrielmfern/forbear/compare/2bc31e9888aa...3edd06847503) |
| [Stuart-Mouse/jai-utils](https://github.com/Stuart-Mouse/jai-utils) | 2 | 1 | 2026-12-16 | [compare](https://github.com/Stuart-Mouse/jai-utils/compare/db30bd1bf1b5...66b70d13970b) |
| [TraceMyers/Ack](https://github.com/TraceMyers/Ack) | 2 | 19 | 2026-12-16 | [compare](https://github.com/TraceMyers/Ack/compare/d3397b8902c1...8fad92f9e914) |
| [Stuart-Mouse/jai-code-format](https://github.com/Stuart-Mouse/jai-code-format) | 2 | 3 | 2026-12-15 | [compare](https://github.com/Stuart-Mouse/jai-code-format/compare/3c4f05b6a77d...a88408dfdd09) |

## New repositories

Found by the `discover upstreams` run of 2026-12-16 (partial: GitHub's rate limit ended the code search early): 5 public Jai repositories the corpus does not pin ([how to add them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#adding-projects)).

| Repository | Stars | Last push | .jai files |
| --- | --- | --- | --- |
| [corruptmemory/jai-wayland-handmade](https://github.com/corruptmemory/jai-wayland-handmade) | 0 | 2026-12-16 | 312 |
| [MarkRebane/learn-jai-docs](https://github.com/MarkRebane/learn-jai-docs) | 0 | 2026-12-16 | 8 |
| [DemonKingSwarn/smoothlife](https://github.com/DemonKingSwarn/smoothlife) | 0 | 2026-12-16 | 1 |
| [qiekn/advent-of-code](https://github.com/qiekn/advent-of-code) | 0 | 2026-12-15 | 2 |
| [aceinetx/dinojair](https://github.com/aceinetx/dinojair) | 0 | 2026-12-15 | 1 |
