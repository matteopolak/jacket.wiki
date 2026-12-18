Code that is most likely wrong, or does nothing. Default: `warn`.

## bitwise_precedence

Finds a bitwise operator that binds differently than in C (`1 << n - 1`).

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

low_bits :: (bits: int) -> int {
    return 1 << bits - 1;
}

main :: () {
    print("%\n", low_bits(4));
}
```

*Diagnostic*

```text
warning[bitwise_precedence]: `<<` binds tighter than `-` in Jai, unlike in C
  --> example.jai:4:12
   |
 4 |     return 1 << bits - 1;
   |            ^^^^^^^^^^^^^
   |
help: `<<` binds first here: write `(1 << bits)`
   |
 4 ~     return (1 << bits) - 1;
   |
   = note: `bitwise_precedence` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

low_bits :: (bits: int) -> int {
    return (1 << bits) - 1;
}

main :: () {
    print("%\n", low_bits(4));
}
```

Jai gives all bitwise and shift operators one level above `*`, grouped left to right, so `1 << n - 1` is `(1 << n) - 1`.

## constant_condition

Finds an `if` or `while` whose condition the compiler shows is always true or false.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

check :: (count: s64) {
    if count > 10 {
        if count < 5 {
            print("never\n");
        }
    }
}

main :: () {
    check(20);
}
```

*Diagnostic*

```text
warning[constant_condition]: this condition is always `false`
  --> example.jai:5:12
   |
 5 |         if count < 5 {
   |            ^^^^^^^^^
   |
   = help: the code it guards never runs: the values its operands can take here decide it; remove the test or fix the logic around it
   = note: `constant_condition` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

check :: (count: s64) {
    if count > 10 {
        if count < 50 {
            print("between\n");
        }
    }
}

main :: () {
    check(20);
}
```

Reports the condition behind a branch that never runs, such as `if count < 5` inside `if count > 10`, or an `else` after a test that always holds. It reads the compiler's reachability facts (`jaic::sema::reachability` and `jaic::ide::values`, the code the editor fades). A condition that depends on the compile target (`OS`, `CPU`, `ARCHITECTURE`, a size or alignment that differs between targets, or a constant made from them) is not reported, nor is the code it guards faded: another target takes the other branch.

## defer_in_loop

Finds a `defer` in a loop body that cleans up something from outside the loop.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    buffer := alloc(64);
    names := string.["a", "b", "c"];

    for names {
        defer free(buffer);
        print("%\n", it);
    }
}
```

*Diagnostic*

```text
warning[defer_in_loop]: this `defer` runs at the end of every iteration, not when the procedure returns
  --> example.jai:8:9
   |
 8 |         defer free(buffer);
   |         ^^^^^^^^^^^^^^^^^^
   |
   = help: move it before the loop if it should run once
   = note: `defer_in_loop` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    buffer := alloc(64);

    defer free(buffer);

    names := string.["a", "b", "c"];

    for names {
        print("%\n", it);
    }
}
```

The loop body's scope ends every iteration, so `defer free(buffer)` frees an outer buffer after the first pass.

## dropped_result

Finds a call drops the `bool` that follows the values it keeps (`n := to_integer(s);`).

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

parse :: (text: string) -> int, bool {
    if text == "7" return 7, true;
    return 0, false;
}

main :: () {
    value := parse("x");
    print("%\n", value);
}
```

*Diagnostic*

```text
warning[dropped_result]: `parse` returns 2 values but this keeps 1; the next value is a `bool`, which usually says whether the call worked
  --> example.jai:9:14
   |
 9 |     value := parse("x");
   |              ^^^^^^^^^^
   |
help: receive the flag, or write `, _` to show it is ignored on purpose
   |
 9 ~     value, _ := parse("x");
   |
   = note: `dropped_result` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

parse :: (text: string) -> int, bool {
    if text == "7" return 7, true;
    return 0, false;
}

main :: () {
    value, ok := parse("x");
    if !ok print("not a number\n");
    else print("%\n", value);
}
```

A declaration or assignment whose right side is one call that returns more values than the left side names, where the first dropped value (the one right after the last kept) is a `bool`. `value := parse(text);` quietly turns a failed parse into `0`.

## duplicate_condition

Finds an `else if` that repeats an earlier condition.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

describe :: (key: int) {
    if key == 1 print("one\n");
    else if key == 2 print("two\n");
    else if key == 1 print("uno\n");
}

