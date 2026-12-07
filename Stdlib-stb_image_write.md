# stb_image_write

> **API reference:** [stb_image_write on the docs site](https://jacket.matteopolak.com/api/stb_image_write) has every declaration with its signature, examples and source link.

Bindings to stb_image_write, an encoder that writes images to files or through a callback.

`stbi_write_png`, `stbi_write_jpg`, `stbi_write_bmp`, `stbi_write_tga` and `stbi_write_hdr` write a file.

`Extensions/Image` encodes PNG, QOI, BMP and PPM in plain Jai into a buffer you own (`encode_png`,
`encode_qoi`, `encode_bmp`, `encode_ppm`), on every target including wasm. It has no JPEG, TGA or HDR
encoder.

## Import

```jai
#import "stb_image_write";
```

The docs site also lists 15 declarations that have no description.

---

Generated from [`stdlib/stb_image_write/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/stb_image_write/module.jai) and its doc comments. Fix the source, not this page.
