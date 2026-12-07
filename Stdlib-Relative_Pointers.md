# Relative_Pointers

> **API reference:** [Relative_Pointers on the docs site](https://jacket.matteopolak.com/api/Relative_Pointers) has every declaration with its signature, examples and source link.

Pointers stored as a small offset from their own address, so a block of memory that holds them can be written to a file or moved and still make sense.

- `Relative_Pointer` holds one pointer and `decode` reads it.
- `Relative_String` holds a string the same way.

```jai
Node :: struct {
    next: Relative_Pointer(s16, u8);
    value: u8;
}

nodes: [2] Node;
assert(decode(*nodes[0].next) == null);
```

## Import

```jai
#import "Relative_Pointers";
```

## Procedures

| Name | Summary |
| --- | --- |
| `decode` | Returns the pointer a `Relative_Pointer` holds, or null if it is unset. |

---

Generated from [`stdlib/Relative_Pointers/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Relative_Pointers/module.jai) and its doc comments. Fix the source, not this page.
