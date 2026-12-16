# stb_image

> **API reference:** [stb_image on the docs site](https://jacket.matteopolak.com/api/stb_image) has every declaration with its signature, examples and source link.

Bindings to stb_image, a decoder for common image formats.

`stbi_load` and `stbi_load_from_memory` return the pixels and the image size; release them with
`stbi_image_free`.

`Extensions/Image` decodes PNG, JPEG, QOI, BMP and PNM in plain Jai, with no foreign code, so it runs
on every target including wasm. It refuses an image larger than `max_pixels` before
allocating, never reads outside the data and reports a failure as an error string. This module keeps
the formats and loaders that `Extensions/Image` does not have, such as GIF, HDR and 16-bit pixels.

## Import

```jai
#import "stb_image";
```

## Types

| Name | Summary |
| --- | --- |
| `stbi_info_res` | get image dimensions, components, etc without fully decoding (new api) |
| `stbi_io_callbacks` | load image by filename, open file, or memory buffer |

## Procedures

| Name | Summary |
| --- | --- |
| `stbi_convert_iphone_png_to_rgb` | indicate whether we should process iphone images back to canonical format, or just pass them through "as-is" |
| `stbi_failure_reason` | get a VERY brief reason for failure on most compilers (and ALL modern mainstream compilers) this is threadsafe |
| `stbi_image_free` | free the loaded image -- this is just `free()` |
| `stbi_info_from_memory` | get image dimensions & components without fully decoding (old api) |
| `stbi_is_hdr_from_callbacks` | `stbi_is_hdr` is always defined, but always returns false if `STBI_NO_HDR` |
| `stbi_load_16_from_memory` | 16-bits-per-channel interface |
| `stbi_load_from_memory` | 8-bits-per-channel interface |
| `stbi_set_flip_vertically_on_load` | flip the image vertically, so the first pixel in the output array is the bottom left |
| `stbi_set_unpremultiply_on_load` | for image formats that explicitly notate that they have premultiplied alpha, we just return the colors as stored in the file. set this flag to force unpremultiplication. results are undefined if the... |
| `stbi_set_unpremultiply_on_load_thread` | as above, but only applies to images loaded on the thread that calls the function this function is only available if your compiler supports thread-local variables; calling it will fail to link if... |
| `stbi_zlib_decode_malloc_guesssize` | ZLIB client - used by PNG, available for other purposes |

The docs site also lists 41 declarations that have no description.

---

Generated from [`stdlib/stb_image/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/stb_image/module.jai) and its doc comments.
