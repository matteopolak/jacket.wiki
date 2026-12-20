# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-20 16:38 UTC (commit `ebdd2ae5b`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50627936896) | replay fuzz regressions, Linux clipboard (X11), shellcheck, stdlib runtime tests (windows-x64, 1/4), stdlib runtime tests (windows-arm64, 2/2) and 19 more |
| determinism | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50645748587) | determinism (macos-15, 1/3) |
| differential | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50627785686) | metamorphic (1/4), metamorphic (3/4), metamorphic (2/4), metamorphic (4/4) |
| fuzzing | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50608110215) | fuzz stdlib group 6, fuzz stdlib group 1, fuzz stdlib group 5, fuzz stdlib group 7, fuzz stdlib group 3 and 30 more |
| fuzzing (weekly) | failed | [2026-12-19](https://github.com/matteopolak/jacket/actions/runs/50478242919) | fuzz check (AddressSanitizer), fuzz interp (AddressSanitizer), corpus coverage of interp, corpus coverage of lsp_workspace, corpus coverage of lsp_typing |
| lsp-compare | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50615472560) | compare shard 2/4, compare shard 1/4, compare shard 4/4, compare shard 3/4 |
| rust coverage | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50613692644) | coverage (ubuntu-24.04) |
| sanitizers | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50613086407) | address (ubuntu-24.04), thread (ubuntu-24.04), miri |
| discover upstreams | passed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50625369141) |  |
| float corpus | passed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50611462823) |  |
| mutants | passed | [2026-12-19](https://github.com/matteopolak/jacket/actions/runs/50470179549) |  |
| protobuf conformance | passed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50611727581) |  |
| upstream corpus | passed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50607610694) |  |
| websocket interop | passed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50609098073) |  |

## Tool pins

These pins are behind the latest stable upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/pin-updates.md)):

| Pin | Pinned | Latest | File |
| --- | --- | --- | --- |
| rust | `nightly-2026-11-13` | stable 1.100.1 (2026-11-27) | `rust-toolchain.toml` |

## Header sources

These sources of the generated bindings have a newer upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/native-bindings.md#header-sources)):

| Source | Pinned | Latest |
| --- | --- | --- |
| freetype | `28c9638df` | `696b5265e` |
| imgui | `23d6ea121` | `4ae4a14e1` |
| vulkan_headers | `v1.4.371` | `v1.4.372` |
| win32metadata | `v71.0.45-preview` | `v71.0.52-preview` |

## Test data

These test data sources have a newer upstream ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/test-data.md#keeping-pins-current)):

| Source | Pinned | Latest |
| --- | --- | --- |
| llhttp | `69936dbc2` | `2c4ac104b` |
| json-schema-test-suite | `b529d5fbf` | `e2a68a15c` |
| zlib | `v1.3.1` | `v1.4` |
| xxhash | `v0.8.3` | `v0.8.4` |
| gltf-validator | `602c54043` | `40a561dad` |
| gltf-sample-assets | `8f492390d` | `e124e8d8d` |
| postgresql-15 | `15.19` | `15.20` |
| postgresql-16 | `16.15` | `16.16` |
| postgresql-17 | `17.11` | `17.12` |
| postgresql-18 | `18.6` | `18.7` |
| websockets | `15.0.1` | `17.4` |
| simdjson | `f46c7b0df` | `d2d9efd20` |

## Corpus updates

