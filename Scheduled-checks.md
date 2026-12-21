# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-21 22:26 UTC (commit `fbd441216`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50845131492) | Documentation site assets, Linux clipboard (X11), stdlib runtime tests (windows-x64, 1/4), stdlib runtime tests (windows-x64, 4/4), shellcheck and 8 more |
| determinism | failed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50852339515) | determinism (ubuntu-24.04, 3/3) |
| differential | failed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50799728350) | metamorphic (1/4), metamorphic (4/4), metamorphic (3/4), metamorphic (2/4) |
| fuzzing | failed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50783455265) | fuzz dap, fuzz lsp_typing, fuzz lsp_incremental, fuzz stdlib group 4, fuzz stdlib group 3 and 6 more |
| fuzzing (weekly) | failed | [2026-12-19](https://github.com/matteopolak/jacket/actions/runs/50478242919) | fuzz check (AddressSanitizer), fuzz interp (AddressSanitizer), corpus coverage of interp, corpus coverage of lsp_workspace, corpus coverage of lsp_typing |
| lsp-compare | failed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50805770131) | compare shard 4/4 |
| rust coverage | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50613692644) | coverage (ubuntu-24.04) |
| sanitizers | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50613086407) | address (ubuntu-24.04), thread (ubuntu-24.04), miri |
| upstream corpus | failed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50782952459) | corpus (ubuntu-24.04, shard 1/4), corpus (ubuntu-24.04, shard 2/4), corpus (ubuntu-24.04, shard 4/4), corpus (ubuntu-24.04, shard 3/4), corpus (macos-15, shard 1/4) and 3 more |
| websocket interop | failed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50787412449) | autobahn |
| discover upstreams | passed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50836306608) |  |
| float corpus | passed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50793906012) |  |
| mutants | passed | [2026-12-19](https://github.com/matteopolak/jacket/actions/runs/50470179549) |  |
| protobuf conformance | passed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50794436090) |  |

## Tool pins

Every pin is current.

## Header sources

These sources of the generated bindings have a newer upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/native-bindings.md#header-sources)):

| Source | Pinned | Latest |
| --- | --- | --- |
| freetype | `696b5265e` | `d23519ac7` |
| imgui | `4ae4a14e1` | `0774d9816` |
| win32metadata | `v71.0.52-preview` | `v71.0.60-preview` |

## Test data

These test data sources have a newer upstream ([how to move one](https://github.com/matteopolak/jacket/blob/main/tools/toolkit/test_data.py)):

| Source | Pinned | Latest |
| --- | --- | --- |
| llhttp | `2c4ac104b` | `063632a48` |
| simdjson | `cc7c81040` | `efc8e9771` |

## Corpus updates

694 followed repositories (50 more held at a consumer's submodule commit): 8 moved, 7 with changed pinned files, 2 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [Kyn21kx/Total-Chaos-Remastered](https://github.com/Kyn21kx/Total-Chaos-Remastered) | 2 | 4 | 2026-12-21 | [compare](https://github.com/Kyn21kx/Total-Chaos-Remastered/compare/40716018d82e...5e123042bab9) |
| [Grouflon/pluebrint](https://github.com/Grouflon/pluebrint) | 1 | 9 | 2026-12-21 | [compare](https://github.com/Grouflon/pluebrint/compare/614330deebcb...ce16f50486d1) |
| [colinbellino/sokol-jai](https://github.com/colinbellino/sokol-jai) | 1 | 2 | 2026-12-21 | [compare](https://github.com/colinbellino/sokol-jai/compare/ab0bdb6b5536...67546f9a44b5) |
| [NullDonut/tm](https://github.com/NullDonut/tm) | 1 | 9 | 2026-12-21 | [compare](https://github.com/NullDonut/tm/compare/2745c3a602f1...99a4369df528) |
| [Stuart-Mouse/jai-utils](https://github.com/Stuart-Mouse/jai-utils) | 1 | 2 | 2026-12-21 | [compare](https://github.com/Stuart-Mouse/jai-utils/compare/d899f762e009...100ad1de4760) |
| [max3a3/WGPU-jai-examples](https://github.com/max3a3/WGPU-jai-examples) | 1 | 110 | 2026-12-21 | [compare](https://github.com/max3a3/WGPU-jai-examples/compare/baac7821b7e7...0a76639dd393) |
| [creikey/fastcord](https://github.com/creikey/fastcord) | 1 | 8 | 2026-12-20 | [compare](https://github.com/creikey/fastcord/compare/7ae035e0cfec...d5df55902222) |

Deleted or private: aznadi64/kiln, cuppajoeman/jit.

## New repositories

Found by the `discover upstreams` run of 2026-12-21 (partial: GitHub's rate limit ended the code search early): 1 public Jai repositories the corpus does not pin ([how to add them](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/upstream-corpus.md#adding-projects)).

| Repository | Stars | Last push | .jai files |
| --- | --- | --- | --- |
| [yasinkaraaslan/sdk.jai](https://github.com/yasinkaraaslan/sdk.jai) | 0 | 2026-12-21 | 3 |