main :: () {
    describe(1);
}
```

*Diagnostic*

```text
warning[duplicate_condition]: `key == 1` was already tested earlier in this chain
  --> example.jai:6:13
   |
 6 |     else if key == 1 print("uno\n");
   |             ^^^^^^^^
   |
help: this branch can never run: was another condition meant?
   |
 6 -     else if key == 1 print("uno\n");
   |
   = note: `duplicate_condition` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

describe :: (key: int) {
    if key == 1 print("one\n");
    else if key == 2 print("two\n");
    else if key == 3 print("three\n");
}

main :: () {
    describe(1);
}
```

Conditions must be side-effect-free. A call in between restarts the comparison.

## erasing_op

Finds an operation that is always `0` (`x * 0`, `x & 0`).

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

offset :: (row: int, col: int) -> int {
    return row * 0 + col;
}

main :: () {
    print("%\n", offset(2, 3));
}
```

*Diagnostic*

```text
warning[erasing_op]: `row * 0` is always `0`
  --> example.jai:4:12
   |
 4 |     return row * 0 + col;
   |            ^^^^^^^
   |
help: `*` with this literal erases `row`: was another value meant?
   |
 4 ~     return 0 + col;
   |
   = note: `erasing_op` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

offset :: (row: int, col: int) -> int {
    return row * 8 + col;
}

main :: () {
    print("%\n", offset(2, 3));
}
```

Left alone inside an index or array literal, where a `0 *` lines up with other rows.

## identical_branches

Finds an `if`/`else` or `ifx` whose branches are the same.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    n := 3;
    label := ifx n > 0 then "positive" else "positive";
    print("%\n", label);
}
```

*Diagnostic*

```text
warning[identical_branches]: both branches of this `ifx` are the same
  --> example.jai:5:14
   |
 5 |     label := ifx n > 0 then "positive" else "positive";
   |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
help: the condition decides nothing: was one branch meant to differ?
   |
 5 ~     label := "positive";
   |
   = note: `identical_branches` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    n := 3;
    label := ifx n > 0 then "positive" else "not positive";
    print("%\n", label);
}
```

Compared by tokens. Empty branches, `#if`, and the last link of an `else if` chain are left alone.

## identical_operands

Finds an operator with the same expression on both sides (`a == a`).

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

Vec :: struct {
    x: int;
    y: int;
}

same :: (a: Vec, b: Vec) -> bool {
    return a.x == b.x && a.y == a.y;
}

main :: () {
    print("%\n", same(.{ 1, 2 }, .{ 1, 3 }));
}
```

*Diagnostic*

```text
warning[identical_operands]: both sides of `==` are `a.y`
  --> example.jai:9:26
   |
 9 |     return a.x == b.x && a.y == a.y;
   |                          ^^^^^^^^^^
   |
   = help: the result is always `true`; was one side meant to be something else?
   = note: `identical_operands` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

Vec :: struct {
    x: int;
    y: int;
}

same :: (a: Vec, b: Vec) -> bool {
    return a.x == b.x && a.y == b.y;
}

main :: () {
    print("%\n", same(.{ 1, 2 }, .{ 1, 3 }));
}
```

Float `==`, `!=` and `-` are left alone (NaN tests), as are operator procedures.

## infinite_loop

Finds a `while` whose condition nothing in the loop changes.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

sum :: (values: [] int) -> int {
    total := 0;
    i := 0;

    while i < values.count {
        total += values[i];
    }

    return total;
}

main :: () {
    print("%\n", sum(.[1, 2, 3]));
}
```

*Diagnostic*

```text
warning[infinite_loop]: this loop's condition never changes inside it
  --> example.jai:7:11
   |
 7 |     while i < values.count {
   |           ^^^^^^^^^^^^^^^^
   |
   = help: nothing in the loop assigns `i` or `values`, and it has no `break` or `return`: once entered it never ends
   = note: `infinite_loop` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

sum :: (values: [] int) -> int {
    total := 0;
    i := 0;

    while i < values.count {
        total += values[i];
        i += 1;
    }

    return total;
}

main :: () {
    print("%\n", sum(.[1, 2, 3]));
}
```

The condition reads only locals, parameters and literals. Bodies with `break`, `return`, `#insert`, `#asm`, `using`, macro calls or taken addresses are skipped.

## integer_division_in_float

