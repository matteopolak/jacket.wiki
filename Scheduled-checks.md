# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-12 21:30 UTC (commit `6d9fc6c98`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-11](https://github.com/matteopolak/jacket/actions/runs/48902193963) | TPDE (ubuntu-24.04-arm), native tests under ASan and UBSan (ubuntu-24.04, 4/4), native tests under ASan and UBSan (ubuntu-24.04, 1/4), native tests under ASan and UBSan (macos-15, 1/2, O0), native tests under ASan and UBSan (macos-15, 2/2, O0) and 3 more |
| determinism | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/48907348512) | determinism (ubuntu-24.04, 2/3), determinism (ubuntu-24.04, 3/3), determinism (ubuntu-24.04, 1/3) |
| differential | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49020627216) | differential (ubuntu-24.04) |
| fuzzing | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49009921995) | fuzz lsp_workspace, fuzz lsp_typing, fuzz coverage, fuzz windows_imports, fuzz jailint_fix and 8 more |
| fuzzing (weekly) | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49024464181) | fuzz interp (AddressSanitizer), corpus coverage of lsp_workspace, corpus coverage of generated, corpus coverage of metaprogram, corpus coverage of lsp_typing |
| lsp-compare | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49020405730) | compare shard 3/4, compare shard 1/4, compare shard 4/4 |
| rust coverage | failed | [2026-12-06](https://github.com/matteopolak/jacket/actions/runs/47658910328) | coverage (ubuntu-24.04) |
| sanitizers | failed | [2026-12-06](https://github.com/matteopolak/jacket/actions/runs/47657908110) | thread (ubuntu-24.04), address (ubuntu-24.04) |
| upstream corpus | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49009607419) | corpus (ubuntu-24.04, shard 2/4), corpus (macos-15, shard 4/4), corpus (macos-15, shard 2/4), corpus (ubuntu-24.04, shard 3/4), corpus (macos-15, shard 3/4) and 3 more |
| mutants | running | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49009935382) |  |
| websocket interop | passed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49012764362) |  |
| discover upstreams | not run yet | | |

## Tool pins

These pins are behind the latest stable upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/tools/pin-updates.md)):

| Pin | Pinned | Latest | File |
| --- | --- | --- | --- |
| rust | `nightly-2026-11-13` | stable 1.100.1 (2026-11-27) | `rust-toolchain.toml` |

## Corpus updates

668 followed repositories (49 more held at a consumer's submodule commit): 0 moved, 0 with changed pinned files, 0 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#keeping-pins-current)).

## New repositories

Found by the `discover upstreams` run of 2026-12-12: 5 public Jai repositories the corpus does not pin ([how to add them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#adding-projects)).

| Repository | Stars | Last push | .jai files |
| --- | --- | --- | --- |
| [mattiebw/Tremble](https://github.com/mattiebw/Tremble) | 0 | 2026-12-09 | 38 |
| [Stuart-Mouse/Stuart-Mouse.github.io](https://github.com/Stuart-Mouse/Stuart-Mouse.github.io) | 0 | 2026-12-09 | 27 |
| [Mano-Liaoyan/jai](https://github.com/Mano-Liaoyan/jai) | 0 | 2026-12-08 | 51 |
| [apilatosba/jai_to_spirv_compiler](https://github.com/apilatosba/jai_to_spirv_compiler) | 0 | 2026-12-07 | 11 |
| [mattiebw/jai-box3d](https://github.com/mattiebw/jai-box3d) | 0 | 2026-11-28 | 4 |
