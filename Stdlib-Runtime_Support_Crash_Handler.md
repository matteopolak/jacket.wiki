# Runtime_Support_Crash_Handler

> **API reference:** [Runtime_Support_Crash_Handler on the docs site](https://jacket.matteopolak.com/api/Runtime_Support_Crash_Handler) has every declaration with its signature, examples and source link.

The signal handler and exception filter that print the signal or exception, the faulting address and a native
stack trace to standard error when the program crashes, then let the crash end the program as it would have,
with the C types and constants they use. The runtime installs them when `ENABLE_BACKTRACE_ON_CRASH` is set.


```jai,only(linux, macos, windows)
init();
```

## Import

```jai
#import "Runtime_Support_Crash_Handler";
```

## Types

| Name | Summary |
| --- | --- |
| `ADDRESS64` | An address in the stack walker: an `Offset` and `Segment`, with the `Mode` that tells how to read it. |
| `CONTEXT` | The ARM64 context (912 bytes, 16-byte aligned) of `winnt.h`'s `ARM64_NT_CONTEXT`. |
| `EXCEPTION_POINTERS` | What an exception filter receives: the exception record and the context of the thread that raised it. |
| `EXCEPTION_RECORD` | A description of an exception: its code, flags, the record it was chained from, its address and its parameters. |
| `mcontext_t` | The machine context of a signal: the exception, general register and floating-point states. |
| `sigaction_t` | How a signal is handled: the handler, the signals blocked while it runs, and flags. |
| `siginfo_t` | The leading fields of the kernel's siginfo; `si_addr` follows 4 bytes of padding. |
| `sigset_t` | 1024 bits of signal mask. |
| `sigval_t` | The value that goes with a signal: an integer or a pointer. |
| `size_t` | The C `size_t`. |
| `stack_t` | The stack a signal handler runs on: its start, size and flags. |
| `STACKFRAME64` | 264 bytes in all; the fields after `AddrStack` (AddrBStore, FuncTableEntry, Params, Far, Virtual, Reserved, KdHelp) are not used here. |
| `ucontext_t` | x86-64 layout up to the general registers. |
| `x64_exception_state64_t_STUB` | The x86-64 thread-state records of `<mach/i386/_structs.h>`, kept as plain storage of the right size; only the general registers are laid out. |
| `x64_float_state64_t_STUB` | The floating-point thread state, kept as bytes of the right size. |
| `x64_thread_state64_t_STUB` | The general registers of the thread state. |

## Constants

| Name | Summary |
| --- | --- |
| `libexecinfo` | The library that provides `backtrace`, which is part of libc. |
| `SA_RESTART_ONSTACK_SIGINFO` | The `sa_flags` of the handler on Linux. |
| `SIGABRT` | The signal sent by `abort`. |
| `SIGBUS` | The signal sent for a bus error, on Linux. |
| `SIGFPE` | The signal sent for an arithmetic error such as a division by zero. |
| `SIGILL` | The signal sent for an illegal instruction. |
| `SIGQUIT` | The signal sent by the quit key. |
| `SIGSEGV` | The signal sent for an invalid memory access. |
| `SIGTRAP` | The signal sent for a breakpoint or trace trap. |

## Procedures

| Name | Summary |
| --- | --- |
| `backtrace` | Prints the stack described by `ctx` to standard error, skipping the first `skips` frames. |
| `handle_exception` | The exception filter the runtime installs: prints the report, then lets the exception end the program. |
| `handle_signal` | The signal handler the runtime installs: prints the report, then re-raises `sig` with the default action. |
| `init` | Installs the crash handlers in this process, as the runtime does at start-up when `ENABLE_BACKTRACE_ON_CRASH` is set. |

The docs site also lists 1 declaration that has no description.

---

Generated from [`stdlib/Runtime_Support_Crash_Handler/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Runtime_Support_Crash_Handler/module.jai) and its doc comments. Fix the source, not this page.
