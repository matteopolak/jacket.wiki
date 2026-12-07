# Extensions/Build_Profile

> **API reference:** [Extensions/Build_Profile on the docs site](https://jacket.matteopolak.com/api/Extensions/Build_Profile) has every declaration with its signature, examples and source link.

The build's settings (the profile `jacket build --release` chose, or jaic's own flags) and the
procedures a build program needs: `apply_build_profile` gives a workspace the settings, and the
rest strip, name, copy, link and wait for the program.

jaic holds the build's settings and applies none of them itself. Before any other compile-time
code of the main file runs, jaic calls `apply_build_profile` on that file's workspace;
`Default_Metaprogram` and `+Plugin` call it for their target workspace. So a build program that
keeps its own output already has the settings, and one that creates a workspace calls
`apply_build_profile` on that workspace's options. `build_settings` reads them.
A build whose outputs all came from workspaces that never received the settings ends with the
`unapplied-build-profile` warning.

Compile-time code always runs with the runtime checks on: the settings' `runtime_checks` decides
only the code a workspace writes out.

A build program that keeps its own output and changes the options it already has:

```jai,ignore
#import "Compiler";
#import "Extensions/Build_Profile";

#run {
    options := get_build_options();
    strip_symbols(*options);
    set_build_options(options);
}

main :: () {}
```

A build program that compiles the program in a workspace of its own:

```jai,ignore
#import "Compiler";
#import "Extensions/Build_Profile";

#run {
    set_build_options_dc(.{do_output = false});
    options := get_build_options();
    apply_build_profile(*options);
    options.output_type = .EXECUTABLE;
    options.output_executable_name = "game";
    build_program(.["main.jai"], options);
}
```

## Import

```jai
#import "Extensions/Build_Profile";
```

## Types

| Name | Summary |
| --- | --- |
| `Build_Backend` | The code generator the settings ask for. |
| `Build_Hooks` | What `wait_for_build` calls for the messages of the workspace it waits on. |
| `Build_Settings` | A build's settings: the values of the profile's `[profile.NAME]` keys (`debug`'s without one), with the command line's own flags (`-O3`, `-no_debug_info`, `-output_path`) in place of the settings... |

## Procedures

| Name | Summary |
| --- | --- |
| `add_linker_arguments` | Adds `arguments` to the end of the linker arguments of `options`. |
| `apply_build_profile` | Writes the build's settings into `options`: the optimization level, the runtime checks and stack traces, the debug information, `strip_symbols` for... |
| `build_program` | Compiles `files` in a new workspace with `options`, and waits for it with `wait_for_build`. |
| `build_settings` | Returns the build's settings. |
| `copy_next_to_output` | Copies the file or folder `source` into the output folder of `options`, under the relative path `into` (the output folder itself when empty). |
| `join_path` | Joins `parts` with `/`, leaving out empty parts and adding no `/` after a part that ends with `/` or `\`. |
| `output_file` | The path of the file the program `options` builds: `output_path` joined with `output_file_name`. |
| `output_file_name` | The name of the file the program `options` builds is written to: `output_executable_name` with the extension its target expects, when the name has none and `append_executable_filename_extension` is... |
| `strip_symbols` | Leaves the symbol table and the debug information out of the program `options` builds. |
| `wait_for_build` | Passes the messages of workspace `w` to `hooks` until `w` completes, then ends the interception of `w`. |

---

Generated from [`stdlib/Extensions/Build_Profile/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Build_Profile/module.jai) and its doc comments. Fix the source, not this page.
