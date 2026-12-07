# Extensions/Meow_Portable

> **API reference:** [Extensions/Meow_Portable on the docs site](https://jacket.matteopolak.com/api/Extensions/Meow_Portable) has every declaration with its signature, examples and source link.

Portable byte-oriented Meow hash for targets without AES-NI.

Credits: Meow hash is by Casey Muratori and Molly Rocket, Inc. (zlib License,
https://github.com/cmuratori/meow_hash). This is a Jai port of its 0.5 scalar algorithm; the license text
is `LICENSE-meow_hash` in this folder, taken from commit aeb07a2e6341d5e81fbaa5369a066eb63a9692f6.

## Import

```jai
#import "Extensions/Meow_Portable";
```

## Procedures

| Name | Summary |
| --- | --- |
| `hash_bytes` | Hashes bytes with Meow 0.5, returning the low and high little-endian 64-bit lanes. |

---

Generated from [`stdlib/Extensions/Meow_Portable/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Meow_Portable/module.jai) and its doc comments. Fix the source, not this page.
