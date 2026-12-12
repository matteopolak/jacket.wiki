# Extensions/Deflate

> **API reference:** [Extensions/Deflate on the docs site](https://jacket.matteopolak.com/api/Extensions/Deflate) has every declaration with its signature, examples and source link.

DEFLATE compression (RFC 1951) with its zlib (RFC 1950) and gzip (RFC 1952) wrappers.
`deflate` compresses, `inflate` decompresses, and `crc32` and `adler32` are the checksums.

```jai
#import "Extensions/Deflate";

bytes := cast([] u8) "hello hello hello hello";
packed := deflate(bytes, .GZIP);
defer free(packed.data);

unpacked, error := inflate(packed, .GZIP);
defer free(unpacked.data);
assert(error.kind == .NONE && cast(string) unpacked == "hello hello hello hello");
```

Results are allocated with `context.allocator` and owned by the caller. An error owns nothing:
its message is a literal.

## Import

```jai
#import "Extensions/Deflate";
```

## Types

| Name | Summary |
| --- | --- |
| `Deflate_Container` | The framing around the compressed blocks. |
| `Deflate_Error` | The outcome of a decode. |
| `Deflate_Error_Kind` | What went wrong. |
| `Deflate_Options` | Settings for `deflate`. |
| `Inflate_Options` | Limits and framing rules for `inflate` and `inflate_into`. |

## Procedures

| Name | Summary |
| --- | --- |
| `adler32` | Adler-32 (the checksum of zlib). |
| `crc32` | CRC-32 (the checksum of gzip and PNG). |
| `deflate` | Compresses `data`; the caller frees the result. |
| `error_text` | One line describing `error`. |
| `inflate` | Decompresses `data` into a new buffer the caller frees. |
| `inflate_into` | Like `inflate`, into a buffer the caller sized, with no allocation. |

---

Generated from [`stdlib/Extensions/Deflate/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Deflate/module.jai) and its doc comments.
