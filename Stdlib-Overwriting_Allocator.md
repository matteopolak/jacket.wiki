# Overwriting_Allocator

> **API reference:** [Overwriting_Allocator on the docs site](https://jacket.matteopolak.com/api/Overwriting_Allocator) has every declaration with its signature, examples and source link.

A debugging allocator that fills memory with a recognizable byte on allocation and on free.

`get_overwriting_allocator` wraps another allocator. Use it with `push_allocator` while hunting for code that reads memory before writing it or after freeing it.

```jai
allocator := get_overwriting_allocator();
{
    push_allocator(allocator);
    bytes := cast(*u8) alloc(4);
    assert(bytes[0] == 0xcd);
    free(bytes);
}
```

## Import

```jai
#import "Overwriting_Allocator";
```

## Types

| Name | Summary |
| --- | --- |
| `Overwriting_Allocator` | The state of an overwriting allocator: the allocator it wraps, a record of live allocations and the fill byte. |

## Procedures

| Name | Summary |
| --- | --- |
| `get_overwriting_allocator` | Returns an allocator that wraps `base_allocator` (the current allocator when unset) and fills memory with `overwrite_byte` when it is allocated and again when it is freed, so reads of uninitialized... |

---

Generated from [`stdlib/Overwriting_Allocator/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Overwriting_Allocator/module.jai) and its doc comments. Fix the source, not this page.
