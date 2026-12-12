# Extensions/Toml

> **API reference:** [Extensions/Toml on the docs site](https://jacket.matteopolak.com/api/Extensions/Toml) has every declaration with its signature, examples and source link.

General TOML 1.1 values, parsing and semantic writing. The core only consumes memory.
Documents own their source, nodes and decoded strings; `free(*doc)` releases them together.

```jai
doc, error := parse_toml("name = 'tool'\n");
assert(error.kind == .NONE);
assert(toml_get(doc.root, "name").text == "tool");
free(*doc);
```

## Import

```jai
#import "Extensions/Toml";
```

## Types

| Name | Summary |
| --- | --- |
| `Toml_Datetime` | A date or time field of a typed struct: which of the four spellings it is, and its fields. |
| `Toml_Decoded` | Names the decoder that built a value, so `free(*value, Toml_Decoded)` can release it. |
| `Toml_Document` | Owns the source, nodes and decoded strings; release with free. |
| `Toml_Error` | Messages are static; errors remain valid after input/document release. |
| `Toml_Error_Kind` | Failure category; NONE means parsing or writing succeeded. |
| `Toml_Kind` | The value stored in a TOML node; temporal spellings retain their distinct kinds. |
| `Toml_Member` | One decoded table key and its document-owned value, in insertion order. |
| `Toml_Options` | Memory, nesting and output limits shared by parsing and writing. |
| `Toml_Span` | Half-open byte offsets in the document source; -1 means no source location. |
| `Toml_Statement` | One optional source projection record; spans and values belong to its document. |
| `Toml_Statement_Kind` | Source statements are optional: record_statements enables this ordered projection without a second parser. |
| `Toml_Temporal` | Civil fields never consult a timezone. |
| `Toml_Unknown` | One key a typed decode had no field for, collected into a struct's `@toml(unknown)` list. |
| `Toml_Value` | Nodes are document-owned and stay at the same address. |

## Procedures

| Name | Summary |
| --- | --- |
| `error_text` | The error as one line: `message at line 3, column 5`, and the key path when it has one. |
| `free` | Releases the document's source, nodes and strings with the allocator it was made under, and resets it. |
| `from_toml` | Decodes `text` into a `T`, which must be a struct, without building a document. |
| `new_toml_document` | Creates an empty document to build with `toml_new_value`, `toml_insert` and `toml_push`. |
| `parse_toml` | Parses a complete TOML 1.1 document. |
| `to_toml` | Writes a struct as a TOML document: key/value lines first, then `[table]` and `[[array of tables]]` headers for struct fields; null pointers are omitted. |
| `toml_error_path` | Returns the key path of the value the error is about, as `$["table"]["key"]`. |
| `toml_get` | Returns the value of `key` in `table`, or null when the key is absent or `table` is null or not a table. |
| `toml_get_path` | Follows `keys` from `table` one table at a time, as `toml_get` does for each. |
| `toml_insert` | Inserts an absent key and a detached same-document node. |
| `toml_new_value` | Allocates a detached node. |
| `toml_push` | Appends a detached same-document node. |
| `toml_set_fraction` | Copies exact fractional-second digits. |
| `toml_set_text` | Copies a string with the document's allocator. |
| `toml_statement_path` | Copies a statement's decoded key segments into caller storage, borrowing the strings from doc. |

---

Generated from [`stdlib/Extensions/Toml/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Toml/module.jai) and its doc comments.
