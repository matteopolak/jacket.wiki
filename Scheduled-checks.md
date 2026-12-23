# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-23 12:58 UTC (commit `8f0bcb8c8`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51085163144) | docs and tooling checks, the suite with direct (macos-arm64), windowed examples under real input (macOS arm64), the suite with direct (windows-x64), the suite with direct (windows-arm64) and 10 more |
| differential | failed | [2026-12-23](https://github.com/matteopolak/jacket/actions/runs/51325335648) | metamorphic (1/4) |
| fuzzing | failed | [2026-12-23](https://github.com/matteopolak/jacket/actions/runs/51307545821) | fuzz stdlib group 2, fuzz stdlib group 1, fuzz stdlib group 7, fuzz stdlib group 3, fuzz lsp_incremental |
| fuzzing (weekly) | failed | [2026-12-19](https://github.com/matteopolak/jacket/actions/runs/50478242919) | fuzz check (AddressSanitizer), fuzz interp (AddressSanitizer), corpus coverage of interp, corpus coverage of lsp_workspace, corpus coverage of lsp_typing |
| lsp-compare | failed | [2026-12-23](https://github.com/matteopolak/jacket/actions/runs/51330397514) | whole projects 3/4 |
| rust coverage | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50613692644) | coverage (ubuntu-24.04) |
| sanitizers | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50613086407) | address (ubuntu-24.04), thread (ubuntu-24.04), miri |
| library recipes | running | [2026-12-23](https://github.com/matteopolak/jacket/actions/runs/51334611983) |  |
| determinism | passed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51091343027) |  |
| discover upstreams | passed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51079267855) |  |
| float corpus | passed | [2026-12-23](https://github.com/matteopolak/jacket/actions/runs/51320931895) |  |
| mutants | passed | [2026-12-19](https://github.com/matteopolak/jacket/actions/runs/50470179549) |  |
| protobuf conformance | passed | [2026-12-23](https://github.com/matteopolak/jacket/actions/runs/51321324929) |  |
| Steam Deck | passed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51037010373) |  |
| upstream corpus | passed | [2026-12-23](https://github.com/matteopolak/jacket/actions/runs/51306642847) |  |
| websocket interop | passed | [2026-12-23](https://github.com/matteopolak/jacket/actions/runs/51313732159) |  |

## Tool pins

Every pin is current.

## Header sources

These sources of the generated bindings have a newer upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/native-bindings.md#header-sources)):

| Source | Pinned | Latest |
| --- | --- | --- |
| freetype | `d23519ac7` | `84255ea20` |
| imgui | `0774d9816` | `db0f2470f` |
| linux_io_uring | `v7.0` | `v7.4` |
| wasi_sysroot | `wasi-sdk-27` | `wasi-sdk-35` |

## Test data

These test data sources have a newer upstream ([how to move one](https://github.com/matteopolak/jacket/blob/main/tools/toolkit/test_data.py)):

| Source | Pinned | Latest |
| --- | --- | --- |
| simdjson | `38f17a818` | `f809678d9` |

## Corpus updates

679 followed repositories (50 more held at a consumer's submodule commit): 18 moved, 18 with changed pinned files, 0 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [NullDonut/tm](https://github.com/NullDonut/tm) | 6 | 11 | 2026-12-23 | [compare](https://github.com/NullDonut/tm/compare/99a4369df528...bcb819f8946e) |
| [MariuzM/bench](https://github.com/MariuzM/bench) | 2 | 11 | 2026-12-23 | [compare](https://github.com/MariuzM/bench/compare/9f4eb7f1ae1f...7f14528b9de0) |
| [gabrielmfern/forbear](https://github.com/gabrielmfern/forbear) | 4 | 1 | 2026-12-23 | [compare](https://github.com/gabrielmfern/forbear/compare/deb4614db748...246203bd4281) |
| [rubenbala/uppies](https://github.com/rubenbala/uppies) | 4 | 25 | 2026-12-23 | [compare](https://github.com/rubenbala/uppies/compare/f25e2e31ca0c...0c87d4e25d99) |
| [segcore/jai-protobuf](https://github.com/segcore/jai-protobuf) | 3 | 6 | 2026-12-23 | [compare](https://github.com/segcore/jai-protobuf/compare/7ccdeebc05e0...988660b54e5a) |
| [yanchith/editor](https://github.com/yanchith/editor) | 2 | 1 | 2026-12-23 | [compare](https://github.com/yanchith/editor/compare/49634d73f393...7611829acc8a) |
| [creikey/fastcord](https://github.com/creikey/fastcord) | 6 | 26 | 2026-12-23 | [compare](https://github.com/creikey/fastcord/compare/d5df55902222...73c56028c921) |
| [das-frama/opushka-game](https://github.com/das-frama/opushka-game) | 3 | 11 | 2026-12-22 | [compare](https://github.com/das-frama/opushka-game/compare/55b69a07c967...650a1a9d3e4c) |
| [Kyn21kx/Total-Chaos-Remastered](https://github.com/Kyn21kx/Total-Chaos-Remastered) | 1 | 14 | 2026-12-22 | [compare](https://github.com/Kyn21kx/Total-Chaos-Remastered/compare/5e123042bab9...1987e50faaaa) |
| [aceinetx/jai-zig-cc](https://github.com/aceinetx/jai-zig-cc) | 3 | 5 | 2026-12-22 | [compare](https://github.com/aceinetx/jai-zig-cc/compare/8f28f59f4a85...812b17660fc0) |
| [DavidColson/UI](https://github.com/DavidColson/UI) | 2 | 2 | 2026-12-22 | [compare](https://github.com/DavidColson/UI/compare/b3cb0dd047e0...524ee9a23535) |
| [ostef/OhMyGUI](https://github.com/ostef/OhMyGUI) | 48 | 55 | 2026-12-22 | [compare](https://github.com/ostef/OhMyGUI/compare/fc4bed604cb1...a0c27b830c25) |
| [weirdcodingdude/auto-youtube-downloader-thingy](https://github.com/weirdcodingdude/auto-youtube-downloader-thingy) | 3 | 9 | 2026-12-22 | [compare](https://github.com/weirdcodingdude/auto-youtube-downloader-thingy/compare/c98153da3189...7a396a6b5809) |
| [colinbellino/sokol-jai](https://github.com/colinbellino/sokol-jai) | 1 | 4 | 2026-12-22 | [compare](https://github.com/colinbellino/sokol-jai/compare/67546f9a44b5...f1e5b9578b5d) |
| [shiMusa/Jai-Tools](https://github.com/shiMusa/Jai-Tools) | 4 | 21 | 2026-12-22 | [compare](https://github.com/shiMusa/Jai-Tools/compare/f1a3807d65db...b5d71f12aace) |
| [TraceMyers/Ack](https://github.com/TraceMyers/Ack) | 3 | 18 | 2026-12-22 | [compare](https://github.com/TraceMyers/Ack/compare/1131767d427a...d5dfebb718d4) |
| [mimhufford/AdventOfCode](https://github.com/mimhufford/AdventOfCode) | 1 | 1 | 2026-12-22 | [compare](https://github.com/mimhufford/AdventOfCode/compare/3b203e2e0b9f...573f51198e0e) |
| [qiekn/jai-software-rasterizer](https://github.com/qiekn/jai-software-rasterizer) | 1 | 28 | 2026-12-22 | [compare](https://github.com/qiekn/jai-software-rasterizer/compare/df69b7797836...6fa81401b9c7) |

## New repositories

Found by the `discover upstreams` run of 2026-12-22 (partial: GitHub's rate limit ended the code search early): 0 public Jai repositories the corpus does not pin ([how to add them](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/upstream-corpus.md#adding-projects)).
