# Windows_Utf8

> **API reference:** [Windows_Utf8 on the docs site](https://jacket.matteopolak.com/api/Windows_Utf8) has every declaration with its signature, examples and source link.

Converts between UTF-8 strings and the UTF-16 strings Windows APIs take. Windows only; on
other systems the module is empty.

## Import

```jai
#import "Windows_Utf8";
```

## Procedures

| Name | Summary |
| --- | --- |
| `utf8_to_wide` | Converts UTF-8 to a null-terminated UTF-16 string allocated with `context.allocator`. |
| `utf8_to_wide_new` | Converts UTF-8 to a null-terminated UTF-16 string allocated with `context.allocator`, or returns null on failure. |
| `wide_to_utf8` | Converts UTF-16 to a UTF-8 string allocated with `context.allocator`, with a null byte after its last character. |
| `wide_to_utf8_new` | Like `wide_to_utf8`, but returns the string alone: empty when the input is null, empty or invalid. |

---

Generated from [`stdlib/Windows_Utf8/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Windows_Utf8/module.jai) and its doc comments.
