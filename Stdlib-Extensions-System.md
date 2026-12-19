# Extensions/System

> **API reference:** [Extensions/System on the docs site](https://jacket.matteopolak.com/api/Extensions/System) has every declaration with its signature, examples and source link.

The program's surroundings: its environment variables, other programs it starts, and the machine it runs on.

- `environment_variable`, `has_environment_variable` read the variables the program was started with. This module only
  reads them; setting variables is not part of it.
- `needs_declared`, `missing_device` tell a program whether the run promised a device (`JACKET_NEEDS`), so that a missing one fails instead of being skipped.
- `output_directory`, `output_path` find where the repository's tools keep generated data.
- `run` starts a program, feeds it input, and returns how it ended with its output; every result is released with one
  call, `free_run`. Not on wasm.
- `replace_process` runs another program in place of this one, keeping the process id. Not on wasm.
- `open_library`, `find_symbol` and `close_library` load a shared library and look up its procedures. Not on wasm.
- `random_bytes` fills a buffer from the system's secure random generator. Not on wasm.
- `host_name`, `user_name` name the machine and the user, and `process_id` the running program. Not on wasm. For the processor count see `Extensions/Io`.
- `Instruction_Counter` counts the instructions the thread retires, where the machine gives a counter.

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
| `Instruction_Counter` | A counter of the instructions the thread that opened it retires. |
| `Library_Error` | What went wrong. |
| `Library_Error_Kind` | Why a library could not be opened or a symbol found. |
| `Run_Result` | What `run` found out about a program: how it ended, and the text it wrote. |
| `Run_Status` | How a program run by `run` ended. |
| `Shared_Library` | A library opened by `open_library`. |

## Constants

| Name | Summary |
| --- | --- |
| `INSTRUCTIONS_SUPPORTED` | Whether this target can count instructions at all (a given machine may still not). |

## Procedures

| Name | Summary |
| --- | --- |
| `close` | Closes the counter. |
| `close_library` | Unloads the library and releases its path; every address looked up from it is invalid afterwards. |
| `environment_variable` | The value of the environment variable `name`, in temporary storage, or "" when it is not set. |
| `find_symbol` | The address of the procedure or variable `name` in the library, or null with the error. |
| `free_run` | Releases the text of a `run` result and clears it, so releasing twice does nothing. |
| `has_environment_variable` | Whether `name` is set at all, which `environment_variable` does not say for a variable set to the empty string. |
| `host_name` | The machine's name, in temporary storage, or "" when the system will not say. |
| `instructions_counted` | The instructions counted while the counter ran, since it was opened; 0 for a closed counter. |
| `missing_device` | What a program that finds a device missing says. |
| `needs_declared` | Whether a run declares that its machine has the capability `name` (`gpu`, `audio_device`, `display`): the comma-separated list in the variable `JACKET_NEEDS`, spelled as the names of `jacket test... |
| `needs_listed` | Whether `name` is one of the comma-separated names in `list`, ignoring spaces around each. |
| `open_instruction_counter` | Opens the counter, paused, for the calling thread. |
| `open_library` | Opens the shared library at `path`, resolving its symbols at once. |
| `output_directory` | The directory the repository's tools write generated test and benchmark data to, which tests and benches read it from: `JACKET_OUTPUT_DIR` when that is set and not empty, else the `target` folder of... |
| `output_path` | `relative` below `output_directory`, joined with `/`, in temporary storage. |
| `pause_counting` | Stops counting until `resume_counting`; the count so far is kept. |
| `process_id` | The number the system gave the running program, which names it among the programs running now. |
| `random_bytes` | Fills `out` with bytes from the operating system's secure random generator (`getentropy`, or `BCryptGenRandom` on Windows), and returns false when the system could not supply them. |
| `replace_process` | Runs the program `args[0]` in place of this one, with `args` as its arguments. |
| `resolve_output_directory` | The output directory for a `JACKET_OUTPUT_DIR` value of `over`: an absolute one as it is, a relative one below the checkout the standard library is in, and the `target` folder of that checkout for "". |
| `resume_counting` | Starts or continues counting. |
| `run` | Runs a program to its end and returns how it ended, with everything it wrote to its standard output and error. |
| `start_process` | Starts a program without waiting for it, for a caller that reads its output and its end as they come. |
| `succeeded` | Whether the program ran to its end and exited with code 0. |
| `user_name` | The name of the user running the program, in temporary storage, or "" when the system will not say. |

---

Generated from [`stdlib/Extensions/System/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/System/module.jai) and its doc comments.