Finds an integer division whose result is used as a float.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    done := 3;
    total := 4;
    ratio := cast(float) (done / total);
    print("%\n", ratio);
}
```

*Diagnostic*

```text
warning[integer_division_in_float]: integer division `done / total` is converted to a float: the remainder is lost first
  --> example.jai:6:27
   |
 6 |     ratio := cast(float) (done / total);
   |                           ^^^^^^^^^^^^
   |
help: divide as floats: `cast(float) done / total`
   |
 6 ~     ratio := cast(float) (cast(float) done / total);
   |
   = note: `integer_division_in_float` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    done := 3;
    total := 4;
    ratio := cast(float) done / cast(float) total;
    print("%\n", ratio);
}
```

Operands are typed before the cast, so the integers divide first.

## leaked_temporary

Finds an inferred owned result that is only compared, measured, indexed or printed, so nothing can free it.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

is_seven :: (n: int) -> bool {
    return sprint("%", n) == "7";
}

main :: () {
    print("%\n", is_seven(7));
}
```

*Diagnostic*

```text
warning[leaked_temporary]: the memory `sprint` allocates is only compared and never freed
  --> example.jai:4:12
   |
 4 |     return sprint("%", n) == "7";
   |            ^^^^^^^^^^^^^^
   |
   = help: keep it in a local and `defer free` it, or use a temporary-storage procedure such as `tprint`
   = note: `leaked_temporary` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

is_seven :: (n: int) -> bool {
    return tprint("%", n) == "7";
}

main :: () {
    print("%\n", is_seven(7));
}
```

A call of a procedure that allocates its result (`sprint`, `join`, `copy_string`, ...) whose result is used where it is read and dropped at once: an operand of a comparison, the receiver of `.count` or of an index, or a value argument of a `@PrintLike` call.

## modified_range_bound

Finds a variable bounding a `for` range assigned in the loop, which does not change it.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

count_nonzero :: (xs: [] int) -> int {
    n := xs.count;

    for 0..n - 1 {
        if xs[it] == 0 n -= 1;
    }

    return n;
}

main :: () {
    print("%\n", count_nonzero(.[1, 0, 2]));
}
```

*Diagnostic*

```text
warning[modified_range_bound]: `n` bounds this loop's range, which was fixed before the first iteration: changing it here does not change the loop
  --> example.jai:7:24
   |
 7 |         if xs[it] == 0 n -= 1;
   |                        ^
   |
   = help: use a `while` loop if the bound should follow the change, or a separate variable if it should not
   = note: `modified_range_bound` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

count_nonzero :: (xs: [] int) -> int {
    n := xs.count;

    for xs {
        if it == 0 n -= 1;
    }

    return n;
}

main :: () {
    print("%\n", count_nonzero(.[1, 0, 2]));
}
```

Only locals named directly in a range end (`n` in `0..n-1`). `xs.count` bounds are left alone.

## no_effect

Finds a statement that computes a value and drops it (`x == 5;`).

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    total := 1;
    total + 1;
    print("%\n", total);
}
```

*Diagnostic*

```text
warning[no_effect]: this statement has no effect
  --> example.jai:5:5
   |
 5 |     total + 1;
   |     ^^^^^^^^^
   |
help: to update `total`, write `total += 1;`
   |
 5 ~     total += 1;
   |
   = note: `no_effect` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    total := 1;
    total += 1;
    print("%\n", total);
}
```

An expression statement containing no call. The editor offers the likely intent: `==` becomes `=`, `x + 1;` becomes `x += 1;`, a procedure name gets `()`, and any other statement is removed.

## note_ends_with_separator

Finds a note whose text ends with `,` or `;`, which was probably meant to end the list or statement.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

helper :: () {} @tag;

main :: () {
    helper();
    print("done\n");
}
```

*Diagnostic*

```text
warning[note_ends_with_separator]: `;` is part of the note `@tag;`
  --> example.jai:3:17
   |
 3 | helper :: () {} @tag;
   |                 ^^^^^
   |
help: put a space before the `;` to end the note there
   |
 3 ~ helper :: () {} @tag ;
   |
   = note: `note_ends_with_separator` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

helper :: () {} @tag ;

main :: () {
    helper();
    print("done\n");
}
```

A plain note (not `@"..."`) whose text ends with `,` or `;`. The punctuation is part of the note, so it no longer ends the parameter list or statement; the editor offers a space before it.

## pointer_into_resizable

Finds a pointer into a resizable array used after a `@GrowsArray` call may have moved the array (`p := *xs[i]; array_add(*xs, v); use(p);`).

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

Item :: struct {
    value: int;
}

main :: () {
    items: [..] Item;

    defer array_free(items);

    array_add(*items, .{ 1 });
    items.count = items.allocated;
    first := *items[0];

    array_add(*items, .{ 2 });

    print("%\n", first.value);
}
```

