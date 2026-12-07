# Bit_Operations

> **API reference:** [Bit_Operations on the docs site](https://jacket.matteopolak.com/api/Bit_Operations) has every declaration with its signature, examples and source link.

Byte swapping, bit scans and population count for integers of any size.

```jai
assert(popcount(cast(u32) 0b1011) == 3);
assert(byte_swap(cast(u16) 0x0102) == 0x0201);
```

## Import

```jai
#import "Bit_Operations";
```

## Procedures

| Name | Summary |
| --- | --- |
| `bit_scan_forward` | The 1-based position of the lowest set bit of `input`: 1 for bit 0, 4 for bit 3. |
| `bit_scan_reverse` | The 1-based position of the highest set bit of `input`, which is also the number of bits needed to hold it (so `floor(log2)` plus one). |
| `byte_swap` | Reverses the byte order of `input` and returns the result; `input` is untouched. |
| `byte_swap_in_place` | Reverses the byte order of `input` where it is stored, the in-place form of `byte_swap`. |
| `popcount` | The number of bits set in `value`, counting only its `size_of(T)` bytes. |

---

Generated from [`stdlib/Bit_Operations/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Bit_Operations/module.jai) and its doc comments. Fix the source, not this page.
