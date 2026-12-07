# Extensions/Frame_Arena

> **API reference:** [Extensions/Frame_Arena on the docs site](https://jacket.matteopolak.com/api/Extensions/Frame_Arena) has every declaration with its signature, examples and source link.

Arenas for per-frame data: a fixed block of memory that allocation walks through and `reset` rewinds.

A `Frame_Arena` suits data that lives for one frame of a loop (a game frame, a request, a render pass): allocate as
freely as needed, then `reset` and everything is free again. A `Double_Frame_Arena` pairs two of them and swaps on
`next_frame`, so what the previous frame built stays valid for the whole current frame. Allocation is a pointer bump;
when the block is full it returns null. Neither arena locks: use one per thread.

`Pool` and `Flat_Pool` also bump-allocate, but a pool grows without limit or asserts when its address range runs out.
An arena has a fixed capacity, reports its high-water mark so you can size it, and never touches the system after setup.

```jai
#import "Extensions/Frame_Arena";

arena: Frame_Arena;
assert(init(*arena, 64 * 1024));
defer fini(*arena);

for frame: 0..2 {
    context.allocator = as_allocator(*arena);
    names: [..] string;
    array_add(*names, "scratch");
    assert(names.count == 1);
    reset(*arena); // frees everything this frame allocated
}
```

## Import

```jai
#import "Extensions/Frame_Arena";
```

## Types

| Name | Summary |
| --- | --- |
| `Double_Frame_Arena` | Two arenas used in turns: allocate in the current one, and read what the previous frame left in the other. |
| `Frame_Arena` | A fixed block of memory handed out by bumping a cursor. |
| `Frame_Arena_Statistics` | What an arena holds right now. |

## Constants

| Name | Summary |
| --- | --- |
| `CAPS_VERSION_STRING` | The name the module reports for its allocator. |

## Procedures

| Name | Summary |
| --- | --- |
| `allocate` | Returns `size` bytes aligned to `alignment`, a power of two, or null when the arena is full. |
| `as_allocator` | The arena as an allocator for `context.allocator`. |
| `current` | The arena new allocations come from. |
| `double_frame_arena_proc` | The `Allocator_Proc` of a `Double_Frame_Arena`. |
| `fini` | Returns the block taken by `init`. |
| `frame_arena_proc` | The `Allocator_Proc` of a `Frame_Arena`. |
| `init` | Takes `capacity` bytes from `backing`, which `fini` gives back. |
| `init_in_memory` | Uses `memory`, which the caller keeps owning, as the arena's block. |
| `next_frame` | Ends the frame: the arena of the frame before is emptied and becomes current, and this frame's data becomes the previous frame's. |
| `owns` | Whether `memory` lies in the part of the arena allocated so far. |
| `previous` | The arena of the frame before, still holding that frame's data. |
| `reset` | Starts a new frame: every allocation becomes free and its memory is reused from the start. |
| `resize` | Changes a block's size, keeping its contents up to the smaller size. |
| `statistics` | The arena's capacity, use and frame count. |

---

Generated from [`stdlib/Extensions/Frame_Arena/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Frame_Arena/module.jai) and its doc comments. Fix the source, not this page.
