# d3d12

> **API reference:** [d3d12 on the docs site](https://jacket.matteopolak.com/api/d3d12) has every declaration with its signature, examples and source link.

Bindings to Direct3D 12. `D3D12CreateDevice` creates a device; the interfaces are COM structs.

The debug-layer interfaces are always included. `#import "d3d12"()(INCLUDE_DEBUG_BINDINGS = true)` is accepted.

## Import

```jai
#import "d3d12";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `INCLUDE_DEBUG_BINDINGS` | `false` | Accepted so a program written for another binding of this API imports unchanged. The debug-layer interfaces are always present. |

The docs site also lists 1518 declarations that have no description.

---

Generated from [`stdlib/d3d12/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/d3d12/module.jai) and its doc comments.
