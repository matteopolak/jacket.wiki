# Xar

> **API reference:** [Xar on the docs site](https://jacket.matteopolak.com/api/Xar) has every declaration with its signature, examples and source link.

A growable array whose elements never move, so pointers to them stay valid while you add more.

- `Xar` is the type; `xar_add` appends and `xar_reset` frees.
- `array.count` counts, and `for` walks it in order.
- `quick_sort` sorts it.

```jai
array: Xar(int, 2, 8);
first := xar_add(*array, 10);
for 1..20 xar_add(*array, it * 10);

assert(array.count == 21 && first.* == 10);
for array if it_index == 5 assert(it == 50);
xar_reset(*array);
```

## Import

```jai
#import "Xar";
```

## Procedures

| Name | Summary |
| --- | --- |
| `for_expansion` | Makes a `Xar` work in a `for` loop: `it` is the element (a pointer with `for *`) and `it_index` its index. |
| `quick_sort` | Sorts in place with a three-way comparator (negative, zero or positive). |
| `xar_add` | Appends `el` and returns a pointer to the stored copy, or `null` if a chunk could not be allocated. |
| `xar_reset` | Frees every chunk and empties the array, so it can be used again. |

---

Generated from [`stdlib/Xar/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Xar/module.jai) and its doc comments. Fix the source, not this page.
