# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-11 01:01 UTC (commit `83ab49135`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| determinism | failed | [2026-12-11](https://github.com/matteopolak/jacket/actions/runs/48681382789) | determinism (ubuntu-24.04, 3/3), determinism (ubuntu-24.04, 1/3), determinism (ubuntu-24.04, 2/3) |
| fuzzing | failed | [2026-12-10](https://github.com/matteopolak/jacket/actions/runs/48616253364) | fuzz lsp, fuzz windows_imports, fuzz lsp_typing, fuzz coverage, fuzz lsp_workspace and 8 more |
| fuzzing (weekly) | failed | [2026-12-05](https://github.com/matteopolak/jacket/actions/runs/47530485821) | fuzz interp (AddressSanitizer), fuzz check (AddressSanitizer), corpus coverage of lsp_edits, corpus coverage of lsp, corpus coverage of lsp_typing and 1 more |
| lsp-compare | failed | [2026-12-10](https://github.com/matteopolak/jacket/actions/runs/48637854578) | compare shard 3/4, compare shard 1/4 |
| rust coverage | failed | [2026-12-06](https://github.com/matteopolak/jacket/actions/runs/47658910328) | coverage (ubuntu-24.04) |
| sanitizers | failed | [2026-12-06](https://github.com/matteopolak/jacket/actions/runs/47657908110) | thread (ubuntu-24.04), address (ubuntu-24.04) |
| upstream corpus | failed | [2026-12-10](https://github.com/matteopolak/jacket/actions/runs/48615669743) | corpus (macos-15, shard 2/4), corpus (macos-15, shard 3/4), corpus (ubuntu-24.04, shard 4/4), corpus (ubuntu-24.04, shard 1/4), corpus (ubuntu-24.04, shard 3/4) and 3 more |
| mutants | cancelled | [2026-12-05](https://github.com/matteopolak/jacket/actions/runs/47518058167) |  |
| compiler checks | running | [2026-12-10](https://github.com/matteopolak/jacket/actions/runs/48674217898) |  |
| differential | passed | [2026-12-10](https://github.com/matteopolak/jacket/actions/runs/48638293228) |  |
| websocket interop | passed | [2026-12-10](https://github.com/matteopolak/jacket/actions/runs/48621597019) |  |

## Tool pins

These pins are behind the latest stable upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/tools/pin-updates.md)):

| Pin | Pinned | Latest | File |
| --- | --- | --- | --- |
| rust | `nightly-2026-11-13` | stable 1.100.1 (2026-11-27) | `rust-toolchain.toml` |
