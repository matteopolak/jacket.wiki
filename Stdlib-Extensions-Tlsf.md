# Extensions/Tlsf

> **API reference:** [Extensions/Tlsf on the docs site](https://jacket.matteopolak.com/api/Extensions/Tlsf) has every declaration with its signature, examples and source link.

A two-level segregated fit allocator: allocation and free take constant time, whatever the pool holds.

A `Tlsf` manages one or more fixed pools of memory, either handed to `init_in_memory` or taken from a backing
allocator by `init`. Free blocks are filed by size in a two-level table, so a request finds a suitable block with two
bit scans, and freed neighbours merge at once. It never calls the system after setup, which makes its timing steady;
the price is a 16-byte header per allocation and a fixed capacity: when no block fits, allocation returns null.
Blocks are 16-byte aligned.

```jai
#import "Extensions/Tlsf";

tlsf: Tlsf;
assert(init(*tlsf, 1024 * 1024));
defer fini(*tlsf);

context.allocator = as_allocator(*tlsf);
numbers := NewArray(100, int);
assert(numbers.count == 100);
array_free(numbers);
```

## Import

```jai
#import "Extensions/Tlsf";
```

## Types

| Name | Summary |
| --- | --- |
| `Tlsf` | The allocator's state. |
| `Tlsf_Pool` | One pool of memory a `Tlsf` manages. |
| `Tlsf_Statistics` | Block counts and sizes of a `Tlsf`, in bytes of block (headers included). |

## Constants

| Name | Summary |
| --- | --- |
| `BLOCK_ALIGNMENT` | The alignment of every block, and the granularity of block sizes. |
| `CAPS_VERSION_STRING` | The name the module reports for its allocator. |
| `MAX_POOLS` | The most pools one `Tlsf` can manage. |

## Procedures

| Name | Summary |
| --- | --- |
| `add_pool` | Gives the `Tlsf` another range of memory to allocate from. |
| `allocate` | Returns a block of at least `size` bytes, aligned to 16, or null when no free block is big enough. |
| `allocate_aligned` | Like `allocate`, with the block aligned to `alignment`, a power of two. |
| `allocation_size` | The bytes a block from `allocate` can hold: at least what was asked for. |
| `as_allocator` | This `Tlsf` as an allocator for `context.allocator`. |
| `check` | Checks the pools and the free tables for corruption: block sizes, neighbour links, merged neighbours and that every free block is filed under its size. |
| `fini` | Forgets every pool and returns the memory `init` took from its backing allocator. |
| `init` | Sets up a pool of `bytes` taken from `backing`, which `fini` gives back. |
| `init_in_memory` | Sets up a pool inside `memory`, which the caller keeps owning and must not touch while the `Tlsf` uses it. |
| `owns` | Whether `memory` lies inside one of the pools. |
| `release` | Makes a block free again, merging it with free neighbours. |
| `resize` | Changes a block's size to `new_size`, keeping its contents up to the smaller size. |
| `statistics` | Counts the blocks and bytes of the pools by walking them. |
| `tlsf_proc` | The `Allocator_Proc` of a `Tlsf`, used as `Allocator.{ tlsf_proc, *tlsf }`. |

---

Generated from [`stdlib/Extensions/Tlsf/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Tlsf/module.jai) and its doc comments. Fix the source, not this page.
