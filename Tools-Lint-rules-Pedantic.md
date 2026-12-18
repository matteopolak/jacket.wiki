Stricter checks with more false positives. Default: `allow`.

## bool_to_int_with_if

Finds `ifx c then 1 else 0`, a `bool` turned into an integer with a branch.

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

main :: () {
    ready := true;
    count := ifx ready then 1 else 0;
    print("%\n", count);
}
```

*Diagnostic*

```text
warning[bool_to_int_with_if]: a `bool` is turned into an integer with a branch
  --> example.jai:5:14
   |
 5 |     count := ifx ready then 1 else 0;
   |              ^^^^^^^^^^^^^^^^^^^^^^^
   |
help: write `cast(s64) ready`
   |
 5 ~     count := cast(s64) ready;
   |
```

*Fixed*

```jai
#import "Basic";

main :: () {
    ready := true;
    count := cast(int) ready;
    print("%\n", count);
}
```

Off by default, since many read the `ifx` more easily than the cast.

## cognitive_complexity

Finds a procedure whose branching scores above `max-complexity` (default 25).

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

Shown with these settings:

```toml
[lint]
max-complexity = 4
```

*Example*

```jai
#import "Basic";

sum_above :: (items: [] int, limit: int) -> int {
    total := 0;

    for items {
        if it < 0 continue;

        if it > limit {
            total += it;
        }
    }

    return total;
}

