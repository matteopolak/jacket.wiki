# Extensions/System

> **API reference:** [Extensions/System on the docs site](https://jacket.matteopolak.com/api/Extensions/System) has every declaration with its signature, examples and source link.

The program's surroundings: its environment variables, other programs it starts, and the machine it runs on.

- `environment_variable`, `has_environment_variable` read the variables the program was started with. This module only
  reads them; setting variables is not part of it.
- `output_directory`, `output_path` find where the repository's tools keep generated data.
- `run` starts a program, feeds it input, and returns how it ended with its output; every result is released with one
  call, `free_run`. Not on wasm.
- `random_bytes` fills a buffer from the system's secure random generator. Not on wasm.
- `host_name`, `user_name` name the machine and the user, and `process_id` the running program. Not on wasm. For the processor count see `Extensions/Io`.

```jai,skip_on(wasm)
assert(has_environment_variable("PATH"));
assert(!has_environment_variable("JAI_DOC_SURELY_UNSET_VARIABLE"));
```

## Import

```jai
#import "Extensions/System";
```

## Types

| Name | Summary |
| --- | --- |
| `Run_Result` | What `run` found out about a program: how it ended, and the text it wrote. |
| `Run_Status` | How a program run by `run` ended. |

## Procedures

| Name | Summary |
| --- | --- |
| `environment_variable` | The value of the environment variable `name`, in temporary storage, or "" when it is not set. |
| `free_run` | Releases the text of a `run` result and clears it, so releasing twice does nothing. |
| `has_environment_variable` | Whether `name` is set at all, which `environment_variable` does not say for a variable set to the empty string. |
| `host_name` | The machine's name, in temporary storage, or "" when the system will not say. |
| `output_directory` | The directory the repository's tools write generated test and benchmark data to, which tests and benches read it from: `JACKET_OUTPUT_DIR` when that is set and not empty, else the `target` folder of... |
| `output_path` | `relative` below `output_directory`, joined with `/`, in temporary storage. |
| `process_id` | The number the system gave the running program, which names it among the programs running now. |
| `random_bytes` | Fills `out` with bytes from the operating system's secure random generator (`getentropy`, or `BCryptGenRandom` on Windows), and returns false when the system could not supply them. |
| `resolve_output_directory` | The output directory for a `JACKET_OUTPUT_DIR` value of `over`: an absolute one as it is, a relative one below the checkout the standard library is in, and the `target` folder of that checkout for "". |
| `run` | Runs a program to its end and returns how it ended, with everything it wrote to its standard output and error. |
| `succeeded` | Whether the program ran to its end and exited with code 0. |
| `user_name` | The name of the user running the program, in temporary storage, or "" when the system will not say. |

---

Generated from [`stdlib/Extensions/System/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/System/module.jai) and its doc comments.
