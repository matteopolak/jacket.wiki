# Extensions/Environment

> **API reference:** [Extensions/Environment on the docs site](https://jacket.matteopolak.com/api/Extensions/Environment) has every declaration with its signature, examples and source link.

Reading the variables the program was started with.

The values are text in the environment as the system hands it over; this module only reads. Setting variables is not
part of it.

```jai,skip_on(wasm)
assert(has_environment_variable("PATH"));
assert(!has_environment_variable("JAI_DOC_SURELY_UNSET_VARIABLE"));
```

## Import

```jai
#import "Extensions/Environment";
```

## Procedures

| Name | Summary |
| --- | --- |
| `environment_variable` | The value of the environment variable `name`, in temporary storage, or "" when it is not set. |
| `has_environment_variable` | Whether `name` is set at all, which `environment_variable` does not say for a variable set to the empty string. |
| `output_directory` | The directory the repository's tools write generated test and benchmark data to, which tests and benches read it from: `JACKET_OUTPUT_DIR` when that is set and not empty, else the `target` folder of... |
| `output_path` | `relative` below `output_directory`, joined with `/`, in temporary storage. |
| `resolve_output_directory` | The output directory for a `JACKET_OUTPUT_DIR` value of `over`: an absolute one as it is, a relative one below the checkout the standard library is in, and the `target` folder of that checkout for "". |
| `resolve_temp_directory` | The temporary directory for the given `TMPDIR` and `TEMP` values: the first that is not empty, else the platform default, without trailing `/` or `\` (a bare root stays as it is). |
| `temp_directory` | The directory for temporary files: `TMPDIR` when it is set and not empty, else `TEMP`, else the platform default (`/tmp`, or `C:/Windows/Temp` on Windows). |

---

Generated from [`stdlib/Extensions/Environment/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Environment/module.jai) and its doc comments.