main :: () {
    print("%\n", sum_above(.[3, -1, 8], 2));
}
```

*Diagnostic*

```text
warning[cognitive_complexity]: `sum_above` has a cognitive complexity of 5, past the limit of 4
  --> example.jai:3:1
   |
 3 | sum_above :: (items: [] int, limit: int) -> int {
   | ^^^^^^^^^
   |
   = help: split it into smaller procedures, return early, or name parts of long conditions
```

*Fixed*

```jai
#import "Basic";

sum_above :: (items: [] int, limit: int) -> int {
    total := 0;

    for items {
        if it > limit && it >= 0 total += it;
    }

    return total;
}

main :: () {
    print("%\n", sum_above(.[3, -1, 8], 2));
}
```

Off by default. Scores how hard a procedure is to follow.

## detached_doc_comment

Finds a comment that reads as a declaration's docs but has a blank line between it and the declaration.

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

// Adds one to the number it is given.

bump :: (n: int) -> int {
    return n + 1;
}

main :: () {
    print("%\n", bump(1));
}
```

*Diagnostic*

```text
warning[detached_doc_comment]: this comment is separated from `bump` by a blank line, so it is not its doc comment
  --> example.jai:3:1
   |
 3 | // Adds one to the number it is given.
   | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
help: remove the blank line to document it
   |
 4 - 
   |
```

*Fixed*

```jai
#import "Basic";

// Adds one to the number it is given.
bump :: (n: int) -> int {
    return n + 1;
}

main :: () {
    print("%\n", bump(1));
}
```

A top-level procedure, struct or enum with a blank line between its declaration and a comment above that reads as a sentence: at least three words, starting with a capital letter or a backtick and ending in `.`, `!` or `?`. Section headings, commented-out code, `jailint:` directives and `TODO`-style markers are not sentences. A comment at the very top of the file, before any code, is a file header and is left alone. The editor offers to close the gap. `--fix` does not, since a comment above a gap may be meant for the section below it.

## excessive_nesting

Finds blocks nested deeper than `max-nesting` (default 6).

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

count_sums :: (a: [] int, b: [] int, c: [] int, target: int) -> int {
    hits := 0;

    for x: a {
        if x > 0 {
            for y: b {
                if y > 0 {
                    for z: c {
                        if z > 0 {
                            if x + y + z == target {
                                hits += 1;
                            }
                        }
                    }
                }
            }
        }
    }

    return hits;
}

main :: () {
    print("%\n", count_sums(.[1, 2], .[3, 4], .[5, 6], 9));
}
```

*Diagnostic*

```text
warning[excessive_nesting]: this block is nested 7 deep, past the limit of 6
  --> example.jai:12:52
   |
12 |                             if x + y + z == target {
   |                                                    ^
   |
   = help: return or `continue` early, or move the inner part into its own procedure
```

*Fixed*

```jai
#import "Basic";

count_sums :: (a: [] int, b: [] int, c: [] int, target: int) -> int {
    hits := 0;

    for x: a {
        if x <= 0 continue;

        for y: b {
            if y <= 0 continue;

            for z: c {
                if z <= 0 continue;
                if x + y + z == target hits += 1;
            }
        }
    }

    return hits;
}

main :: () {
    print("%\n", count_sums(.[1, 2], .[3, 4], .[5, 6], 9));
}
```

Off by default. A level is a braced block or a `switch`. `else if` chains and `#if` add none.

## field_reassign_with_default

Finds `x: T; x.a = 1; x.b = 2;` where a struct literal `x := T.{ a = 1, b = 2 }` sets the fields at the declaration.

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

Config :: struct {
    width: int = 80;
    height: int = 24;
    title: string;
}

make :: (title: string) -> Config {
    config: Config;
    config.width = 100;
    config.title = title;

    return config;
}

main :: () {
    print("%\n", make("demo"));
}
```

*Diagnostic*

```text
warning[field_reassign_with_default]: `config` is made with its defaults and then its fields set
  --> example.jai:10:5
   |
10 |     config: Config;
   |     ^^^^^^
   |
help: set the fields in a struct literal where the variable is declared
   |
10 -     config: Config;
11 -     config.width = 100;
12 -     config.title = title;
10 +     config := Config.{ width = 100, title = title };
   |
```

*Fixed*

```jai
#import "Basic";

Config :: struct {
    width: int = 80;
    height: int = 24;
    title: string;
}

make :: (title: string) -> Config {
    return .{ width = 100, title = title };
}

main :: () {
    print("%\n", make("demo"));
}
```

The fields not named in the literal keep their defaults, as in the declaration. The values are set where the variable is made, instead of in statements that a later edit can separate from it.

## float_equality

Finds `==` or `!=` between two computed floats.

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

same_total :: (a: float, b: float, expected: float) -> bool {
    return a + b == expected;
}

main :: () {
    print("%\n", same_total(0.1, 0.2, 0.3));
}
```

*Diagnostic*

```text
warning[float_equality]: comparing floats for exact equality
  --> example.jai:4:12
   |
 4 |     return a + b == expected;
   |            ^^^^^^^^^^^^^^^^^
   |
   = help: compare the difference with a tolerance: `abs(a - b) < epsilon`
```

*Fixed*

```jai
#import "Basic";
#import "Math";

same_total :: (a: float, b: float, expected: float) -> bool {
    return abs(a + b - expected) < 0.000001;
}

main :: () {
    print("%\n", same_total(0.1, 0.2, 0.3));
}
```

Off by default: exact comparison is often deliberate.

## float_loop_counter

Finds a `while` loop counted in floats (`while t < 1.0 { t += 0.1; }`).

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

main :: () {
    t := 0.0;

    while t < 1.0 {
        print("%\n", t);
        t += 0.1;
    }
}
```

*Diagnostic*

```text
warning[float_loop_counter]: `t` counts this loop in floats, so rounding error decides how many times it runs
  --> example.jai:6:11
   |
 6 |     while t < 1.0 {
   |           ^
   |
   = help: count with an integer and compute the float from it: `for i: 0..n-1 { x := start + i * step; }`
```

*Fixed*

```jai
#import "Basic";

main :: () {
    for i: 0..9 {
        print("%\n", i * 0.1);
    }
}
```

Adding `0.1` ten times does not give `1.0`. Whether the loop runs ten or eleven times depends on rounding error, which grows with the iteration count.

## identical_case_bodies

Finds two cases of a `switch` with the same body, which could list their values together.

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

Kind :: enum {
    PNG;
    JPEG;
    WAV;
}

describe :: (kind: Kind) -> string {
    if kind == {
        case .PNG;
            return "image";
        case .JPEG;
            return "image";
        case .WAV;
            return "audio";
    }

    return "";
}

main :: () {
    print("%\n", describe(.PNG));
}
```

*Diagnostic*

```text
warning[identical_case_bodies]: `case .JPEG` does the same as `case .PNG`
  --> example.jai:13:9
   |
13 |         case .JPEG;
   |         ^^^^^^^^^^
   |
help: list the values together: `case .PNG, .JPEG;`
   |
11 -         case .PNG;
12 -             return "image";
13 -         case .JPEG;
11 +         case .PNG, .JPEG;
   |
```

*Fixed*

```jai
#import "Basic";

Kind :: enum {
    PNG;
    JPEG;
    WAV;
}

describe :: (kind: Kind) -> string {
    if kind == {
        case .PNG; #through;
        case .JPEG;
            return "image";
        case .WAV;
            return "audio";
    }

    return "";
}

main :: () {
    print("%\n", describe(.PNG));
}
```

Off by default, since one case per row is sometimes the clearer table.

## if_not_else

Finds an `if` or `ifx` with a negated condition and an `else`.

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

main :: () {
    ready := false;

    if !ready {
        print("waiting\n");
    } else {
        print("going\n");
    }
}
```

*Diagnostic*

```text
warning[if_not_else]: `if !ready` is negated, with an `else`
  --> example.jai:6:5
   |
 6 |     if !ready {
   |     ^^^^^^^^^
   |
help: test `ready` first and swap the branches
   |
 6 ~     if ready {
 7 ~         print("going\n");
 9 ~         print("waiting\n");
   |
```

*Fixed*

```jai
#import "Basic";

main :: () {
    ready := false;

    if ready {
        print("going\n");
    } else {
        print("waiting\n");
    }
}
```

Off by default, since putting the exceptional or shorter branch first is often right.

## incomplete_enum_switch

Finds a `switch` on an enum that neither covers every member nor has a default case.

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

Shape :: enum {
    CIRCLE;
    SQUARE;
    TRIANGLE;
}

sides :: (kind: Shape) -> int {
    if kind == {
        case .CIRCLE; return 0;
        case .SQUARE; return 4;
    }

    return -1;
}

main :: () {
    print("%\n", sides(.TRIANGLE));
}
```

*Diagnostic*

```text
warning[incomplete_enum_switch]: this `switch` on `Shape` does not handle .TRIANGLE
  --> example.jai:10:5
   |
10 |     if kind == {
   |     ^^^^^^^^^^^^
   |
   = help: handle them, or add `case;` for the rest, or write `#complete` so the compiler checks the list
```

*Fixed*

```jai
#import "Basic";

Shape :: enum {
    CIRCLE;
    SQUARE;
    TRIANGLE;
}

sides :: (kind: Shape) -> int {
    if kind == {
        case .CIRCLE; return 0;
        case .SQUARE; return 4;
        case .TRIANGLE; return 3;
    }

    return -1;
}

main :: () {
    print("%\n", sides(.TRIANGLE));
}
```

Lists the members no case mentions. Mark the switch `#complete` so the compiler keeps the list current, or add `case;` to name the fallback.

## large_stack_array

Finds a local fixed array bigger than `max-stack-array-bytes` (default 64 KiB).

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

main :: () {
    scratch: [1 << 20] u8;
    scratch[0] = 1;

    print("%\n", scratch[0]);
}
```

*Diagnostic*

```text
warning[large_stack_array]: `scratch` is 1 MiB on the stack, past the limit of 64 KiB
  --> example.jai:4:5
   |
 4 |     scratch: [1 << 20] u8;
   |     ^^^^^^^
   |
   = help: allocate it (`NewArray`, `alloc`), use a resizable array, or keep it in a global
```

*Fixed*

```jai
#import "Basic";

main :: () {
    scratch := NewArray(1 << 20, u8);
    defer free(scratch.data);
    scratch[0] = 1;

    print("%\n", scratch[0]);
}
```

Locals live on the stack. It is small (a thread's is often 1 MiB or less) and shared with deep recursion, so a local of a megabyte can overflow it with no message beyond a crash.

## leaked_allocation

Finds a local holding inferred owned storage that is never freed, returned or handed on.

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

Parser :: struct {
    depth: int;
}

main :: () {
    parser := New(Parser);
    parser.depth = 3;

    if parser.depth > 2 print("deep\n");
}
```

*Diagnostic*

```text
warning[leaked_allocation]: `parser` holds memory from `New` that is never freed, returned or handed on
  --> example.jai:8:5
   |
 8 |     parser := New(Parser);
   |     ^^^^^^
   |
help: free it when done, for example `defer free(parser);` right after this line
   |
 9 +     defer free(parser);
   |
```

*Fixed*

```jai
#import "Basic";

Parser :: struct {
    depth: int;
}

main :: () {
    parser := New(Parser);
    defer free(parser);
    parser.depth = 3;

    if parser.depth > 2 print("deep\n");
}
```

Off by default: ownership conventions differ, and a program that allocates once for its whole run may leak on purpose.

## lossy_xx

Finds `xx` that narrows a number to a smaller type.

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

main :: () {
    big := 70000;
    small: u16 = xx big;
    print("%\n", small);
}
```

*Diagnostic*

```text
warning[lossy_xx]: `xx` converts `s64` to `u16`, which can lose the high bits
  --> example.jai:5:18
   |
 5 |     small: u16 = xx big;
   |                  ^^^^^^
   |
help: write `cast(u16)` to make the conversion visible
   |
 5 ~     small: u16 = cast(u16) big;
   |
```

*Fixed*

```jai
#import "Basic";

main :: () {
    big := 70000;
    small: u16 = cast,trunc(u16) big;
    print("%\n", small);
}
```

Off by default: narrowing with `xx` is common Jai style.

## magic_number

Finds an unexplained number in arithmetic, a comparison or an assignment.

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

expires :: (start: int) -> int {
    return start + 86400;
}

main :: () {
    print("%\n", expires(0));
}
```

*Diagnostic*

```text
warning[magic_number]: magic number `86400` in arithmetic
  --> example.jai:4:20
   |
 4 |     return start + 86400;
   |                    ^^^^^
   |
   = help: name it with a constant (`NAME :: value;`), or add it to `[lint] magic_number_allow`
```

*Fixed*

```jai
#import "Basic";

SECONDS_PER_DAY :: 86400;

expires :: (start: int) -> int {
    return start + SECONDS_PER_DAY;
}

main :: () {
    print("%\n", expires(0));
}
```

Off by default. Reports a decimal literal written directly as an operand of `+ - * / %` or a comparison, or as the value of an assignment (`x = 37;`, `x += 37;`).

## neg_cmp_float

Finds `!(a < b)` on floats, which differs from `a >= b` when a value is NaN.

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

within :: (x: float, limit: float) -> bool {
    return !(x < limit);
}

main :: () {
    print("%\n", within(1, 2));
}
```

*Diagnostic*

```text
warning[neg_cmp_float]: `!(x < limit)` is not `x >= limit` when a float is NaN
  --> example.jai:4:12
   |
 4 |     return !(x < limit);
   |            ^^^^^^^^^^^^
   |
help: write the inverted comparison if NaN should not take the branch, or test for NaN explicitly if it should
   |
 4 ~     return x >= limit;
   |
```

*Fixed*

```jai
#import "Basic";

within :: (x: float, limit: float) -> bool {
    return x >= limit;
}

main :: () {
    print("%\n", within(1, 2));
}
```

Every comparison with a NaN is false, so `!(a < b)` is true for NaN where `a >= b` is false.

## shadowed_local

Finds a local variable named like a parameter or another local in an enclosing scope of the same procedure.

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

clamp_count :: (count: int) -> int {
    if count > 10 {
        count := 10;
        return count;
    }

    return count;
}

main :: () {
    print("%\n", clamp_count(12));
}
```

*Diagnostic*

```text
warning[shadowed_local]: `count` shadows the variable of that name declared on line 3
  --> example.jai:5:9
   |
 5 |         count := 10;
   |         ^^^^^
   |
   = help: rename one of them; an assignment here no longer reaches the outer one
```

*Fixed*

```jai
#import "Basic";

clamp_count :: (count: int) -> int {
    if count > 10 {
        capped := 10;
        return capped;
    }

    return count;
}

main :: () {
    print("%\n", clamp_count(12));
}
```

A variable declaration (`name := ...`, `name: T`) in a nested block, loop body or `case` body whose name is a parameter or a variable declared earlier in an enclosing block of the same procedure.

## temp_storage_escape

Finds temporary storage (`tprint`, `talloc`, or a procedure returning it) stored in a global or through a pointer, or returned.

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

current_label: string;

set_label :: (id: int) {
    current_label = tprint("item %", id);
}

main :: () {
    set_label(1);
    print("%\n", current_label);
}
```

*Diagnostic*

```text
warning[temp_storage_escape]: `tprint` holds temporary storage, which is reset, but it is kept in a global
  --> example.jai:6:21
   |
 6 |     current_label = tprint("item %", id);
   |                     ^^^^^^^^^^^^^^^^^^^^
   |                     -------------------- temporary storage allocated here
   |
   = help: copy it first (`copy_string`) so it outlives the reset
```

*Fixed*

```jai
#import "Basic";

current_label: string;

set_label :: (id: int) {
    free(current_label);
    current_label = sprint("item %", id);
}

main :: () {
    set_label(1);
    print("%\n", current_label);
}
```

Off by default: handing back a temporary string from a helper is a common, documented convention. Fires when temporary memory is kept past a reset or a restored mark (`auto_release_temp`) that frees it. Values baked at compile time are copied out, so a `tprint` in a constant is fine.

## union_read

Finds a union member read without checking which one is live.

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

Shape :: struct {
    kind: enum {
        CIRCLE;
        SQUARE;
    };
    union {
        radius: float;
        side: float;
    }
}

circle_area :: (s: Shape) -> float {
    r := s.radius;
    return 3.14159 * r * r;
}

main :: () {
    print("%\n", circle_area(.{ kind = .CIRCLE, radius = 2 }));
}
```

*Diagnostic*

```text
warning[union_read]: `s.radius` reads a union member, but nothing here says it is the live one
  --> example.jai:15:10
   |
15 |     r := s.radius;
   |          ^^^^^^^^
   |
   = help: check `s.kind` first, or write `s.radius` here before reading it
```

*Fixed*

```jai
#import "Basic";

Shape :: struct {
    kind: enum {
        CIRCLE;
        SQUARE;
    };
    union {
        radius: float;
        side: float;
    }
}

circle_area :: (s: Shape) -> float {
    if s.kind != .CIRCLE return 0;
    r := s.radius;
    return 3.14159 * r * r;
}

main :: () {
    print("%\n", circle_area(.{ kind = .CIRCLE, radius = 2 }));
}
```

Off by default. The repository turns it on for `stdlib/**` outside tests. A union records nothing about which member was written last, so a read is only as safe as the code around it. A read of `v.m` counts as checked when it is:

- inside an `if`, `while`, `ifx` or `switch` whose condition reads another member of `v` (the tag) or passes `v` to a call (`if is_table(v)`), or after an `&&` or `||` whose left side does;
- after an earlier `if` or `assert(...)` on the tag in an enclosing block (`if v.kind != .TEXT return "";`);
- after the procedure assigns `v` or a place inside one of its union members, declares `v` with a value, or takes `*v` (`XNextEvent(display, *event)` fills it): a pun such as `b.f = x; return b.u;` is deliberate;
- in memory reached through a pointer parameter of a `#c_call` or foreign procedure (`info._sifields._sigfault` in a signal handler): the caller filled it, so no member was written last in view;
- of the union's common initial sequence: fields every struct member begins with, as in C event unions (`event.type`, `event.xany.window`). Such a member also serves as the tag. Fixed arrays (padding) are not compared, and two plain members of one type share nothing.

The help names the likely tag: the field the union's members all begin with when there is one (`e.type`, or `p.pong.id` when only struct members share it), else the holder's first enum or integer field outside the union.

Tagged unions are not reported. The check is by shape, so testing the wrong tag value still counts. A helper whose caller checks the tag states it with an `assert` on its first line. A binary-format view that is read as more than one member at once takes an `allow` with the reason.

## unreachable_declaration

Finds a top-level declaration that nothing reachable from the program's roots uses.

Category `pedantic`, `allow` by default.

An editor fades the code it marks.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

describe :: (n: int) -> string {
    return "number";
}

main :: () {
    print("hello\n");
}
```

*Diagnostic*

```text
warning[unreachable_declaration]: `describe` is not used by anything reachable from the program's roots
  --> example.jai:3:1
   |
 3 | describe :: (n: int) -> string {
   | ^^^^^^^^
   |
help: delete it, or use it from code that runs
   |
 3 - describe :: (n: int) -> string {
 4 -     return "number";
 5 - }
 6 - 
   |
```

*Fixed*

```jai
#import "Basic";

main :: () {
    print("hello\n");
}
```

Off by default. Judges a program's own top-level declarations by following uses from its roots, the programs `jailint` compiles (entries, tests, benches, build files, examples). A file several programs share is reported only when none uses the name. Quiet when the program did not compile cleanly. A module's exported names are never reported. `#run`, `#if`, notes, `#program_export` and the entry point are roots.

The editor offers to delete the declaration with the comments directly above it. `--fix` leaves it, since what is reachable depends on the roots `jailint` was given.

## unreadable_literal

Finds a long number without `_` separators (`1000000`, `0xdeadbeef`).

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

TIMEOUT :: 1000000;

main :: () {
    print("%\n", TIMEOUT);
}
```

*Diagnostic*

```text
warning[unreadable_literal]: `1000000` is hard to read without separators
  --> example.jai:3:12
   |
 3 | TIMEOUT :: 1000000;
   |            ^^^^^^^
   |
help: write `1_000_000`
   |
 3 ~ TIMEOUT :: 1_000_000;
   |
```

*Fixed*

```jai
#import "Basic";

TIMEOUT :: 1_000_000;

main :: () {
    print("%\n", TIMEOUT);
}
```

Off by default: the standard library alone has thousands of such constants.

## using_pollution

Finds a `using` of a struct whose members share names with parameters, locals or globals already in scope.

Category `pedantic`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

Style :: struct {
    count: int;
    color: int;
}

draw :: (count: int, using style: Style) -> int {
    return count + color;
}

main :: () {
    print("%\n", draw(1, .{ 2, 3 }));
}
```

*Diagnostic*

```text
warning[using_pollution]: `using style` brings in `count`, which is already in scope
  --> example.jai:8:22
   |
 8 | draw :: (count: int, using style: Style) -> int {
   |                      ^^^^^^^^^^^^^^^^^^
   |
   = help: list the members that are meant (`using,only(...)`) or write `name.member`
```

*Fixed*

```jai
#import "Basic";

Style :: struct {
    count: int;
    color: int;
}

draw :: (count: int, style: Style) -> int {
    return count + style.color;
}

main :: () {
    print("%\n", draw(1, .{ 2, 3 }));
}
```

A `using x;` statement, `using x: T;` declaration or `using` parameter whose struct has a member with the same name as something already in scope: a parameter, a visible variable, a top-level non-procedure non-type declaration of the file, or a member from an earlier `using` in the procedure. The struct's members are its own and those of the structs it `using`s, through a pointer too. `using,only(...)` and `using,except(...)` lists narrow them. The other filter forms are skipped. A member named `_` or with no name is ignored, as are macros (`#expand`). No fix. Off by default: structs often share common member names like `x` or `name` with variables around them, and the program is fine.

---

Generated from [`docs/reference/lint-rules.md`](https://github.com/matteopolak/jacket/blob/main/docs/reference/lint-rules.md).
