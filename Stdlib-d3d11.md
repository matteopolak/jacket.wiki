# d3d11

> **API reference:** [d3d11 on the docs site](https://jacket.matteopolak.com/api/d3d11) has every declaration with its signature, examples and source link.

Bindings to Direct3D 11. `D3D11CreateDevice` creates a device and its immediate context; the interfaces
are COM structs.

Turn on `INCLUDE_DEBUG_BINDINGS` to add the debug-layer interfaces.

## Import

```jai
#import "d3d11";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `INCLUDE_DEBUG_BINDINGS` | `false` | Includes the debug-layer interfaces. |

## Types

| Name | Summary |
| --- | --- |
| `D3D11_CBUFFER_TYPE` | These are defined as version-neutral in d3dcommon.h |

The docs site also lists 1302 declarations that have no description.

---

Generated from [`stdlib/d3d11/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/d3d11/module.jai) and its doc comments. Fix the source, not this page.
