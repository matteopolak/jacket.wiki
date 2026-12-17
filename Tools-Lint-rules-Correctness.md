Code that is wrong: it does not do what it says. Default: `deny`.

## absurd_comparison

Finds a comparison an unsigned value always passes or fails (`u >= 0`).

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

countdown :: (n: u32) {
    i := n;
    while i >= 0 {
        print("%\n", i);
        i -= 1;
    }
}

main :: () {
    countdown(3);
}
```

*Diagnostic*

```text
error[absurd_comparison]: `i >= 0` is always `true`
  --> example.jai:5:11
   |
 5 |     while i >= 0 {
   |           ^^^^^^
   |
help: `u32` is unsigned and holds nothing below 0; compare with a signed value, or drop the check
   |
 5 ~     while true {
   |
   = note: `absurd_comparison` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

countdown :: (n: u32) {
    i := n;
    while i > 0 {
        print("%\n", i);
        i -= 1;
    }
}

main :: () {
    countdown(3);
}
```

An unsigned value is never below zero, so counting down an unsigned `i` with `while i >= 0` never stops.

## almost_swapped

Finds `a = b; b = a;`, a swap that sets both to `b`.

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

main :: () {
    a := 1;
    b := 2;

    a = b;
    b = a;

    print("% %\n", a, b);
}
```

*Diagnostic*

```text
error[almost_swapped]: this sets both `a` and `b` to `b`
  --> example.jai:7:5
   |
 7 |     a = b;
   |     ^^^^^^
   |
help: to swap them, write `a, b = b, a;`
   |
 7 -     a = b;
 8 -     b = a;
 7 +     a, b = b, a;
   |
   = note: `almost_swapped` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    a := 1;
    b := 2;

    tmp := a;

    a = b;
    b = tmp;

    print("% %\n", a, b);
}
```

Two consecutive statements with side-effect-free sides of the same type.

## bad_bit_mask

Finds a mask test that can never match (`(x & 4) == 1`, `(x | 2) == 0`).

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

can_write :: (flags: u32) -> bool {
    return (flags & 4) == 1;
}

main :: () {
    print("%\n", can_write(5));
}
```

*Diagnostic*

```text
error[bad_bit_mask]: `(flags & 4) == 1` is always `false`: `& 4` leaves only the bits of 4, and 1 has others
  --> example.jai:4:13
   |
 4 |     return (flags & 4) == 1;
   |             ^^^^^^^^^^^^^^^
   |
help: compare with the mask itself (`(x & m) == m`) or test for non-zero
   |
 4 ~     return false;
   |
   = note: `bad_bit_mask` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

can_write :: (flags: u32) -> bool {
    return (flags & 4) != 0;
}

main :: () {
    print("%\n", can_write(5));
}
```

`x & m` has only bits of `m`, so a constant with a bit outside `m` is never equal to it. `x | m` always has the bits of `m`, so a constant missing one never equals it.

## defer_frees_returned

Finds `defer free(p);` followed by `return p;`, which hands back freed memory.

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";
#import "String";

full_name :: (first: string) -> string {
    name := join(first, " Smith");
    defer free(name);
    return name;
}

main :: () {
    name := full_name("Ada");
    print("%\n", name);
}
```

*Diagnostic*

```text
error[defer_frees_returned]: `name` is returned, but the `defer` above frees it
  --> example.jai:7:12
   |
 7 |     return name;
   |            ^^^^
   |
help: the deferred call runs after the value is returned: drop the `defer`, or return a copy
   |
 6 -     defer free(name);
   |
   = note: `defer_frees_returned` is `deny` by default
```

*Fixed*

```jai
#import "Basic";
#import "String";

full_name :: (first: string) -> string {
    name := join(first, " Smith");
    return name;
}

main :: () {
    name := full_name("Ada");
    print("%\n", name);
    free(name);
}
```

The `defer` must be a single call that frees its first argument, a local.

## double_free

Finds two calls that free the same variable with nothing in between (`free(p); free(p);`).

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

Node :: struct {
    value: int;
}

main :: () {
    node := New(Node);
    node.value = 3;
    print("%\n", node.value);

    free(node);
    free(node);
}
```

*Diagnostic*

```text
error[double_free]: `node` is freed a second time
  --> example.jai:13:5
   |
 8 |     node := New(Node);
   |             --------- storage derived here
   ...
12 |     free(node);
   |     ---------- storage invalidated here
13 |     free(node);
   |     ^^^^^^^^^^
   |
help: remove the second call, or assign `node` a new value in between
   |
13 -     free(node);
   |
   = note: `double_free` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

Node :: struct {
    value: int;
}

main :: () {
    node := New(Node);
    node.value = 3;
    print("%\n", node.value);

    free(node);
}
```

A value freed or closed on every path, then freed or closed again (`free(p); free(p);`, `close(f); close(f);`), through copies and wrappers. See [lifetime rules](Tools-jailint#lifetime-rules).

## element_count_as_bytes

Finds `memcpy(d, xs.data, xs.count)` with elements wider than a byte.

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

copy_values :: (dest: [] s32, values: [] s32) {
    memcpy(dest.data, values.data, values.count);
}

main :: () {
    a: [4] s32;
    b := s32.[1, 2, 3, 4];
    copy_values(a, b);
    print("%\n", a);
}
```

*Diagnostic*

```text
error[element_count_as_bytes]: `values.count` counts `s32` elements, but this argument is a number of bytes
  --> example.jai:4:36
   |
 4 |     memcpy(dest.data, values.data, values.count);
   |                                    ^^^^^^^^^^^^
   |
help: multiply by the element size: `values.count * size_of(s32)`
   |
 4 ~     memcpy(dest.data, values.data, values.count * size_of(s32));
   |
   = note: `element_count_as_bytes` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

copy_values :: (dest: [] s32, values: [] s32) {
    memcpy(dest.data, values.data, values.count * size_of(s32));
}

main :: () {
    a: [4] s32;
    b := s32.[1, 2, 3, 4];
    copy_values(a, b);
    print("%\n", a);
}
```

Only when `xs.data` is another argument of the same call, so the count clearly describes that array.

## impossible_comparison

Finds comparisons of one integer that never pass together (`x > 5 && x < 3`).

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

is_live :: (code: int) -> bool {
    return code != 404 || code != 410;
}

main :: () {
    print("%\n", is_live(200));
}
```

*Diagnostic*

```text
error[impossible_comparison]: `code != 404 || code != 410` is always `true`
  --> example.jai:4:12
   |
 4 |     return code != 404 || code != 410;
   |            ^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
help: every integer passes one of these comparisons: was `&&` meant?
   |
 4 ~     return code != 404 && code != 410;
   |
   = note: `impossible_comparison` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

is_live :: (code: int) -> bool {
    return code != 404 && code != 410;
}

main :: () {
    print("%\n", is_live(200));
}
```

Only integer expressions compared with integer literals, within one run of `&&` or `||`.

## min_max

Finds `min(0, max(100, x))`, a clamp that is always one bound.

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

main :: () {
    volume := 140;
    volume = min(0, max(100, volume));
    print("%\n", volume);
}
```

*Diagnostic*

```text
error[min_max]: this is always `0`: the bounds are swapped
  --> example.jai:5:14
   |
 5 |     volume = min(0, max(100, volume));
   |              ^^^^^^^^^^^^^^^^^^^^^^^^
   |
help: to keep a value between 0 and 100, write `clamp(value, 0, 100)`
   |
 5 ~     volume = clamp(volume, 0, 100);
   |
   = note: `min_max` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    volume := 140;
    volume = min(100, max(0, volume));
    print("%\n", volume);
}
```

Literal bounds only, with procedures that select the smaller or larger argument (the library's `min`/`max`).

## misrefactored_assign_op

Finds `a += a + b`, an update that applies the operator to `a` twice.

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

main :: () {
    total := 10;
    price := 5;

    total += total + price;

    print("%\n", total);
}
```

*Diagnostic*

```text
error[misrefactored_assign_op]: `total += total + ...` applies `+` to `total` twice
  --> example.jai:7:5
   |
 7 |     total += total + price;
   |     ^^^^^^^^^^^^^^^^^^^^^^
   |
help: `+=` already starts from `total`: write `total += price`
   |
 7 ~     total += price;
   |
   = note: `misrefactored_assign_op` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    total := 10;
    price := 5;

    total += price;

    print("%\n", total);
}
```

The same operator on both sides, and a side-effect-free target of a number type spelled the same in both places (`a op= a op b`). For `+ * & | ^` on integers it also covers `a op= b op a`.

## range_past_count

Finds `for i: 0..xs.count` indexing `xs[i]`, one past the end.

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

main :: () {
    names := string.["a", "b", "c"];
    for i: 0..names.count {
        print("%\n", names[i]);
    }
}
```

*Diagnostic*

```text
error[range_past_count]: `names.count` is one past the last index of `names`
  --> example.jai:5:15
   |
 5 |     for i: 0..names.count {
   |               ^^^^^^^^^^^
   |
help: ranges include their end: write `names.count - 1`
   |
 5 ~     for i: 0..names.count - 1 {
   |
   = note: `range_past_count` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    names := string.["a", "b", "c"];
    for i: 0..names.count - 1 {
        print("%\n", names[i]);
    }
}
```

Ranges include their end. Quiet when the body mentions `xs.count` (it may guard the index).

## remove_in_for

Finds removing from an array while a `for` walks it forward.

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

main :: () {
    xs: [..] int;

    array_add(*xs, 1, 2, 2, 3);

    for xs {
        if it == 2 array_unordered_remove_by_index(*xs, it_index);
    }

    print("%\n", xs);
}
```

*Diagnostic*

```text
error[remove_in_for]: `array_unordered_remove_by_index` changes `xs` while this `for` walks it
  --> example.jai:9:20
   |
 8 |     for xs {
   |         -- this collection's cursor advances after removal
 9 |         if it == 2 array_unordered_remove_by_index(*xs, it_index);
   |                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
help: the element moved into the freed slot is skipped; use `remove it;` (or loop backwards with `for < xs`)
   |
 9 ~         if it == 2 remove it;
   |
   = note: `remove_in_for` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    xs: [..] int;

    array_add(*xs, 1, 2, 2, 3);

    for xs {
        if it == 2 remove it;
    }

    print("%\n", xs);
}
```

The loop steps past the element moved into the removed slot. Fires when a removal at the cursor reaches the loop's step on every path. `break`, `return` or writing the index yourself stops it. Removal inferred through a wrapper counts.

## returned_local_address

Finds `return *x;` with `x` a local, a pointer into a stack frame that is gone.

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

Point :: struct {
    x, y: int;
}

origin :: () -> *Point {
    p: Point;
    return *p;
}

main :: () {
    p := origin();
    print("%\n", p.x);
}
```

*Diagnostic*

```text
error[returned_local_address]: this returns the address of the local `p`, which is gone once the procedure returns
  --> example.jai:9:12
   |
 9 |     return *p;
   |            ^^
   |            -- stack storage borrowed here
   |
   = help: return the value itself, take the memory from an allocator (`New`, `alloc`), or have the caller pass the place to fill
   = note: `returned_local_address` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

Point :: struct {
    x, y: int;
}

origin :: () -> *Point {
    p := New(Point);
    return p;
}

main :: () {
    p := origin();
    print("%\n", p.x);
    free(p);
}
```

Covers locals, by-value parameters (the copy is the callee's), `for` variables and views of local fixed arrays, through copies, fields and `Any`. Literals the compiler keeps alive are fine.

## reversed_range

Finds a range whose start is above its end, which never runs.

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

main :: () {
    for i: 10..0 {
        print("%\n", i);
    }
}
```

*Diagnostic*

```text
error[reversed_range]: the range `10..0` is empty: ranges count up
  --> example.jai:4:12
   |
 4 |     for i: 10..0 {
   |            ^^^^^
   |
help: to count down, write `for < ...: 0..10`
   |
 4 ~     for < i: 0..10 {
   |
   = note: `reversed_range` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    for < i: 0..10 {
        print("%\n", i);
    }
}
```

Counting down is `for < i: 0..10`. The fix changes behaviour, so it is editor-only.

## string_literal_write

Finds a write into a string literal, which is read-only (`s := "abc"; s[0] = x;`).

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

main :: () {
    word := "hello";
    word[0] = #char "j";
    print("%\n", word);
}
```

*Diagnostic*

```text
error[string_literal_write]: `word[0]` writes into a string literal: `word` still holds one, and literals are read-only
  --> example.jai:5:5
   |
 5 |     word[0] = #char "j";
   |     ^^^^^^^
   |
help: copy it where `word` is declared: `copy_string("hello")` (free the copy when done)
   |
 4 ~     word := copy_string("hello");
   |
   = note: `string_literal_write` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    word := copy_string("hello");
    word[0] = #char "j";
    print("%\n", word);
    free(word);
}
```

Literals are read-only and equal literals share storage, so the write is a runtime error (interpreter) or a crash (native).

## unconditional_recursion

Finds a procedure that calls itself on every path, so it never returns.

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

Pool :: struct {
    slots: [..] int;
}

free :: (pool: *Pool) {
    array_free(pool.slots);
    free(pool);
}

main :: () {
    pool := New(Pool);
    free(pool);
}
```

*Diagnostic*

```text
error[unconditional_recursion]: `free` calls itself on every path, so it never returns
  --> example.jai:9:5
   |
 9 |     free(pool);
   |     ^^^^
   |
   = help: if a different procedure was meant, give the call an argument that selects it (`free(cast(*void) p)`); otherwise end the recursion with a condition
   = note: `unconditional_recursion` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

Pool :: struct {
    slots: [..] int;
}

free :: (pool: *Pool) {
    array_free(pool.slots);
    free(cast(*void) pool);
}

main :: () {
    pool := New(Pool);
    free(pool);
}
```

A named procedure whose body reaches a call to itself on every path, so it never returns. The usual cause is a rename: `free :: (pool: *Pool)` ending in `free(pool)` calls itself, where `free(cast(*void) pool)` calls the library's `free`. Which procedure a call reaches is decided by overload resolution, so a call that picks another overload is not recursion.

Reported when the first statement that can matter calls the procedure in a place that always runs: nothing before it returns, and for an `if` both branches do. A call under `&&`, `||`, an `ifx` branch, a loop body or a `switch` case is not counted. Polymorphic procedures and macros are not checked.

## uninit_read

Finds a variable declared `= ---` read before anything is written to it.

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

sum :: (xs: [] int) -> int {
    total: int = ---;
    for xs total += it;
    return total;
}

main :: () {
    print("%\n", sum(int.[1, 2, 3]));
}
```

*Diagnostic*

```text
error[uninit_read]: `total` is read here before anything is written to it
  --> example.jai:5:12
   |
 5 |     for xs total += it;
   |            ^^^^^
   |
help: `= ---` leaves `total` holding whatever was in memory: give it a value first, or drop the `= ---`
   |
 4 ~     total: int;
   |
   = note: `uninit_read` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

sum :: (xs: [] int) -> int {
    total := 0;
    for xs total += it;
    return total;
}

main :: () {
    print("%\n", sum(int.[1, 2, 3]));
}
```

The first mention after the declaration, in the same block, decides. A write anywhere (even inside an `if`) ends the check, so only straight-line reads are reported.

## use_after_free

Finds a variable read after a call freed it (`free(p); use(p);`, or a wrapper that frees).

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

Node :: struct {
    value: int;
}

main :: () {
    node := New(Node);
    node.value = 7;

    free(node);
    print("%\n", node.value);
}
```

*Diagnostic*

```text
error[use_after_free]: `node` is used after the call above freed it
  --> example.jai:12:18
   |
 8 |     node := New(Node);
   |             --------- storage derived here
   ...
11 |     free(node);
   |     ---------- storage invalidated here
12 |     print("%\n", node.value);
   |                  ^^^^
   |
   = help: free it after its last use, or give it a new value before using it again
   = note: `use_after_free` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

Node :: struct {
    value: int;
}

main :: () {
    node := New(Node);
    node.value = 7;

    print("%\n", node.value);
    free(node);
}
```

A pointer read after every path to it freed its storage: `free(p)`, `array_free(*xs)` then `xs.data`, a wrapper that frees, a `defer` that already ran. See [lifetime rules](Tools-jailint#lifetime-rules).

## wrapping_constant

Finds a constant that wraps to the type the other operand gives it (`(0xffff_ffff - 40) / h`).

Category `correctness`, `deny` by default.

*Example*

```jai
#import "Basic";

bucket :: (id: s32) -> s32 {
    return id % 0x8000_0000;
}

main :: () {
    print("%\n", bucket(5));
}
```

*Diagnostic*

```text
error[wrapping_constant]: constant `0x8000_0000` is 2147483648, which does not fit in `s32`: `%` uses it as -2147483648
  --> example.jai:4:17
   |
 4 |     return id % 0x8000_0000;
   |                 ^^^^^^^^^^^ `s32` comes from `id`
   |
help: to use 2147483648, compute in `s64` (`cast(s64) id`); to mean -2147483648, write -2147483648
   |
 4 ~     return cast(s64) id % 0x8000_0000;
   |
   = note: `wrapping_constant` is `deny` by default
```

*Fixed*

```jai
#import "Basic";

bucket :: (id: s32) -> s32 {
    return id % 0x7fff_ffff;
}

main :: () {
    print("%\n", bucket(5));
}
```

A constant takes the other operand's type, so the first divides `-41` by `h`.

---

Generated from [`docs/reference/lint-rules.md`](https://github.com/matteopolak/jacket/blob/main/docs/reference/lint-rules.md).
