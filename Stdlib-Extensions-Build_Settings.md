# Extensions/Build_Settings

> **API reference:** [Extensions/Build_Settings on the docs site](https://jacket.matteopolak.com/api/Extensions/Build_Settings) has every declaration with its signature, examples and source link.

The build's settings (the profile `jacket build --release` chose, or jaic's own flags) and the
procedures that put them into `Build_Options`. It imports only `Compiler`; jaic compiles it into
a build whose settings differ from the defaults, to give the main file's workspace the settings.
`Extensions/Build_Profile` offers the same procedures with the rest of what a build program
needs.

## Import

```jai
#import "Extensions/Build_Settings";
```

## Types

| Name | Summary |
| --- | --- |
| `Build_Backend` | The code generator the settings ask for. |
| `Build_Settings` | A build's settings: the values of the profile's `[profile.NAME]` keys (`debug`'s without one), with the command line's own flags (`-O3`, `-no_debug_info`, `-output_path`) in place of the settings... |

## Procedures

| Name | Summary |
| --- | --- |
| `add_linker_arguments` | Adds `arguments` to the end of the linker arguments of `options`. |
| `apply_build_profile` | Writes the build's settings into `options`: the optimization level, the runtime checks and stack traces, the debug information, `strip_symbols` for... |
| `build_settings` | Returns the build's settings. |
| `strip_symbols` | Leaves the symbol table and the debug information out of the program `options` builds. |
| `write_build_settings` | `apply_build_profile` without counting the caller as a workspace that applied the settings: jaic's settings prelude gives the main file's... |

---

Generated from [`stdlib/Extensions/Build_Settings/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Build_Settings/module.jai) and its doc comments. Fix the source, not this page.
