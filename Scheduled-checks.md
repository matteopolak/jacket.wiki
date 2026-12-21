# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-21 12:03 UTC (commit `158c06177`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50627936896) | replay fuzz regressions, Linux clipboard (X11), shellcheck, stdlib runtime tests (windows-x64, 1/4), stdlib runtime tests (windows-arm64, 2/2) and 19 more |
| determinism | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50645748587) | determinism (macos-15, 1/3) |
| differential | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50627785686) | metamorphic (1/4), metamorphic (3/4), metamorphic (2/4), metamorphic (4/4) |
| fuzzing | failed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50783455265) | fuzz dap, fuzz lsp_typing, fuzz lsp_incremental, fuzz stdlib group 4, fuzz stdlib group 3 and 6 more |
| fuzzing (weekly) | failed | [2026-12-19](https://github.com/matteopolak/jacket/actions/runs/50478242919) | fuzz check (AddressSanitizer), fuzz interp (AddressSanitizer), corpus coverage of interp, corpus coverage of lsp_workspace, corpus coverage of lsp_typing |
| lsp-compare | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50615472560) | compare shard 2/4, compare shard 1/4, compare shard 4/4, compare shard 3/4 |
| rust coverage | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50613692644) | coverage (ubuntu-24.04) |
| sanitizers | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50613086407) | address (ubuntu-24.04), thread (ubuntu-24.04), miri |
| upstream corpus | failed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50782952459) | corpus (ubuntu-24.04, shard 1/4), corpus (ubuntu-24.04, shard 2/4), corpus (ubuntu-24.04, shard 4/4), corpus (ubuntu-24.04, shard 3/4), corpus (macos-15, shard 1/4) and 3 more |
| websocket interop | failed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50787412449) | autobahn |
| discover upstreams | passed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50625369141) |  |
| float corpus | passed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50793906012) |  |
| mutants | passed | [2026-12-19](https://github.com/matteopolak/jacket/actions/runs/50470179549) |  |
| protobuf conformance | passed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50794436090) |  |

## Tool pins

Every pin is current.

## Header sources

These sources of the generated bindings have a newer upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/native-bindings.md#header-sources)):

| Source | Pinned | Latest |
| --- | --- | --- |
| freetype | `696b5265e` | `414618eae` |
| win32metadata | `v71.0.52-preview` | `v71.0.60-preview` |

## Test data

These test data sources have a newer upstream ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/test-data.md#keeping-pins-current)):

| Source | Pinned | Latest |
| --- | --- | --- |
| llhttp | `2c4ac104b` | `063632a48` |
| simdjson | `cc7c81040` | `559eea413` |

## Corpus updates

694 followed repositories (50 more held at a consumer's submodule commit): 8 moved, 7 with changed pinned files, 2 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [Grouflon/pluebrint](https://github.com/Grouflon/pluebrint) | 1 | 9 | 2026-12-21 | [compare](https://github.com/Grouflon/pluebrint/compare/614330deebcb...ce16f50486d1) |
| [colinbellino/sokol-jai](https://github.com/colinbellino/sokol-jai) | 1 | 2 | 2026-12-21 | [compare](https://github.com/colinbellino/sokol-jai/compare/ab0bdb6b5536...67546f9a44b5) |
| [NullDonut/tm](https://github.com/NullDonut/tm) | 1 | 9 | 2026-12-21 | [compare](https://github.com/NullDonut/tm/compare/2745c3a602f1...99a4369df528) |
| [Stuart-Mouse/jai-utils](https://github.com/Stuart-Mouse/jai-utils) | 1 | 2 | 2026-12-21 | [compare](https://github.com/Stuart-Mouse/jai-utils/compare/d899f762e009...100ad1de4760) |
| [max3a3/WGPU-jai-examples](https://github.com/max3a3/WGPU-jai-examples) | 1 | 110 | 2026-12-21 | [compare](https://github.com/max3a3/WGPU-jai-examples/compare/baac7821b7e7...0a76639dd393) |
| [Kyn21kx/Total-Chaos-Remastered](https://github.com/Kyn21kx/Total-Chaos-Remastered) | 1 | 4 | 2026-12-21 | [compare](https://github.com/Kyn21kx/Total-Chaos-Remastered/compare/40716018d82e...b6c603b8d4ee) |
| [creikey/fastcord](https://github.com/creikey/fastcord) | 1 | 8 | 2026-12-20 | [compare](https://github.com/creikey/fastcord/compare/7ae035e0cfec...d5df55902222) |

Deleted or private: aznadi64/kiln, cuppajoeman/jit.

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
