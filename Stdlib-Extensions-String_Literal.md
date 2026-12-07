# Extensions/String_Literal

> **API reference:** [Extensions/String_Literal on the docs site](https://jacket.matteopolak.com/api/Extensions/String_Literal) has every declaration with its signature, examples and source link.

Where a byte of a string literal's value sits in the source.

Compile-time code that checks a string it was given (a query, a pattern, a format) can report
a problem at the exact character instead of at the whole literal:

```jai,ignore
check_sql :: (code: Code) {
    literal := cast(*Code_Literal) compiler_get_nodes(code);
    error_at := find_problem(literal._string);
    location := String_Literal.location_of_byte(literal, error_at);
    compiler_report("syntax error", location);
}
```

Not run: it is a compile-time macro that reports to the compiler.

Both quoted literals (with every escape) and here-strings (`#string`, `#string,cr`,
`#string,\%`) are mapped. The source is read through the compiler's file system, so the
editor maps against the unsaved buffer.

## Import

```jai
#import "Extensions/String_Literal";
```

## Procedures

| Name | Summary |
| --- | --- |
| `location_of_byte` | The location of byte `byte` of the value of `literal` (a string literal node from `compiler_get_nodes`); `byte == value.count` is the end of the value. |

---

Generated from [`stdlib/Extensions/String_Literal/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/String_Literal/module.jai) and its doc comments. Fix the source, not this page.
