# meow_hash

> **API reference:** [meow_hash on the docs site](https://jacket.matteopolak.com/api/meow_hash) has every declaration with its signature, examples and source link.

Meow hash, a fast 128-bit non-cryptographic hash built on AES instructions.

`MeowHash` hashes a buffer in one call; `meow_state` with `MeowBegin`, `MeowAbsorb` and `MeowEnd` takes it
in pieces. The result lives in a vector register: read it with `MeowU64From`. Only x64
CPUs with AES-NI have it.

Input needs no alignment or padding, and the hash never reads outside the bytes it is given: one-shot hashing reads
`Len` bytes, streaming updates read each chunk's `Len` bytes, and `MeowAbsorbBlocks` needs `BlockCount * 256` readable
bytes. Null is valid for zero-length input. Seeds and non-null stored-state outputs still need 128 bytes. `MeowMaskLen`
and `MeowShiftAdjust` stay mutable; a mask that selects a byte outside the input yields zero for it.

## Import

```jai
#import "meow_hash";
```

## Types

| Name | Summary |
| --- | --- |
| `meow_state` | The state of a hash fed in pieces: `MeowBegin`, any number of `MeowAbsorb`, then `MeowEnd`. |

## Procedures

| Name | Summary |
| --- | --- |
| `MeowAbsorb` | Feeds `Len` bytes at `Source` into a streamed hash. |
| `MeowBegin` | Loads the seed into the eight state registers. |
| `MeowEnd` | Public finalization operates on the trailing (less than 256-byte) input region and never reads outside it: the 16-byte tail window is a direct load when it lies inside the region, a load of the... |
| `MeowHash` | Hashes `Len` bytes at `Source` with `Seed` in one call, leaving the 128-bit result in the register `h0`. |
| `MeowU64From` | Reads 64-bit lane `INDEX` (0 or 1) of a 128-bit register. |

---

Generated from [`stdlib/meow_hash/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/meow_hash/module.jai) and its doc comments.
