# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-08 21:57 UTC (commit `d33370747`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-08](https://github.com/matteopolak/jacket/actions/runs/48138746385) | dependency hygiene, flake (macos-15), Tools scripts, flake (ubuntu-24.04), stdlib runtime tests (windows-x64, 1/4) and 20 more |
| differential | failed | [2026-12-08](https://github.com/matteopolak/jacket/actions/runs/48100206117) | differential (ubuntu-24.04) |
| fuzzing | failed | [2026-12-08](https://github.com/matteopolak/jacket/actions/runs/48083270489) | fuzz windows_imports, fuzz lsp_workspace, fuzz coverage, fuzz stdlib group 2, fuzz stdlib group 6 and 6 more |
| fuzzing (weekly) | failed | [2026-12-05](https://github.com/matteopolak/jacket/actions/runs/47530485821) | fuzz interp (AddressSanitizer), fuzz check (AddressSanitizer), corpus coverage of lsp_edits, corpus coverage of lsp, corpus coverage of lsp_typing and 1 more |
| lsp-compare | failed | [2026-12-08](https://github.com/matteopolak/jacket/actions/runs/48099880205) | compare shard 3/4, compare shard 1/4 |
| rust coverage | failed | [2026-12-06](https://github.com/matteopolak/jacket/actions/runs/47658910328) | coverage (ubuntu-24.04) |
| sanitizers | failed | [2026-12-06](https://github.com/matteopolak/jacket/actions/runs/47657908110) | thread (ubuntu-24.04), address (ubuntu-24.04) |
| upstream corpus | failed | [2026-12-08](https://github.com/matteopolak/jacket/actions/runs/48082789248) | corpus (ubuntu-24.04, shard 3/4), corpus (ubuntu-24.04, shard 1/4), corpus (macos-15, shard 3/4), corpus (macos-15, shard 4/4), corpus (ubuntu-24.04, shard 4/4) and 1 more |
| mutants | cancelled | [2026-12-05](https://github.com/matteopolak/jacket/actions/runs/47518058167) |  |
| determinism | passed | [2026-12-08](https://github.com/matteopolak/jacket/actions/runs/48144383246) |  |
| websocket interop | passed | [2026-12-08](https://github.com/matteopolak/jacket/actions/runs/48086456291) |  |

## Tool pins

Every pin is current.
