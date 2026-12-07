# Memory

> **API reference:** [Memory on the docs site](https://jacket.matteopolak.com/api/Memory) has every declaration with its signature, examples and source link.

Byte-copying helpers. `copy` is the one to use.

## Import

```jai
#import "Memory";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `with_candidates` | `false` | Adds `copy_0` and the other numbered copies. Each copies as `copy` does. |
| `with_unwraps` | `false` | Adds the unrolled fixed-size copies, such as `copy_128`. |

## Procedures

| Name | Summary |
| --- | --- |
| `copy` | Copies `count` bytes from `source` to `destination`. |
| `copy_0` | Copies `count` bytes as `copy` does; the ranges may overlap. |
| `copy_13_sse_1024` | Copies `count` bytes as `copy` does; the ranges may overlap. |
| `copy_1_u64` | Copies `count` bytes as `copy` does; the ranges may overlap. |
| `copy_20_avx_256` | Copies `count` bytes as `copy` does; the ranges may overlap. |
| `copy_3_u64_256` | Copies `count` bytes as `copy` does; the ranges may overlap. |
| `copy_5_asm_rep` | Copies `count` bytes as `copy` does; the ranges may overlap. |

---

Generated from [`stdlib/Memory/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Memory/module.jai) and its doc comments. Fix the source, not this page.
