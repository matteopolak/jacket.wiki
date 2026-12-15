# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-15 10:04 UTC (commit `db70700cc`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-15](https://github.com/matteopolak/jacket/actions/runs/49450838501) | scripting interpreter (LLVM-free WebAssembly), replay fuzz regressions, jaic on Windows x64 (MSVC, graphics), jaic on Windows arm64 (MSVC, graphics), stdlib runtime tests (windows-arm64, 1/2) and 16 more |
| determinism | failed | [2026-12-15](https://github.com/matteopolak/jacket/actions/runs/49458573483) | determinism (ubuntu-24.04, 2/3), determinism (ubuntu-24.04, 1/3) |
| differential | failed | [2026-12-14](https://github.com/matteopolak/jacket/actions/runs/49400046706) | differential (ubuntu-24.04), metamorphic (1/4), metamorphic (3/4), metamorphic (4/4), metamorphic (2/4) |
| fuzzing | failed | [2026-12-14](https://github.com/matteopolak/jacket/actions/runs/49373251120) | fuzz stdlib group 2, fuzz stdlib group 6, fuzz stdlib group 8, fuzz stdlib group 1, fuzz stdlib group 4 and 5 more |
| fuzzing (weekly) | failed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49024464181) | fuzz interp (AddressSanitizer), corpus coverage of lsp_workspace, corpus coverage of generated, corpus coverage of metaprogram, corpus coverage of lsp_typing |
| sanitizers | failed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49153607131) | address (ubuntu-24.04), miri |
| upstream corpus | failed | [2026-12-14](https://github.com/matteopolak/jacket/actions/runs/49372897323) | corpus (ubuntu-24.04, shard 2/4), corpus (macos-15, shard 1/4), corpus (ubuntu-24.04, shard 4/4), corpus (macos-15, shard 2/4), corpus (ubuntu-24.04, shard 1/4) and 3 more |
| discover upstreams | passed | [2026-12-15](https://github.com/matteopolak/jacket/actions/runs/49442969055) |  |
| lsp-compare | passed | [2026-12-14](https://github.com/matteopolak/jacket/actions/runs/49399617082) |  |
| mutants | passed | [2026-12-12](https://github.com/matteopolak/jacket/actions/runs/49009935382) |  |
| rust coverage | passed | [2026-12-13](https://github.com/matteopolak/jacket/actions/runs/49154663070) |  |
| websocket interop | passed | [2026-12-14](https://github.com/matteopolak/jacket/actions/runs/49379045735) |  |

## Tool pins

These pins are behind the latest stable upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/tools/pin-updates.md)):

| Pin | Pinned | Latest | File |
| --- | --- | --- | --- |
| rust | `nightly-2026-11-13` | stable 1.100.1 (2026-11-27) | `rust-toolchain.toml` |

## Corpus updates

672 followed repositories (49 more held at a consumer's submodule commit): 5 moved, 5 with changed pinned files, 0 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [apilatosba/jai_queue](https://github.com/apilatosba/jai_queue) | 1 | 3 | 2026-12-15 | [compare](https://github.com/apilatosba/jai_queue/compare/6a5e3d69e38c...d85785350551) |
| [apilatosba/vulkan_jai](https://github.com/apilatosba/vulkan_jai) | 1 | 1 | 2026-12-15 | [compare](https://github.com/apilatosba/vulkan_jai/compare/51a5cba2f22e...421d9c63bda7) |
| [ahmedqarmout2/raylib-jai](https://github.com/ahmedqarmout2/raylib-jai) | 1 | 1 | 2026-12-15 | [compare](https://github.com/ahmedqarmout2/raylib-jai/compare/0c326f23afe9...8d0b8867a316) |
| [creikey/fastcord](https://github.com/creikey/fastcord) | 1 | 5 | 2026-12-15 | [compare](https://github.com/creikey/fastcord/compare/1691ba79fc36...aece91cbb31c) |
| [ostef/OhMyGUI](https://github.com/ostef/OhMyGUI) | 25 | 29 | 2026-12-15 | [compare](https://github.com/ostef/OhMyGUI/compare/1ec176828d98...fc4bed604cb1) |

## New repositories

Found by the `discover upstreams` run of 2026-12-15 (partial: GitHub's rate limit ended the code search early): 8 public Jai repositories the corpus does not pin ([how to add them](https://github.com/matteopolak/jacket/blob/main/docs/tools/upstream-corpus.md#adding-projects)).

| Repository | Stars | Last push | .jai files |
| --- | --- | --- | --- |
| [MarkRebane/learn-jai-docs](https://github.com/MarkRebane/learn-jai-docs) | 0 | 2026-12-14 | 8 |
| [DemonKingSwarn/rtx-term](https://github.com/DemonKingSwarn/rtx-term) | 0 | 2026-12-14 | 8 |
| [AkifSahn/jaiui](https://github.com/AkifSahn/jaiui) | 0 | 2026-12-14 | 3 |
| [Thoq-jar/qai](https://github.com/Thoq-jar/qai) | 0 | 2026-12-13 | 10 |
| [jai-toolbox/index_pool](https://github.com/jai-toolbox/index_pool) | 0 | 2026-12-12 | 1 |
| [mattiebw/Tremble](https://github.com/mattiebw/Tremble) | 0 | 2026-12-09 | 38 |
| [Mano-Liaoyan/jai](https://github.com/Mano-Liaoyan/jai) | 0 | 2026-12-08 | 51 |
| [aceinetx/jai-zig-cc](https://github.com/aceinetx/jai-zig-cc) | 0 | 2026-11-27 | 3 |
