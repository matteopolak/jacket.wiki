# Float16

> **API reference:** [Float16 on the docs site](https://jacket.matteopolak.com/api/Float16) has every declaration with its signature, examples and source link.

Conversion to the built-in `float16`.

`Float16` is `float16`, the IEEE half-precision type: `cast(float16) x` rounds to the nearest half and a half widens to `float32` without a cast. `float32_to_float16` is that cast under its usual name. Halves have about three decimal digits and top out at 65504.

```jai
half := float32_to_float16(1.5);
back: float32 = half;
assert(back == 1.5);
```

## Import

```jai
#import "Float16";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `ASSERT_ON_OVERFLOW` | `false` | Fails an assert when a finite value is too large for a half, instead of making it infinity. |

## Types

| Name | Summary |
| --- | --- |
| `Float16` | The built-in `float16`. |

## Procedures

| Name | Summary |
| --- | --- |
| `float32_to_float16` | Converts a `float32` to the nearest half, rounding ties to even, as `cast(Float16)` does. |

---

Generated from [`stdlib/Float16/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Float16/module.jai) and its doc comments. Fix the source, not this page.
