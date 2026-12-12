# Extensions/Csv

> **API reference:** [Extensions/Csv on the docs site](https://jacket.matteopolak.com/api/Extensions/Csv) has every declaration with its signature, examples and source link.

Reads and writes CSV with explicit limits. `from_csv` decodes every record into your struct and
`to_csv` writes them; for a large document, read it record by record with a `Csv_Reader`. A
record read from a reader is borrowed until the next call; copy it to keep it. A reader made
with a row type (`csv_reader(User, ...)`) decodes each record into that struct; its rows own
their strings unless `borrow` is set.

```jai
#import "Extensions/Csv";

User :: struct {
    name: string;
    age: int;
}

users, error := from_csv(User, "name,age\nada,36\n", .{ header = true });
assert(error.kind == .NONE && users[0].name == "ada" && users[0].age == 36);
text, _ := to_csv(users, .{ line_ending = .LF });
assert(text == "name,age\nada,36\n");
free(text);
free(*users, Csv_Decoded);

r := csv_reader(cast([] u8) "name,age\nada,36\n", .{ header = true });
defer free(*r);
fields, present, _ := next(*r);
assert(present && fields[0] == "ada" && fields[1] == "36");

typed := csv_reader(User, cast([] u8) "name,age\nada,36\n", .{ header = true });
defer free(*typed);
for user: typed {
    defer free(*user, Csv_Decoded);
    assert(user.name == "ada" && user.age == 36);
}
assert(typed.error.kind == .NONE);
```

## Import

```jai
#import "Extensions/Csv";
```

## Types

| Name | Summary |
| --- | --- |
| `Csv_Core` | The parser state every reader shares: the input window, the position, the header and the column mapping. |
| `Csv_Decoded` | Names the decoder that built a row, so `free(*row, Csv_Decoded)` can release it. |
| `Csv_Error` | The outcome of a CSV operation; `kind` is `.NONE` on success. |
| `Csv_Error_Kind` | Why reading, writing or decoding a CSV failed. |
| `Csv_Line_Ending` | The record terminator written by `write_csv`. |
| `Csv_Options` | How a CSV document is read and written. |
| `Csv_Record` | A record that owns its fields, made by `copy`. |
| `Csv_Source` | A CSV document that arrives in pieces: `fill` puts the next piece in `buffer` and returns how many bytes it wrote (0 at the end), or a non-empty string when the source failed. |

## Procedures

| Name | Summary |
| --- | --- |
| `copy` | Copies a borrowed record into fields it owns, so they outlive the next `next` call and the reader. |
| `csv_reader` | Creates a reader of records over `input`, which it borrows; release it with `free(*reader)`. |
| `error_text` | The error as one line: `message at line 3, column 5`, and the header column when it has one. |
| `for_expansion` | Iterates a reader: `for row: reader` runs the body per record (a `[] string` or a `Row`) until the input ends or a record fails, and `reader.error` then says which. |
| `free` | Releases a record from `copy`, including its field strings, and zeroes it. |
| `from_csv` | Decodes every record of `text` into a `Row`, matching header names (or declaration order without a header; see `@csv(name=...)` and `@csv(skip)`). |
| `next` | Returns the next record as borrowed fields, or false with `.NONE` at the end of the input. |
| `to_csv` | Writes `rows` as a CSV document, a header record and then one record per element, and returns it as text from `context.allocator`; free it with `free`. |
| `write_csv` | Appends one record with `options.line_ending`, quoting the fields that need it. |

---

Generated from [`stdlib/Extensions/Csv/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Csv/module.jai) and its doc comments.
