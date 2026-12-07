# Deep_Copy

> **API reference:** [Deep_Copy on the docs site](https://jacket.matteopolak.com/api/Deep_Copy) has every declaration with its signature, examples and source link.

Deep copies of values and the data they point to, with `Deep_Copy`.

```jai
n: s64 = 5;
copy := Deep_Copy(*n, .{});
assert(copy != *n && copy.* == 5);
```

## Import

```jai
#import "Deep_Copy";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `DC_DEBUG` | `false` | Tracks the depth of each copy, for debugging `Deep_Copy` itself. |
| `DEBUG_PRINT` | `false` | With `DC_DEBUG`, prints every value the copy visits. |

## Types

| Name | Summary |
| --- | --- |
| `Deep_Copy_Config` | Options for `Deep_Copy`: a proc to rewrite every string it copies, and whether to follow pointers to structs. |
| `Pointer_Map` | Remembers which source pointers were already copied, so shared and cyclic data is copied once. |

## Procedures

| Name | Summary |
| --- | --- |
| `Deep_Copy` | Copies `value` and everything it points to, and returns the copy (null for null). |

---

Generated from [`stdlib/Deep_Copy/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Deep_Copy/module.jai) and its doc comments. Fix the source, not this page.
