# Extensions/Allocators

> **API reference:** [Extensions/Allocators on the docs site](https://jacket.matteopolak.com/api/Extensions/Allocators) has every declaration with its signature, examples and source link.

Allocators for memory you size yourself: per-frame arenas, a stack, a constant-time general allocator, pools for game
objects, an offset allocator for GPU buffers, mimalloc and rpmalloc 2.0.

- `Frame_Arena` and `Double_Frame_Arena` hand out a fixed block by bumping a cursor, and `reset` rewinds it, so data
  that lives for one frame of a loop costs a pointer move. A double arena keeps the previous frame's data valid for the
  whole current frame.
- `Stack_Allocator` is last in, first out: `mark` and `rewind` free everything allocated since a point in one step.
- `Tlsf` is a two-level segregated fit allocator over pools you give it: allocation and `free` take constant time,
  whatever the pool holds, and it never calls the system after setup.
- `Object_Pool(T)` is a fixed number of same-size slots on a free list: allocating and freeing a slot take constant time,
  nothing fragments, and an object keeps its address. Its `as_allocator` serves one size class to `context.allocator`.
- `Handle_Pool(T)` keeps items next to each other and refers to them with `Handle(T)`s instead of pointers. A handle to
  a released item is rejected rather than dangling, and a slot is retired before its generation count could wrap.
- `Offset_Allocator` divides a range such as a GPU buffer into aligned sub-ranges and returns offsets. Its bookkeeping
  is a separate table, so the range itself can be memory the CPU can not address.
- `mimalloc_allocator` is the mimalloc C library as a `context.allocator` (macOS and Linux only), and `make_heap`
  creates a private heap that one `free` releases.
- `rpmalloc2_allocator` is the rpmalloc 2.0 C library as a `context.allocator` on Linux, macOS and Windows, and an
  `Rpmalloc2_Heap` is a private heap that one `free` releases. It is not the `rpmalloc` module, which binds the older,
  patched 1.4 behind `Default_Allocator`; a program can use both.

Keep `Default_Allocator`, what `context.allocator` starts as, unless a measurement of your program says otherwise. Of
the two libraries here, choose rpmalloc 2.0 when you need Windows or the current rpmalloc, and mimalloc when its
options and `collect` matter or address space is limited, since rpmalloc 2.0 reserves it 256 MiB at a time.

All but mimalloc and rpmalloc 2.0 have a fixed capacity: when it is used up, allocation returns null (a null handle, or false, for the
pool of handles and the offset allocator). None locks, except a `Tlsf` made with `thread_safe`: use one allocator per
thread. Each is set up with `init` (memory from a backing allocator) or `init_in_memory` (memory you own), reads back
its use with `statistics`, and, where it hands out memory, is given to `context.allocator` with `as_allocator`.
`free` gives back what `init` took.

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

```jai
#import "Extensions/Allocators";

Particle :: struct {
    x, y: float32;
    life := 1.0;
}

particles: Object_Pool(Particle);
assert(init(*particles, 10000));
defer free(*particles);

spark := allocate(*particles); // set to the defaults, or null when all 10000 are in use
assert(spark != null && spark.life == 1.0);
free(*particles, spark);
```

```jai
#import "Extensions/Allocators";

enemies: Handle_Pool(s32);
assert(init(*enemies, 256));
defer free(*enemies);

boss, _ := add(*enemies, 100); // keep the handle, not a pointer
release(*enemies, boss);
assert(get(*enemies, boss) == null); // stale, not dangling
```

```jai
#import "Extensions/Allocators";

vertices: Offset_Allocator;
assert(init(*vertices, 16 * 1024 * 1024)); // a 16 MiB buffer on the GPU
defer free(*vertices);

mesh, ok := allocate(*vertices, 4096, 256);
assert(ok && mesh.offset % 256 == 0); // upload the data at `mesh.offset`
free(*vertices, mesh);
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
| `Handle_Pool_Statistics` | What a handle pool holds right now. |
| `Handle_Slot` | The slot's use count and where its item is, or, with no item, the next slot with none. |
| `Offset_Allocator` | Divides a range of `size` bytes, such as a vertex, uniform or staging buffer on the GPU, into sub-ranges and hands out their offsets. |
| `Offset_Block` | The bookkeeping for one stretch of the range. |
| `Offset_Range` | A live allocation, as `allocate` returns it. |
| `Offset_Statistics` | What an offset allocator holds right now. |
| `Pool_Statistics` | What a pool holds right now. |
| `Rpmalloc2_Heap` | A private heap: `free` releases every block allocated from it at once. |
| `Rpmalloc2_Statistics` | What the library counts for the whole process. |
| `Slot_Pool` | The state behind an `Object_Pool`. |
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
| `rpmalloc2_allocator` | rpmalloc 2.0 as a `context.allocator`: each thread allocates from its own heap without locking and may free any block. |

## Procedures

| Name | Summary |
| --- | --- |
| `add` | Stores `value` and returns a handle to it and a pointer for filling it in. |
| `add_pool` | Gives the `Tlsf` another range of memory to allocate from. |
| `allocate` | Returns `size` bytes aligned to `alignment`, a power of two, or null when the arena is full. |
| `allocate_aligned` | Like `allocate`, with the block aligned to `alignment`, a power of two. |
| `allocation_size` | The bytes a block from `allocate` can hold: at least what was asked for. |
| `as_allocator` | The arena as an allocator for `context.allocator`. |
| `check` | Checks the pools and the free tables for corruption: block sizes, neighbour links, merged neighbours and that every free block is filed under its size. |
| `collect` | Returns unused memory to the operating system now instead of when mimalloc decides to. |
| `contains` | Whether `handle` refers to an item now. |
| `current` | The arena new allocations come from. |
| `double_frame_arena_proc` | The `Allocator_Proc` of a `Double_Frame_Arena`. |
| `frame_arena_proc` | The `Allocator_Proc` of a `Frame_Arena`. |
| `free` | Returns the block taken by `init`. |
| `get` | The item `handle` refers to, or null when the handle is null, was released, or came from another pool. |
| `handle_at` | The handle of the item at `position` in `items`, from 0 up to but not including `statistics(pool).count`. |
| `init` | Takes `capacity` bytes from `backing`, which `free` gives back. |
| `init_in_memory` | Uses `memory`, which the caller keeps owning, as the arena's block. |
| `is_null` | Whether `handle` is the null handle, the zeroed one that `add` returns when the pool is full. |
| `items` | The live items as a slice, for `for items(*pool)`. |
| `make_heap` | Creates a heap whose allocations `free` frees together. |
| `mark` | Notes the current position so `rewind` can return to it. |
| `mimalloc_proc` | The `Allocator_Proc` of mimalloc: use it as `Allocator.{ mimalloc_proc, null }` or with a heap from `make_heap`. |
| `next_frame` | Ends the frame: the arena of the frame before is emptied and becomes current, and this frame's data becomes the previous frame's. |
| `operator==` | Whether two handles are the same reference. |
| `owns` | Whether `memory` lies in the part of the arena allocated so far. |
| `previous` | The arena of the frame before, still holding that frame's data. |
| `release` | Takes an item out of the pool, moving the last item into its place, and returns whether the handle referred to one. |
| `reset` | Starts a new frame: every allocation becomes free and its memory is reused from the start. |
| `resize` | Changes a block's size, keeping its contents up to the smaller size. |
| `rewind` | Frees every block allocated after `point`, whether or not it was released. |
| `rpmalloc2_allocate_aligned` | Allocates `size` bytes aligned to `alignment`, a power of two below 256 KiB, from `heap` or from the calling thread's own heap. |
| `rpmalloc2_proc` | The `Allocator_Proc` of rpmalloc 2.0, behind `rpmalloc2_allocator` and `as_allocator` of a `Rpmalloc2_Heap`. |
| `rpmalloc2_statistics` | Reads the process-wide counters. |
| `rpmalloc2_usable_size` | The number of bytes a block from this allocator or one of its heaps can hold, at least what was requested. |
| `slot_pool_proc` | The `Allocator_Proc` of a pool's slots. |
| `stack_allocator_proc` | The `Allocator_Proc` of a `Stack_Allocator`. |
| `statistics` | The arena's capacity, use and frame count. |
| `tlsf_proc` | The `Allocator_Proc` of a `Tlsf`, used as `Allocator.{ tlsf_proc, *tlsf }`. |
| `usable_size` | The number of bytes a block from this allocator can hold, at least what was requested. |

---

Generated from [`stdlib/Extensions/Allocators/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Allocators/module.jai) and its doc comments.
