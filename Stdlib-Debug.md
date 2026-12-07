# Debug

> **API reference:** [Debug on the docs site](https://jacket.matteopolak.com/api/Debug) has every declaration with its signature, examples and source link.

Crash and assert reporting, stack traces and debugger control.

- `init` installs the crash handler and an assert handler that prints the failure and, with
  `USE_GRAPHICS`, asks in a dialog whether to retry, ignore or abort.
- `backtrace` returns the current stack, symbolized; free it with `free_backtrace`.
- `is_debugger_present`, `attach_to_debugger`, `breakpoint` and `break_once` work with a debugger.

```jai,only(linux, macos, windows) no_run
init();
trace := backtrace();
defer free_backtrace(trace);
for trace print("%\n", it);
```

## Import

```jai
#import "Debug";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `USE_GRAPHICS` | `true` | Reports a failed assert in an interactive window, not only on the console. |

## Types

| Name | Summary |
| --- | --- |
| `Assert_Response` | What to do after a failed assert: `Ignore` it from now on, `Debug` to stop in the debugger, or `Abort`. |
| `Exit_Code` | The exit codes the runtime reports: `Abort` is what `abort` uses by default, and `Assert` follows an aborted assert. |
| `Minidump_State` | What the crash handler writes when the program crashes: nothing, a small dump or a full one. |

## Constants

| Name | Summary |
| --- | --- |
| `CRASH_HANDLER_USE_SEPARATE_THREAD` | Whether the Windows crash handler runs on its own thread. |

## Procedures

| Name | Summary |
| --- | --- |
| `abort` | Ends the program at once with `exit_code`. |
| `attach_to_debugger` | Returns true when a debugger is attached, attaching one first if none is. |
| `backtrace` | Fills `trace` with the return addresses on the current stack, innermost first, skipping the first `skip` frames. |
| `backtrace_symbols` | Returns one symbolized line for each of the first `n` addresses in `trace`. |
| `break_assert` | An assert handler that prints the failure and then attaches a debugger. |
| `break_once` | `breakpoint`, but only the first time this call site is reached. |
| `breakpoint` | Stops in the debugger at the caller, when one is attached. |
| `disable_signal_handler` | Puts back the crash handling that was there before `enable_signal_handler`. |
| `enable_signal_handler` | Installs the handler that prints a stack trace, or calls `crash_handler`, when the program crashes. |
| `free_backtrace` | Frees what `backtrace` or `backtrace_symbols` returned. |
| `init` | Installs the crash handler and, unless the program set its own, an assert handler: `interactive_assert` with `USE_GRAPHICS`, else... |
| `init_crash_handler_thread` | Does nothing: the crash handler runs on the crashing thread. |
| `interactive_assert` | An assert handler that prints the failure and asks in a dialog what to do: Retry attaches a debugger, Ignore skips this assert from now on, Abort exits with `Exit_Code.Assert`. |
| `is_debugger_present` | Returns false: there is no debugger to detect on this target. |
| `is_valid_pointer` | Returns whether the memory `ptr` points at can be read, without crashing when it can't. |
| `no_assert` | An assert handler that does nothing, so failed asserts are ignored. |
| `output` | Writes `text` to standard error, unbuffered. |
| `print_assert` | An assert handler that prints `file:line:character: assertion failed: message` and returns. |
| `set_report_mode` | Turns the assert dialog of `interactive_assert` on or off. |
| `trace_assert` | An assert handler that prints the failure and a stack trace, then returns. |

---

Generated from [`stdlib/Debug/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Debug/module.jai) and its doc comments. Fix the source, not this page.
