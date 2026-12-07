# Extensions/Member_Overlays

> **API reference:** [Extensions/Member_Overlays on the docs site](https://jacket.matteopolak.com/api/Extensions/Member_Overlays) has every declaration with its signature, examples and source link.

Extra members for the records that Bindings_Generator writes.

A header sometimes lacks a member that public code uses. Listing it here makes the generator add it to the record,
laid over a member the record already has, so both read and write the same bytes. `generate_bindings` reads the list
when it runs; the other options are not involved.

```jai,skip_on(wasm)
array_add(*member_overlays, .{ record = "_OVERLAPPED", member = "Offset64", type = "u64", over = "Offset" });
assert(member_overlays.count == 1);
clear_member_overlays();
```

## Import

```jai
#import "Extensions/Member_Overlays";
```

## Types

| Name | Summary |
| --- | --- |
| `Member_Overlay` | One member to add: `member`, of the integer type `type` (`u8` to `u64` or `s8` to `s64`), in the record named `record` in the header, laid over the member `over` of that record. |

## Procedures

| Name | Summary |
| --- | --- |
| `clear_member_overlays` | Empties `member_overlays`. |

---

Generated from [`stdlib/Extensions/Member_Overlays/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Member_Overlays/module.jai) and its doc comments. Fix the source, not this page.
