Code that says something in a roundabout way. Default: `warn`.

## bool_comparison

Finds comparing a bool with `true` or `false`.

Category `complexity`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    ready := true;

    if ready == true print("ready\n");
}
```

*Diagnostic*

```text
warning[bool_comparison]: comparing a bool with `true`: `ready == true`
  --> example.jai:6:8
   |
 6 |     if ready == true print("ready\n");
   |        ^^^^^^^^^^^^^
   |
help: write `ready`
   |
 6 ~     if ready print("ready\n");
   |
   = note: `bool_comparison` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    ready := true;

    if ready print("ready\n");
}
```

Only when the other side is a non-constant `bool`.

## identity_op

Finds an operation that changes nothing (`x + 0`, `x * 1`).

Category `complexity`, `warn` by default.

*Example*

```jai
#import "Basic";

size_in_bytes :: (count: int) -> int {
    return count * 1;
}

main :: () {
    print("%\n", size_in_bytes(8));
}
```

*Diagnostic*

```text
warning[identity_op]: `count * 1` is just `count`: `*` with this operand changes nothing
  --> example.jai:4:12
   |
 4 |     return count * 1;
   |            ^^^^^^^^^
   |
help: write `count`
   |
 4 ~     return count;
   |
   = note: `identity_op` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

size_in_bytes :: (count: int) -> int {
    return count;
}

main :: () {
    print("%\n", size_in_bytes(8));
}
```

`0 + x`, operations inside indexes and array literals, and shifts by `0` are left alone inside larger expressions (they line up with neighbours).

A statement that stores the unchanged value back (`x = x + 0;`, `x *= 1;`, `x <<= 0;`, `x &= ~0;`) is reported whole, and the fix removes it with its line. The target must be free of calls, so `a[next()] += 0;` is left alone. `x = x;` is reported by `self_assignment`, which removes the statement the same way.

## index_only_loop

Finds `for i: 0..xs.count-1` where `i` only indexes `xs`.

Category `complexity`, `warn` by default.

*Example*

```jai
#import "Basic";

sum :: (xs: [] int) -> int {
    total := 0;

    for i: 0..xs.count - 1 {
        total += xs[i];
    }

    return total;
}

main :: () {
    print("%\n", sum(.[1, 2, 3]));
}
```

*Diagnostic*

```text
warning[index_only_loop]: `i` is only used to index `xs`
  --> example.jai:6:5
   |
 6 |     for i: 0..xs.count - 1 {
   |     ^^^^^^^^^^^^^^^^^^^^^^
   |
help: loop over the elements: `for xs` and `it`
   |
 6 ~     for xs {
 7 ~         total += it;
   |
   = note: `index_only_loop` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

sum :: (xs: [] int) -> int {
    total := 0;

    for xs {
        total += it;
    }

    return total;
}

main :: () {
    print("%\n", sum(.[1, 2, 3]));
}
```

Becomes `for xs` (or `for *xs` when elements are written). Other uses of `i` become `it_index`.

## int_plus_one

Finds `x >= y + 1`, which is `x > y`.

Category `complexity`, `warn` by default.

*Example*

```jai
#import "Basic";

over_limit :: (count: int, limit: int) -> bool {
    return count >= limit + 1;
}

main :: () {
    print("%\n", over_limit(5, 4));
}
```

*Diagnostic*

```text
warning[int_plus_one]: `count >= limit + 1` is a strict comparison written with `1`
  --> example.jai:4:12
   |
 4 |     return count >= limit + 1;
   |            ^^^^^^^^^^^^^^^^^^
   |
help: write `count > limit`
   |
 4 ~     return count > limit;
   |
   = note: `int_plus_one` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

over_limit :: (count: int, limit: int) -> bool {
    return count > limit;
}

main :: () {
    print("%\n", over_limit(5, 4));
}
```

Integers only, and only the literal `1`. The editor offers the strict comparison. `--fix` leaves it, since where `y + 1` wraps (the top of the type) the two forms differ.

## loop_with_break_condition

Finds `while true { if !c break; ... }`, a loop whose condition is its first statement.

Category `complexity`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    i := 0;

    while true {
        if i >= 10 break;
        i += 1;
    }

    print("%\n", i);
}
```

*Diagnostic*

```text
warning[loop_with_break_condition]: this loop leaves on its first statement; the test belongs in the `while`
  --> example.jai:6:11
   |
 6 |     while true {
   |           ^^^^
   |
help: write `while i < 10` and drop the `if`
   |
 6 -     while true {
 7 -         if i >= 10 break;
 6 +     while i < 10 {
   |
   = note: `loop_with_break_condition` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    i := 0;

    while i < 10 {
        i += 1;
    }

    print("%\n", i);
}
```

A `while true` (macros aside) whose body starts with an `if` without an `else` that only does an unlabelled `break`, with or without braces.

## manual_array_find

Finds a loop that searches an array and breaks with a found flag or index, which `array_find` does.

Category `complexity`, `warn` by default.

*Example*

```jai
#import "Basic";

has :: (names: [] string, wanted: string) -> bool {
    found := false;

    for names {
        if it == wanted {
            found = true;
            break;
        }
    }

    return found;
}

main :: () {
    print("%\n", has(.["ada", "grace"], "grace"));
}
```

*Diagnostic*

```text
warning[manual_array_find]: this loop looks for `wanted` in `names` by hand
  --> example.jai:6:5
   |
 6 |     for names {
   |     ^^^^^^^^^
   |
   = help: `array_find(names, wanted)` returns whether it was found, and the index after that
   = note: `manual_array_find` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

has :: (names: [] string, wanted: string) -> bool {
    found := array_find(names, wanted);
    return found;
}

main :: () {
    print("%\n", has(.["ada", "grace"], "grace"));
}
```

Fires on a `for` over an array whose body is one `if` without an `else`. The `if` compares the loop's value (`it`, or the name given to it) with another expression of the same type that does not mention the loop's names. Its body is assignments of `true`, `false`, the value or the index to variables outside the loop, followed by `break`. Loops over a pointer, in reverse, or with a custom iterator are left alone. So are searches that compare a member (`it.id == key`), which need a comparison function. No fix.

## manual_assign_op

Finds `a = a + b` instead of `a += b`.

Category `complexity`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    total := 10;
    price := 5;

    total = total + price;

    print("%\n", total);
}
```

*Diagnostic*

```text
warning[manual_assign_op]: `total` is updated with `+` spelled out
  --> example.jai:7:5
   |
 7 |     total = total + price;
   |     ^^^^^^^^^^^^^^^^^^^^^
   |
help: write `total += price`
   |
 7 ~     total += price;
   |
   = note: `manual_assign_op` is `warn` by default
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

The target must be side-effect-free and the operation must keep its type.

## manual_clamp

Finds a value kept between two constant bounds by hand instead of with `clamp`.

Category `complexity`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    volume := 140;
    volume = max(0, min(100, volume));
    print("%\n", volume);
}
```

*Diagnostic*

```text
warning[manual_clamp]: `volume` is kept between `0` and `100` by hand
  --> example.jai:5:14
   |
 5 |     volume = max(0, min(100, volume));
   |              ^^^^^^^^^^^^^^^^^^^^^^^^
   |
