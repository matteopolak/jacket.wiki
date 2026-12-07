# Hash

> **API reference:** [Hash on the docs site](https://jacket.matteopolak.com/api/Hash) has every declaration with its signature, examples and source link.

Hash functions for strings, bytes and scalars: `get_hash` for general use, `fnv1a_hash` and `sdbm_hash` for bytes, `djb2_hash` for strings.

The functions are fast and well spread, not secure: don't use them for passwords or to guard against crafted input.

```jai
assert(get_hash("jacket") == get_hash("jacket"));
assert(get_hash(1) != get_hash(2));
```

## Import

```jai
#import "Hash";
```

## Constants

| Name | Summary |
| --- | --- |
| `FNV_64_OFFSET_BIAS` | The starting value of a 64-bit FNV-1a hash. |

## Procedures

| Name | Summary |
| --- | --- |
| `djb2_hash` | A 32-bit hash of a string. |
| `fnv1a_hash` | One step of 64-bit FNV-1a: mixes `val` into the hash `h`. |
| `get_hash` | A 32-bit hash of a string. |
| `knuth_hash` | Scrambles an integer by multiplying it with a large odd constant. |
| `sdbm_float_hash` | A 32-bit hash of `count` floats starting at `f`. |
| `sdbm_hash` | A 32-bit hash of `size` bytes at `data`. |

---

Generated from [`stdlib/Hash/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Hash/module.jai) and its doc comments. Fix the source, not this page.
