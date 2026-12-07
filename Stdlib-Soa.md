# Soa

> **API reference:** [Soa on the docs site](https://jacket.matteopolak.com/api/Soa) has every declaration with its signature, examples and source link.

Fixed-size arrays of structs stored as one array per member: `Soa(T, N)`.

```jai
Point :: struct {
    x: float;
    y: float;
}
points: Soa(Point, 4);
points.x[0] = 1;
points.y[0] = 2;
assert(points.y[0] == 2);
```

## Import

```jai
#import "Soa";
```

## Procedures

| Name | Summary |
| --- | --- |
| `for_expansion` | Lets a `Soa` be used in a `for` loop over its `N` elements; `it` is a copy of the element and `it_index` its index. |

---

Generated from [`stdlib/Soa/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Soa/module.jai) and its doc comments. Fix the source, not this page.
