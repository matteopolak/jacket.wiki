# Metal

> **API reference:** [Metal on the docs site](https://jacket.matteopolak.com/api/Metal) has every declaration with its signature, examples and source link.

Bindings to Metal, Apple's GPU API. Metal's types are Objective-C classes used through `Objective_C`.

`MTLCreateSystemDefaultDevice` returns the system's default GPU device.

## Import

```jai
#import "Metal";
```

## Types

| Name | Summary |
| --- | --- |
| `CAMetalDrawable` | CAMetalDrawable represents a displayable buffer that vends an object that conforms to the `MTLTexture` protocol that may be used to create a render target for Metal. |

## Constants

| Name | Summary |
| --- | --- |
| `MTL_TENSOR_MAX_RANK` | The largest rank a tensor can have. |
| `MTLResourceCPUCacheModeShift` | A set of optional arguments to influence the creation of a `MTLResource` (`MTLTexture` or `MTLBuffer`) |

## Procedures

| Name | Summary |
| --- | --- |
| `init_metal` | Loads the Objective_C classes Metal needs. |
| `MTL4BufferRangeMake` | The C function `MTL4BufferRangeMake`, which the header defines. |
| `MTLClearColorMake` | The C function `MTLClearColorMake`, which the header defines. |
| `MTLCoordinate2DMake` | The C function `MTLCoordinate2DMake`, which the header defines. |
| `MTLIndirectCommandBufferExecutionRangeMake` | The C function `MTLIndirectCommandBufferExecutionRangeMake`, which the header defines. |
| `MTLOriginMake` | The C function `MTLOriginMake`, which the header defines. |
| `MTLPackedFloat3Make` | The C function `MTLPackedFloat3Make`, which the header defines. |
| `MTLPackedFloatQuaternionMake` | The C function `MTLPackedFloatQuaternionMake`, which the header defines. |
| `MTLRegionMake1D` | The C function `MTLRegionMake1D`, which the header defines. |
| `MTLRegionMake2D` | The C function `MTLRegionMake2D`, which the header defines. |
| `MTLRegionMake3D` | The C function `MTLRegionMake3D`, which the header defines. |
| `MTLSamplePositionMake` | The C function `MTLSamplePositionMake`, which the header defines. |
| `MTLSizeMake` | The C function `MTLSizeMake`, which the header defines. |
| `MTLTextureSwizzleChannelsMake` | The C function `MTLTextureSwizzleChannelsMake`, which the header defines. |

The docs site also lists 452 declarations that have no description.

---

Generated from [`stdlib/Metal/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Metal/module.jai) and its doc comments.
