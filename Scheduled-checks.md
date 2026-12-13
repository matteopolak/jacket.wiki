# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-13 22:07 UTC (commit `ee6abc2de`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49036418509) | VS Code extension, TPDE (ubuntu-24.04-arm), native tests under ASan and UBSan (ubuntu-24.04, 4/4), native tests under ASan and UBSan (macos-15, 2/2, O0), native tests under ASan and UBSan (ubuntu-24.04, 2/4) and 14 more |
| determinism | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49038929291) | determinism (ubuntu-24.04, 2/3), determinism (ubuntu-24.04, 3/3), determinism (ubuntu-24.04, 1/3) |
| fuzzing | failed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49143914481) | fuzz interp, fuzz lsp_typing, fuzz stdlib group 3, fuzz stdlib group 7, fuzz stdlib group 6 and 5 more |
| fuzzing (weekly) | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49024464181) | fuzz interp (AddressSanitizer), corpus coverage of lsp_workspace, corpus coverage of generated, corpus coverage of metaprogram, corpus coverage of lsp_typing |
| lsp-compare | failed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49153785469) | compare shard 3/4, compare shard 2/4, compare shard 1/4 |
| upstream corpus | failed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49143263432) | corpus (ubuntu-24.04, shard 4/4), corpus (macos-15, shard 4/4), corpus (ubuntu-24.04, shard 3/4), corpus (ubuntu-24.04, shard 2/4), corpus (ubuntu-24.04, shard 1/4) and 3 more |
| sanitizers | running | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49153607131) |  |
| differential | passed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49153971202) |  |
| discover upstreams | passed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49168557252) |  |
| mutants | passed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49009935382) |  |
| rust coverage | passed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49154663070) |  |
| websocket interop | passed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49146587506) |  |

## Tool pins

These pins are behind the latest stable upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/tools/pin-updates.md)):

| Pin | Pinned | Latest | File |
| --- | --- | --- | --- |
| rust | `nightly-2026-11-13` | stable 1.100.1 (2026-11-27) | `rust-toolchain.toml` |

## Corpus updates

668 followed repositories (49 more held at a consumer's submodule commit): 6 moved, 6 with changed pinned files, 0 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [colinbellino/sokol-jai](https://github.com/colinbellino/sokol-jai) | 2 | 3 | 2026-12-13 | [compare](https://github.com/colinbellino/sokol-jai/compare/a539ffe0b67e...5d1f445f84f8) |
| [4iwen/raytracing](https://github.com/4iwen/raytracing) | 1 | 9 | 2026-12-13 | [compare](https://github.com/4iwen/raytracing/compare/8fe346ea393b...22cec57c911a) |
| [apilatosba/VulkanJaiImguiBackend](https://github.com/apilatosba/VulkanJaiImguiBackend) | 1 | 1 | 2026-12-13 | [compare](https://github.com/apilatosba/VulkanJaiImguiBackend/compare/744b5cc9edb8...1717ca614800) |
| [Grouflon/pluebrint](https://github.com/Grouflon/pluebrint) | 1 | 7 | 2026-12-13 | [compare](https://github.com/Grouflon/pluebrint/compare/6bd146535468...2667beff83c9) |
| [GufNZ/jai](https://github.com/GufNZ/jai) | 4 | 1 | 2026-12-12 | [compare](https://github.com/GufNZ/jai/compare/4bb8cf1ab82c...24d46a206fc7) |
| [GufNZ/JaiModules-Jai_Parser](https://github.com/GufNZ/JaiModules-Jai_Parser) | 6 | 26 | 2026-12-12 | [compare](https://github.com/GufNZ/JaiModules-Jai_Parser/compare/2495d62a16ce...f21a1425b73d) |

## New repositories

Found by the `discover upstreams` run of 2026-12-13 (partial: GitHub's rate limit ended the code search early): 4 public Jai repositories the corpus does not pin ([how to add them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#adding-projects)).

| Repository | Stars | Last push | .jai files |
| --- | --- | --- | --- |
| [Thoq-jar/qai](https://github.com/Thoq-jar/qai) | 0 | 2026-12-13 | 10 |
| [DemonKingSwarn/rtx-term](https://github.com/DemonKingSwarn/rtx-term) | 0 | 2026-12-13 | 3 |
| [AkifSahn/jaiui](https://github.com/AkifSahn/jaiui) | 0 | 2026-12-13 | 3 |
| [jai-toolbox/index_pool](https://github.com/jai-toolbox/index_pool) | 0 | 2026-12-12 | 1 |
