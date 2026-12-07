# Default_Metaprogram

> **API reference:** [Default_Metaprogram on the docs site](https://jacket.matteopolak.com/api/Default_Metaprogram) has every declaration with its signature, examples and source link.

The metaprogram that compiles a program from command-line options and plugins. `build` runs it.

The arguments name the source files, `-add` and `-run` code, and build options; `HELP_STRING` lists them. An
argument `+Name` loads the module `Name` as a plugin through its `get_plugin` and gives it the arguments up
to the next `+Name` or a lone `-`. A lone `-` ends plugin and option parsing; the arguments after it go to
the program as its compile-time command line.

Invalid options exit with status 1. The plugins receive every compiler message until the build completes.

## Import

```jai
#import "Default_Metaprogram";
```

## Constants

| Name | Summary |
| --- | --- |
| `HELP_STRING` | The help text of the default build. |

## Procedures

| Name | Summary |
| --- | --- |
| `build` | Runs the default build: creates the target workspace, applies the build profile (`apply_build_profile` from `Extensions/Build_Profile`) and then the command-line options, loads the requested plugins... |
| `is_absolute_path` | Returns whether `path` looks absolute: it starts with `/` or `\`, or is at least three bytes long with `:` as its second byte. |
| `message_loop` | Passes each compiler message to the `message` callback of every plugin until the `COMPLETE` message for `w`, then ends interception, calls each plugin's `finish` and shuts the plugins down. |

---

Generated from [`stdlib/Default_Metaprogram/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Default_Metaprogram/module.jai) and its doc comments. Fix the source, not this page.
