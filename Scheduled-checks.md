# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-10 03:43 UTC (commit `d33370747`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-09](https://github.com/matteopolak/jacket/actions/runs/48413921148) | scripting interpreter (LLVM-free WebAssembly), dependency hygiene, VS Code extension, replay fuzz regressions, Tools scripts and 23 more |
| fuzzing | failed | [2026-12-09](https://github.com/matteopolak/jacket/actions/runs/48355092727) | fuzz coverage, fuzz windows_imports, fuzz lsp_workspace, fuzz stdlib group 4, fuzz stdlib group 2 and 6 more |
| fuzzing (weekly) | failed | [2026-12-05](https://github.com/matteopolak/jacket/actions/runs/47530485821) | fuzz interp (AddressSanitizer), fuzz check (AddressSanitizer), corpus coverage of lsp_edits, corpus coverage of lsp, corpus coverage of lsp_typing and 1 more |
| lsp-compare | failed | [2026-12-09](https://github.com/matteopolak/jacket/actions/runs/48374106680) | compare shard 1/4, compare shard 3/4 |
| rust coverage | failed | [2026-12-06](https://github.com/matteopolak/jacket/actions/runs/47658910328) | coverage (ubuntu-24.04) |
| sanitizers | failed | [2026-12-06](https://github.com/matteopolak/jacket/actions/runs/47657908110) | thread (ubuntu-24.04), address (ubuntu-24.04) |
| upstream corpus | failed | [2026-12-09](https://github.com/matteopolak/jacket/actions/runs/48354645719) | corpus (ubuntu-24.04, shard 3/4), corpus (macos-15, shard 2/4), corpus (ubuntu-24.04, shard 2/4), corpus (ubuntu-24.04, shard 1/4), corpus (macos-15, shard 4/4) and 3 more |
| mutants | cancelled | [2026-12-05](https://github.com/matteopolak/jacket/actions/runs/47518058167) |  |
| determinism | passed | [2026-12-09](https://github.com/matteopolak/jacket/actions/runs/48421973046) |  |
| differential | passed | [2026-12-09](https://github.com/matteopolak/jacket/actions/runs/48374473560) |  |
| websocket interop | passed | [2026-12-09](https://github.com/matteopolak/jacket/actions/runs/48360048039) |  |

## Tool pins

Every pin is current.
