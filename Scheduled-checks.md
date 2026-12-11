# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-11 02:37 UTC (commit `eff7b33cb`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-10](https://github.com/matteopolak/jacket/actions/runs/48674217898) | dependency hygiene, replay fuzz regressions, VS Code extension, scripting interpreter (LLVM-free WebAssembly), flake (macos-15) and 23 more |
| determinism | failed | [2026-12-11](https://github.com/matteopolak/jacket/actions/runs/48681382789) | determinism (ubuntu-24.04, 3/3), determinism (ubuntu-24.04, 1/3), determinism (ubuntu-24.04, 2/3) |
| fuzzing | failed | [2026-12-10](https://github.com/matteopolak/jacket/actions/runs/48616253364) | fuzz lsp, fuzz windows_imports, fuzz lsp_typing, fuzz coverage, fuzz lsp_workspace and 8 more |
| fuzzing (weekly) | failed | [2026-12-05](https://github.com/matteopolak/jacket/actions/runs/47530485821) | fuzz interp (AddressSanitizer), fuzz check (AddressSanitizer), corpus coverage of lsp_edits, corpus coverage of lsp, corpus coverage of lsp_typing and 1 more |
| lsp-compare | failed | [2026-12-10](https://github.com/matteopolak/jacket/actions/runs/48637854578) | compare shard 3/4, compare shard 1/4 |
| rust coverage | failed | [2026-12-06](https://github.com/matteopolak/jacket/actions/runs/47658910328) | coverage (ubuntu-24.04) |
| sanitizers | failed | [2026-12-06](https://github.com/matteopolak/jacket/actions/runs/47657908110) | thread (ubuntu-24.04), address (ubuntu-24.04) |
| upstream corpus | failed | [2026-12-10](https://github.com/matteopolak/jacket/actions/runs/48615669743) | corpus (macos-15, shard 2/4), corpus (macos-15, shard 3/4), corpus (ubuntu-24.04, shard 4/4), corpus (ubuntu-24.04, shard 1/4), corpus (ubuntu-24.04, shard 3/4) and 3 more |
| mutants | cancelled | [2026-12-05](https://github.com/matteopolak/jacket/actions/runs/47518058167) |  |
| differential | passed | [2026-12-10](https://github.com/matteopolak/jacket/actions/runs/48638293228) |  |
| websocket interop | passed | [2026-12-10](https://github.com/matteopolak/jacket/actions/runs/48621597019) |  |

## Tool pins

These pins are behind the latest stable upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/tools/pin-updates.md)):

| Pin | Pinned | Latest | File |
| --- | --- | --- | --- |
| rust | `nightly-2026-11-13` | stable 1.100.1 (2026-11-27) | `rust-toolchain.toml` |

## Corpus updates

683 pinned repositories: 76 moved, 76 with changed pinned files, 2 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [GufNZ/jai](https://github.com/GufNZ/jai) | 82 | 6 | 2026-12-11 | [compare](https://github.com/GufNZ/jai/compare/ae068f85f5f2...78a9fb9f0a27) |
| [GufNZ/JaiModules-Jai_Parser](https://github.com/GufNZ/JaiModules-Jai_Parser) | 86 | 93 | 2026-12-11 | [compare](https://github.com/GufNZ/JaiModules-Jai_Parser/compare/ca4834ae0f70...c8986ef37e0a) |
| [creikey/fastcord](https://github.com/creikey/fastcord) | 11 | 29 | 2026-12-10 | [compare](https://github.com/creikey/fastcord/compare/7944a0264372...4dcd5ab1665e) |
| [Murky15/codebase](https://github.com/Murky15/codebase) | 3 | 300 | 2026-12-10 | [compare](https://github.com/Murky15/codebase/compare/1185279a9b72...a7a77d5092fa) |
| [yanchith/editor](https://github.com/yanchith/editor) | 95 | 52 | 2026-12-10 | [compare](https://github.com/yanchith/editor/compare/1bd0fda06654...86fe5b3e8882) |
| [yanchith/jai-profiler](https://github.com/yanchith/jai-profiler) | 1 | 3 | 2026-12-10 | [compare](https://github.com/yanchith/jai-profiler/compare/d7bc466b24b6...07b6d2e6dba8) |
| [TraceMyers/Ack](https://github.com/TraceMyers/Ack) | 7 | 22 | 2026-12-10 | [compare](https://github.com/TraceMyers/Ack/compare/17a5c8aaae53...bc313489ff44) |
| [ostef/OhMyGUI](https://github.com/ostef/OhMyGUI) | 144 | 42 | 2026-12-09 | [compare](https://github.com/ostef/OhMyGUI/compare/89729c59c492...1ec176828d98) |
| [wolfpld/tracy](https://github.com/wolfpld/tracy) | 379 | 41 | 2026-12-09 | [compare](https://github.com/wolfpld/tracy/compare/30997d5ca6bb...74af82a55a5a) |
| [sivertjoe/Advent-of-Code](https://github.com/sivertjoe/Advent-of-Code) | 16 | 12 | 2026-12-09 | [compare](https://github.com/sivertjoe/Advent-of-Code/compare/6f78a79307a6...34812b038274) |
| [Grouflon/yae-jai](https://github.com/Grouflon/yae-jai) | 6 | 8 | 2026-12-09 | [compare](https://github.com/Grouflon/yae-jai/compare/2ad29c048ac5...618085bdee62) |
| [mimhufford/AdventOfCode](https://github.com/mimhufford/AdventOfCode) | 48 | 22 | 2026-12-09 | [compare](https://github.com/mimhufford/AdventOfCode/compare/773bc0b0c30a...91706ebaae15) |
| [qiekn/jai](https://github.com/qiekn/jai) | 4 | 11 | 2026-12-09 | [compare](https://github.com/qiekn/jai/compare/2d18b69b59fe...b4ec9046cfb0) |
| [isomorphic-tech/jai-imgui](https://github.com/isomorphic-tech/jai-imgui) | 8 | 345 | 2026-12-09 | [compare](https://github.com/isomorphic-tech/jai-imgui/compare/fe60631ef387...ef5bf8296352) |
| [jai-toolbox/turns](https://github.com/jai-toolbox/turns) | 1 | 1 | 2026-12-09 | [compare](https://github.com/jai-toolbox/turns/compare/f40c07e6ee8a...3040e7b98296) |
| [jai-toolbox/math](https://github.com/jai-toolbox/math) | 1 | 2 | 2026-12-09 | [compare](https://github.com/jai-toolbox/math/compare/efd52c217919...7b077047583e) |
| [jai-toolbox/engine](https://github.com/jai-toolbox/engine) | 10 | 25 | 2026-12-09 | [compare](https://github.com/jai-toolbox/engine/compare/8f00f63bf392...8e3a02702ad2) |
| [Stuart-Mouse/jai-utils](https://github.com/Stuart-Mouse/jai-utils) | 4 | 5 | 2026-12-09 | [compare](https://github.com/Stuart-Mouse/jai-utils/compare/dede2c779677...db30bd1bf1b5) |
| [sjorsdonkers/toml-jai](https://github.com/sjorsdonkers/toml-jai) | 1 | 6 | 2026-12-09 | [compare](https://github.com/sjorsdonkers/toml-jai/compare/2ccf45a9464c...f05746f7618b) |
| [lungsin/advent-of-code](https://github.com/lungsin/advent-of-code) | 6 | 21 | 2026-12-08 | [compare](https://github.com/lungsin/advent-of-code/compare/ffc386754af8...a7ddf5af5ab1) |
| [gabrielmfern/forbear](https://github.com/gabrielmfern/forbear) | 601 | 54 | 2026-12-08 | [compare](https://github.com/gabrielmfern/forbear/compare/3d5d731bb965...1c5431dadfe0) |
| [onelivesleft/jai-steam](https://github.com/onelivesleft/jai-steam) | 4 | 246 | 2026-12-08 | [compare](https://github.com/onelivesleft/jai-steam/compare/26c03ac4f3aa...74007c6c86c9) |
| [gabrielmfern/dummy](https://github.com/gabrielmfern/dummy) | 2 | 2 | 2026-12-08 | [compare](https://github.com/gabrielmfern/dummy/compare/59028693fa01...593b3e0692e9) |
| [loochio/jengA12](https://github.com/loochio/jengA12) | 5 | 67 | 2026-12-08 | [compare](https://github.com/loochio/jengA12/compare/a3554745451c...e2b4913c2564) |
| [qiekn/jai-software-rasterizer](https://github.com/qiekn/jai-software-rasterizer) | 3 | 3 | 2026-12-08 | [compare](https://github.com/qiekn/jai-software-rasterizer/compare/3768e45d98a9...df69b7797836) |
| [Stuart-Mouse/jai-code-format](https://github.com/Stuart-Mouse/jai-code-format) | 5 | 3 | 2026-12-08 | [compare](https://github.com/Stuart-Mouse/jai-code-format/compare/55beb5c22cb4...3c4f05b6a77d) |
| [PetEngine/PetEngine](https://github.com/PetEngine/PetEngine) | 3 | 12 | 2026-12-07 | [compare](https://github.com/PetEngine/PetEngine/compare/85c7535c398a...1a2d5395aca8) |
| [4iwen/raytracing](https://github.com/4iwen/raytracing) | 22 | 26 | 2026-12-07 | [compare](https://github.com/4iwen/raytracing/compare/96fd3f1cb9ca...8fe346ea393b) |
| [colinbellino/sokol-jai](https://github.com/colinbellino/sokol-jai) | 22 | 16 | 2026-12-07 | [compare](https://github.com/colinbellino/sokol-jai/compare/4c7d7c8a5a9e...5a61fe7b6650) |
| [NullDonut/tm](https://github.com/NullDonut/tm) | 7 | 15 | 2026-12-07 | [compare](https://github.com/NullDonut/tm/compare/3ecdfd40b712...1f570c46e462) |
| [tsoding/markut](https://github.com/tsoding/markut) | 4 | 66 | 2026-12-07 | [compare](https://github.com/tsoding/markut/compare/a39373e1f04d...6a3e725d3f12) |
| [OrangeLightning219/jai-format](https://github.com/OrangeLightning219/jai-format) | 6 | 10 | 2026-12-07 | [compare](https://github.com/OrangeLightning219/jai-format/compare/6107331d6344...fd54bd115351) |
| [focus-editor/focus](https://github.com/focus-editor/focus) | 2 | 3 | 2026-12-07 | [compare](https://github.com/focus-editor/focus/compare/3186b61dc55b...bfa9e4aa83f0) |
| [OrangeLightning219/jai_parser](https://github.com/OrangeLightning219/jai_parser) | 17 | 6 | 2026-12-07 | [compare](https://github.com/OrangeLightning219/jai_parser/compare/7745b7960f3a...67919fa143b0) |
| [SogoCZE/jai_parser](https://github.com/SogoCZE/jai_parser) | 10 | 4 | 2026-12-07 | [compare](https://github.com/SogoCZE/jai_parser/compare/a06033e0f2a2...67919fa143b0) |
| [isomorphic-tech/jai-sdl3](https://github.com/isomorphic-tech/jai-sdl3) | 3 | 176 | 2026-12-06 | [compare](https://github.com/isomorphic-tech/jai-sdl3/compare/af25158bbb41...4bbc41ddf21e) |
| [yasinkaraaslan/Gaco](https://github.com/yasinkaraaslan/Gaco) | 12 | 35 | 2026-12-06 | [compare](https://github.com/yasinkaraaslan/Gaco/compare/97cb2f6602e2...5065202639ec) |
| [awayofmusic/awayofmusic](https://github.com/awayofmusic/awayofmusic) | 6 | 4 | 2026-12-06 | [compare](https://github.com/awayofmusic/awayofmusic/compare/3a3b6392d1fb...a52f735ff7b3) |
| [Sam-Hedges/Advent-of-Code-2026](https://github.com/Sam-Hedges/Advent-of-Code-2026) | 3 | 3 | 2026-12-06 | [compare](https://github.com/Sam-Hedges/Advent-of-Code-2026/compare/4d8b79dd8328...4a852d995ce9) |
| [ahmedqarmout2/raylib-jai](https://github.com/ahmedqarmout2/raylib-jai) | 25 | 62 | 2026-12-05 | [compare](https://github.com/ahmedqarmout2/raylib-jai/compare/643e36043b36...6dc884af32e4) |
| [apilatosba/vulkan_jai](https://github.com/apilatosba/vulkan_jai) | 1 | 1 | 2026-12-04 | [compare](https://github.com/apilatosba/vulkan_jai/compare/0d2182f32487...4c3f2c3b0e33) |
| [rezich/Enumerated_Array](https://github.com/rezich/Enumerated_Array) | 1 | 3 | 2026-12-04 | [compare](https://github.com/rezich/Enumerated_Array/compare/73b309205691...a45ae6114f84) |
| [SogoCZE/jai_yyjson](https://github.com/SogoCZE/jai_yyjson) | 1 | 1 | 2026-12-04 | [compare](https://github.com/SogoCZE/jai_yyjson/compare/c44b2d6d5947...eda53b712823) |
| [kevinw/peel](https://github.com/kevinw/peel) | 1 | 31 | 2026-12-04 | [compare](https://github.com/kevinw/peel/compare/5cd3289e0e0e...c94c182cff8c) |
| [kevinw/jai-gpu](https://github.com/kevinw/jai-gpu) | 1 | 13 | 2026-12-04 | [compare](https://github.com/kevinw/jai-gpu/compare/9769ad59d25f...c946c8030449) |
| [IrvingWash/metal](https://github.com/IrvingWash/metal) | 1 | 4 | 2026-12-04 | [compare](https://github.com/IrvingWash/metal/compare/9d45b2ea4bd5...c6f004e90ffc) |
| [Ivo-Balbaert/The_Way_to_Jai](https://github.com/Ivo-Balbaert/The_Way_to_Jai) | 2 | 2 | 2026-12-04 | [compare](https://github.com/Ivo-Balbaert/The_Way_to_Jai/compare/19cb4b7acb0d...7cb2ea307ddb) |
| [corruptmemory/jai-wayland](https://github.com/corruptmemory/jai-wayland) | 29 | 198 | 2026-12-04 | [compare](https://github.com/corruptmemory/jai-wayland/compare/7b4a20d24472...806b16496fe7) |
| [commrade-goad/jai-wasm-dom](https://github.com/commrade-goad/jai-wasm-dom) | 1 | 9 | 2026-12-03 | [compare](https://github.com/commrade-goad/jai-wasm-dom/compare/d8bb82d897b1...60f429e841ce) |
| [DemonKingSwarn/dix](https://github.com/DemonKingSwarn/dix) | 3 | 5 | 2026-12-03 | [compare](https://github.com/DemonKingSwarn/dix/compare/05ea06ec18cb...5232e1e2b507) |
| [rluba/hyperserve](https://github.com/rluba/hyperserve) | 5 | 1 | 2026-12-03 | [compare](https://github.com/rluba/hyperserve/compare/5286acf11791...91ad7651cabd) |
| [rluba/uniform](https://github.com/rluba/uniform) | 1 | 1 | 2026-12-03 | [compare](https://github.com/rluba/uniform/compare/d624b6d6c77c...9059cd1dd192) |
| [rluba/jai-postgres](https://github.com/rluba/jai-postgres) | 2 | 1 | 2026-12-03 | [compare](https://github.com/rluba/jai-postgres/compare/1fec19889899...cb2102cf9aea) |
| [dinkelspiel/lavender](https://github.com/dinkelspiel/lavender) | 1 | 17 | 2026-12-02 | [compare](https://github.com/dinkelspiel/lavender/compare/c9a5fb26c4c4...281dc97367cd) |
| [asmvik/spaced](https://github.com/asmvik/spaced) | 34 | 5 | 2026-11-30 | [compare](https://github.com/asmvik/spaced/compare/6c8ed58a3477...ceebeaad778e) |
| [qiekn/ootss-cmd](https://github.com/qiekn/ootss-cmd) | 34 | 51 | 2026-11-29 | [compare](https://github.com/qiekn/ootss-cmd/compare/cf432e95962b...6f8f2572de20) |
| [kujukuju/KodaJai](https://github.com/kujukuju/KodaJai) | 7 | 8 | 2026-11-28 | [compare](https://github.com/kujukuju/KodaJai/compare/7be4946936b2...22716f29c888) |
| [kooparse/ui_builder](https://github.com/kooparse/ui_builder) | 2 | 1 | 2026-11-27 | [compare](https://github.com/kooparse/ui_builder/compare/f05c0007047c...99b4be59e569) |
| [Breush/sloubi-chess](https://github.com/Breush/sloubi-chess) | 1 | 10 | 2026-11-27 | [compare](https://github.com/Breush/sloubi-chess/compare/dda3bf126820...2931e5201718) |
| [Breush/lava-jai](https://github.com/Breush/lava-jai) | 1 | 12 | 2026-11-27 | [compare](https://github.com/Breush/lava-jai/compare/b27ef37d8047...6dfe45fdf038) |
| [Breush/lava-jai-bindings](https://github.com/Breush/lava-jai-bindings) | 1 | 1 | 2026-11-27 | [compare](https://github.com/Breush/lava-jai-bindings/compare/72097ee7e573...a92c32a72a33) |
| [drshapeless/vulkan-jai-binding](https://github.com/drshapeless/vulkan-jai-binding) | 2 | 10 | 2026-11-21 | [compare](https://github.com/drshapeless/vulkan-jai-binding/compare/ad4ace4e01fc...a764ea48d5e1) |
| [DavidColson/Photon](https://github.com/DavidColson/Photon) | 72 | 22 | 2026-11-19 | [compare](https://github.com/DavidColson/Photon/compare/258b248ea216...491daf9fe427) |
| [rluba/wait_group](https://github.com/rluba/wait_group) | 1 | 1 | 2026-11-19 | [compare](https://github.com/rluba/wait_group/compare/411f0f350cd8...11e4d062715d) |
| [Chowdhury-DSP/wdf_compiler](https://github.com/Chowdhury-DSP/wdf_compiler) | 3 | 236 | 2026-11-16 | [compare](https://github.com/Chowdhury-DSP/wdf_compiler/compare/1311cb871069...f2820fed5ca9) |
| [dbechrd/jai-simpler](https://github.com/dbechrd/jai-simpler) | 1 | 1 | 2026-11-14 | [compare](https://github.com/dbechrd/jai-simpler/compare/3d43a69aa5f8...5835ccbeb378) |
| [kujukuju/ContiguousJsonJai](https://github.com/kujukuju/ContiguousJsonJai) | 2 | 1 | 2026-11-12 | [compare](https://github.com/kujukuju/ContiguousJsonJai/compare/a936b3c26002...e99d6f8f4305) |
| [arjenwitteveen/jai-midi](https://github.com/arjenwitteveen/jai-midi) | 15 | 9 | 2026-11-10 | [compare](https://github.com/arjenwitteveen/jai-midi/compare/a042108aa1c6...2f7eb96c40ee) |
| [GufNZ/JaiModules-AST_Utils](https://github.com/GufNZ/JaiModules-AST_Utils) | 1 | 1 | 2026-10-29 | [compare](https://github.com/GufNZ/JaiModules-AST_Utils/compare/5ca4f5eeb071...f9f40571f551) |
| [LuisThiamNye/ButteryTaskbar2](https://github.com/LuisThiamNye/ButteryTaskbar2) | 1 | 1 | 2026-10-26 | [compare](https://github.com/LuisThiamNye/ButteryTaskbar2/compare/089dd77d4778...5a51f6462ccb) |
| [TraceMyers/vai](https://github.com/TraceMyers/vai) | 1 | 2 | 2026-10-20 | [compare](https://github.com/TraceMyers/vai/compare/12e8b0f28035...5dc07302dfa1) |
| [rexim/rexim.github.io](https://github.com/rexim/rexim.github.io) | 5 | 16 | 2026-10-17 | [compare](https://github.com/rexim/rexim.github.io/compare/9de6e087b8be...616fb8e7da5f) |
| [rluba/stubborn](https://github.com/rluba/stubborn) | 1 | 1 | 2026-10-15 | [compare](https://github.com/rluba/stubborn/compare/bad3d44895c9...a74d422f6290) |
| [rluba/cluster](https://github.com/rluba/cluster) | 1 | 1 | 2026-10-12 | [compare](https://github.com/rluba/cluster/compare/455607c129ee...250a5934cafc) |
| [roeyb1/sgpu](https://github.com/roeyb1/sgpu) | 1 | 1 | 2026-10-12 | [compare](https://github.com/roeyb1/sgpu/compare/8ad94f50a50a...569ba55c0d75) |
| [ostef/Vk-Engine](https://github.com/ostef/Vk-Engine) | 1 | 1 | 2026-10-09 | [compare](https://github.com/ostef/Vk-Engine/compare/cc91b617d93d...416c41e440c8) |

Deleted or private: evocn/graphics, m13silva/YAML-jai.
