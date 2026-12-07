# Reflection

> **API reference:** [Reflection on the docs site](https://jacket.matteopolak.com/api/Reflection) has every declaration with its signature, examples and source link.

Helpers for working with type information at run time: integer ranges, struct members, enum names and values, and setting a value from text.

```jai
Color :: enum {
    RED;
    GREEN;
    BLUE;
}
assert(enum_value_to_name(Color.GREEN) == "GREEN");

value: Color;
assert(set_value_from_string(value, "BLUE"));
assert(value == .BLUE);
```

## Import

```jai
#import "Reflection";
```

## Procedures

| Name | Summary |
| --- | --- |
| `enum_name_to_value` | The member of the enum `T` called `name`, and whether there is one. |
| `enum_value_to_name` | The name of an enum value, or an empty string when it matches no member. |
| `get_array_count_and_data` | The element count and data pointer of the array at `pointer`, whose type is `info`. |
| `get_enum_value` | Reads the enum stored at `data`, whose type is `info`, as an `s64`. |
| `get_struct_field_info` | The member called `name` of a struct, or null. |
| `range_check_and_store` | Stores `value` at `pointer` as the integer type `info` describes, if it fits. |
| `set_enum_value` | Stores `value` in the enum at `data`, whose type is `info`. |
| `set_value_from_string` | Reads text into the value `any` points to: a bool (`true` or `false`), an integer, a float, a quoted string or an enum member name. |
| `signed_integer_range_from_size` | The lowest and highest signed value that fits in `size_in_bytes` bytes (1, 2, 4 or 8). |
| `unsigned_integer_range_from_size` | The lowest and highest unsigned value that fits in `size_in_bytes` bytes (1, 2, 4 or 8). |

---

Generated from [`stdlib/Reflection/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Reflection/module.jai) and its doc comments. Fix the source, not this page.
