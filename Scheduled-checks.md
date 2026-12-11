# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-11 20:24 UTC (commit `51e4e4b76`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-10](https://github.com/matteopolak/jacket/actions/runs/48674217898) | dependency hygiene, replay fuzz regressions, VS Code extension, scripting interpreter (LLVM-free WebAssembly), flake (macos-15) and 23 more |
| determinism | failed | [2026-12-11](https://github.com/matteopolak/jacket/actions/runs/48681382789) | determinism (ubuntu-24.04, 3/3), determinism (ubuntu-24.04, 1/3), determinism (ubuntu-24.04, 2/3) |
| fuzzing | failed | [2026-12-11](https://github.com/matteopolak/jacket/actions/runs/48861395857) | fuzz coverage, fuzz lsp_workspace, fuzz lsp_typing, fuzz windows_imports, fuzz stdlib group 5 and 7 more |
| fuzzing (weekly) | failed | [2026-12-05](https://github.com/matteopolak/jacket/actions/runs/47530485821) | fuzz interp (AddressSanitizer), fuzz check (AddressSanitizer), corpus coverage of lsp_edits, corpus coverage of lsp, corpus coverage of lsp_typing and 1 more |
| lsp-compare | failed | [2026-12-10](https://github.com/matteopolak/jacket/actions/runs/48637854578) | compare shard 3/4, compare shard 1/4 |
| rust coverage | failed | [2026-12-06](https://github.com/matteopolak/jacket/actions/runs/47658910328) | coverage (ubuntu-24.04) |
| sanitizers | failed | [2026-12-06](https://github.com/matteopolak/jacket/actions/runs/47657908110) | thread (ubuntu-24.04), address (ubuntu-24.04) |
| upstream corpus | failed | [2026-12-11](https://github.com/matteopolak/jacket/actions/runs/48861283841) | corpus (macos-15, shard 2/4), corpus (macos-15, shard 4/4), corpus (ubuntu-24.04, shard 3/4), corpus (ubuntu-24.04, shard 4/4), corpus (ubuntu-24.04, shard 1/4) and 3 more |
| mutants | cancelled | [2026-12-05](https://github.com/matteopolak/jacket/actions/runs/47518058167) |  |
| differential | passed | [2026-12-10](https://github.com/matteopolak/jacket/actions/runs/48638293228) |  |
| websocket interop | passed | [2026-12-11](https://github.com/matteopolak/jacket/actions/runs/48864879075) |  |
| discover upstreams | not run yet | | |

## Tool pins

These pins are behind the latest stable upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/tools/pin-updates.md)):

| Pin | Pinned | Latest | File |
| --- | --- | --- | --- |
| rust | `nightly-2026-11-13` | stable 1.100.1 (2026-11-27) | `rust-toolchain.toml` |

## Corpus updates

698 pinned repositories: 0 moved, 0 with changed pinned files, 0 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#keeping-pins-current)).
