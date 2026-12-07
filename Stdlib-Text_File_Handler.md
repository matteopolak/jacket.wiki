# Text_File_Handler

> **API reference:** [Text_File_Handler on the docs site](https://jacket.matteopolak.com/api/Text_File_Handler) has every declaration with its signature, examples and source link.

A line reader for simple text and configuration files.

It skips blank lines and `#` comments, can read a `[version]` header, and reports problems with
the file and line number through the context logger. Use `file_to_array` to
load a whole file, or a `Text_File_Handler` to go line by line.

```jai
ok, lines := file_to_array("x", use_data_from_memory = true, data_from_memory = "a\n# c\nb\n");
assert(ok && lines.count == 2);
for line: lines free(line);
array_free(lines);
```

## Import

```jai
#import "Text_File_Handler";
```

## Types

| Name | Summary |
| --- | --- |
| `Text_File_Handler` | Reads a text file line by line, skipping comments and blank lines. |

## Procedures

| Name | Summary |
| --- | --- |
| `break_by_spaces` | Splits `line` after its first word: the word, and the rest with the spaces before it removed. |
| `consume_next_line` | Removes the first line from `sp` and returns it, and whether there was one. |
| `deinit` | Frees the file the handler read, if any, and empties it. |
| `error` | Logs an error for the handler, as `file:line: message`, through the context logger. |
| `file_to_array` | Reads a whole file into an array of lines. |
| `start_file` | Starts reading the file at `full_path`. |
| `start_from_memory` | Starts reading `_file_data`. |
| `warn` | Logs a warning for the handler, as `file:line: message`, through the context logger. |

---

Generated from [`stdlib/Text_File_Handler/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Text_File_Handler/module.jai) and its doc comments. Fix the source, not this page.
