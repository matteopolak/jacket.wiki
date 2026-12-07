# Sloppy_Math

> **API reference:** [Sloppy_Math on the docs site](https://jacket.matteopolak.com/api/Sloppy_Math) has every declaration with its signature, examples and source link.

Approximate float comparison and the numeric limits of a type.

```jai
assert(values_are_close(0.1 + 0.2, 0.3));
assert(max_of_type(u8) == 255);
```

## Import

```jai
#import "Sloppy_Math";
```

## Procedures

| Name | Summary |
| --- | --- |
| `max_of_type` | The largest finite value of the numeric type `T`: `255` for `u8`, `Math.FLOAT32_MAX` for `float32`. |
| `min_of_type` | The smallest value of the numeric type `T`: the lowest integer, so `-128` for `s8` and `0` for any unsigned type. |
| `values_are_close` | True when `f0` and `f1` differ by at most `epsilon` (`0.0001` unless given). |

---

Generated from [`stdlib/Sloppy_Math/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Sloppy_Math/module.jai) and its doc comments. Fix the source, not this page.
