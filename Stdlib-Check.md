# Check

> **API reference:** [Check on the docs site](https://jacket.matteopolak.com/api/Check) has every declaration with its signature, examples and source link.

A build plugin that catches mistakes common in code ported from C: fixed arrays used as pointers, and small integers added without a cast.

Turn it on from the command line with `+Check`, or add `get_plugin`'s result to a workspace yourself. Pass `-no_check_bindings` to skip the binding checks.

```jai,no_run
plugin := get_plugin();
assert(plugin.message != null);
```

## Import

```jai
#import "Check";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `CHECK_BINDINGS` | `true` | Checks each `#elsewhere` procedure against the library that provides it. |
| `CHECK_BINDINGS` | `true` | The checks as a module of their own. Check imports it where it exports only `get_plugin`, so the checking procedures stay out of its scope there. |
| `DEBUG_BINDINGS` | `false` | The checks as a module of their own. Check imports it where it exports only `get_plugin`, so the checking procedures stay out of its scope there. |

## Constants

| Name | Summary |
| --- | --- |
| `DEBUG_BINDINGS` | Set to print debugging information while checking. |

## Procedures

| Name | Summary |
| --- | --- |
| `check_c_porting` | Reports porting mistakes in the procedure bodies of a `.TYPECHECKED` message: a fixed array used as a pointer in an assignment or a call, and two small integers added without an intermediate cast. |
| `do_error_checking` | The plugin's `message` callback, as `get_plugin` sets it: it checks the messages of the plugin's own workspace (every message when `p` is null) as the Windows build of this... |
| `finish_error_checking` | Prints the statistics of `print_binding_check_memory_stats` when the module is built with `DEBUG_BINDINGS`; otherwise does... |
| `get_plugin` | Returns the checking plugin. |
| `is_of_fixed_array_type` | Returns whether the type of `node` is a fixed-size array. |
| `print_binding_check_memory_stats` | Logs the peak and total number of bytes the binding checks used for parsing mangled types. |
| `should_skip` | Returns whether the checks skip `node`: always for a null node, and for code from an imported module when `options.skip_imports` is set. |
| `verify_elsewhere_binding` | Checks that the foreign name of an `#elsewhere` procedure header matches its Jai signature for the given operating system and CPU, and returns whether it does. |

---

Generated from [`stdlib/Check/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Check/module.jai) and its doc comments. Fix the source, not this page.
