# Extensions/Json

> **API reference:** [Extensions/Json on the docs site](https://jacket.matteopolak.com/api/Extensions/Json) has every declaration with its signature, examples and source link.

JSON to and from your own types. `to_json` encodes a value and `from_json` decodes text into a
type; both are generated from the type at compile time. When the shape is not known, decode
into a `Json_Value` instead. Behaviour per field is set with `@json(...)` notes.

```jai
#import "Extensions/Json";

User :: struct @json(rename_all=camelCase) {
    id: int;
    display_name: string; // "displayName"
    email: string; @json(skip_serializing_if=empty)
    tags: [..] string;
}

ada := User.{ id = 7, display_name = "Ada" };
text := to_json(ada); // pretty: to_json(ada, pretty = true)
user, error := from_json(User, text); // error.kind == .NONE on success
value, value_error := from_json(Json_Value, text); // when the shape is unknown
free(*user, Json_Decoded); // also for a Json_Value and a Json_Error
```

Credits: the attribute names and the encoding rules are modelled on serde and serde_json
(MIT OR Apache-2.0, https://github.com/serde-rs/json).

## Import

```jai
#import "Extensions/Json";
```

## Types

| Name | Summary |
| --- | --- |
| `Array_Status` | What `json_array_next` found: an item, the end of the array, or an error. |
| `Json_Decoded` | Names the decoder that built a value, so `free(*value, Json_Decoded)` can release it. |
| `Json_Duplicate_Keys` | What a repeated key in an object does; see `Json_Options`. |
| `Json_Error` | Why decoding failed and where. |
| `Json_Error_Kind` | Why decoding failed. |
| `Json_Fill` | Where a document comes from when it is not in memory yet: `fill` puts the next piece of text in `buffer` and returns how many bytes it wrote (0 at the end), and a non-empty string when the source... |
| `Json_Index_Stats` | How the structural index fared since the program began. |
| `Json_Kind` | What a `Json_Value` holds. |
| `Json_Member` | One `key: value` of an object. |
| `Json_Options` | Limits and strictness for `from_json`. |
| `Json_Presence` | A field that distinguishes a key that is missing, a `null` and a value. |
| `Json_Reader` | Reads one JSON document. |
| `Json_Scan` | Which scanning paths decoding takes. |
| `Json_Source` | A document that arrives in pieces; see `Json_Fill`. |
| `Json_Value` | One JSON value. |
| `Json_Writer` | Where an encoder writes: the builder, whether to indent, and the nesting depth. |
| `Object_Status` | What `json_object_next` found: a key, the end of the object, or an error. |
| `Query_Pair` | One `key=value` of a query or a form, already percent-decoded. |

## Constants

| Name | Summary |
| --- | --- |
| `POWER_OF_FIVE_128` | The 128-bit significands of the powers of five from 5^-342 up, two words each. |
| `POWER_OF_TEN_126` | The 128-bit significands of the powers of ten from 10^-324 up, two words each. |

## Procedures

| Name | Summary |
| --- | --- |
| `append_json_string` | Appends `text` as a JSON string with its quotes. |
| `error_text` | The error as one line: `message at line 3, column 5 (tags[2])`. |
| `free` | Releases what `from_json` allocated for a value of any type of yours: its strings, arrays, pointers (and what they point to), tables and nested values, all with `free`. |
| `from_json` | Decodes a `T` from a source in pieces. |
| `from_param` | Decodes a `T` from one piece of text: an integer, float, bool, string or enum. |
| `from_query` | Decodes a `T` from `pairs`. |
| `index_stats` | How many documents were indexed and how many were not. |
| `json_array` | An empty JSON array; fill it with `json_push`. |
| `json_array_next` | Moves to the next element of the array: `.ITEM` with the reader at its value, or `.END`. |
| `json_as_bool` | The boolean and true, or false and false when the value is not a boolean. |
| `json_as_float64` | Any number, rounded to the nearest float64. |
| `json_as_s64` | A number that is written as an integer and fits. |
| `json_as_string` | The text and true, or "" and false when the value is not a string. |
| `json_as_u64` | The same as `json_as_s64`, for an unsigned integer. |
| `json_at` | Element `index` of an array, or null. |
| `json_begin_array` | `[`. |
| `json_begin_object` | `{`. |
| `json_bool` | A JSON `true` or `false`. |
| `json_count` | How many elements an array has, or members an object has; 0 for anything else. |
| `json_decode` | Reads a `T` into `out` from the reader `r`; false after recording an error. |
| `json_duplicate_field` | Records a duplicate-field error for `key`. |
| `json_encode` | Writes the JSON of the value `value` points to to the writer `w`. |
| `json_end_array` | `]`, on a line of its own when pretty-printing. |
| `json_end_object` | `}`, on a line of its own when pretty-printing. |
| `json_fail` | Records an error at the current position (when there is none yet) and returns false. |
| `json_fail_at` | Like `json_fail`, at the byte `offset`. |
| `json_float` | NaN and infinities have no JSON spelling and become null. |
| `json_get` | The member `key` of an object (the last one, if the key repeats), or null. |
| `json_int` | A JSON number from a signed integer. |
| `json_item` | Starts an array element. |
| `json_keep_key` | Keeps a key from json_read_name: a slice of the input with `borrow` (unless it had escapes and lives in the scratch space), else a copy. |
| `json_key` | Starts a member: the separator, then the key. |
| `json_key_dynamic` | A member whose key is only known at run time (a Hash_Table's). |
| `json_key_fixed` | json_key with the compact forms prebuilt at compile time: `first_form` is `"key":` and `next_form` is `,"key":`, so compact output costs one append. |
| `json_missing_field` | Records a missing-field error for `key`. |
| `json_next_is_null` | Whether the next value is `null`, without consuming it. |
| `json_null` | A JSON `null`. |
| `json_object` | An empty JSON object; fill it with `json_set`. |
| `json_object_next` | Reads up to the next member of the object: its key (valid until the next read) and the colon after it, or the closing brace. |
| `json_path_index` | Like `json_path_key`, for an array element. |
| `json_path_key` | Say the value being read is at `key` / `index` of its parent. |
| `json_path_text` | The error's path in jsonpath form, as `jsonb_path_query` takes it: `$` for the document itself, `$.address.tags[2]`, and a key that is not a plain identifier quoted: `$."we ird"`. |
| `json_peek` | The next significant byte (0 at the end of the input). |
| `json_push` | Appends to an array; `array` takes ownership of `item`. |
| `json_read_bool` | Reads `true` or `false`. |
| `json_read_float32` | Reads any number into a float32. |
| `json_read_float64` | Reads any number into a float64. |
| `json_read_name` | A string value without copying: a view of the input, or of the reader's scratch space when it has escapes. |
| `json_read_null` | Consumes a `null`. |
| `json_read_number` | A number's text, checked against the JSON grammar but not converted, for types the readers above don't cover (exact decimals, 128-bit integers). |
| `json_read_signed` | Reads an integer into `out`, which must fit between `low` and `high`. |
| `json_read_string` | A string value, copied into new memory from context.allocator (with `borrow`, a slice of the input when it has no escapes). |
| `json_read_unsigned` | Like `json_read_signed`, for an unsigned integer up to `high`. |
| `json_read_value` | Reads any value into a Json_Value. |
| `json_reader_error` | The reader's error with its line, column and path filled in; the caller owns it and frees it with free. |
| `json_reader_free` | Releases a reader's scratch space. |
| `json_reader_init` | Starts a reader over `text` for a decoder written by hand instead of generated from a type. |
| `json_remove` | Removes the members of an object named `key` and frees them, keeping the order of the rest. |
| `json_set` | Sets a member of an object, replacing the last member with that key; `object` takes ownership of `value` and copies `key`. |
| `json_skip_value` | Checks the next value and moves past it without keeping anything. |
| `json_string` | A JSON string. |
| `json_uint` | A JSON number from an unsigned integer. |
| `json_unknown_field` | Records an unknown-field error for `key`. |
| `json_write_bool` | Writes `true` or `false`. |
| `json_write_float32` | Writes a float32, like `json_write_float64`. |
| `json_write_float64` | Writes a float64; NaN and infinities have no JSON spelling and are written as `null`. |
| `json_write_int` | Writes a signed integer. |
| `json_write_null` | Writes `null`. |
| `json_write_raw` | Appends text that is already JSON, as is. |
| `json_write_string` | Writes a quoted, escaped string. |
| `json_write_uint` | Writes an unsigned integer. |
| `json_write_value` | Writes a `Json_Value`. |
| `to_json` | Encodes `value`. |
| `to_json_value` | Encodes `value` into a `Json_Value`, the inverse of `from_json` on a value: the tree holds what parsing `to_json`'s output gives, so... |
| `write_json` | Like `to_json`, appending to a `String_Builder` instead of allocating a string. |

---

Generated from [`stdlib/Extensions/Json/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Json/module.jai) and its doc comments.
