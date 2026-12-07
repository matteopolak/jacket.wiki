# Extensions/Stack_Allocator

> **API reference:** [Extensions/Stack_Allocator on the docs site](https://jacket.matteopolak.com/api/Extensions/Stack_Allocator) has every declaration with its signature, examples and source link.

A last-in, first-out allocator over a fixed block of memory.

Allocation bumps a cursor and records a small header before each block; `release` of the newest block moves the
cursor back, so scoped data costs no more than a pointer move. `mark` and `rewind` free everything allocated since a
point in one step. Releasing a block that is not the newest does nothing until a later `rewind` or `reset` covers it.
When the block is full allocation returns null. It does not lock: use one stack per thread.

```jai
#import "Extensions/Stack_Allocator";

stack: Stack_Allocator;
assert(init(*stack, 16 * 1024));
defer fini(*stack);

scope := mark(*stack);
scratch := allocate(*stack, 1000);
assert(scratch != null);
rewind(*stack, scope); // scratch is gone
```

## Import

```jai
#import "Extensions/Stack_Allocator";
```

## Types

| Name | Summary |
| --- | --- |
| `Stack_Allocator` | The state of a stack allocator. |
| `Stack_Mark` | A point in the stack to `rewind` to. |
| `Stack_Statistics` | What a stack holds right now. |

## Constants

| Name | Summary |
| --- | --- |
| `CAPS_VERSION_STRING` | The name the module reports for its allocator. |

## Procedures

| Name | Summary |
| --- | --- |
| `allocate` | Returns `size` bytes aligned to `alignment`, a power of two, or null when the stack is full. |
| `as_allocator` | The stack as an allocator for `context.allocator`. |
| `fini` | Returns the block taken by `init`. |
| `init` | Takes `capacity` bytes from `backing`, which `fini` gives back. |
| `init_in_memory` | Uses `memory`, which the caller keeps owning, as the stack's block. |
| `mark` | Notes the current position so `rewind` can return to it. |
| `owns` | Whether `memory` lies in the part of the stack in use. |
| `release` | Frees a block. |
| `reset` | Frees everything. |
| `resize` | Changes a block's size, keeping its contents up to the smaller size. |
| `rewind` | Frees every block allocated after `point`, whether or not it was released. |
| `stack_allocator_proc` | The `Allocator_Proc` of a `Stack_Allocator`. |
| `statistics` | The stack's capacity and use. |

---

Generated from [`stdlib/Extensions/Stack_Allocator/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Stack_Allocator/module.jai) and its doc comments. Fix the source, not this page.
