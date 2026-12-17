# Extensions/Text

> **API reference:** [Extensions/Text on the docs site](https://jacket.matteopolak.com/api/Extensions/Text) has every declaration with its signature, examples and source link.

Text: UTF-8, searching and everyday string work in one module.

Three groups. UTF-8 (`decode`, `encode`, `is_valid`) is strict and never allocates. Searching (`find`, `find_last`,
`count`, `Finder`, `Byte_Set`) is vectorized, linear in the text, and takes `start` and returns a position in the
whole text, or -1. The rest is trimming, splitting, joining, replacing, ASCII case and whole-number parsing and
formatting: results that are pieces of the input are slices of it, and new text is allocated with
`context.allocator` and freed by the caller.

```jai
Text :: #import "Extensions/Text";

line := Text.trim("  width = 42 \n");
parts := Text.split(line, "=");
defer Text.free_parts(parts);
value, ok := Text.parse_int(Text.trim(parts[1]));
assert(ok && value == 42 && Text.trim(parts[0]) == "width");
```

Not here yet: Unicode case mapping and normalization (`Unicode_Text`), and floating-point parsing and formatting.

## Import

```jai
#import "Extensions/Text";
```

## Types

| Name | Summary |
| --- | --- |
| `Byte_Set` | A set of bytes to search for, any number of them. |
| `Finder` | A needle prepared for repeated searches. |

## Procedures

| Name | Summary |
| --- | --- |
| `contains` | Whether `byte` is in the set. |
| `count` | How many times `byte` occurs in the text. |
| `decode` | Decodes the character that starts at byte `at` of `text` and returns it with its length in bytes. |
| `encode` | Writes `code` as UTF-8 at `out` and returns the number of bytes, 1 to 4. |
| `ends_with` | Whether `text` ends with `suffix`. |
| `equal_fold` | Whether `a` and `b` are the same apart from ASCII case. |
| `find` | The first `byte` at or after `start`, or -1. |
| `find_any` | The first of any of `bytes` at or after `start`, or -1. |
| `find_last` | The last `byte` before `end` (-1: the end of the text), or -1. |
| `find_last_any` | The last of any of `bytes` before `end` (-1: the end of the text), or -1. |
| `find_pair` | The first i at or after `start` where text[i] is in `first` and text[i + gap] is in `second`, or -1. |
| `find_triple` | The same with three sets: text[i] in `first`, text[i + gap_2] in `second`, text[i + gap_3] in `third`, with gap_3 the largest gap. |
| `format_int` | `value` written in `base` (2 to 36) with small letters for digits above 9 and a `-` for a negative number, as a new string the caller frees. |
| `format_uint` | `value` written in `base` (2 to 36), as `format_int` does. |
| `free_parts` | Frees the array that `split` or `split_lines` returned. |
| `hex_digit` | The value of the hexadecimal digit `c`, 0 to 15, for `0`-`9`, `a`-`f` and `A`-`F`; -1 for any other byte. |
| `is_ascii` | Whether every byte of `bytes` is below 128. |
| `is_scalar` | Whether `code` is a Unicode scalar value: at most U+10FFFF and not a surrogate. |
| `is_space` | Whether `c` is ASCII white space: space, tab, line feed, vertical tab, form feed or carriage return. |
| `is_valid` | Whether every byte of `bytes` belongs to a strictly valid UTF-8 sequence. |
| `join` | The pieces with `separator` between them, as a new string the caller frees. |
| `lower` | `text` with its ASCII capitals made small, as a new string the caller frees. |
| `make_byte_set` | Builds the `Byte_Set` holding `bytes`. |
| `make_finder` | Analyses `needle` once so that `find` and `find_last` on the `Finder` skip that work. |
| `parse_int` | The number `text` writes in `base` (2 to 36): an optional `+` or `-`, then at least one digit. |
| `parse_uint` | The unsigned number `text` writes in `base` (2 to 36): digits only, at least one. |
| `repeat` | `text` written `count` times in a row, as a new string the caller frees. |
| `replace` | `text` with each `from` (or the first `limit` of them; `-1` is all) changed to `to`, as a new string the caller frees. |
| `split` | The pieces of `text` between occurrences of `separator`, as slices of `text`, in a new array that the caller frees with `free_parts`. |
| `split_lines` | The lines of `text`, as slices, ending at `\n` or `\r\n`. |
| `starts_with` | Whether `text` begins with `prefix`. |
| `trim` | `text` without the leading and trailing bytes that are in `set` (white space by default), as a slice of `text`. |
| `trim_end` | `text` without the trailing bytes that are in `set`. |
| `trim_start` | `text` without the leading bytes that are in `set`. |
| `upper` | `text` with its ASCII small letters made capitals, as a new string the caller frees (see `lower`). |

---

Generated from [`stdlib/Extensions/Text/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Text/module.jai) and its doc comments.
