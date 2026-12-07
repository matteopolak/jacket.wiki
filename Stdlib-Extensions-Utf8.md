# Extensions/Utf8

> **API reference:** [Extensions/Utf8 on the docs site](https://jacket.matteopolak.com/api/Extensions/Utf8) has every declaration with its signature, examples and source link.

Strict UTF-8 decoding, encoding and validation that never allocate.

```jai
Utf8 :: #import "Extensions/Utf8";

text := "caf\xc3\xa9";
assert(Utf8.is_valid(text));

code, size := Utf8.decode(text, 3); // the character that starts at byte 3
assert(code == 0xe9 && size == 2);

buffer: [4] u8;
count := Utf8.encode(0x20ac, buffer.data);
assert(count == 3 && buffer[0] == 0xe2);

code, size = Utf8.decode("\xed\xa0\x80", 0); // a surrogate is not a character
assert(size == 0);
```

"Strict" is the standard's definition: overlong forms, the surrogates U+D800 to U+DFFF, values
past U+10FFFF and truncated sequences are all invalid.

## Import

```jai
#import "Extensions/Utf8";
```

## Procedures

| Name | Summary |
| --- | --- |
| `decode` | Decodes the character that starts at byte `at` of `text` and returns it with its length in bytes. |
| `encode` | Writes `code` as UTF-8 at `out` and returns the number of bytes, 1 to 4. |
| `is_ascii` | Whether every byte of `bytes` is below 128. |
| `is_scalar` | Whether `code` is a Unicode scalar value: at most U+10FFFF and not a surrogate. |
| `is_valid` | Whether every byte of `bytes` belongs to a strictly valid UTF-8 sequence. |

---

Generated from [`stdlib/Extensions/Utf8/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Utf8/module.jai) and its doc comments. Fix the source, not this page.
