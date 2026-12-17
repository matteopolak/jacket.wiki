# Extensions/Image

> **API reference:** [Extensions/Image on the docs site](https://jacket.matteopolak.com/api/Extensions/Image) has every declaration with its signature, examples and source link.

Decodes, encodes and transforms raster images (PNG, JPEG, QOI, BMP and PNM) in plain Jai, on every
target including wasm.

`decode_image` reads any supported file and `encode_image` writes one. `read_image_info` reads the
format and size from the header. `resize`, `crop`, `convert` and the flips and rotation change an `Image`. Procedures that
return an `Image` or a `[] u8` allocate with `context.allocator`; free the image with `free`. Errors
are an `Image_Error` that owns nothing.

```jai
#import "Extensions/Image";

image := make_image(2, 2, .RGBA8);
defer free(*image);
image.pixels[0] = 255; // top left pixel: red
image.pixels[3] = 255;

png := encode_image(image, .PNG);
defer free(png.data);

decoded, error := decode_image(png);
defer free(*decoded);
assert(error.kind == .NONE && decoded.width == 2 && decoded.pixels[0] == 255);
```

## Import

```jai
#import "Extensions/Image";
```

## Types

| Name | Summary |
| --- | --- |
| `Decode_Options` | Limits for `decode_image`, `decode_image_as`, `read_image_info` and... |
| `Encode_Options` | Options for `encode_image`. |
| `Gif` | A decoded GIF. |
| `Gif_Frame` | One step of an animation: the whole logical screen as it looks while the frame is shown. |
| `Gif_Limits` | What `decode_gif` may spend. |
| `Image` | A decoded image. |
| `Image_Error` | The outcome of an image operation. |
| `Image_Error_Kind` | Why a decode or encode failed. |
| `Image_File_Format` | A file format `read_image_info` can name. |
| `Image_Info` | What `read_image_info` learns from a file's header. |
| `Pixel_Format` | How the bytes of one pixel are laid out. |
| `Resize_Filter` | How `resize` samples the source: `NEAREST` takes the closest pixel, `BILINEAR` blends the four around a point, `BOX` averages the whole area under each output pixel. |
| `Turn` | Which way `rotate_90` turns the image. |

## Constants

| Name | Summary |
| --- | --- |
| `DEFAULT_MAX_PIXELS` | Decoders refuse images with more pixels than this, before allocating them. |

## Procedures

| Name | Summary |
| --- | --- |
| `bytes_per_pixel` | The size of one pixel in bytes. |
| `convert` | The same pixels in another format. |
| `convert_luma` | The Rec. 709 brightness of an RGB colour, from 0 to 255. |
| `crop` | The `width` by `height` rectangle with its top left corner at `x, y`. |
| `decode_gif` | Decodes every frame of a GIF (87a or 89a) into full-size RGBA8 canvases: each frame's pixels are drawn over the previous canvas, with transparency and the file's disposal methods applied (clear to... |
| `decode_ico` | Decodes the largest entry of an ICO file into owned RGBA8 pixels. |
| `decode_ico_entry` | Decodes ICO directory entry `index` (counting from 0), and only that entry. |
| `decode_image` | Decodes a PNG, JPEG, QOI, BMP or PNM file into the nearest pixel format to the one it's stored in. |
| `decode_image_as` | Like `decode_image`, then converts to `format` if the file holds something else. |
| `encode_image` | Encodes `image` as a `.PNG`, `.QOI`, `.BMP` or `.PNM` file (PPM, or PGM for gray). |
| `error_text` | One line describing `error`. |
| `flip_horizontal` | Mirrors the image left to right, in place. |
| `flip_vertical` | Mirrors the image top to bottom, in place. |
| `free` | Frees the pixels and empties the image. |
| `gif_clear` | Makes the w by h rectangle at `left`, `top` transparent, as far as it lies on the canvas. |
| `gif_extension` | One extension block at `at` (after its 0x21): a graphic control block sets the delay, disposal and transparent index of the next image, a NETSCAPE2.0 block the loop count, and any other is skipped. |
| `gif_paint` | Draws the image `indexes` (w by h, rows in the file's order) onto `canvas` with `table`'s colours. |
| `has_alpha` | Whether the format has an alpha channel. |
| `make_image` | A zeroed image of the given size, or an empty one when the size or format is invalid. |
| `premultiply_alpha` | Multiplies the colour channels by alpha, in place. |
| `read_image_info` | Names the file format and reads the size and channel count from the header, without decoding the pixels or allocating. |
| `resize` | A new image of `width` by `height`. |
| `rotate_90` | A new image turned a quarter turn, clockwise or counter-clockwise. |

---

Generated from [`stdlib/Extensions/Image/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Image/module.jai) and its doc comments.
