# Unicode

> **API reference:** [Unicode on the docs site](https://jacket.matteopolak.com/api/Unicode) has every declaration with its signature, examples and source link.

Decoding and encoding UTF-8 text, one character at a time.

Strings elsewhere in the standard library are plain bytes; this module is where bytes become code
points and back. Decoding is lenient unless asked to be `strict`, and the iterator `utf8_iter` is
always strict. Procedures that allocate use the context allocator and the caller frees the result.

```jai
encoded := character_utf32_to_utf8(0xe9);
defer free(encoded);
code, size, status := character_utf8_to_utf32(encoded.data, encoded.count, true);
assert(status == .CONVERSION_OK && code == 0xe9 && size == 2);
```

## Import

```jai
#import "Unicode";
```

## Types

| Name | Summary |
| --- | --- |
| `Unicode_Result` | How decoding one character went. |

## Constants

| Name | Summary |
| --- | --- |
| `firstByteMark` | The top bits of the first byte of a sequence, by sequence length. |
| `trailingBytesForUTF8` | How many continuation bytes follow a first byte, for each byte value. |
| `UNI_REPLACEMENT_CHAR` | U+FFFD, the code point that stands in for a character that could not be decoded or encoded. |

## Procedures

| Name | Summary |
| --- | --- |
| `character_utf32_to_utf8` | Writes the UTF-8 form of `ch` into the buffer `preallocated_string` points to, and sets its `count` to the number of bytes used (1 to 4). |
| `character_utf8_to_utf32` | Decodes the character that starts at `s`, where `source_length` bytes are available. |
| `unicode_next_character` | A pointer to the byte after the character that starts at `s`, going by its first byte only. |
| `utf8_iter` | Loops over the code points of a string: `for: utf8_iter text { ... }`. |
| `utf8_next_character` | Decodes the first character of `s` and removes it from the start of `s`. |

---

Generated from [`stdlib/Unicode/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Unicode/module.jai) and its doc comments. Fix the source, not this page.
