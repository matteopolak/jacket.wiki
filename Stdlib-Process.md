# Process

> **API reference:** [Process on the docs site](https://jacket.matteopolak.com/api/Process) has every declaration with its signature, examples and source link.

Starting programs, feeding them input and collecting their output and exit status.

`run_command` is the short way: it runs a program to its end, optionally with a time limit and with its output
captured, and returns how it ended. `create_process` starts one that you then drive yourself with
`write_to_process`, `read_from_process`, `get_process_result` and `kill_process`, and release with `deinit`.
No shell is involved: the arguments go to the program as they are, so use `/bin/sh -c` when you want shell syntax.
`break_command_into_strings`, `get_quoted_command_string` and `append_quoted` handle command-line text.

Unix targets (Linux, macOS) report a signal-killed child as `SIGNALED`, and a program that cannot be started as a failed launch, also
under an emulator that runs a `clone` as a `fork`; macOS asks the system to start the program with `posix_spawnp`, other targets start it
from a short-lived copy of this program that replaces itself; Windows builds one command line, and reports everything as `EXITED`. A child
started with `kill_process_if_parent_exits` (the default) does not outlive this program: it is killed when the program ends
through `exit` or by returning from `main`, and as soon as the system closes the program's pipes after the program is killed or crashes. There is
no wasm backend.

```jai,only(linux, macos)
result, out, err, timed_out := run_command("/bin/sh", "-c", "printf hello", capture_and_return_output = true, timeout_ms = 5000);
assert(!timed_out && result.type == .EXITED && result.exit_code == 0);
assert(out == "hello");
free(out);
free(err);
```

## Import

```jai
#import "Process";
```

## Types

| Name | Summary |
| --- | --- |
| `Process` | A child process and its pipes. |
| `Process_Argument_Quoting` | Whether `create_process` and `run_command` put quotes around the arguments they are given. |
| `Process_Result` | How a process ended: the `type`, the `exit_code` when it `.EXITED` (`-1` otherwise) and the `signal`, which is always `0` on Windows. |
| `Process_Result_Type` | How far a process has got, as `Process_Result.type`: `UNSTARTED` (nothing was created), `STILL_RUNNING`, `FAILED_TO_LAUNCH` (`run_command` could not start the program) and `EXITED` with its... |

## Procedures

| Name | Summary |
| --- | --- |
| `append_quoted` | Appends `s` to `builder`, in double quotes when it has to be: when it is empty or holds a space, a tab or a double quote. |
| `break_command_into_strings` | Splits a command line into words: the pieces between spaces, where a piece in double quotes may hold spaces and loses its quotes. |
| `create_process` | Starts the program `args[0]` with the arguments `args[1..]` and returns `true` once it is running; the result comes later from `get_process_result`. |
| `deinit` | Releases a `Process`: closes its pipes and handles and leaves it as a fresh record. |
| `get_process_result` | The state of the child as `(success, result)`, waiting up to `timeout_ms` for it to finish. |
| `get_quoted_command_string` | Joins `args` into one command line with a space between them, each quoted as `append_quoted` does. |
| `init_named_pipe_pair` | Sets up `pipe` as one end of a new named pipe and returns the other end for the child, as `(success, client_handle)`. |
| `kill_process` | Terminates the child with exit code `1` and returns whether that was done: `false` for a process that was never started, and `true` without doing anything for one that has already ended. |
| `os_run_command` | `run_command` with the answer in the order older programs read it: whether the program ran to its end, its exit code, and its output and error text. |
| `read_from_process` | Waits up to `timeout_ms` for the child's output or error and reads what arrived into the two buffers: `(success, output_bytes, error_bytes)`. |
| `read_pipe` | Reads what is available now from one pipe of a process into `buffer`, and returns `(success, bytes_read)`. |
| `run_command` | Runs a program to its end and returns how it ended: `(process_result, output_string, error_string, timeout_reached)`. |
| `write_to_process` | Writes `data` to the child's standard input and returns `(success, bytes_written)`. |

---

Generated from [`stdlib/Process/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Process/module.jai) and its doc comments.
