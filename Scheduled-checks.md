# Scheduled checks

The latest scheduled run of each workflow that runs on a timer, as of 2026-12-22 11:41 UTC (commit `f4eb1799f`).

| Workflow | Result | Run | Failed jobs |
| --- | --- | --- | --- |
| compiler checks | failed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50845131492) | Documentation site assets, Linux clipboard (X11), stdlib runtime tests (windows-x64, 1/4), stdlib runtime tests (windows-x64, 4/4), shellcheck and 8 more |
| determinism | failed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50852339515) | determinism (ubuntu-24.04, 3/3) |
| differential | failed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50799728350) | metamorphic (1/4), metamorphic (4/4), metamorphic (3/4), metamorphic (2/4) |
| fuzzing | failed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51033292368) | fuzz stdlib group 2, fuzz stdlib group 1, fuzz stdlib group 7, fuzz stdlib group 3, fuzz lsp and 2 more |
| fuzzing (weekly) | failed | [2026-12-19](https://github.com/matteopolak/jacket/actions/runs/50478242919) | fuzz check (AddressSanitizer), fuzz interp (AddressSanitizer), corpus coverage of interp, corpus coverage of lsp_workspace, corpus coverage of lsp_typing |
| lsp-compare | failed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50805770131) | compare shard 4/4 |
| rust coverage | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50613692644) | coverage (ubuntu-24.04) |
| sanitizers | failed | [2026-12-20](https://github.com/matteopolak/jacket/actions/runs/50613086407) | address (ubuntu-24.04), thread (ubuntu-24.04), miri |
| upstream corpus | failed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51032891268) | corpus (macos-15, shard 4/4) |
| websocket interop | failed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51037255037) | autobahn |
| float corpus | running | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51047369095) |  |
| protobuf conformance | running | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51048005905) |  |
| discover upstreams | passed | [2026-12-21](https://github.com/matteopolak/jacket/actions/runs/50836306608) |  |
| mutants | passed | [2026-12-19](https://github.com/matteopolak/jacket/actions/runs/50470179549) |  |
| Steam Deck | passed | [2026-12-22](https://github.com/matteopolak/jacket/actions/runs/51037010373) |  |

## Tool pins

Every pin is current.

## Header sources

These sources of the generated bindings have a newer upstream release ([how to move one](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/native-bindings.md#header-sources)):

| Source | Pinned | Latest |
| --- | --- | --- |
| linux_io_uring | `v7.0` | `v7.4` |
| wasi_sysroot | `wasi-sdk-27` | `wasi-sdk-35` |

## Test data

These test data sources have a newer upstream ([how to move one](https://github.com/matteopolak/jacket/blob/main/tools/toolkit/test_data.py)):

| Source | Pinned | Latest |
| --- | --- | --- |
| simdjson | `38f17a818` | `adee106ea` |

## Corpus updates

679 followed repositories (50 more held at a consumer's submodule commit): 4 moved, 3 with changed pinned files, 0 missing ([how to look at and pull them](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/upstream-corpus.md#keeping-pins-current)).

| Repository | Commits behind | Changed pinned files | Newest commit | Compare |
| --- | --- | --- | --- | --- |
| [qiekn/jai-software-rasterizer](https://github.com/qiekn/jai-software-rasterizer) | 1 | 28 | 2026-12-22 | [compare](https://github.com/qiekn/jai-software-rasterizer/compare/df69b7797836...6fa81401b9c7) |
| [TraceMyers/Ack](https://github.com/TraceMyers/Ack) | 2 | 16 | 2026-12-22 | [compare](https://github.com/TraceMyers/Ack/compare/1131767d427a...5eacd870d789) |
| [weirdcodingdude/auto-youtube-downloader-thingy](https://github.com/weirdcodingdude/auto-youtube-downloader-thingy) | 2 | 8 | 2026-12-22 | [compare](https://github.com/weirdcodingdude/auto-youtube-downloader-thingy/compare/c98153da3189...3fe4045ce9c6) |

## New repositories

Found by the `discover upstreams` run of 2026-12-21 (partial: GitHub's rate limit ended the code search early): 1 public Jai repositories the corpus does not pin ([how to add them](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/tools/upstream-corpus.md#adding-projects)).

| Repository | Stars | Last push | .jai files |
| --- | --- | --- | --- |
| [yasinkaraaslan/sdk.jai](https://github.com/yasinkaraaslan/sdk.jai) | 0 | 2026-12-21 | 3 |
