# Extensions/Image

> **API reference:** [Extensions/Image on the docs site](https://jacket.matteopolak.com/api/Extensions/Image) has every declaration with its signature, examples and source link.

Decodes, encodes and transforms raster images (PNG, JPEG, QOI, BMP and PNM) in plain Jai, on every
target including wasm.

`decode_image` reads any supported file; `encode_png`, `encode_qoi`, `encode_bmp` and `encode_ppm`
write one. `resize`, `crop`, `convert` and the flips and rotation change an `Image`. Procedures that
return an `Image` or a `[] u8` allocate with `context.allocator`; free the image with `deinit`. Errors
are static strings.

```jai
#import "Extensions/Image";

image := make_image(2, 2, .RGBA8);
defer deinit(*image);
image.pixels[0] = 255; // top left pixel: red
image.pixels[3] = 255;

png := encode_png(image);
defer free(png.data);

decoded, ok, error := decode_image(png);
defer deinit(*decoded);
assert(ok && decoded.width == 2 && decoded.pixels[0] == 255);
```

## Import

```jai
#import "Extensions/Image";
```

## Types

| Name | Summary |
| --- | --- |
| `Image` | A decoded image. |
| `Image_File_Format` | A file format `detect_image_format` can name. |
| `Image_Info` | What `read_image_info` learns from a file's header. |
| `Pixel_Format` | How the bytes of one pixel are laid out. |
| `Resize_Filter` | How `resize` samples the source: `NEAREST` takes the closest pixel, `BILINEAR` blends the four around a point, `BOX` averages the whole area under each output pixel. |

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
| `decode_bmp` | Decodes a BMP file of 1, 4, 8 (palette, optionally RLE), 16, 24 or 32 bits per pixel. |
| `decode_ico` | Decode one ICO directory entry (largest area by default) into owned RGBA8 pixels. |
| `decode_image` | Decodes a PNG, JPEG, QOI, BMP or PNM file into the nearest pixel format to the one it's stored in. |
| `decode_image_as` | Like `decode_image`, then converts to `format` if the file holds something else. |
| `decode_jpeg` | Decodes a baseline, extended sequential or progressive JPEG with 8-bit samples. |
| `decode_png` | Decodes a PNG to `GRAY8`, `GRAY_ALPHA8`, `RGB8` or `RGBA8`. |
| `decode_pnm` | Decodes a PGM (P2, P5) to `GRAY8` or a PPM (P3, P6) to `RGB8`. |
| `decode_qoi` | Decodes a QOI file to `RGB8` (3 channels) or `RGBA8` (4 channels). |
| `deinit` | Frees the pixels and empties the image. |
| `detect_image_format` | Which file format the bytes start like. |
| `encode_bmp` | Encodes an uncompressed BMP: 24-bit, or 32-bit with an alpha mask when the image has alpha. |
| `encode_png` | Encodes an 8-bit PNG: gray, gray with alpha, RGB or RGBA (BGRA is written as RGBA). |
| `encode_ppm` | Encodes a binary PPM (P6), or a PGM (P5) for gray images. |
| `encode_qoi` | Encodes a QOI file, with 4 channels when the image has alpha and 3 otherwise. |
| `flip_horizontal` | Mirrors the image left to right, in place. |
| `flip_vertical` | Mirrors the image top to bottom, in place. |
| `has_alpha` | Whether the format has an alpha channel. |
| `make_image` | A zeroed image of the given size, or an empty one when the size or format is invalid. |
| `png_read_info` | Checks the signature and the first chunk, which must be a whole IHDR with a valid checksum, and reports its size. |
| `premultiply_alpha` | Multiplies the colour channels by alpha, in place. |
| `read_image_info` | Reads the format, size and channel count from the header of a PNG or JPEG without decoding the pixels or allocating. |
| `resize` | A new image of `width` by `height`. |
| `rotate_90` | A new image turned a quarter turn, clockwise or counter-clockwise. |

---

Generated from [`stdlib/Extensions/Image/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Image/module.jai) and its doc comments. Fix the source, not this page.
