# xxHash

> **API reference:** [xxHash on the docs site](https://jacket.matteopolak.com/api/xxHash) has every declaration with its signature, examples and source link.

Bindings to the xxHash library: fast non-cryptographic 32- and 64-bit hashes of a buffer
(`native_XXH32`, `native_XXH64`), or of data fed in pieces (`XXH64_reset`, `XXH64_update`, `XXH64_digest`).

## Import

```jai
#import "xxHash";
```

## Types

| Name | Summary |
| --- | --- |
| `XXH32_canonical_t` | Canonical representation |
| `XXH32_hash_t` | 32-bit hash |
| `XXH32_state_t` | Streaming |
| `XXH64_canonical_t` | Canonical representation |
| `XXH64_hash_t` | 64-bit hash |
| `XXH64_state_t` | Streaming |

## Constants

| Name | Summary |
| --- | --- |
| `XXH_VERSION_MAJOR` | Version |

## Procedures

| Name | Summary |
| --- | --- |
| `native_XXH32` | The hash of `length` bytes at `input`; `seed` alters the result predictably. |
| `native_XXH64` | XXH64() : Calculate the 64-bit hash of sequence of length "len" stored at memory address "input". "seed" can be used to alter the result predictably. |
| `XXH32` | XXH32() : Calculate the 32-bit hash of sequence "length" bytes stored at memory address "input". |
| `XXH3_64bits` | note : variants without seed produce same result as variant with seed == 0 |
| `XXH64` | XXH64() : Calculate the 64-bit hash of sequence of length "len" stored at memory address "input". "seed" can be used to alter the result predictably. |

The docs site also lists 28 declarations that have no description.

---

Generated from [`stdlib/xxHash/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/xxHash/module.jai) and its doc comments.
