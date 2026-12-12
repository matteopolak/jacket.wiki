# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-12 05:52 UTC (commit `184976e02`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-11](https://github.com/matteopolak/jacket/actions/runs/48902193963) | TPDE (ubuntu-24.04-arm), native tests under ASan and UBSan (ubuntu-24.04, 4/4), native tests under ASan and UBSan (ubuntu-24.04, 1/4), native tests under ASan and UBSan (macos-15, 1/2, O0), native tests under ASan and UBSan (macos-15, 2/2, O0) and 3 more |
| determinism | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/48907348512) | determinism (ubuntu-24.04, 2/3), determinism (ubuntu-24.04, 3/3), determinism (ubuntu-24.04, 1/3) |
| fuzzing | failed | [2026-12-11](https://github.com/matteopolak/jacket/actions/runs/48861395857) | fuzz coverage, fuzz lsp_workspace, fuzz lsp_typing, fuzz windows_imports, fuzz stdlib group 5 and 7 more |
| fuzzing (weekly) | failed | [2026-12-05](https://github.com/matteopolak/jacket/actions/runs/47530485821) | fuzz interp (AddressSanitizer), fuzz check (AddressSanitizer), corpus coverage of lsp_edits, corpus coverage of lsp, corpus coverage of lsp_typing and 1 more |
| lsp-compare | failed | [2026-12-11](https://github.com/matteopolak/jacket/actions/runs/48879274388) | compare shard 2/4, compare shard 4/4, compare shard 1/4, compare shard 3/4 |
| rust coverage | failed | [2026-12-06](https://github.com/matteopolak/jacket/actions/runs/47658910328) | coverage (ubuntu-24.04) |
| sanitizers | failed | [2026-12-06](https://github.com/matteopolak/jacket/actions/runs/47657908110) | thread (ubuntu-24.04), address (ubuntu-24.04) |
| upstream corpus | failed | [2026-12-11](https://github.com/matteopolak/jacket/actions/runs/48861283841) | corpus (macos-15, shard 2/4), corpus (macos-15, shard 4/4), corpus (ubuntu-24.04, shard 3/4), corpus (ubuntu-24.04, shard 4/4), corpus (ubuntu-24.04, shard 1/4) and 3 more |
| mutants | cancelled | [2026-12-05](https://github.com/matteopolak/jacket/actions/runs/47518058167) |  |
| differential | passed | [2026-12-11](https://github.com/matteopolak/jacket/actions/runs/48879659697) |  |
| websocket interop | passed | [2026-12-11](https://github.com/matteopolak/jacket/actions/runs/48864879075) |  |
| discover upstreams | not run yet | | |

## Tool pins

These pins are behind the latest stable upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/tools/pin-updates.md)):

| Pin | Pinned | Latest | File |
| --- | --- | --- | --- |
| rust | `nightly-2026-11-13` | stable 1.100.1 (2026-11-27) | `rust-toolchain.toml` |

## Corpus updates

668 followed repositories (49 more held at a consumer's submodule commit): 6 moved, 6 with changed pinned files, 0 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [GufNZ/jai](https://github.com/GufNZ/jai) | 20 | 1 | 2026-12-12 | [compare](https://github.com/GufNZ/jai/compare/f4af726bc859...3d98c19e8cda) |
| [GufNZ/JaiModules-Jai_Parser](https://github.com/GufNZ/JaiModules-Jai_Parser) | 20 | 103 | 2026-12-12 | [compare](https://github.com/GufNZ/JaiModules-Jai_Parser/compare/0beaff73955d...ab3e6f7ddf0b) |
| [focus-editor/focus](https://github.com/focus-editor/focus) | 1 | 1 | 2026-12-12 | [compare](https://github.com/focus-editor/focus/compare/bfa9e4aa83f0...95503df6a5c8) |
| [max3a3/WGPU-jai-examples](https://github.com/max3a3/WGPU-jai-examples) | 2 | 3 | 2026-12-11 | [compare](https://github.com/max3a3/WGPU-jai-examples/compare/be32671fa84f...baac7821b7e7) |
| [Kyn21kx/Total-Chaos-Remastered](https://github.com/Kyn21kx/Total-Chaos-Remastered) | 1 | 4 | 2026-12-11 | [compare](https://github.com/Kyn21kx/Total-Chaos-Remastered/compare/062bb3ab4a59...42dcd4b79b7b) |
| [sivertjoe/Advent-of-Code](https://github.com/sivertjoe/Advent-of-Code) | 1 | 7 | 2026-12-11 | [compare](https://github.com/sivertjoe/Advent-of-Code/compare/7c5aeff1277b...1bb0155f6b06) |

## New repositories

Found by the `discover upstreams` run of 2026-12-12: 5 public Jai repositories the corpus does not pin ([how to add them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#adding-projects)).

| Repository | Stars | Last push | .jai files |
| --- | --- | --- | --- |
| [mattiebw/Tremble](https://github.com/mattiebw/Tremble) | 0 | 2026-12-09 | 38 |
| [Stuart-Mouse/Stuart-Mouse.github.io](https://github.com/Stuart-Mouse/Stuart-Mouse.github.io) | 0 | 2026-12-09 | 27 |
| [Mano-Liaoyan/jai](https://github.com/Mano-Liaoyan/jai) | 0 | 2026-12-08 | 51 |
| [apilatosba/jai_to_spirv_compiler](https://github.com/apilatosba/jai_to_spirv_compiler) | 0 | 2026-12-07 | 11 |
| [mattiebw/jai-box3d](https://github.com/mattiebw/jai-box3d) | 0 | 2026-11-28 | 4 |
