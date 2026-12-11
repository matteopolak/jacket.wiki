# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-11 05:52 UTC (commit `10de29e61`).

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

676 pinned repositories: 6 moved, 6 with changed pinned files, 0 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [kujukuju/KodaAudio](https://github.com/kujukuju/KodaAudio) | 1 | 2 | 2026-12-11 | [compare](https://github.com/kujukuju/KodaAudio/compare/2613d5bf4700...8173851b0017) |
| [jai-toolbox/model_loading](https://github.com/jai-toolbox/model_loading) | 1 | 4 | 2026-12-11 | [compare](https://github.com/jai-toolbox/model_loading/compare/9779cc6b5920...4955b1520e47) |
| [jai-toolbox/engine](https://github.com/jai-toolbox/engine) | 2 | 14 | 2026-12-11 | [compare](https://github.com/jai-toolbox/engine/compare/8e3a02702ad2...92f1e0336c1c) |
| [GufNZ/jai](https://github.com/GufNZ/jai) | 2 | 1 | 2026-12-11 | [compare](https://github.com/GufNZ/jai/compare/78a9fb9f0a27...cbd6eae20b77) |
| [GufNZ/JaiModules-Jai_Parser](https://github.com/GufNZ/JaiModules-Jai_Parser) | 2 | 3 | 2026-12-11 | [compare](https://github.com/GufNZ/JaiModules-Jai_Parser/compare/c8986ef37e0a...35c73d0ee49b) |
| [creikey/fastcord](https://github.com/creikey/fastcord) | 1 | 6 | 2026-12-11 | [compare](https://github.com/creikey/fastcord/compare/4dcd5ab1665e...fd6c9d4f9925) |
