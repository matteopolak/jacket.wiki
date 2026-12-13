# d3d12

> **API reference:** [d3d12 on the docs site](https://jacket.matteopolak.com/api/d3d12) has every declaration with its signature, examples and source link.

Bindings to Direct3D 12. `D3D12CreateDevice` creates a device; the interfaces are COM structs.

The debug-layer interfaces of `d3d12sdklayers.h` (`ID3D12Debug`, `ID3D12InfoQueue` and the rest) are left out unless
the import asks for them: `#import "d3d12"()(INCLUDE_DEBUG_BINDINGS = true)`.

## Import

```jai
#import "d3d12";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `INCLUDE_DEBUG_BINDINGS` | `false` | Includes the debug-layer interfaces, their enums and constants. |

The docs site also lists 1374 declarations that have no description.

---

Generated from [`stdlib/d3d12/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/d3d12/module.jai) and its doc comments.
