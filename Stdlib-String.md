# String

> **API reference:** [String on the docs site](https://jacket.matteopolak.com/api/String) has every declaration with its signature, examples and source link.

Searching, comparing, splitting, trimming and scanning strings, and working with file paths.

Strings are bytes. Case-insensitive procedures fold only the ASCII letters, and nothing here
decodes UTF-8; use `Unicode` for that. Procedures that return a part of their input (`trim`,
the splits, `path_filename`) return a view into it, not a copy. Procedures that build a new string
(`join`, `replace`, `to_lower_copy`, `path_join`) allocate it with the context allocator, and the
caller frees it. A search that finds nothing returns -1, or `false` with an empty or whole string.

```jai
assert(trim("  hello  ") == "hello");
found, key, value := split_from_left("name=jai", #char "=");
assert(found && key == "name" && value == "jai");
```

## Import

```jai
#import "String";
```

## Constants

| Name | Summary |
| --- | --- |
| `DEFAULT_DELIMITERS` | The bytes `parse_token` treats as tokens of their own by default: `;`, `=`, `(` and `)`. |
| `DEFAULT_SPACES` | The bytes `trim`, `trim_left` and `trim_right` remove by default: space, tab, carriage return and line feed. |
| `PATH_SEPARATOR` | The separator a path joined on this platform uses: `\` on Windows and `/` elsewhere. |

## Procedures

| Name | Summary |
| --- | --- |
| `basename` | The last component of `s` without its extension; the result points into `s`. |
| `begins_with` | Whether `s` starts with `prefix`. |
| `begins_with_nocase` | Like `begins_with`, with ASCII letters matched in either case. |
| `compare` | Orders two strings byte by byte: -1 when `a` sorts first, 1 when `b` does, 0 when they are equal. |
| `compare_nocase` | Like `compare`, but ASCII letters match in either case. |
| `contains` | Whether `substring` appears in `s`, and the part of `s` after its first match. |
| `contains_any_character` | Whether any byte of `chars` appears in `s`, and the part of `s` after the first such byte. |
| `contains_any_string` | Whether any of the `substrings` appears in `s`, and the part of `s` after the earliest match. |
| `contains_nocase` | Like `contains`, with ASCII letters matched in either case. |
| `decomp_filename` | Splits `name` into its directory (with the trailing separator), its name without the extension, the extension without the dot, and the name with the extension. |
| `eat_trailing_spaces` | `_s` without the spaces, tabs and line breaks at its end. |
| `eat_until_space` | The part of `_s` before its first space, tab or line break, or all of it when it has none. |
| `ends_with` | Whether `s` ends with `suffix`. |
| `ends_with_nocase` | Like `ends_with`, with ASCII letters matched in either case. |
| `equal` | Whether the two strings hold the same bytes. |
| `equal_nocase` | Whether the two strings are equal when ASCII letters are matched in either case. |
| `find_index_from_left` | The index of the first `byte` in `s` at or after `start_index`, or -1 when there is none. |
| `find_index_from_right` | The index of the last `byte` in `s`, or -1 when there is none. |
| `find_index_of_any_from_left` | The index of the first byte of `s` that is in `bytes`, or -1 when there is none. |
| `find_index_of_any_from_right` | The index of the last byte of `s` that is in `bytes`, or -1 when there is none. |
| `index_of_string_nocase` | The index where `substring` first appears in `s` when ASCII letters are matched in either case, and whether it was found. |
| `is_absolute_path` | Whether `path` is absolute: it starts with `/` elsewhere, or with a drive letter, `:` and a separator on Windows. |
| `is_any` | Whether the byte `c` appears in `chars`. |
| `join` | The strings one after another, with `separator` between them. |
| `last_index_of_string` | The index where `substring` last appears in `s`, and whether it was found. |
| `match_token` | Reads the next token as `parse_token` does and returns it with whether it is equal to `match`. |
| `match_token_nocase` | Like `match_token`, with ASCII letters matched in either case. |
| `normalize_line_endings` | Removes the carriage return from every `\r\n` pair in `s`, in place, and shortens `s`. |
| `parse_bool` | Reads the next token and reads it as `true` or `false`, in either case. |
| `parse_enum` | Reads the next token and looks it up by name among the values of the enum type `T`. |
| `parse_float` | Reads the next token as a decimal number. |
| `parse_int` | Reads the next token as a whole number of type `T` (`int` by default). |
| `parse_token` | Reads the next token from `line` and removes it, with any spaces before it, from `line`. |
| `path_basename` | The last component of `s` without its extension; the result points into `s`. |
| `path_decomp` | Splits `name` into its directory (with the trailing separator), its name without the extension, the extension without the dot, and the name with the extension. |
| `path_ensure_extension` | `path` when its extension is already `extension` (without the dot); otherwise a new string with `.extension` added. |
| `path_extension` | The extension of the last component of `path`, without the dot, and whether it has one. |
| `path_filename` | The last component of `path`: everything after the last `/` or `\`. |
| `path_join` | The components one after another with `separator` between them. |
| `path_overwrite_separators` | Replaces every `/` and `\` in `path` with `separator` (the platform's by default), in place. |
| `path_strip_extension` | `path` without the extension of its last component and the dot before it. |
| `path_strip_filename` | The directory part of `path`, including its trailing separator. |
| `replace` | A copy of `s` with every non-overlapping `old` replaced by `new`, and how many were replaced. |
| `replace_chars` | Overwrites every byte of `s` that is in `chars` with `replacement`. |
| `scan` | Reads values from `text` as `format` describes. |
| `scan2` | Reads values from `text` as `format` describes, storing them through the pointers in `args`. |
| `slice` | The part of `s` that starts at `index` and holds at most `count` bytes; empty when `index` is past the end. |
| `split` | The pieces of `s` between each `separator` (a string or a byte). |
| `split_from_left` | Splits `s` at the first `byte`. |
| `split_from_left_by_any` | Splits `s` at the first byte that is in `bytes`. |
| `split_from_right` | Splits `s` at the last `byte`. |
| `split_from_right_by_any` | Splits `s` at the last byte that is in `bytes`. |
| `starts_with` | Whether `s` starts with `prefix`. |
| `stop_at_any` | The part of `s` before the first byte that is in `bytes`, or all of `s` when there is none. |
| `string_tests` | Runs a few checks of the module with asserts. |
| `to_lower_copy` | A copy of `s` with ASCII capitals turned into lower case. |
| `to_lower_in_place` | Turns the ASCII capitals of `s` into lower case, in place. |
| `to_upper_copy` | A copy of `s` with ASCII lower case letters turned into capitals. |
| `to_upper_in_place` | Turns the ASCII lower case letters of `s` into capitals, in place. |
| `trim` | `s` without the `chars` at either end; the result points into `s`. |
| `trim_left` | `s` without the `chars` at its start; the result points into `s`. |
| `trim_right` | `s` without the `chars` at its end; the result points into `s`. |
| `wildcard_match` | Whether the whole of `s` matches the pattern `pat`. |

---

Generated from [`stdlib/String/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/String/module.jai) and its doc comments.
