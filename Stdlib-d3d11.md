# d3d11

> **API reference:** [d3d11 on the docs site](https://jacket.matteopolak.com/api/d3d11) has every declaration with its signature, examples and source link.

Bindings to Direct3D 11. `D3D11CreateDevice` creates a device and its immediate context; the interfaces
are COM structs.

The debug-layer interfaces of `d3d11sdklayers.h` (`ID3D11Debug`, `ID3D11InfoQueue` and the rest) are left out unless
the import asks for them: `#import "d3d11"()(INCLUDE_DEBUG_BINDINGS = true)`.

## Import

```jai
#import "d3d11";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `INCLUDE_DEBUG_BINDINGS` | `false` | Includes the debug-layer interfaces, their enums and constants. |

## Types

| Name | Summary |
| --- | --- |
| `D3D11_CBUFFER_TYPE` | These are defined as version-neutral in d3dcommon.h |

The docs site also lists 1301 declarations that have no description.

---

Generated from [`stdlib/d3d11/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/d3d11/module.jai) and its doc comments.
