# Extensions/Mimalloc

> **API reference:** [Extensions/Mimalloc on the docs site](https://jacket.matteopolak.com/api/Extensions/Mimalloc) has every declaration with its signature, examples and source link.

mimalloc as a `context.allocator`.

Binds the mimalloc C library (pinned in `tools/native/native-libs.json`, built into `target/native-libs`) on macOS
and Linux. `mimalloc_allocator` allocates from the calling thread's heap; `make_heap` creates a separate heap that
`release_heap` frees in one call.

```jai
#import "Extensions/Mimalloc";

context.allocator = mimalloc_allocator;
numbers := NewArray(100, int);
assert(numbers.count == 100);
array_free(numbers);
```

## Import

```jai
#import "Extensions/Mimalloc";
```

## Constants

| Name | Summary |
| --- | --- |
| `CAPS_VERSION_STRING` | The name the module reports for its allocator. |
| `mimalloc_allocator` | Allocates from the calling thread's own heap and may be used from every thread. |

## Procedures

| Name | Summary |
| --- | --- |
| `allocate_aligned` | Allocates `size` bytes aligned to `alignment`, a power of two. |
| `collect` | Returns unused memory to the operating system now instead of when mimalloc decides to. |
| `make_heap` | Creates a heap whose allocations `release_heap` frees together. |
| `mimalloc_proc` | The `Allocator_Proc` of mimalloc: use it as `Allocator.{ mimalloc_proc, null }` or with a heap from `make_heap`. |
| `release_heap` | Frees every block of a heap made by `make_heap`. |
| `usable_size` | The number of bytes a block from this allocator can hold, at least what was requested. |

---

Generated from [`stdlib/Extensions/Mimalloc/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Mimalloc/module.jai) and its doc comments. Fix the source, not this page.
