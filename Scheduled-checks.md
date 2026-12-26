# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-26 17:07 UTC (commit `8f0bcb8c8`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-26](https://github.com/matteopolak/jacket/actions/runs/51956920664) | Generated bindings are current (macos-arm64), scripting interpreter (LLVM-free WebAssembly), flake (ubuntu-24.04), flake (macos-15), windowed examples under real input (macOS arm64) and 26 more |
| differential | failed | [2026-12-26](https://github.com/matteopolak/jacket/actions/runs/51940079345) | metamorphic (1/4) |
| fuzzing | failed | [2026-12-26](https://github.com/matteopolak/jacket/actions/runs/51932992098) | fuzz stdlib group 3, fuzz stdlib group 7, fuzz stdlib group 1, fuzz stdlib group 2, fuzz lsp_edits |
| fuzzing (weekly) | failed | [2026-12-26](https://github.com/matteopolak/jacket/actions/runs/51942853306) | fuzz interp (AddressSanitizer), fuzz check (AddressSanitizer), corpus coverage of lsp_typing |
| library recipes | failed | [2026-12-26](https://github.com/matteopolak/jacket/actions/runs/51944084145) | lz4 (macos-15-intel) |
| lsp-compare | failed | [2026-12-26](https://github.com/matteopolak/jacket/actions/runs/51942597862) | whole projects 3/4, whole projects 2/4 |
| mutants | failed | [2026-12-26](https://github.com/matteopolak/jacket/actions/runs/51933007406) | shard 0/8, shard 3/8, shard 5/8, shard 2/8, shard 6/8 and 3 more |
| rust coverage | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50613692644) | coverage (ubuntu-24.04) |
| sanitizers | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50613086407) | address (ubuntu-24.04), thread (ubuntu-24.04), miri |
| determinism | passed | [2026-12-26](https://github.com/matteopolak/jacket/actions/runs/51960203343) |  |
| discover upstreams | passed | [2026-12-26](https://github.com/matteopolak/jacket/actions/runs/51953484931) |  |
| float corpus | passed | [2026-12-26](https://github.com/matteopolak/jacket/actions/runs/51937880446) |  |
| protobuf conformance | passed | [2026-12-26](https://github.com/matteopolak/jacket/actions/runs/51938026467) |  |
| Steam Deck | passed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51037010373) |  |
| upstream corpus | passed | [2026-12-26](https://github.com/matteopolak/jacket/actions/runs/51932621871) |  |
| websocket interop | passed | [2026-12-26](https://github.com/matteopolak/jacket/actions/runs/51935361621) |  |

## Tool pins

Every pin is current.

## Header sources

These sources of the generated bindings have a newer upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/native-bindings.md#header-sources)):

| Source | Pinned | Latest |
| --- | --- | --- |
| lz4 | `v1.11.1` | `v1.12.0` |
| freetype | `d23519ac7` | `7f8530a61` |
| imgui | `0774d9816` | `34e18a4b8` |
| linux_io_uring | `v7.0` | `v7.4` |
| wasi_sysroot | `wasi-sdk-27` | `wasi-sdk-35` |

## Test data

These test data sources have a newer upstream ([how to move one](https://github.com/matteopolak/jacket/blob/main/tools/toolkit/test_data.py)):

| Source | Pinned | Latest |
| --- | --- | --- |
| json-schema-test-suite | `e2a68a15c` | `c03f61e29` |
| simdjson | `38f17a818` | `5ef77e88b` |

## Corpus updates

679 followed repositories (50 more held at a consumer's submodule commit): 40 moved, 40 with changed pinned files, 0 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [das-frama/opushka-game](https://github.com/das-frama/opushka-game) | 8 | 20 | 2026-12-26 | [compare](https://github.com/das-frama/opushka-game/compare/55b69a07c967...0e77fbc78668) |
| [worstprgr/context-thing](https://github.com/worstprgr/context-thing) | 1 | 1 | 2026-12-26 | [compare](https://github.com/worstprgr/context-thing/compare/d969ed74df20...f17944c2f611) |
| [rluba/uniform](https://github.com/rluba/uniform) | 1 | 2 | 2026-12-26 | [compare](https://github.com/rluba/uniform/compare/ffb1ed6de288...691a4e8fcd4d) |
| [drshapeless/vulkan-jai-binding](https://github.com/drshapeless/vulkan-jai-binding) | 5 | 16 | 2026-12-26 | [compare](https://github.com/drshapeless/vulkan-jai-binding/compare/a764ea48d5e1...efb362ad5d91) |
| [Grouflon/pluebrint](https://github.com/Grouflon/pluebrint) | 4 | 15 | 2026-12-26 | [compare](https://github.com/Grouflon/pluebrint/compare/ce16f50486d1...e123f90475c9) |
| [GufNZ/jai](https://github.com/GufNZ/jai) | 2 | 3 | 2026-12-26 | [compare](https://github.com/GufNZ/jai/compare/7bc247fa9972...6abab7a57f73) |
| [GufNZ/JaiModules-Jai_Parser](https://github.com/GufNZ/JaiModules-Jai_Parser) | 1 | 39 | 2026-12-26 | [compare](https://github.com/GufNZ/JaiModules-Jai_Parser/compare/d41837c5329f...9de307349fab) |
| [jai-toolbox/tbx](https://github.com/jai-toolbox/tbx) | 1 | 7 | 2026-12-26 | [compare](https://github.com/jai-toolbox/tbx/compare/9f93e5756d9d...5202fa46a7e3) |
| [Murky15/codebase](https://github.com/Murky15/codebase) | 4 | 3 | 2026-12-26 | [compare](https://github.com/Murky15/codebase/compare/a7a77d5092fa...9135bc1d6545) |
| [Jakenv/SnakeJai](https://github.com/Jakenv/SnakeJai) | 5 | 4 | 2026-12-26 | [compare](https://github.com/Jakenv/SnakeJai/compare/ba89bfc15d3e...5429b6898793) |
| [corruptmemory/jai-wayland-handmade](https://github.com/corruptmemory/jai-wayland-handmade) | 3 | 178 | 2026-12-25 | [compare](https://github.com/corruptmemory/jai-wayland-handmade/compare/4593e699b47c...5371817f611e) |
| [Grouflon/yae-jai](https://github.com/Grouflon/yae-jai) | 1 | 2 | 2026-12-25 | [compare](https://github.com/Grouflon/yae-jai/compare/f744d10cfc3a...034fb2985296) |
| [colinbellino/sokol-jai](https://github.com/colinbellino/sokol-jai) | 4 | 9 | 2026-12-25 | [compare](https://github.com/colinbellino/sokol-jai/compare/67546f9a44b5...437ca945853f) |
| [NullDonut/tm](https://github.com/NullDonut/tm) | 16 | 17 | 2026-12-25 | [compare](https://github.com/NullDonut/tm/compare/99a4369df528...a2a2a3f2f73f) |
| [jai-toolbox/mwe_ui](https://github.com/jai-toolbox/mwe_ui) | 1 | 7 | 2026-12-25 | [compare](https://github.com/jai-toolbox/mwe_ui/compare/310da1f1eac7...5f0d3c84c747) |
| [nathany/jai-examples](https://github.com/nathany/jai-examples) | 3 | 7 | 2026-12-24 | [compare](https://github.com/nathany/jai-examples/compare/d717e10ff10e...c8651ae676b2) |
| [ShadowCurse/tempest](https://github.com/ShadowCurse/tempest) | 2 | 12 | 2026-12-24 | [compare](https://github.com/ShadowCurse/tempest/compare/60bbbd539c8a...0f5906e107c4) |
| [SogoCZE/jai_yyjson](https://github.com/SogoCZE/jai_yyjson) | 1 | 1 | 2026-12-24 | [compare](https://github.com/SogoCZE/jai_yyjson/compare/eda53b712823...ef0457d25573) |
| [loochio/wheel](https://github.com/loochio/wheel) | 1 | 1 | 2026-12-24 | [compare](https://github.com/loochio/wheel/compare/84dae1d1b821...eea25a0a0341) |
| [kujukuju/BlockAllocatorJai](https://github.com/kujukuju/BlockAllocatorJai) | 1 | 1 | 2026-12-24 | [compare](https://github.com/kujukuju/BlockAllocatorJai/compare/a3c97f2d74fa...ecd38d1cce89) |
| [kujukuju/JaiBoundingTree](https://github.com/kujukuju/JaiBoundingTree) | 1 | 2 | 2026-12-24 | [compare](https://github.com/kujukuju/JaiBoundingTree/compare/d3235f3749f8...2c5a25f3ab40) |
| [kujukuju/KodaJai](https://github.com/kujukuju/KodaJai) | 2 | 12 | 2026-12-24 | [compare](https://github.com/kujukuju/KodaJai/compare/22716f29c888...e8152abcd73a) |
| [kujukuju/KodaPathFinding](https://github.com/kujukuju/KodaPathFinding) | 1 | 3 | 2026-12-24 | [compare](https://github.com/kujukuju/KodaPathFinding/compare/78db68c43bdd...b0029a61a766) |
| [TraceMyers/Ack](https://github.com/TraceMyers/Ack) | 5 | 26 | 2026-12-24 | [compare](https://github.com/TraceMyers/Ack/compare/1131767d427a...64e79c073eb5) |
| [kujukuju/ContiguousJsonJai](https://github.com/kujukuju/ContiguousJsonJai) | 1 | 2 | 2026-12-24 | [compare](https://github.com/kujukuju/ContiguousJsonJai/compare/e99d6f8f4305...36b4d5fb51da) |
| [apilatosba/vulkan_jai](https://github.com/apilatosba/vulkan_jai) | 1 | 1 | 2026-12-24 | [compare](https://github.com/apilatosba/vulkan_jai/compare/421d9c63bda7...a0841c9b35fe) |
| [creikey/fastcord](https://github.com/creikey/fastcord) | 8 | 33 | 2026-12-24 | [compare](https://github.com/creikey/fastcord/compare/d5df55902222...e26a6d751131) |
| [segcore/jai-protobuf](https://github.com/segcore/jai-protobuf) | 5 | 7 | 2026-12-23 | [compare](https://github.com/segcore/jai-protobuf/compare/7ccdeebc05e0...b3508402c107) |
| [MariuzM/bench](https://github.com/MariuzM/bench) | 2 | 11 | 2026-12-23 | [compare](https://github.com/MariuzM/bench/compare/9f4eb7f1ae1f...7f14528b9de0) |
| [gabrielmfern/forbear](https://github.com/gabrielmfern/forbear) | 4 | 1 | 2026-12-23 | [compare](https://github.com/gabrielmfern/forbear/compare/deb4614db748...246203bd4281) |
| [rubenbala/uppies](https://github.com/rubenbala/uppies) | 4 | 25 | 2026-12-23 | [compare](https://github.com/rubenbala/uppies/compare/f25e2e31ca0c...0c87d4e25d99) |
| [yanchith/editor](https://github.com/yanchith/editor) | 2 | 1 | 2026-12-23 | [compare](https://github.com/yanchith/editor/compare/49634d73f393...7611829acc8a) |
| [Kyn21kx/Total-Chaos-Remastered](https://github.com/Kyn21kx/Total-Chaos-Remastered) | 1 | 14 | 2026-12-22 | [compare](https://github.com/Kyn21kx/Total-Chaos-Remastered/compare/5e123042bab9...1987e50faaaa) |
| [aceinetx/jai-zig-cc](https://github.com/aceinetx/jai-zig-cc) | 3 | 5 | 2026-12-22 | [compare](https://github.com/aceinetx/jai-zig-cc/compare/8f28f59f4a85...812b17660fc0) |
| [DavidColson/UI](https://github.com/DavidColson/UI) | 2 | 2 | 2026-12-22 | [compare](https://github.com/DavidColson/UI/compare/b3cb0dd047e0...524ee9a23535) |
| [ostef/OhMyGUI](https://github.com/ostef/OhMyGUI) | 48 | 55 | 2026-12-22 | [compare](https://github.com/ostef/OhMyGUI/compare/fc4bed604cb1...a0c27b830c25) |
| [weirdcodingdude/auto-youtube-downloader-thingy](https://github.com/weirdcodingdude/auto-youtube-downloader-thingy) | 3 | 9 | 2026-12-22 | [compare](https://github.com/weirdcodingdude/auto-youtube-downloader-thingy/compare/c98153da3189...7a396a6b5809) |
| [shiMusa/Jai-Tools](https://github.com/shiMusa/Jai-Tools) | 4 | 21 | 2026-12-22 | [compare](https://github.com/shiMusa/Jai-Tools/compare/f1a3807d65db...b5d71f12aace) |
| [mimhufford/AdventOfCode](https://github.com/mimhufford/AdventOfCode) | 1 | 1 | 2026-12-22 | [compare](https://github.com/mimhufford/AdventOfCode/compare/3b203e2e0b9f...573f51198e0e) |
| [qiekn/jai-software-rasterizer](https://github.com/qiekn/jai-software-rasterizer) | 1 | 28 | 2026-12-22 | [compare](https://github.com/qiekn/jai-software-rasterizer/compare/df69b7797836...6fa81401b9c7) |

## New repositories

Found by the `discover upstreams` run of 2026-12-26 (partial: GitHub's rate limit ended the code search early): 4 public Jai repositories the corpus does not pin ([how to add them](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/upstream-corpus.md#adding-projects)).

| Repository | Stars | Last push | .jai files |
| --- | --- | --- | --- |
| [Katajisto/ilo](https://github.com/Katajisto/ilo) | 0 | 2026-12-26 | 25 |
| [daafu/pxl_sample_game](https://github.com/daafu/pxl_sample_game) | 0 | 2026-12-24 | 8 |
| [IrvingWash/Puant](https://github.com/IrvingWash/Puant) | 0 | 2026-12-23 | 10 |
| [tsukinoko-kun/tetris](https://github.com/tsukinoko-kun/tetris) | 0 | 2026-12-08 | 2 |
