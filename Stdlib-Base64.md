# Base64

> **API reference:** [Base64 on the docs site](https://jacket.matteopolak.com/api/Base64) has every declaration with its signature, examples and source link.

Base64 encoding and decoding, in the standard alphabet and the URL-safe one.

Results are allocated with the context allocator and the caller frees them. Decoding reports
invalid input through a `success` result instead of failing; see `base64_decode`.

```jai
encoded := base64_encode("hello");
defer free(encoded);
assert(encoded == "aGVsbG8=");
```

## Import

```jai
#import "Base64";
```

## Constants

| Name | Summary |
| --- | --- |
| `BASE64URL_ENCODER_TABLE` | The 64 symbols of the URL-safe alphabet: the standard one with `-` and `_` in place of `+` and `/`. |

## Procedures

| Name | Summary |
| --- | --- |
| `base64_decode` | The bytes that `input` encodes, and whether all of it was valid. |
| `base64_encode` | The Base64 text of the bytes in `input`, using the 64 symbols in `table`. |
| `base64url_decode` | The bytes that URL-safe Base64 text encodes, and whether all of it was valid. |
| `base64url_encode` | The URL-safe Base64 text of `input`, with no `=` padding. |

---

Generated from [`stdlib/Base64/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Base64/module.jai) and its doc comments. Fix the source, not this page.
