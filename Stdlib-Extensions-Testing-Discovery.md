# Extensions/Testing/Discovery

> **API reference:** [Extensions/Testing/Discovery on the docs site](https://jacket.matteopolak.com/api/Extensions/Testing/Discovery) has every declaration with its signature, examples and source link.

The metaprogram plugin behind `jacket test`: `jaic tests.jai +Extensions/Testing/Discovery`.
It collects the program's procedures with a `@test` or `@bench` note, then adds a table of
the tests and an entry point, `__jacket_test_main`, that runs them (Testing's `run_tests`).
The program's own `main`, if it has one, stays as it is and does not run.

Its option `list` is for a program that is only listed (`jacket test --list`): the
`@compile_time` tests are named but not run, since nothing will replay what they report.
It prints what it found on standard output as records, the framing the
test program's own records use (`\x02`, the kind, each field after `\x1f`, then `\x03`):
    manifest    one per test and bench: kind, name, file, line, then its notes
    source      one per line of the code it adds, for a program that adds it itself, since
                `-interp` compiles much less of a program than a build with a plugin does
                (`jacket test --interp`)
    discovered  last: everything above is out
Printing works for a target whose compile-time code cannot write files (`-os wasm`).

Procedures of the main program are collected, and those of the modules named with `module=NAME`
(a library whose files hold tests next to its code). Only those at file level outside
`#scope_file` count, since the table is added at the top level and has to name them; the program
imports each named module, so the table reaches them.

## Import

```jai
#import "Extensions/Testing/Discovery";
```

## Procedures

| Name | Summary |
| --- | --- |
| `get_plugin` | Returns the plugin; the compiler calls it when the module is named with `+` on the command line. |

---

Generated from [`stdlib/Extensions/Testing/Discovery/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Testing/Discovery/module.jai) and its doc comments.
