# Extensions/Allocators

> **API reference:** [Extensions/Allocators on the docs site](https://jacket.matteopolak.com/api/Extensions/Allocators) has every declaration with its signature, examples and source link.

Allocators for memory you size yourself: per-frame arenas, a stack, a constant-time general allocator, and mimalloc.

- `Frame_Arena` and `Double_Frame_Arena` hand out a fixed block by bumping a cursor, and `reset` rewinds it, so data
  that lives for one frame of a loop costs a pointer move. A double arena keeps the previous frame's data valid for the
  whole current frame.
- `Stack_Allocator` is last in, first out: `mark` and `rewind` free everything allocated since a point in one step.
- `Tlsf` is a two-level segregated fit allocator over pools you give it: allocation and `free` take constant time,
  whatever the pool holds, and it never calls the system after setup.
- `mimalloc_allocator` is the mimalloc C library as a `context.allocator` (macOS and Linux only), and `make_heap`
  creates a private heap that one `free` releases.

The first three have a fixed capacity: when it is used up, allocation returns null. None locks, except a `Tlsf` made
with `thread_safe`: use one arena or stack per thread. Each is set up with `init` (memory from a backing allocator) or
`init_in_memory` (memory you own), reads back its use with `statistics`, and is handed to `context.allocator` with
`as_allocator`. `free` gives back what `init` took.

```jai
#import "Extensions/Allocators";

arena: Frame_Arena;
assert(init(*arena, 64 * 1024));
defer free(*arena);

for frame: 0..2 {
    context.allocator = as_allocator(*arena);
    names: [..] string;
    array_add(*names, "scratch");
    assert(names.count == 1);
    reset(*arena); // frees everything this frame allocated
}
```

```jai
#import "Extensions/Allocators";

tlsf: Tlsf;
assert(init(*tlsf, 1024 * 1024));
defer free(*tlsf);

context.allocator = as_allocator(*tlsf);
numbers := NewArray(100, int);
assert(numbers.count == 100);
array_free(numbers);
```

## Import

```jai
#import "Extensions/Allocators";
```

## Types

| Name | Summary |
| --- | --- |
| `Double_Frame_Arena` | Two arenas used in turns: allocate in the current one, and read what the previous frame left in the other. |
| `Frame_Arena` | A fixed block of memory handed out by bumping a cursor. |
| `Frame_Arena_Statistics` | What an arena holds right now. |
| `Stack_Allocator` | The state of a stack allocator. |
| `Stack_Mark` | A point in the stack to `rewind` to. |
| `Stack_Statistics` | What a stack holds right now. |
| `Tlsf` | The allocator's state. |
| `Tlsf_Pool` | One pool of memory a `Tlsf` manages. |
| `Tlsf_Statistics` | Block counts and sizes of a `Tlsf`, in bytes of block (headers included). |

## Constants

| Name | Summary |
| --- | --- |
| `BLOCK_ALIGNMENT` | The alignment of every block, and the granularity of block sizes. |
| `MAX_POOLS` | The most pools one `Tlsf` can manage. |
| `mimalloc_allocator` | Allocates from the calling thread's own heap and may be used from every thread. |

## Procedures

| Name | Summary |
| --- | --- |
| `add_pool` | Gives the `Tlsf` another range of memory to allocate from. |
| `allocate` | Returns `size` bytes aligned to `alignment`, a power of two, or null when the arena is full. |
| `allocate_aligned` | Like `allocate`, with the block aligned to `alignment`, a power of two. |
| `allocation_size` | The bytes a block from `allocate` can hold: at least what was asked for. |
| `as_allocator` | The arena as an allocator for `context.allocator`. |
| `check` | Checks the pools and the free tables for corruption: block sizes, neighbour links, merged neighbours and that every free block is filed under its size. |
| `collect` | Returns unused memory to the operating system now instead of when mimalloc decides to. |
| `current` | The arena new allocations come from. |
| `double_frame_arena_proc` | The `Allocator_Proc` of a `Double_Frame_Arena`. |
| `frame_arena_proc` | The `Allocator_Proc` of a `Frame_Arena`. |
| `free` | Returns the block taken by `init`. |
| `init` | Takes `capacity` bytes from `backing`, which `free` gives back. |
| `init_in_memory` | Uses `memory`, which the caller keeps owning, as the arena's block. |
| `make_heap` | Creates a heap whose allocations `free` frees together. |
| `mark` | Notes the current position so `rewind` can return to it. |
| `mimalloc_proc` | The `Allocator_Proc` of mimalloc: use it as `Allocator.{ mimalloc_proc, null }` or with a heap from `make_heap`. |
| `next_frame` | Ends the frame: the arena of the frame before is emptied and becomes current, and this frame's data becomes the previous frame's. |
| `owns` | Whether `memory` lies in the part of the arena allocated so far. |
| `previous` | The arena of the frame before, still holding that frame's data. |
| `reset` | Starts a new frame: every allocation becomes free and its memory is reused from the start. |
| `resize` | Changes a block's size, keeping its contents up to the smaller size. |
| `rewind` | Frees every block allocated after `point`, whether or not it was released. |
| `stack_allocator_proc` | The `Allocator_Proc` of a `Stack_Allocator`. |
| `statistics` | The arena's capacity, use and frame count. |
| `tlsf_proc` | The `Allocator_Proc` of a `Tlsf`, used as `Allocator.{ tlsf_proc, *tlsf }`. |
| `usable_size` | The number of bytes a block from this allocator can hold, at least what was requested. |

---

Generated from [`stdlib/Extensions/Allocators/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Allocators/module.jai) and its doc comments.
