# Autorun

> **API reference:** [Autorun on the docs site](https://jacket.matteopolak.com/api/Autorun) has every declaration with its signature, examples and source link.

A build plugin that runs the executable a workspace produced once its build succeeds. Enable it with
`+Autorun`; the options after it are passed to the program as its arguments.

`get_plugin` returns the plugin. `run_build_result_of_workspace` starts the built program directly.
Failures to start the program, and nonzero exits, are logged as errors rather than failing the build.

## Import

```jai
#import "Autorun";
```

## Procedures

| Name | Summary |
| --- | --- |
| `get_plugin` | Returns the plugin. |
| `run_build_result_of_workspace` | Runs the executable built by workspace `w` with `args`. |

---

Generated from [`stdlib/Autorun/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Autorun/module.jai) and its doc comments. Fix the source, not this page.
