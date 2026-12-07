# Flat_Pool

> **API reference:** [Flat_Pool on the docs site](https://jacket.matteopolak.com/api/Flat_Pool) has every declaration with its signature, examples and source link.

A bump allocator over one contiguous range of reserved address space.

Use it when allocations never move and everything is dropped together: `get` hands out memory, `reset` takes it all back.

```jai,skip_on(wasm)
pool: Flat_Pool;
defer fini(*pool);
list := cast(*u8) get(*pool, 100);
list[99] = 1;
assert(list[99] == 1);
```

## Import

```jai
#import "Flat_Pool";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `DEFAULT_VIRTUAL_MEMORY_RESERVE` | `256 * 1024 * 1024` | The address space a pool reserves when `init` is not given a size, in bytes. |
| `OVERWRITE_ALL_POOLS_ON_RESET` | `false` | Fills reset memory with `0xcc` for every pool. |

## Types

| Name | Summary |
| --- | --- |
| `Flat_Pool` | A bump allocator over one contiguous range of reserved address space, committed page by page as it is used. |

## Procedures

| Name | Summary |
| --- | --- |
| `fini` | Gives the pool's whole address range back to the system. |
| `flat_pool_allocator_proc` | The `Allocator_Proc` for a flat pool: use it as `Allocator.{ flat_pool_allocator_proc, *pool }`. |
| `get` | Returns `nbytes` bytes from the pool, aligned to its alignment. |
| `init` | Reserves `reserve` bytes of address space for the pool (256 MiB by default) and sets it up. |
| `reset` | Rewinds the pool to the start, keeping its committed pages for reuse. |

---

Generated from [`stdlib/Flat_Pool/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Flat_Pool/module.jai) and its doc comments. Fix the source, not this page.
