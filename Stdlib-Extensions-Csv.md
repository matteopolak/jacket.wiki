# Extensions/Csv

> **API reference:** [Extensions/Csv on the docs site](https://jacket.matteopolak.com/api/Extensions/Csv) has every declaration with its signature, examples and source link.

Reads and writes CSV with explicit limits. A record read from a `Csv_Reader` is borrowed until
the next call; copy it to keep it. A reader made with a row type (`csv_reader(User, ...)`)
decodes each record into that struct; its rows own their strings unless `borrow` is set.

```jai
#import "Extensions/Csv";

r := csv_reader(cast([] u8) "name,age\nada,36\n", .{ header = true });
defer csv_reader_free(*r);
fields, present, error := csv_next(*r);
assert(present && error.kind == .NONE);
assert(fields[0] == "ada" && fields[1] == "36");

User :: struct {
    name: string;
    age: int;
}
typed := csv_reader(User, cast([] u8) "name,age\nada,36\n", .{ header = true });
defer csv_reader_free(*typed);
for user: typed {
    defer csv_row_free(*user);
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
| `Csv_Error` | The outcome of a CSV operation; `kind` is `.NONE` on success. |
| `Csv_Error_Kind` | Why reading, writing or decoding a CSV failed. |
| `Csv_Line_Ending` | The record terminator written by `csv_write_record`. |
| `Csv_Options` | How a CSV document is read and written. |
| `Csv_Source` | A CSV document that arrives in pieces: `fill` puts the next piece in `buffer` and returns how many bytes it wrote (0 at the end), or a non-empty string when the source failed. |

## Procedures

| Name | Summary |
| --- | --- |
| `csv_next` | Returns the next record as borrowed fields, or false with `.NONE` at the end of the input. |
| `csv_reader` | Creates a reader of records over `input`, which it borrows; release it with csv_reader_free. |
| `csv_reader_free` | Releases the reader's storage with the allocator it was made under. |
| `csv_record_copy` | Copies a borrowed record into fields it owns, so they outlive the next `csv_next` call and the reader. |
| `csv_record_free` | Releases a record from `csv_record_copy`, including its field strings. |
| `csv_row_free` | Releases strings and optional pointers owned by a typed row; resets decoded fields. |
| `csv_write_record` | Appends one record with `options.line_ending`, quoting the fields that need it. |
| `csv_write_rows` | Writes a header record and then one record per element of `rows`, honoring `@csv(name=...)` and `@csv(skip)`. |
| `for_expansion` | Iterates a reader: `for row: reader` runs the body per record (a `[] string` or a `Row`) until the input ends or a record fails, and `reader.error` then says which. |

---

Generated from [`stdlib/Extensions/Csv/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Csv/module.jai) and its doc comments. Fix the source, not this page.
