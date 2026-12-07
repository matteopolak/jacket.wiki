# Program_Print

> **API reference:** [Program_Print on the docs site](https://jacket.matteopolak.com/api/Program_Print) has every declaration with its signature, examples and source link.

Turns compiler code nodes back into Jai source text.

- `print_expression` writes one expression into a `String_Builder`.
- `print_declaration` returns a declaration as a string.
- `get_plugin` is a metaprogram plugin that writes a `pp_<file>.txt` for every file the build loads.

```jai
Compiler :: #import "Compiler";
left := Compiler.make_integer_literal(-13);
right := Compiler.make_integer_literal(29);
sum: Compiler.Code_Binary_Operator;
sum.kind = .BINARY_OPERATOR;
sum.operator_type = cast(Compiler.Operator_Type) #char "+";
sum.left = left;
sum.right = right;

builder: String_Builder;
init_string_builder(*builder);
assert(print_expression(*builder, *sum));
assert(builder_to_string(*builder) == "(-13 + 29)");
```

## Import

```jai
#import "Program_Print";
```

## Procedures

| Name | Summary |
| --- | --- |
| `get_plugin` | Returns a metaprogram plugin that writes the loaded program back out as source, one `pp_<file>.txt` per file. |
| `print_declaration` | Returns `decl` as source text, or an empty string if it cannot be printed. |
| `print_expression` | Writes `expression` to `builder` as source text. |
| `print_string_literal` | Writes `s` to `builder` as a quoted Jai string literal, escaping quotes, backslashes and control characters. |
| `program_print_finish` | The plugin's finish hook: writes the collected files. |
| `program_print_receive_message` | The plugin's message hook: collects each message for the final write. |

---

Generated from [`stdlib/Program_Print/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Program_Print/module.jai) and its doc comments. Fix the source, not this page.
