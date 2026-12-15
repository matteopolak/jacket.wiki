# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-15 02:16 UTC (commit `16f0afea0`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| determinism | failed | [2026-12-14](https://github.com/matteopolak/jacket/actions/runs/49196113184) | determinism (macos-15, 2/3), determinism (ubuntu-24.04, 2/3), determinism (ubuntu-24.04, 3/3), determinism (macos-15, 3/3) |
| differential | failed | [2026-12-14](https://github.com/matteopolak/jacket/actions/runs/49400046706) | differential (ubuntu-24.04), metamorphic (1/4), metamorphic (3/4), metamorphic (4/4), metamorphic (2/4) |
| fuzzing | failed | [2026-12-14](https://github.com/matteopolak/jacket/actions/runs/49373251120) | fuzz stdlib group 2, fuzz stdlib group 6, fuzz stdlib group 8, fuzz stdlib group 1, fuzz stdlib group 4 and 5 more |
| fuzzing (weekly) | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49024464181) | fuzz interp (AddressSanitizer), corpus coverage of lsp_workspace, corpus coverage of generated, corpus coverage of metaprogram, corpus coverage of lsp_typing |
| sanitizers | failed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49153607131) | address (ubuntu-24.04), miri |
| upstream corpus | failed | [2026-12-14](https://github.com/matteopolak/jacket/actions/runs/49372897323) | corpus (ubuntu-24.04, shard 2/4), corpus (macos-15, shard 1/4), corpus (ubuntu-24.04, shard 4/4), corpus (macos-15, shard 2/4), corpus (ubuntu-24.04, shard 1/4) and 3 more |
| compiler checks | cancelled | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49172037119) |  |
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

## Corpus updates

672 followed repositories (49 more held at a consumer's submodule commit): 13 moved, 13 with changed pinned files, 0 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [creikey/fastcord](https://github.com/creikey/fastcord) | 8 | 20 | 2026-12-15 | [compare](https://github.com/creikey/fastcord/compare/fd6c9d4f9925...1691ba79fc36) |
| [TraceMyers/Ack](https://github.com/TraceMyers/Ack) | 3 | 17 | 2026-12-15 | [compare](https://github.com/TraceMyers/Ack/compare/bc313489ff44...5fad3e1722aa) |
| [Grouflon/pluebrint](https://github.com/Grouflon/pluebrint) | 3 | 9 | 2026-12-14 | [compare](https://github.com/Grouflon/pluebrint/compare/6bd146535468...b89d07e568b2) |
| [mimhufford/AdventOfCode](https://github.com/mimhufford/AdventOfCode) | 17 | 4 | 2026-12-14 | [compare](https://github.com/mimhufford/AdventOfCode/compare/526aaab2207c...51d8592991d5) |
| [4iwen/raytracing](https://github.com/4iwen/raytracing) | 3 | 16 | 2026-12-14 | [compare](https://github.com/4iwen/raytracing/compare/8fe346ea393b...508424909679) |
| [yanchith/editor](https://github.com/yanchith/editor) | 3 | 20 | 2026-12-14 | [compare](https://github.com/yanchith/editor/compare/7a12dd74802a...da7b85196fd5) |
| [focus-editor/focus](https://github.com/focus-editor/focus) | 1 | 1 | 2026-12-14 | [compare](https://github.com/focus-editor/focus/compare/95503df6a5c8...e02533498735) |
| [ahmedqarmout2/raylib-jai](https://github.com/ahmedqarmout2/raylib-jai) | 1 | 5 | 2026-12-14 | [compare](https://github.com/ahmedqarmout2/raylib-jai/compare/6dc884af32e4...0c326f23afe9) |
| [apilatosba/vulkan_jai](https://github.com/apilatosba/vulkan_jai) | 1 | 1 | 2026-12-13 | [compare](https://github.com/apilatosba/vulkan_jai/compare/4c3f2c3b0e33...51a5cba2f22e) |
| [colinbellino/sokol-jai](https://github.com/colinbellino/sokol-jai) | 2 | 3 | 2026-12-13 | [compare](https://github.com/colinbellino/sokol-jai/compare/a539ffe0b67e...5d1f445f84f8) |
| [apilatosba/VulkanJaiImguiBackend](https://github.com/apilatosba/VulkanJaiImguiBackend) | 1 | 1 | 2026-12-13 | [compare](https://github.com/apilatosba/VulkanJaiImguiBackend/compare/744b5cc9edb8...1717ca614800) |
| [GufNZ/jai](https://github.com/GufNZ/jai) | 4 | 1 | 2026-12-12 | [compare](https://github.com/GufNZ/jai/compare/4bb8cf1ab82c...24d46a206fc7) |
| [GufNZ/JaiModules-Jai_Parser](https://github.com/GufNZ/JaiModules-Jai_Parser) | 6 | 26 | 2026-12-12 | [compare](https://github.com/GufNZ/JaiModules-Jai_Parser/compare/2495d62a16ce...f21a1425b73d) |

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
