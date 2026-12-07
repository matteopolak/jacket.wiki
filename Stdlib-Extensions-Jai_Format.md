# Extensions/Jai_Format

> **API reference:** [Extensions/Jai_Format on the docs site](https://jacket.matteopolak.com/api/Extensions/Jai_Format) has every declaration with its signature, examples and source link.

A source formatter for Jai: indentation, spacing, brace placement and blank lines. It is text
in, text out, with no file access of its own. `format_source` formats, `parse_config` reads the
`[format]` section of a `jacket.toml`, and `format_find_config` finds the right one for a file.

```jai
text := "main::()  {\nx:=1;\n}\n";
formatted, ok, error := format_source(text);
assert(ok);
assert(formatted == "main :: () {\n    x := 1;\n}\n");
```

Formatting never changes the token stream. The result is lexed again and compared with the
input, and on any difference `format_source` fails instead of returning text.

## Import

```jai
#import "Extensions/Jai_Format";
```

## Types

| Name | Summary |
| --- | --- |
| `Brace_Style` | Where an opening brace goes. |
| `Doc_Setting` | One `[doc.format]` key and its value as written in the TOML file. |
| `Format_Config` | The formatter's settings, which are the keys of the `[format]` table in `jacket.toml`. |
| `Format_File_Reader` | Reads the file at `path` for `format_find_config`: its text, and whether it could be read. |

## Constants

| Name | Summary |
| --- | --- |
| `JACKET_CONFIG_FILE_NAME` | The config file the command-line tool looks for, upward from each file (its `[format]` section). |

## Procedures

| Name | Summary |
| --- | --- |
| `find_config` | The settings for files in `directory`: the `[format]` of the nearest jacket.toml in it or one of its parents, up to and including `stop` ("" to go to the top), else the defaults. |
| `format_apply_setting` | Sets one setting from `key=value`, the value written as in the TOML file (`4`, `true`, `"preserve"`): how a caller that already resolved the settings passes them on. |
| `format_count_long_lines` | Lines in `text` longer than `max_width` code points. |
| `format_find_config` | The settings for files in `directory`, from the nearest jacket.toml at or above it (up to `stop`), with `read` supplying file contents. |
| `format_glob_match` | Whether the glob `pattern` matches the path `text`, with the rules of `format_is_ignored`. |
| `format_is_ignored` | Is `path` ignored by `config.ignore`? |
| `format_parent_directory` | `a/b/c` -> `a/b`; `/a` -> `/`; `a` -> "". |
| `format_range` | Formats only the top-level statements that the byte range `from` to `to` touches, and returns the whole text with everything outside them untouched. |
| `format_source` | Formats Jai source. |
| `format_tokens_equivalent` | Whether `before` and `after` are the same program as far as the compiler can tell: the same tokens, comments and the line breaks and adjacency the parser depends on. |
| `parent_directory_of` | `a/b/c` -> `a/b`; `/a` -> `/`; `a` -> "". |
| `parse_config` | Parses a complete TOML 1.1 jacket.toml and consumes its `[format]`/`[doc.format]` settings. |

---

Generated from [`stdlib/Extensions/Jai_Format/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Jai_Format/module.jai) and its doc comments. Fix the source, not this page.
