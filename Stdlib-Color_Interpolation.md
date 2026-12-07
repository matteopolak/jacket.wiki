# Color_Interpolation

> **API reference:** [Color_Interpolation on the docs site](https://jacket.matteopolak.com/api/Color_Interpolation) has every declaration with its signature, examples and source link.

Converts colors between red, green, blue and hue, saturation, value.

```jai
#import "Math";
assert(hsv_to_rgb(xyz(120, 1, 1)) == xyz(0, 1, 0));
assert(rgb_to_hsv(xyz(1, 0, 0)) == xyz(0, 1, 1));
```

## Import

```jai
#import "Color_Interpolation";
```

## Procedures

| Name | Summary |
| --- | --- |
| `hsv_to_rgb` | Converts hue in degrees, saturation and value (both in [0, 1]) to red, green, blue. |
| `rgb_to_hsv` | Converts a red, green, blue color (channels in [0, 1]) to hue in degrees [0, 360), saturation and value in [0, 1]. |

---

Generated from [`stdlib/Color_Interpolation/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Color_Interpolation/module.jai) and its doc comments. Fix the source, not this page.
