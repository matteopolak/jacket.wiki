# Pool

> **API reference:** [Pool on the docs site](https://jacket.matteopolak.com/api/Pool) has every declaration with its signature, examples and source link.

A bump allocator over blocks of memory that are reused or freed all together.

Allocation is cheap and there is no per-item free: you `reset` the pool to take everything back at once. Use it for data
that lives and dies together.

```jai
pool: Pool;
defer release(*pool);
values := cast(*int) get(*pool, 4 * size_of(int));
for 0..3 values[it] = it * it;
assert(values[3] == 9);
reset(*pool);
```

## Import

```jai
#import "Pool";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `USE_UNMAPPING_ALLOCATOR` | `false` | Gets blocks from the `Unmapping_Allocator`, which returns them to the OS when the pool is reset. |

## Types

| Name | Summary |
| --- | --- |
| `Pool` | A bump allocator that hands out memory from large blocks and frees it all at once. |

## Constants

| Name | Summary |
| --- | --- |
| `POOL_BUCKET_SIZE_DEFAULT` | The size in bytes of the blocks a pool allocates when none is given. |
| `POOL_OVERSIZED_SIZE_DEFAULT` | The size from which an allocation gets a block of its own, when none is given. |

## Procedures

| Name | Summary |
| --- | --- |
| `calculate_used_memory` | How much the pool has handed out: the bytes used in ordinary blocks (including their headers and alignment padding) and the number of oversized blocks. |
| `get` | Returns `nbytes` bytes aligned to the pool's alignment, or `null` when the underlying allocator fails or the size is too large to represent. |
| `pool_allocator_proc` | The `Allocator_Proc` for a pool: use it as `Allocator.{ pool_allocator_proc, *pool }`. |
| `release` | Resets the pool and frees all its blocks through `block_allocator`. |
| `reset` | Gives all memory back to the pool: oversized blocks are freed, ordinary blocks are kept for reuse (or freed too, with `free_memblocks_on_reset`). |
| `set_allocators` | Chooses the allocator the pool takes its blocks from: `block_allocator` if given, else `context.allocator`. |

---

Generated from [`stdlib/Pool/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Pool/module.jai) and its doc comments. Fix the source, not this page.