*Diagnostic*

```text
warning[pointer_into_resizable]: `first` points into `items`, which `array_add` may have moved by now
  --> example.jai:18:18
   |
14 |     first := *items[0];
   |              --------- pointer derived here
   ...
16 |     array_add(*items, .{ 2 });
   |     ------------------------- `items` storage invalidated here
   ...
18 |     print("%\n", first.value);
   |                  ^^^^^ pointer used here after its storage was invalidated
   |
   = help: take the pointer again after the array has grown, or keep the index instead
   = note: `pointer_into_resizable` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

Item :: struct {
    value: int;
}

main :: () {
    items: [..] Item;

    defer array_free(items);

    array_add(*items, .{ 1 });
    first := items[0];

    array_add(*items, .{ 2 });

    print("%\n", first.value);
}
```

A resizable array that outgrows its storage gets a new block and frees the old one, so a pointer taken into the old block dangles. It uses the [lifetime engine](Tools-jailint#lifetime-rules). `pointer_lifetime` also covers removals and moves.

By default it reports growth that happens on every path. Strict mode also reports growth on one branch:

```jai
first := *names[0];
if verbose  array_add(*names, "grace");
print("%\n", first.*);   // strict: `first` may outlive the storage it refers to
```

See [Must and strict](Learn-Memory-safety-and-the-linter#must-and-strict) for the full example and output.

## push_in_static_if

Finds a scoped push directly in an `#if` arm, which lasts past the arm.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

USE_ARENA :: true;

main :: () {
    arena := context.allocator;

    #if USE_ARENA {
        push_allocator(arena);
    }

    print("%\n", alloc(8) != null);
}
```

*Diagnostic*

```text
warning[push_in_static_if]: this push lasts until the end of the enclosing procedure, not the end of the `#if` arm
  --> example.jai:9:9
   |
 9 |         push_allocator(arena);
   |         ^^^^^^^^^^^^^^^^^^^^^
   |
   = help: wrap it and the code it covers in a `{ }` block, or move it out of the `#if`
   = note: `push_in_static_if` is `warn` by default
```

`#if` adds no scope, so `push_allocator(a);` directly in an `#if` or `#else` arm lasts to the end of the enclosing block or procedure, not the arm.

## self_assignment

Finds a value assigned to itself (`x = x;`).

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

Size :: struct {
    width: int;
    height: int;
}

set_width :: (size: *Size, width: int) {
    width = width;
}

main :: () {
    s: Size;
    set_width(*s, 4);
    print("%\n", s);
}
```

*Diagnostic*

```text
warning[self_assignment]: `width` is assigned to itself
  --> example.jai:9:5
   |
 9 |     width = width;
   |     ^^^^^^^^^^^^^
   |
help: this does nothing; was another value or target meant? (after `using`, both sides name the same field)
   |
 9 -     width = width;
   |
   = note: `self_assignment` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

Size :: struct {
    width: int;
    height: int;
}

set_width :: (size: *Size, width: int) {
    size.width = width;
}

main :: () {
    s: Size;
    set_width(*s, 4);
    print("%\n", s);
}
```

Not auto-fixed: the slip may be on the other side.

## shadowed_it

Finds a nested `for` hides an `it` the enclosing loop uses.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    rows := int.[1, 2];

    for rows {
        for 0..it print("%", it);
        print(" row %\n", it);
    }
}
```

*Diagnostic*

```text
warning[shadowed_it]: this loop's `it` hides the `it` of the loop on line 6, which is also used
  --> example.jai:7:9
   |
 7 |         for 0..it print("%", it);
   |         ^^^^^^^^^
   |
   = help: name one of the iterators: `for name: ...`
   = note: `shadowed_it` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    rows := int.[1, 2];

    for row: rows {
        for 0..row print("%", it);
        print(" row %\n", row);
    }
}
```

`row := it;` before the inner loop is the usual idiom and is not reported.

## shift_overflow

Finds a shift by at least the bit width of its operand (`x << 40` with `x: s32`).

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

high_word :: (bits: u32) -> u32 {
    return bits << 32;
}

main :: () {
    print("%\n", high_word(1));
}
```

*Diagnostic*

```text
warning[shift_overflow]: shifting a `u32` by 32 shifts out all 32 of its bits
  --> example.jai:4:12
   |
 4 |     return bits << 32;
   |            ^^^^^^^^^^
   |
   = help: the shift count must be below 32; widen the value first, `(cast(u64) x) << 32`, if more bits are needed
   = note: `shift_overflow` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

high_word :: (bits: u64) -> u64 {
    return bits << 32;
}

main :: () {
    print("%\n", high_word(1));
}
```

The result is `0` (or `-1` for `>>` on a negative signed value) whatever the operand holds, and the compiler accepts it.

## unclosed_resource

Finds a local opened by an `@Opens` call (`file_open`, `append(*builder, ..)`) that nothing closes.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";
#import "File";

is_readable :: (path: string) -> bool {
    file, ok := file_open(path);
    if !ok return false;

    return true;
}

main :: () {
    print("%\n", is_readable("notes.txt"));
}
```

*Diagnostic*

```text
warning[unclosed_resource]: `file` is opened by `file_open` but nothing closes it
  --> example.jai:5:17
   |
 5 |     file, ok := file_open(path);
   |                 ^^^^^^^^^^^^^^^
   |
   = help: close it when done, for example with a `defer` right after opening
   = note: `unclosed_resource` is `warn` by default
```

*Fixed*

```jai
#import "Basic";
#import "File";

is_readable :: (path: string) -> bool {
    file, ok := file_open(path);
    if !ok return false;
    defer file_close(*file);

    return true;
}

main :: () {
    print("%\n", is_readable("notes.txt"));
}
```

A local that an `@Opens` call acquired something for, and that nothing closes.

## unknown_allow

Finds a `// jailint: allow(...)` comment naming a rule that does not exist.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

// jailint: allow(float_equlity)
is_zero :: (x: float) -> bool {
    return x == 0.0;
}

main :: () {
    print("%\n", is_zero(0.0));
}
```

*Diagnostic*

```text
warning[unknown_allow]: `float_equlity` is not a jailint rule, so this comment allows nothing
  --> example.jai:3:19
   |
 3 | // jailint: allow(float_equlity)
   |                   ^^^^^^^^^^^^^
   |
help: did you mean `float_equality`? (`--list` shows every rule)
   |
 3 ~ // jailint: allow(float_equality)
   |
   = note: `unknown_allow` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

// jailint: allow(float_equality)
is_zero :: (x: float) -> bool {
    return x == 0.0;
}

main :: () {
    print("%\n", is_zero(0.0));
}
```

A name in a line comment's `allow(...)` or `allow-file(...)` list that is not a rule, a category or `all`.

## unpaired_lock

Finds a `@Locks` call with a path that returns or ends without a matching `@Unlocks`.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";
#import "Thread";

State :: struct {
    mutex: Mutex;
    count: int;
    closed: bool;
}

bump :: (state: *State) -> bool {
    lock(*state.mutex);
    if state.closed return false;

    state.count += 1;
    unlock(*state.mutex);

    return true;
}

main :: () {
    state: State;
    init(*state.mutex);
    print("%\n", bump(*state));
}
```

*Diagnostic*

```text
warning[unpaired_lock]: this `return` leaves `*state.mutex` locked
  --> example.jai:12:21
   |
12 |     if state.closed return false;
   |                     ^^^^^^^^^^^^^
   |
   = help: unlock it before returning, or `defer` the unlock right after locking
   = note: `unpaired_lock` is `warn` by default
```

*Fixed*

```jai
#import "Basic";
#import "Thread";

State :: struct {
    mutex: Mutex;
    count: int;
    closed: bool;
}

bump :: (state: *State) -> bool {
    lock(*state.mutex);
    defer unlock(*state.mutex);

    if state.closed return false;

    state.count += 1;

    return true;
}

main :: () {
    state: State;
    init(*state.mutex);
    print("%\n", bump(*state));
}
```

A statement-level call of a `@Locks` procedure with an argument (`lock(*state.mutex);`) at the top level of a procedure body, followed by a path that reaches a `return` or the end of the body without an `@Unlocks` call on the same first argument or a `defer` of one.

## unsigned_range_end_minus_one

Finds `for 0..n-1` with an unsigned `n`, which wraps around when `n` is 0.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";

sum :: (data: *u8, n: u32) -> int {
    total := 0;

    for i: 0..n - 1 {
        total += data[i];
    }

    return total;
}

main :: () {
    bytes := u8.[1, 2, 3];
    print("%\n", sum(bytes.data, 3));
}
```

*Diagnostic*

```text
warning[unsigned_range_end_minus_one]: `n` is unsigned, so this range runs past the end when it is 0
  --> example.jai:6:15
   |
 6 |     for i: 0..n - 1 {
   |               ^^^^^
   |
   = help: `n` has type `u32` and `- 1` wraps around at 0: check for 0 first, or count with a signed integer
   = note: `unsigned_range_end_minus_one` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

sum :: (data: *u8, n: s64) -> int {
    total := 0;

    for i: 0..n - 1 {
        total += data[i];
    }

    return total;
}

main :: () {
    bytes := u8.[1, 2, 3];
    print("%\n", sum(bytes.data, 3));
}
```

Ranges include their end, so `0..n-1` visits the `n` indices below `n`. With an unsigned `n` of `0` the end wraps around (or stops the program with overflow checks on) instead of giving an empty loop.

## unused_private_declaration

Finds a `#scope_file` declaration that nothing in its file uses.

Category `suspicious`, `warn` by default.

An editor fades the code it marks.

*Example*

```jai
#import "Basic";

main :: () {
    print("hello\n");
}

#scope_file

LIMIT :: 64;
```

*Diagnostic*

```text
warning[unused_private_declaration]: `LIMIT` is private to this file and nothing in the file uses it
  --> example.jai:9:1
   |
 9 | LIMIT :: 64;
   | ^^^^^
   |
help: delete it, or put it under `#scope_export` if another file should use it
   |
 8 - 
 9 - LIMIT :: 64;
   |
   = note: `unused_private_declaration` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    print("hello\n");
}
```

A procedure, struct, enum, constant or variable declared after `#scope_file` whose name appears nowhere else in its file. Mentions in its own declaration do not count, so a procedure that only calls itself is unused. Mentions in code an `#if` left out do count.

`--fix` deletes the declaration with the comments directly above it and one blank line, except a variable whose initializer calls something, which is left. The editor also offers to export it: `#scope_export` goes before the declaration (in place of a `#scope_file` right above it) and `#scope_file` after it, so no other declaration changes scope. No `#scope_file` is added when the file ends there or another scope directive follows.

## unused_result

Finds a call to a `@UseResult` procedure, as a statement.

Category `suspicious`, `warn` by default.

*Example*

```jai
#import "Basic";
#import "String";

main :: () {
    line := "  hello  ";

    trim(line);

    print("[%]\n", line);
}
```

*Diagnostic*

```text
warning[unused_result]: the result of `trim` is discarded; it does not change its arguments
  --> example.jai:7:5
   |
 7 |     trim(line);
   |     ^^^^^^^^^^
   |
help: to update the argument, write `line = trim(line);`
   |
 7 ~     line = trim(line);
   |
   = note: `unused_result` is `warn` by default
```

*Fixed*

```jai
#import "Basic";
#import "String";

main :: () {
    line := "  hello  ";

    line = trim(line);

    print("[%]\n", line);
}
```

Procedures declared with `@UseResult` (many in `Basic`, `String` and `Math`). A program's own `trim` is left alone unless it carries the note.

## unused_suppression

Finds a name in a `// jailint: allow(...)` comment or `@jailint_allow` note that silences nothing.

Category `suspicious`, `warn` by default.

An editor fades the code it marks.

*Example*

```jai
#import "Basic";

scale :: (a: int) -> int {
    // jailint: allow(unused_variable)
    total := a * 2;

    return total;
}

main :: () {
    print("%\n", scale(4));
}
```

*Diagnostic*

```text
warning[unused_suppression]: `unused_variable` allows nothing here
  --> example.jai:4:23
   |
 4 |     // jailint: allow(unused_variable)
   |                       ^^^^^^^^^^^^^^^
   |
help: nothing it covers is reported any more; remove it
   |
 4 -     // jailint: allow(unused_variable)
   |
   = note: `unused_suppression` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

scale :: (a: int) -> int {
    total := a * 2;

    return total;
}

main :: () {
    print("%\n", scale(4));
}
```

A name in a `// jailint: allow(...)`, `allow-file(...)` or `@jailint_allow(...)` that no finding was silenced by, reported on the name (or on the whole note).

`--fix` takes the name out of a `//` comment's list, or the whole comment when it lists no other name and has no words after the list. It leaves a `@jailint_allow` note.

---

Generated from [`docs/reference/lint-rules.md`](https://github.com/matteopolak/jacket/blob/main/docs/reference/lint-rules.md).
