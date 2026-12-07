Code that could be faster. Default: `warn`.

## format_push_string

Finds `append(*b, tprint(...))`, which formats into a new string to add it to a builder.

Category `perf`, `warn` by default.

*Example*

```jai
#import "Basic";

describe :: (name: string, value: int) -> string {
    builder: String_Builder;
    defer free_buffers(*builder);

    append(*builder, tprint("%: %\n", name, value));

    return builder_to_string(*builder);
}

main :: () {
    print("%\n", describe("x", 1));
}
```

*Diagnostic*

```text
warning[format_push_string]: `tprint` formats into a new string just to append it to a builder
  --> example.jai:7:5
   |
 7 |     append(*builder, tprint("%: %\n", name, value));
   |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
help: `print_to_builder` writes into the builder directly
   |
 7 ~     print_to_builder(*builder, "%: %\n", name, value);
   |
   = note: `format_push_string` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

describe :: (name: string, value: int) -> string {
    builder: String_Builder;
    defer free_buffers(*builder);

    print_to_builder(*builder, "%: %\n", name, value);

    return builder_to_string(*builder);
}

main :: () {
    print("%\n", describe("x", 1));
}
```

Fires on a call of a procedure noted `@AppendsString` (the library's `append` of a string) whose string is a call of one noted `@FormatsToString` (`tprint`, `sprint`).

## manual_memcpy

Finds `for i: 0..n-1 { dst[i] = src[i]; }`, an element-by-element copy `memcpy` does at once.

Category `perf`, `warn` by default.

*Example*

```jai
#import "Basic";

copy_all :: (dst: *int, src: [] int, count: int) {
    for i: 0..count - 1 {
        dst[i] = src[i];
    }
}

main :: () {
    values := int.[1, 2, 3, 4];
    out: [4] int;

    copy_all(out.data, values, 4);
    print("%\n", out);
}
```

*Diagnostic*

```text
warning[manual_memcpy]: this loop copies `src` into `dst` one element at a time
  --> example.jai:4:5
   |
 4 |     for i: 0..count - 1 {
   |     ^^^^^^^^^^^^^^^^^^^^
   |
   = help: copy the elements at once: `memcpy(dst, src.data, count * size_of(s64))`
   = note: `manual_memcpy` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

copy_all :: (dst: *int, src: [] int, count: int) {
    memcpy(dst, src.data, count * size_of(int));
}

main :: () {
    values := int.[1, 2, 3, 4];
    out: [4] int;

    copy_all(out.data, values, 4);
    print("%\n", out);
}
```

Fires on a `for` over a range starting at `0` whose only statement is `dst[i] = src[i];` with `i` the loop's variable. `dst` and `src` must be different names or member paths, both arrays or pointers, with the same element type on both sides.

## useless_resizable

Finds a local `[..] T` that is only filled with a known number of `array_add` calls and never resized.

Category `perf`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    parts: [..] string;

    defer array_free(parts);

    array_add(*parts, "a");
    array_add(*parts, "b");

    for parts print("%\n", it);
}
```

*Diagnostic*

```text
warning[useless_resizable]: `parts` is a resizable array that only ever holds 2 elements
  --> example.jai:4:5
   |
 4 |     parts: [..] string;
   |     ^^^^^
   |
   = help: a fixed array does not allocate: `parts: [2] string;`, and the call that frees it goes away
   = note: `useless_resizable` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    parts := string.["a", "b"];

    for parts print("%\n", it);
}
```

A resizable array allocates and has to be freed. A handful of elements known up front fit in a fixed array on the stack (`parts: [2] string`).

---

Generated from [`docs/reference/lint-rules.md`](https://github.com/matteopolak/jacket/blob/main/docs/reference/lint-rules.md). Fix the source, not this page.
