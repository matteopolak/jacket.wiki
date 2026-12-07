# Runtime_Support

> **API reference:** [Runtime_Support on the docs site](https://jacket.matteopolak.com/api/Runtime_Support) has every declaration with its signature, examples and source link.

What every program links: the context, the entry point that sets it up, the handlers that
bounds, null and overflow checks call, and unbuffered output for code that can't import Basic.

## Import

```jai
#import "Runtime_Support";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `DEFINE_SYSTEM_ENTRY_POINT` |  | Defines the program's system entry point. |
| `DEFINE_INITIALIZATION` |  | Defines the initialization that runs before `main`. |
| `ENABLE_BACKTRACE_ON_CRASH` |  | Installs the crash handler that prints a backtrace. |

## Types

| Name | Summary |
| --- | --- |
| `Context_Base` | The fields every context has. |
| `Temporary_Storage` | The state of temporary storage: a block that allocations take from in order and that `reset_temporary_storage` empties at once. |

## Constants

| Name | Summary |
| --- | --- |
| `OS_IS_UNIX` | Whether the target is a Unix-like system. |

## Procedures

| Name | Summary |
| --- | --- |
| `__arithmetic_overflow` | Called by overflow-checked code when `left` and `right` overflow their type. |
| `__array_bounds_check_fail` | Called by bounds-checked code when `index` is outside an array of `limit` elements. |
| `__element_duplicate` | Fills an array of `num_elements` elements of `size` bytes by copying the first one into the rest. |
| `__instrumentation_first` | Runs before `main`; empty. |
| `__instrumentation_second` | Runs before `main`, after `__instrumentation_first`; empty. |
| `__jai_runtime_fini` | Frees a context made by `__jai_runtime_init`, with its temporary storage. |
| `__jai_runtime_init` | Allocates and sets up the context the program runs on, with temporary storage and the command line in `__command_line_arguments`. |
| `android_flush_write_string_buffer` | Writes the buffered standard output and error. |
| `c_style_strlen` | Returns the number of bytes before the first zero byte at `str`, or 0 for null. |
| `compile_time_debug_break` | `debug_break`, callable at compile time. |
| `debug_break` | Executes a trap instruction. |
| `one_time_init` | Runs `to_insert` once across all threads that reach it with the same `synch_value`, which starts at 0. |
| `runtime_support_assertion_failed` | The default `context.assertion_failed`: writes `file:line: assertion failed: message` as error output, then calls the panic hook. |
| `runtime_support_default_allocator_proc` | The allocator procedure. |
| `runtime_support_default_logger` | The default `context.logger`: writes the message through `write_string`, as error output when it has `.ERROR`, adding a newline if it lacks one. |
| `to_string` | Returns a string viewing the zero-terminated bytes at `c_string`, without copying. |
| `write_nonnegative_number` | Writes `n` in `base`, clamped to 2..16, with lowercase digits and no prefix. |
| `write_number` | Writes `n` in `base`, clamped to 2..16, with a leading `-` when negative. |
| `write_string` | Passes `s` to the console hook, or drops it when there is none. |
| `write_string_unsynchronized` | Passes `s` to the console hook, or drops it when there is none. |
| `write_strings` | Writes each string as `write_string` does. |

---

Generated from [`stdlib/Runtime_Support/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Runtime_Support/module.jai) and its doc comments. Fix the source, not this page.
