# rpmalloc

> **API reference:** [rpmalloc on the docs site](https://jacket.matteopolak.com/api/rpmalloc) has every declaration with its signature, examples and source link.

A general-purpose allocator for programs that allocate from many threads, with per-thread caches and separate heaps.

Use `rpmalloc_allocator_proc` as the `Allocator` procedure: its `.STARTUP` and `.SHUTDOWN` modes set the allocator up and
tear it down, and `.THREAD_START` and `.THREAD_STOP` do the same for each thread. `rpaligned_alloc` and `rpfree` allocate and
free directly. `heap_acquire` gives a separate heap that `heap_free_all` empties in one call.

Every import with the same module parameters shares one allocator, and imports with different parameters get separate
ones. The parameters turn on statistics, the caches and argument checks; with `USE_RAW := true` the allocator keeps the
C types.

## Import

```jai
#import "rpmalloc";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `HEAP_ARRAY_SIZE` | `47` | The size of the table of heaps that threads share. |
| `DEFAULT_SPAN_MAP_COUNT` | `64` | How many spans are mapped at a time. |
| `GLOBAL_CACHE_MULTIPLIER` | `8` | How many times larger the global cache is than a thread cache. |
| `ENABLE_THREAD_CACHE` | `true` | Keeps freed spans in a cache for each thread. |
| `ENABLE_GLOBAL_CACHE` | `true` | Keeps freed spans in a cache that threads share. Needs the thread cache. |
| `ENABLE_STATISTICS` | `true` | Counts allocations and mapped memory. |
| `ENABLE_ASSERTS` | `true` | Checks the allocator's internal invariants. |
| `ENABLE_VALIDATE_ARGS` | `true` | Checks the arguments of its procedures. |
| `LINUX_FREE_ADVICE` | `.DONTNEED` | The advice given to Linux when pages are freed. |
| `CONFIGURABLE` | `false` | Lets the allocator be configured when it is initialized. |
| `ENABLE_ADAPTIVE_THREAD_CACHE` | `false` | Sizes each thread's cache from how the thread allocates. Needs the thread cache. |
| `LINUX_HUGE_PAGES` | `false` | Asks Linux for transparent huge pages. |
| `USE_RAW` | `false` | Binds the C interface with `size_t` and the C types as the header writes them, not `s64`. |
| `DISABLE_UNMAP` | `false` | Never returns memory to the OS. Needs the global and unlimited caches. |
| `ENABLE_UNLIMITED_CACHE` | `false` | Lets the caches grow without a limit. Needs the global cache. |

## Types

| Name | Summary |
| --- | --- |
| `Heap` | The allocator's heap record. |

## Procedures

| Name | Summary |
| --- | --- |
| `heap_acquire` | Returns a new heap, or null when the allocator is not set up or no heap can be created. |
| `heap_alloc` | Returns a block of at least `size` bytes from `heap`, or null when `heap` is null, `size` is negative or too large, or the allocation fails. |
| `heap_free` | Frees the block at `ptr`. |
| `heap_free_all` | Frees every block allocated from `heap`. |
| `heap_is_this_yours` | Returns whether `memory` lies in a span of `heap`'s current size-class lists or its large-block list. |
| `heap_release` | Releases `heap`, which `heap_acquire` returned. |
| `is_in_span` | Returns whether `memory` lies within `span`. |
| `rpaligned_alloc` | Returns a block of `size` bytes aligned to `alignment`, or null when the request is invalid or the allocation fails. |
| `rpfree` | Frees the block at `ptr`, which the allocator returned. |
| `rpmalloc_allocator_proc` | The allocator procedure, for an `Allocator`. |
| `rpmalloc_heap_free` | Frees the block at `ptr` that belongs to `heap`. |
| `usable_size` | Returns the usable size in bytes of the block at `ptr`. |

---

Generated from [`stdlib/rpmalloc/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/rpmalloc/module.jai) and its doc comments. Fix the source, not this page.
