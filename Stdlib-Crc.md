# Crc

> **API reference:** [Crc on the docs site](https://jacket.matteopolak.com/api/Crc) has every declaration with its signature, examples and source link.

A 64-bit CRC checksum: `crc64` for detecting corrupted data.

```jai
assert(crc64("jacket") == crc64("jacket"));
```

## Import

```jai
#import "Crc";
```

## Procedures

| Name | Summary |
| --- | --- |
| `crc64` | A 64-bit CRC of `s` (polynomial 0x42f0e1eba9ea3693, bits fed high first, start and end value all ones). |

---

Generated from [`stdlib/Crc/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Crc/module.jai) and its doc comments. Fix the source, not this page.
