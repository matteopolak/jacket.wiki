# Default_Allocator

> **API reference:** [Default_Allocator on the docs site](https://jacket.matteopolak.com/api/Default_Allocator) has every declaration with its signature, examples and source link.

The general-purpose heap allocator behind `context.allocator`. It is thread safe, can create separate heaps, and tells you whether it owns a pointer.

- `allocator_proc` is the allocator procedure; call it directly or wrap it in an `Allocator`.
- `usable_size` and `is_this_yours` ask about an allocation.
- It refuses to free or resize a pointer it did not hand out (a local, a global, another allocator's memory, a block that
  was already freed, or a claimed size larger than the block): the call is reported with `assert` as an invalid pointer and
  returns null, and nothing reaches `free`. With `ENABLE_ASSERTS = false` the report is off and the pointer is still left alone.
- Where the C allocator backs it (every target but x64 outside iOS, and Nintendo Switch 2), `.IS_THIS_YOURS` is available on macOS and iOS only, answered with `malloc_zone_from_ptr`; other systems have no check that is safe for any pointer, so the capability is not advertised.

```jai
memory := cast(*u8) allocator_proc(.ALLOCATE, 16, 0, null, null);
memory[0] = 42;
assert(memory[0] == 42);
allocator_proc(.FREE, 0, 16, memory, null);
```

## Import

```jai
#import "Default_Allocator";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `ENABLE_ASSERTS` | `true` | Checks the allocator's internal invariants. |
| `ENABLE_VALIDATE_ARGS` | `true` | Checks the arguments of its procedures. |

## Types

| Name | Summary |
| --- | --- |
| `SYSTEM_INFO` | The page size and allocation granularity fields of the Windows `SYSTEM_INFO` record, with the rest as padding. |

## Constants

| Name | Summary |
| --- | --- |
| `allocator` | The default heap as an `Allocator`. |

## Procedures

| Name | Summary |
| --- | --- |
| `allocator_proc` | The allocator procedure. |
| `finalize` | Frees every heap and every block in them, and returns the allocator to its unset-up state. |
| `global_statistics` | Returns counters for the whole allocator. |
| `heap_statistics` | Returns counters for `heap`. |
| `initialize_if_needed` | Sets the allocator up if nothing has used it yet. |
| `is_this_yours` | True if `memory` is a live allocation from `heap`. |
| `unsafe_reset` | Releases the allocator's lock whoever holds it. |
| `usable_size` | Returns how many bytes the allocation at `ptr` can hold, which can exceed what was asked for. |

---

Generated from [`stdlib/Default_Allocator/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Default_Allocator/module.jai) and its doc comments.