678 followed repositories (49 more held at a consumer's submodule commit): 30 moved, 29 with changed pinned files, 1 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [segcore/jai-protobuf](https://github.com/segcore/jai-protobuf) | 2 | 3 | 2026-12-20 | [compare](https://github.com/segcore/jai-protobuf/compare/8c48ea930424...7ccdeebc05e0) |
| [Grouflon/pluebrint](https://github.com/Grouflon/pluebrint) | 5 | 16 | 2026-12-20 | [compare](https://github.com/Grouflon/pluebrint/compare/a23c34b9b6ad...614330deebcb) |
| [Grouflon/yae-jai](https://github.com/Grouflon/yae-jai) | 2 | 4 | 2026-12-20 | [compare](https://github.com/Grouflon/yae-jai/compare/618085bdee62...f744d10cfc3a) |
| [colinbellino/sokol-jai](https://github.com/colinbellino/sokol-jai) | 2 | 4 | 2026-12-20 | [compare](https://github.com/colinbellino/sokol-jai/compare/5d1f445f84f8...ab0bdb6b5536) |
| [jai-toolbox/tbx](https://github.com/jai-toolbox/tbx) | 4 | 16 | 2026-12-20 | [compare](https://github.com/jai-toolbox/tbx/compare/dfce46bc5bac...4e60538d16cf) |
| [bSalmon842/loam](https://github.com/bSalmon842/loam) | 1 | 6 | 2026-12-20 | [compare](https://github.com/bSalmon842/loam/compare/5c0b75627513...9283d4537f39) |
| [creikey/fastcord](https://github.com/creikey/fastcord) | 18 | 38 | 2026-12-20 | [compare](https://github.com/creikey/fastcord/compare/b595afec57fe...7ae035e0cfec) |
| [TraceMyers/Ack](https://github.com/TraceMyers/Ack) | 9 | 62 | 2026-12-20 | [compare](https://github.com/TraceMyers/Ack/compare/5f73e091966e...1131767d427a) |
| [NullDonut/tm](https://github.com/NullDonut/tm) | 2 | 4 | 2026-12-19 | [compare](https://github.com/NullDonut/tm/compare/1f570c46e462...2745c3a602f1) |
| [cuppajoeman/jit](https://github.com/cuppajoeman/jit) | 3 | 8 | 2026-12-19 | [compare](https://github.com/cuppajoeman/jit/compare/51549d599c97...25c8cab3876a) |
| [mimhufford/AdventOfCode](https://github.com/mimhufford/AdventOfCode) | 20 | 3 | 2026-12-19 | [compare](https://github.com/mimhufford/AdventOfCode/compare/1b2b45b004b9...3b203e2e0b9f) |
| [GufNZ/JaiModules-Jai_Parser](https://github.com/GufNZ/JaiModules-Jai_Parser) | 5 | 210 | 2026-12-19 | [compare](https://github.com/GufNZ/JaiModules-Jai_Parser/compare/f21a1425b73d...d41837c5329f) |
| [GufNZ/jai](https://github.com/GufNZ/jai) | 4 | 3 | 2026-12-19 | [compare](https://github.com/GufNZ/jai/compare/24d46a206fc7...7bc247fa9972) |
| [farzher/clipman](https://github.com/farzher/clipman) | 0 | unknown | 2026-12-19 | [compare](https://github.com/farzher/clipman/compare/e90cf13da9f7...f2e886079a48) |
| [OrangeLightning219/jai-format](https://github.com/OrangeLightning219/jai-format) | 3 | 2 | 2026-12-18 | [compare](https://github.com/OrangeLightning219/jai-format/compare/fadd46813b3d...ef2086415a7f) |
| [AkifSahn/jaiui](https://github.com/AkifSahn/jaiui) | 1 | 1 | 2026-12-18 | [compare](https://github.com/AkifSahn/jaiui/compare/31cd81327246...212d6657c3dd) |
| [Kyn21kx/Total-Chaos-Remastered](https://github.com/Kyn21kx/Total-Chaos-Remastered) | 9 | 10 | 2026-12-18 | [compare](https://github.com/Kyn21kx/Total-Chaos-Remastered/compare/42dcd4b79b7b...40716018d82e) |
| [NullDonut/img_proc](https://github.com/NullDonut/img_proc) | 4 | 3 | 2026-12-18 | [compare](https://github.com/NullDonut/img_proc/compare/4efc771bd689...314ac53ab54f) |
| [rluba/hyperserve](https://github.com/rluba/hyperserve) | 2 | 1 | 2026-12-18 | [compare](https://github.com/rluba/hyperserve/compare/91ad7651cabd...c1644e2bd5e7) |
| [apilatosba/jai_stable_index_array](https://github.com/apilatosba/jai_stable_index_array) | 1 | 1 | 2026-12-18 | [compare](https://github.com/apilatosba/jai_stable_index_array/compare/b2599acfa9b7...956f570a95fb) |
| [rluba/stubborn](https://github.com/rluba/stubborn) | 1 | 1 | 2026-12-18 | [compare](https://github.com/rluba/stubborn/compare/a74d422f6290...a18db9254626) |
| [4iwen/raytracing](https://github.com/4iwen/raytracing) | 4 | 49 | 2026-12-17 | [compare](https://github.com/4iwen/raytracing/compare/5ae086a16f7f...86d8dc94b628) |
| [spanzeri/jai-vulkan-bindings-generator](https://github.com/spanzeri/jai-vulkan-bindings-generator) | 1 | 2 | 2026-12-17 | [compare](https://github.com/spanzeri/jai-vulkan-bindings-generator/compare/f66a90517e0a...8b02c336ec5d) |
| [rluba/uniform](https://github.com/rluba/uniform) | 1 | 1 | 2026-12-17 | [compare](https://github.com/rluba/uniform/compare/9059cd1dd192...ffb1ed6de288) |
| [Stuart-Mouse/jai-utils](https://github.com/Stuart-Mouse/jai-utils) | 3 | 3 | 2026-12-17 | [compare](https://github.com/Stuart-Mouse/jai-utils/compare/66b70d13970b...d899f762e009) |
| [gabrielmfern/forbear](https://github.com/gabrielmfern/forbear) | 11 | 2 | 2026-12-17 | [compare](https://github.com/gabrielmfern/forbear/compare/3edd06847503...deb4614db748) |
| [Sam-Hedges/Advent-of-Code-2026](https://github.com/Sam-Hedges/Advent-of-Code-2026) | 1 | 1 | 2026-12-17 | [compare](https://github.com/Sam-Hedges/Advent-of-Code-2026/compare/4a852d995ce9...d77db86f7e82) |
| [loochio/wheel](https://github.com/loochio/wheel) | 4 | 8 | 2026-12-17 | [compare](https://github.com/loochio/wheel/compare/581f29a81ee1...84dae1d1b821) |
| [Stuart-Mouse/jai-code-format](https://github.com/Stuart-Mouse/jai-code-format) | 1 | 1 | 2026-12-17 | [compare](https://github.com/Stuart-Mouse/jai-code-format/compare/a88408dfdd09...eeeecb26eea6) |

Deleted or private: aznadi64/kiln.

## New repositories

Found by the `discover upstreams` run of 2026-12-20 (partial: GitHub's rate limit ended the code search early): 15 public Jai repositories the corpus does not pin ([how to add them](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/upstream-corpus.md#adding-projects)).

| Repository | Stars | Last push | .jai files |
| --- | --- | --- | --- |
| [sstadick/jaiverse](https://github.com/sstadick/jaiverse) | 0 | 2026-12-20 | 25 |
| [ragnarlodbrok1992/isometric-fantasy-economic](https://github.com/ragnarlodbrok1992/isometric-fantasy-economic) | 0 | 2026-12-19 | 19 |
| [danielcastelluccio/sat-solver](https://github.com/danielcastelluccio/sat-solver) | 0 | 2026-12-19 | 5 |
| [aceinetx/jai-getrect-experiments](https://github.com/aceinetx/jai-getrect-experiments) | 0 | 2026-12-19 | 1 |
| [DemonKingSwarn/hermes](https://github.com/DemonKingSwarn/hermes) | 0 | 2026-12-19 | 7 |
| [nathany/jai-examples](https://github.com/nathany/jai-examples) | 0 | 2026-12-18 | 8 |
| [cuppajoeman/LANParty](https://github.com/cuppajoeman/LANParty) | 0 | 2026-12-18 | 2 |
| [commrade-goad/xidle](https://github.com/commrade-goad/xidle) | 0 | 2026-12-18 | 8 |
| [JonathanAckerman/project_spit](https://github.com/JonathanAckerman/project_spit) | 0 | 2026-12-18 | 21 |
| [JonathanAckerman/project_room](https://github.com/JonathanAckerman/project_room) | 0 | 2026-12-18 | 16 |
| [JonathanAckerman/project_boomerang](https://github.com/JonathanAckerman/project_boomerang) | 0 | 2026-12-18 | 20 |
| [Stuart-Mouse/jai-closure](https://github.com/Stuart-Mouse/jai-closure) | 2 | 2026-12-17 | 2 |
| [DemonKingSwarn/smoothlife](https://github.com/DemonKingSwarn/smoothlife) | 0 | 2026-12-16 | 1 |
| [qiekn/advent-of-code](https://github.com/qiekn/advent-of-code) | 0 | 2026-12-15 | 2 |
| [aceinetx/dinojair](https://github.com/aceinetx/dinojair) | 0 | 2026-12-15 | 1 |
