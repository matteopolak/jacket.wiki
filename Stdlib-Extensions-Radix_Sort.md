# Extensions/Radix_Sort

> **API reference:** [Extensions/Radix_Sort on the docs site](https://jacket.matteopolak.com/api/Extensions/Radix_Sort) has every declaration with its signature, examples and source link.

Sorts numbers by their bytes instead of comparing them (a radix sort): the time grows linearly with the count, and
large arrays sort several times faster than with a comparison sort.

`sort` sorts an array in place. `sorted_order` leaves the keys alone and returns their order, which `reorder` applies
to any array of the same length. Keys are integers of any size, `float32` or `float64`. Every result is stable: equal
keys keep their input order.

```jai
#import "Basic";
#import "Extensions/Radix_Sort";

scores := float64.[2.5, -1, 9];
names := string.["bo", "al", "cy"];
order := sorted_order(scores); // [1, 0, 2]
defer array_free(order);
reorder(names, order);
assert(names[0] == "al" && names[2] == "cy");
sort(scores);
assert(scores[0] == -1 && scores[2] == 9);
```

## Import

```jai
#import "Extensions/Radix_Sort";
```

## Procedures

| Name | Summary |
| --- | --- |
| `reorder` | Moves `values` into the order `order` gives, in place: the new `values[i]` is the old `values[order[i]]`. |
| `sort` | Sorts `values` from smallest to largest, in place. |
| `sorted_order` | The order that sorts `keys`, without moving them: `keys[order[0]]` is the smallest, `keys[order[1]]` the next. |

---

Generated from [`stdlib/Extensions/Radix_Sort/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Radix_Sort/module.jai) and its doc comments.
