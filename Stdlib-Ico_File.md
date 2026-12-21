# Ico_File

> **API reference:** [Ico_File on the docs site](https://jacket.matteopolak.com/api/Ico_File) has every declaration with its signature, examples and source link.

Makes Windows ICO files from pictures: `create_ico_file` from pixels, or
`create_ico_file_from_bitmap_filename` from an image file. Each icon holds five square sizes: 256, 128, 48, 32 and 16 pixels.
Free the returned `string` with `Basic.free`. On error the procedures log and return an empty string.

Native targets decode files with stb, including native-only formats such as uncompressed TGA. Wasm uses
`Extensions/Image.decode_image` (PNG, JPEG, QOI, BMP and PNM) and rejects images over `Image.DEFAULT_MAX_PIXELS`. Both
accept RGB and RGBA decoded output only, reject encoded files over `0x7fffffff` bytes, and need stb in `JAIC_NATIVE_LIBS`
to run natively.

Each size is resized from the original pixels by averaging sRGB colours in linear light, weighted by alpha. Pixels
whose alpha is zero become black, and the AND mask marks exactly those pixels, as Windows needs for fully transparent icons.

## Import

```jai
#import "Ico_File";
```

## Procedures

| Name | Summary |
| --- | --- |
| `create_ico_file` | Builds an ICO file from a picture of `x` by `y` pixels, scaled to 256, 128, 48, 32 and 16 pixels square. |
| `create_ico_file_from_bitmap_filename` | Reads an image file (any format the image decoder knows) and returns it as an ICO file, as `create_ico_file` does. |
| `get_bytes_for_image` | How many bytes one square icon image takes in an ICO file: the 40-byte bitmap header with the pixel rows, the 1-bit transparency mask (one 32-bit-aligned row per scan line), and the total. |
| `get_total_bytes_for_size` | The total of `get_bytes_for_image` for an image of `size` by `size` pixels. |

---

Generated from [`stdlib/Ico_File/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Ico_File/module.jai) and its doc comments.
