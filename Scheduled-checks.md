# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-17 17:55 UTC (commit `f816df013`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-17](https://github.com/matteopolak/jacket/actions/runs/50068468583) | replay fuzz regressions, scripting interpreter (LLVM-free WebAssembly), dependency hygiene, independent gRPC interoperability (windows-x64), third-party projects (macos-arm64) and 60 more |
| determinism | failed | [2026-12-17](https://github.com/matteopolak/jacket/actions/runs/50076145798) | determinism (ubuntu-24.04, 2/3), determinism (ubuntu-24.04, 1/3), determinism (ubuntu-24.04, 3/3) |
| differential | failed | [2026-12-17](https://github.com/matteopolak/jacket/actions/runs/50040298498) | metamorphic (1/4), metamorphic (3/4), metamorphic (2/4), metamorphic (4/4) |
| fuzzing | failed | [2026-12-17](https://github.com/matteopolak/jacket/actions/runs/50026317771) | fuzz interp, fuzz parser, fuzz lsp_typing, fuzz jailint_fix, fuzz jacket_dep and 24 more |
| fuzzing (weekly) | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49024464181) | fuzz interp (AddressSanitizer), corpus coverage of lsp_workspace, corpus coverage of generated, corpus coverage of metaprogram, corpus coverage of lsp_typing |
| lsp-compare | failed | [2026-12-17](https://github.com/matteopolak/jacket/actions/runs/50044397985) | compare shard 4/4, whole projects, compare shard 3/4, compare shard 1/4, compare shard 2/4 |
| sanitizers | failed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49153607131) | address (ubuntu-24.04), miri |
| discover upstreams | passed | [2026-12-17](https://github.com/matteopolak/jacket/actions/runs/50062249022) |  |
| float corpus | passed | [2026-12-17](https://github.com/matteopolak/jacket/actions/runs/50036797569) |  |
| mutants | passed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49009935382) |  |
| protobuf conformance | passed | [2026-12-17](https://github.com/matteopolak/jacket/actions/runs/50037052853) |  |
| rust coverage | passed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49154663070) |  |
| upstream corpus | passed | [2026-12-17](https://github.com/matteopolak/jacket/actions/runs/50025998623) |  |
| websocket interop | passed | [2026-12-17](https://github.com/matteopolak/jacket/actions/runs/50031845259) |  |

## Tool pins

These pins are behind the latest stable upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/pin-updates.md)):

| Pin | Pinned | Latest | File |
| --- | --- | --- | --- |
| rust | `nightly-2026-11-13` | stable 1.100.1 (2026-11-27) | `rust-toolchain.toml` |

## Header sources

These sources of the generated bindings have a newer upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/native-bindings.md#header-sources)):

| Source | Pinned | Latest |
| --- | --- | --- |
| freetype | `28c9638df` | `e90773409` |
| imgui | `23d6ea121` | `8dde37568` |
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
| simdjson | `f46c7b0df` | `b0fcd0ca1` |

## Corpus updates

678 followed repositories (49 more held at a consumer's submodule commit): 13 moved, 13 with changed pinned files, 0 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [spanzeri/jai-vulkan-bindings-generator](https://github.com/spanzeri/jai-vulkan-bindings-generator) | 1 | 2 | 2026-12-17 | [compare](https://github.com/spanzeri/jai-vulkan-bindings-generator/compare/f66a90517e0a...8b02c336ec5d) |
| [rluba/uniform](https://github.com/rluba/uniform) | 1 | 1 | 2026-12-17 | [compare](https://github.com/rluba/uniform/compare/9059cd1dd192...ffb1ed6de288) |
| [Grouflon/pluebrint](https://github.com/Grouflon/pluebrint) | 2 | 11 | 2026-12-17 | [compare](https://github.com/Grouflon/pluebrint/compare/a23c34b9b6ad...161821a893c8) |
| [Stuart-Mouse/jai-utils](https://github.com/Stuart-Mouse/jai-utils) | 3 | 3 | 2026-12-17 | [compare](https://github.com/Stuart-Mouse/jai-utils/compare/66b70d13970b...d899f762e009) |
| [mimhufford/AdventOfCode](https://github.com/mimhufford/AdventOfCode) | 6 | 1 | 2026-12-17 | [compare](https://github.com/mimhufford/AdventOfCode/compare/1b2b45b004b9...4d4ab2bfb589) |
| [gabrielmfern/forbear](https://github.com/gabrielmfern/forbear) | 11 | 2 | 2026-12-17 | [compare](https://github.com/gabrielmfern/forbear/compare/3edd06847503...deb4614db748) |
| [Sam-Hedges/Advent-of-Code-2026](https://github.com/Sam-Hedges/Advent-of-Code-2026) | 1 | 1 | 2026-12-17 | [compare](https://github.com/Sam-Hedges/Advent-of-Code-2026/compare/4a852d995ce9...d77db86f7e82) |
| [GufNZ/jai](https://github.com/GufNZ/jai) | 1 | 1 | 2026-12-17 | [compare](https://github.com/GufNZ/jai/compare/24d46a206fc7...a9e882f78854) |
| [GufNZ/JaiModules-Jai_Parser](https://github.com/GufNZ/JaiModules-Jai_Parser) | 1 | 15 | 2026-12-17 | [compare](https://github.com/GufNZ/JaiModules-Jai_Parser/compare/f21a1425b73d...2dcef4f55788) |
| [TraceMyers/Ack](https://github.com/TraceMyers/Ack) | 6 | 38 | 2026-12-17 | [compare](https://github.com/TraceMyers/Ack/compare/5f73e091966e...50e67a82121e) |
| [loochio/wheel](https://github.com/loochio/wheel) | 4 | 8 | 2026-12-17 | [compare](https://github.com/loochio/wheel/compare/581f29a81ee1...84dae1d1b821) |
| [creikey/fastcord](https://github.com/creikey/fastcord) | 15 | 25 | 2026-12-17 | [compare](https://github.com/creikey/fastcord/compare/b595afec57fe...1d538dd92e61) |
| [Stuart-Mouse/jai-code-format](https://github.com/Stuart-Mouse/jai-code-format) | 1 | 1 | 2026-12-17 | [compare](https://github.com/Stuart-Mouse/jai-code-format/compare/a88408dfdd09...eeeecb26eea6) |

## New repositories

Found by the `discover upstreams` run of 2026-12-17 (partial: GitHub's rate limit ended the code search early): 3 public Jai repositories the corpus does not pin ([how to add them](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/upstream-corpus.md#adding-projects)).

| Repository | Stars | Last push | .jai files |
| --- | --- | --- | --- |
| [DemonKingSwarn/smoothlife](https://github.com/DemonKingSwarn/smoothlife) | 0 | 2026-12-16 | 1 |
| [qiekn/advent-of-code](https://github.com/qiekn/advent-of-code) | 0 | 2026-12-15 | 2 |
| [aceinetx/dinojair](https://github.com/aceinetx/dinojair) | 0 | 2026-12-15 | 1 |