help: write `clamp(volume, 0, 100)`
   |
 5 ~     volume = clamp(volume, 0, 100);
   |
   = note: `manual_clamp` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    volume := 140;
    volume = clamp(volume, 0, 100);
    print("%\n", volume);
}
```

Numbers with constant bounds, the lower not above the upper (a swapped pair is `min_max`'s).

## manual_index_counter

Finds a counter incremented in a `for` loop that always equals `it_index`.

Category `complexity`, `warn` by default.

*Example*

```jai
#import "Basic";

show :: (names: [] string) {
    n := 0;

    for names {
        print("% %\n", n, it);
        n += 1;
    }
}

main :: () {
    show(.["ada", "grace"]);
}
```

*Diagnostic*

```text
warning[manual_index_counter]: `n` always equals `it_index` of the loop that follows
  --> example.jai:4:5
   |
 4 |     n := 0;
   |     ^
   |
help: use `it_index` instead of counting by hand
   |
 4 -     n := 0;
 7 -         print("% %\n", n, it);
 8 -         n += 1;
 6 +         print("% %\n", it_index, it);
   |
   = note: `manual_index_counter` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

show :: (names: [] string) {
    for names {
        print("% %\n", it_index, it);
    }
}

main :: () {
    show(.["ada", "grace"]);
}
```

`n := 0` right before a forward `for` (in a block, a `case` body or a `#if` branch), `n += 1` at the end of the body (or `defer n += 1`), and `n` unused after the loop.

## needless_bool

Finds `ifx c then true else false` and `if c return true; else return false;`.

Category `complexity`, `warn` by default.

*Example*

```jai
#import "Basic";

is_positive :: (n: int) -> bool {
    if n > 0 return true;
    else return false;
}

main :: () {
    print("%\n", is_positive(3));
}
```

*Diagnostic*

```text
warning[needless_bool]: this `if` returns its own condition as a `bool`
  --> example.jai:4:5
   |
 4 |     if n > 0 return true;
   |     ^^^^^^^^^^^^^^^^^^^^^
   |
help: write `return n > 0;`
   |
 4 -     if n > 0 return true;
 5 -     else return false;
 4 +     return n > 0;
   |
   = note: `needless_bool` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

is_positive :: (n: int) -> bool {
    return n > 0;
}

main :: () {
    print("%\n", is_positive(3));
}
```

