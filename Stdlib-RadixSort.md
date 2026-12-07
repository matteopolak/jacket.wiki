# RadixSort

> **API reference:** [RadixSort on the docs site](https://jacket.matteopolak.com/api/RadixSort) has every declaration with its signature, examples and source link.

Ranks `u32`, `u64` and `float` data by radix sorting, without moving it: `sort` fills a
`RadixSort` and `rank` says which input element comes next.

```jai
values := u32.[3, 1, 2];
sorter: RadixSort;
sort(*sorter, values);
assert(values[rank(*sorter, 0)] == 1 && values[rank(*sorter, 2)] == 3);
free_resources(*sorter);
```

## Import

```jai
#import "RadixSort";
```

## Types

| Name | Summary |
| --- | --- |
| `RadixSort` | Scratch state for radix sorting, which orders the numbers in an array by their bytes rather than by comparing them. |

## Procedures

| Name | Summary |
| --- | --- |
| `free_resources` | Frees the rank tables and clears the ranks. |
| `rank` | The index in the sorted input of the `i`-th smallest element. |
| `sort` | Ranks `count` numbers at `input` from smallest to largest, or all of an array view; supports `u32`, `u64` and `float`. |

---

Generated from [`stdlib/RadixSort/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/RadixSort/module.jai) and its doc comments. Fix the source, not this page.
