# Extensions/Deflate

> **API reference:** [Extensions/Deflate on the docs site](https://jacket.matteopolak.com/api/Extensions/Deflate) has every declaration with its signature, examples and source link.

DEFLATE compression (RFC 1951) with its zlib (RFC 1950) and gzip (RFC 1952) wrappers.
`deflate` compresses, `inflate` decompresses, and `crc32` and `adler32` are the checksums.

```jai
#import "Extensions/Deflate";

bytes := cast([] u8) "hello hello hello hello";
packed := deflate(bytes, .GZIP);
unpacked, ok, error := inflate(packed, .GZIP);
assert(ok && cast(string) unpacked == "hello hello hello hello");
```

Results are allocated with `context.allocator` and owned by the caller. Errors are static strings.

## Import

```jai
#import "Extensions/Deflate";
```

## Types

| Name | Summary |
| --- | --- |
| `Deflate_Container` | The framing around the compressed blocks. |

## Constants

| Name | Summary |
| --- | --- |
| `DEFAULT_MAX_OUTPUT` | inflate refuses to produce more than this many bytes unless told otherwise. |
| `GZIP_MIN_SIZE` | A gzip member is at least this long: 10 bytes of header and 8 of trailer. |
| `MAX_RATIO` | DEFLATE cannot expand a byte past 1032 bytes of output. |

## Procedures

| Name | Summary |
| --- | --- |
| `adler32` | Adler-32 (the checksum of zlib). |
| `crc32` | CRC-32 (the checksum of gzip and PNG). |
| `deflate` | Compresses `data`. |
| `deflate_sync` | Encodes a raw DEFLATE message ending at Z_SYNC_FLUSH, with the four-byte tail omitted. |
| `inflate` | Decompresses `data` into a new buffer. |
| `inflate_complete` | Decompresses a complete protocol payload, rejecting trailing bytes. |
| `inflate_into` | Like `inflate`, into a buffer the caller sized. |
| `inflate_sync` | Decodes a sync-flushed message with a borrowed history tail (at most 32 KiB). |

---

Generated from [`stdlib/Extensions/Deflate/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Deflate/module.jai) and its doc comments. Fix the source, not this page.
