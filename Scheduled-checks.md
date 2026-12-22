# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-22 19:18 UTC (commit `8f0bcb8c8`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51085163144) | docs and tooling checks, the suite with direct (macos-arm64), windowed examples under real input (macOS arm64), the suite with direct (windows-x64), the suite with direct (windows-arm64) and 10 more |
| differential | failed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51053671365) | metamorphic (4/4), metamorphic (1/4), metamorphic (2/4) |
| fuzzing | failed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51033292368) | fuzz stdlib group 2, fuzz stdlib group 1, fuzz stdlib group 7, fuzz stdlib group 3, fuzz lsp and 2 more |
| fuzzing (weekly) | failed | [2026-12-19](https://github.com/matteopolak/jacket/actions/runs/50478242919) | fuzz check (AddressSanitizer), fuzz interp (AddressSanitizer), corpus coverage of interp, corpus coverage of lsp_workspace, corpus coverage of lsp_typing |
| lsp-compare | failed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51060092347) | compare shard 1/4, compare shard 3/4 |
| rust coverage | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50613692644) | coverage (ubuntu-24.04) |
| sanitizers | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50613086407) | address (ubuntu-24.04), thread (ubuntu-24.04), miri |
| upstream corpus | failed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51032891268) | corpus (macos-15, shard 4/4) |
| websocket interop | failed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51037255037) | autobahn |
| determinism | passed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51091343027) |  |
| discover upstreams | passed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51079267855) |  |
| float corpus | passed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51047369095) |  |
| mutants | passed | [2026-12-19](https://github.com/matteopolak/jacket/actions/runs/50470179549) |  |
| protobuf conformance | passed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51048005905) |  |
| Steam Deck | passed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51037010373) |  |
| library recipes | not run yet | | |

## Tool pins

Every pin is current.

## Header sources

These sources of the generated bindings have a newer upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/native-bindings.md#header-sources)):

| Source | Pinned | Latest |
| --- | --- | --- |
| linux_io_uring | `v7.0` | `v7.4` |
| wasi_sysroot | `wasi-sdk-27` | `wasi-sdk-35` |

## Test data

These test data sources have a newer upstream ([how to move one](https://github.com/matteopolak/jacket/blob/main/tools/toolkit/test_data.py)):

| Source | Pinned | Latest |
| --- | --- | --- |
| simdjson | `38f17a818` | `adee106ea` |

## Corpus updates

679 followed repositories (50 more held at a consumer's submodule commit): 11 moved, 10 with changed pinned files, 0 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [DavidColson/UI](https://github.com/DavidColson/UI) | 2 | 2 | 2026-12-22 | [compare](https://github.com/DavidColson/UI/compare/b3cb0dd047e0...524ee9a23535) |
| [aceinetx/jai-zig-cc](https://github.com/aceinetx/jai-zig-cc) | 1 | 2 | 2026-12-22 | [compare](https://github.com/aceinetx/jai-zig-cc/compare/8f28f59f4a85...5e5eff61b817) |
| [ostef/OhMyGUI](https://github.com/ostef/OhMyGUI) | 48 | 55 | 2026-12-22 | [compare](https://github.com/ostef/OhMyGUI/compare/fc4bed604cb1...a0c27b830c25) |
| [weirdcodingdude/auto-youtube-downloader-thingy](https://github.com/weirdcodingdude/auto-youtube-downloader-thingy) | 3 | 9 | 2026-12-22 | [compare](https://github.com/weirdcodingdude/auto-youtube-downloader-thingy/compare/c98153da3189...7a396a6b5809) |
| [segcore/jai-protobuf](https://github.com/segcore/jai-protobuf) | 1 | 3 | 2026-12-22 | [compare](https://github.com/segcore/jai-protobuf/compare/7ccdeebc05e0...282f2e5ab0ad) |
| [colinbellino/sokol-jai](https://github.com/colinbellino/sokol-jai) | 1 | 4 | 2026-12-22 | [compare](https://github.com/colinbellino/sokol-jai/compare/67546f9a44b5...f1e5b9578b5d) |
| [shiMusa/Jai-Tools](https://github.com/shiMusa/Jai-Tools) | 4 | 21 | 2026-12-22 | [compare](https://github.com/shiMusa/Jai-Tools/compare/f1a3807d65db...b5d71f12aace) |
| [TraceMyers/Ack](https://github.com/TraceMyers/Ack) | 3 | 18 | 2026-12-22 | [compare](https://github.com/TraceMyers/Ack/compare/1131767d427a...d5dfebb718d4) |
| [mimhufford/AdventOfCode](https://github.com/mimhufford/AdventOfCode) | 1 | 1 | 2026-12-22 | [compare](https://github.com/mimhufford/AdventOfCode/compare/3b203e2e0b9f...573f51198e0e) |
| [qiekn/jai-software-rasterizer](https://github.com/qiekn/jai-software-rasterizer) | 1 | 28 | 2026-12-22 | [compare](https://github.com/qiekn/jai-software-rasterizer/compare/df69b7797836...6fa81401b9c7) |

## New repositories

Found by the `discover upstreams` run of 2026-12-22 (partial: GitHub's rate limit ended the code search early): 0 public Jai repositories the corpus does not pin ([how to add them](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/upstream-corpus.md#adding-projects)).
