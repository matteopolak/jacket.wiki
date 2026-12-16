# Extensions/Unicode_Text

> **API reference:** [Extensions/Unicode_Text on the docs site](https://jacket.matteopolak.com/api/Extensions/Unicode_Text) has every declaration with its signature, examples and source link.

Unicode normalization and text boundaries (UCD 17.0.0).

- `normalize` and `is_normalized` for the four normalization forms.
- `code_point_width` and `string_width` for the terminal columns text takes.
- `segments` and `next_segment` for grapheme cluster, word and sentence boundaries, with
  `next_grapheme`, `previous_grapheme` and `grapheme_count` for moving a cursor by characters.

```jai
count, error := grapheme_count("e\xcc\x81te\xcc\x81");
assert(error.kind == .NONE && count == 3);

builder: String_Builder;
normalize("e\xcc\x81te\xcc\x81", .NFC, *builder);
text := builder_to_string(*builder);
defer free(text);
assert(text == "\xc3\xa9t\xc3\xa9");
```

Offsets are bytes, and every procedure borrows its input. Nothing allocates except `normalize`,
which appends to the caller's builder. Inputs and outputs are bounded by
`Unicode_Text_Options`; error messages are static.

## Import

```jai
#import "Extensions/Unicode_Text";
```

## Types

| Name | Summary |
| --- | --- |
| `Normalization_Form` | A Unicode normalization form: canonical composition (`NFC`) or decomposition (`NFD`), or the compatibility variants (`NFKC`, `NFKD`). |
| `Segment_Iterator` | Borrows its text and allocates nothing. |
| `Segmentation` | Which Unicode boundaries `segments` finds: extended grapheme clusters, words or sentences. |
| `Unicode_Text_Error` | The outcome of a text operation; `kind` is `.NONE` on success. |
| `Unicode_Text_Error_Kind` | Why a text operation failed. |
| `Unicode_Text_Options` | Limits for normalization and segmentation. |

## Procedures

| Name | Summary |
| --- | --- |
| `code_point_width` | The number of terminal columns code point `cp` takes: 0, 1 or 2. |
| `grapheme_count` | Counts the extended grapheme clusters in `text`, what a reader sees as characters. |
| `is_normalized` | Reports whether `text` is already in form `form`. |
| `next_grapheme` | Returns the end of the grapheme cluster that starts at `index`, which must be a cluster boundary. |
| `next_segment` | Returns the byte range `[start, end)` of the next segment and true, or false at the end or on an error; check `iter.error` after the loop to tell them apart. |
| `normalize` | Appends `text` in normalization form `form` to `builder`. |
| `previous_grapheme` | Returns the start of the grapheme cluster that ends at or contains the byte before `index`. |
| `segments` | Returns an iterator over the `kind` boundaries of `text`; advance it with `next_segment`. |
| `string_width` | The number of terminal columns `text` takes: the sum of `code_point_width` over its code points, as the C library's `wcswidth` counts. |

---

Generated from [`stdlib/Extensions/Unicode_Text/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Unicode_Text/module.jai) and its doc comments.
