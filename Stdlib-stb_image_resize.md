# stb_image_resize

> **API reference:** [stb_image_resize on the docs site](https://jacket.matteopolak.com/api/stb_image_resize) has every declaration with its signature, examples and source link.

Bindings to stb_image_resize, which scales images.

`stbir_resize_uint8` scales 8-bit pixels and `stbir_resize_float` scales float pixels.

`Extensions/Image` has `resize` for its `Image` type, in plain Jai on every target including wasm, with
`NEAREST`, `BILINEAR` and `BOX` filters. Call `premultiply_alpha` first when transparent colors must not bleed.

## Import

```jai
#import "stb_image_resize";
```

## Types

| Name | Summary |
| --- | --- |
| `stbir_datatype` | Full-complexity API |
| `stbir_filter` | Medium-complexity API |

## Constants

| Name | Summary |
| --- | --- |
| `STBIR_ALPHA_CHANNEL_NONE` | The following functions interpret image data as gamma-corrected sRGB. |
| `STBIR_FLAG_ALPHA_PREMULTIPLIED` | Set this flag if your texture has premultiplied alpha. |
| `STBIR_FLAG_ALPHA_USES_COLORSPACE` | The specified alpha channel should be handled as gamma-corrected value even when doing sRGB operations. |

## Procedures

| Name | Summary |
| --- | --- |
| `stbir_resize_uint8` | Easy-to-use API: |
| `stbir_resize_uint8_generic` | The following functions are all identical except for the type of the image data |
| `stbir_resize_uint8_srgb_edgemode` | This function adds the ability to specify how requests to sample off the edge of the image are handled. |

The docs site also lists 12 declarations that have no description.

---

Generated from [`stdlib/stb_image_resize/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/stb_image_resize/module.jai) and its doc comments. Fix the source, not this page.