A trailing `if c return true; return false;` is left alone when an earlier guard in the block also returns a literal.

## redundant_alias

Finds a local that only exists to be copied into another local or returned.

Category `complexity`, `warn` by default.

*Example*

```jai
#import "Basic";

square :: (n: int) -> int {
    result := n * n;
    return result;
}

main :: () {
    print("%\n", square(4));
}
```

*Diagnostic*

```text
warning[redundant_alias]: `result` is returned right after it is declared
  --> example.jai:4:5
   |
 4 |     result := n * n;
   |     ^^^^^^
   |
help: return the value directly
   |
 4 -     result := n * n;
 5 -     return result;
 4 +     return n * n;
   |
   = note: `redundant_alias` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

square :: (n: int) -> int {
    return n * n;
}

main :: () {
    print("%\n", square(4));
}
```

A narrow style rule, so the fix never changes behaviour. All of these must hold:

- The two statements are adjacent with nothing (not even a comment) between them.
- The first name appears exactly twice in the body.
- The types are identical.
- No `#insert`, `using`, notes or flags are involved.

## redundant_cast

Finds a cast to the type the value already has.

Category `complexity`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    x: s32 = 5;
    y := cast(s32) x;
    print("%\n", y);
}
```

*Diagnostic*

```text
warning[redundant_cast]: `x` is already `s32`
  --> example.jai:5:10
   |
 5 |     y := cast(s32) x;
   |          ^^^^^^^^^^^
   |
help: remove the cast
   |
 5 ~     y := x;
   |
   = note: `redundant_cast` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    x: s32 = 5;
    y := x;
    print("%\n", y);
}
```

Aliases like `c_long` differ per platform, so the value must be declared with the same type spelling.

## redundant_deref

Finds `p.*.field` where `p.field` means the same.

Category `complexity`, `warn` by default.

*Example*

```jai
#import "Basic";

Point :: struct {
    x: int;
    y: int;
}

main :: () {
    p := Point.{ 1, 2 };
    q := *p;

    print("%\n", q.*.x + q.y);
}
```

*Diagnostic*

```text
warning[redundant_deref]: `q.*` is not needed to reach `x`
  --> example.jai:12:19
   |
12 |     print("%\n", q.*.x + q.y);
   |                   ^^
   |
help: write `q.x`: member access already looks through the pointer
   |
12 ~     print("%\n", q.x + q.y);
   |
   = note: `redundant_deref` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

Point :: struct {
    x: int;
    y: int;
}

main :: () {
    p := Point.{ 1, 2 };
    q := *p;

    print("%\n", q.x + q.y);
}
```

Fires when a member is taken from the dereference of an expression whose type is a pointer to a struct or union.

## unnecessary_force_cast

Finds `cast,force` where the value already has the type or the conversion widens.

Category `complexity`, `warn` by default.

*Example*

```jai
#import "Basic";

widen :: (a: s32) -> s64 {
    return cast,force(s64) a;
}

main :: () {
    print("%\n", widen(7));
}
```

*Diagnostic*

```text
warning[unnecessary_force_cast]: `cast,force` from `s32` to `s64` reinterprets nothing and has no range to check
  --> example.jai:4:12
   |
 4 |     return cast,force(s64) a;
   |            ^^^^^^^^^^^^^^
   |
help: remove `,force`: the plain cast does the same
   |
 4 ~     return cast(s64) a;
   |
   = note: `unnecessary_force_cast` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

widen :: (a: s32) -> s64 {
    return cast(s64) a;
}

main :: () {
    print("%\n", widen(7));
}
```

`,force` reinterprets the bits of a number as a float (or back) or of an aggregate as another of the same size. It also skips the range check a plain cast makes when it narrows an integer.

## useless_format

Finds `tprint("%", s)` or `sprint("%", s)` with a string `s`, which only copies it.

Category `complexity`, `warn` by default.

*Example*

```jai
#import "Basic";

greeting :: (name: string) -> string {
    return tprint("%", name);
}

main :: () {
    print("%\n", greeting("Ada"));
}
```

*Diagnostic*

```text
warning[useless_format]: `tprint("%", name)` only copies a string
  --> example.jai:4:12
   |
 4 |     return tprint("%", name);
   |            ^^^^^^^^^^^^^^^^^
   |
help: use the string itself, or `copy_string` for a copy you own
   |
 4 ~     return name;
   |
   = note: `useless_format` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

greeting :: (name: string) -> string {
    return name;
}

main :: () {
    print("%\n", greeting("Ada"));
}
```

Fires on a call of a procedure noted `@FormatsToString` (the library's `tprint` and `sprint`) whose format is exactly `"%"` and whose single value is a `string`.

---

Generated from [`docs/reference/lint-rules.md`](https://github.com/matteopolak/jacket/blob/main/docs/reference/lint-rules.md).
