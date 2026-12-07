# Unmapping_Allocator

> **API reference:** [Unmapping_Allocator on the docs site](https://jacket.matteopolak.com/api/Unmapping_Allocator) has every declaration with its signature, examples and source link.

A debugging allocator that turns use-after-free and buffer overruns into immediate crashes by giving each allocation its own pages.

Make one with `get_unmapping_allocator` and use it with `push_allocator` around the code you suspect. Needs a system with virtual memory: macOS, Linux, Android or Windows.

```jai
allocator := get_unmapping_allocator();
{
    push_allocator(allocator);
    bytes := cast(*u8) alloc(8);
    bytes[7] = 1;
    free(bytes);
}
deinit_unmapping_allocator(allocator);
```

## Import

```jai
#import "Unmapping_Allocator";
```

## Types

| Name | Summary |
| --- | --- |
| `Unmapping_Allocator` | The state of an unmapping allocator: a record of live allocations and a lock. |

## Procedures

| Name | Summary |
| --- | --- |
| `deinit_unmapping_allocator` | Frees an allocator made by `get_unmapping_allocator`, along with its records. |
| `get_unmapping_allocator` | Returns an allocator, backed by the current one for its records, that gives every allocation its own pages. |
| `unmapping_allocator_proc` | The allocator procedure; use it through the `Allocator` from `get_unmapping_allocator`. |

---

Generated from [`stdlib/Unmapping_Allocator/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Unmapping_Allocator/module.jai) and its doc comments. Fix the source, not this page.
