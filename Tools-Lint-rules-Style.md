Code that works but is not written the usual way. Default: `warn`.

## approx_constant

Finds a hand-typed `3.14159` or `1.4142` where `Math` has the constant.

Category `style`, `warn` by default.

*Example*

```jai
#import "Basic";

area :: (r: float) -> float {
    return 3.14159 * r * r;
}

main :: () {
    print("%\n", area(2));
}
```

*Diagnostic*

```text
warning[approx_constant]: `3.14159` is an approximation of `PI`
  --> example.jai:4:12
   |
 4 |     return 3.14159 * r * r;
   |            ^^^^^^^
   |
help: write `PI` from `Math` (`PI64` for `float64`)
   |
 4 ~     return PI * r * r;
   |
   = note: `approx_constant` is `warn` by default
```

*Fixed*

```jai
#import "Basic";
#import "Math";

area :: (r: float) -> float {
    return PI * r * r;
}

main :: () {
    print("%\n", area(2));
}
```

Needs at least four significant digits (`3.14` is a rough value on purpose) and a match where the literal stops, rounded or cut off.

## assert_constant

Finds `assert(true)` or `#assert true`, which can never fail.

Category `style`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    x := 3;

    assert(true, "x is positive");

    print("%\n", x);
}
```

*Diagnostic*

```text
warning[assert_constant]: `assert(true)` can never fail
  --> example.jai:6:5
   |
 6 |     assert(true, "x is positive");
   |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
help: remove it, or assert the condition it stands in for
   |
 6 -     assert(true, "x is positive");
 7 - 
   |
   = note: `assert_constant` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    x := 3;

    assert(x > 0, "x is positive");

    print("%\n", x);
}
```

The call must be to a procedure with the `@AssertsArgument` note (the library's `assert`).

## banner_comment

Finds a comment that is only a line of `-`, `=` or `*` fencing off a section.

Category `style`, `warn` by default.

*Example*

```jai
#import "Basic";

// -----------------------------------------------------------------------------
// Helpers

double :: (n: int) -> int {
    return n * 2;
}

main :: () {
    print("%\n", double(4));
}
```

*Diagnostic*

```text
warning[banner_comment]: this comment is only a line of rule characters
  --> example.jai:3:1
   |
 3 | // -----------------------------------------------------------------------------
   | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
help: drop the line, and name the section in one plain `//` line if it needs a name; a long section can move to its own file
   |
 3 - // -----------------------------------------------------------------------------
   |
   = note: `banner_comment` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

// Helpers

double :: (n: int) -> int {
    return n * 2;
}

main :: () {
    print("%\n", double(4));
}
```

A comment of three or more of `-=*#~_` and nothing else, line or block (`// ------`).

## broken_doc_link

Finds a link in a doc comment (`[name]`) that names no declaration.

Category `style`, `warn` by default.

*Example*

```jai
#import "Basic";

Point :: struct {
    x: int;
    y: int;
}

// Scales a [Point] and prints it with [prnt].
scale :: (p: Point) {
    print("%\n", p.x * 2);
}

main :: () {
    scale(.{ 1, 2 });
}
```

*Diagnostic*

```text
warning[broken_doc_link]: `[prnt]` doesn't resolve to a declaration
  --> example.jai:8:40
   |
 8 | // Scales a [Point] and prints it with [prnt].
   |                                        ^^^^^^ not found from the documented declaration's scope
   |
help: did you mean `print`?
   |
 8 ~ // Scales a [Point] and prints it with [print].
   |
   = note: `broken_doc_link` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

Point :: struct {
    x: int;
    y: int;
}

// Scales a [Point] and prints it with [print].
scale :: (p: Point) {
    print("%\n", p.x * 2);
}

main :: () {
    scale(.{ 1, 2 });
}
```

Only comments directly above a declaration (or trailing a field or parameter) are read. Links resolve like the language server's.

A name declared only in another target's `#if` branch is in no scope of this compile. A link the compile cannot resolve is therefore also looked up in the module's declarations on every target. Those are read by parsing the files its entry reaches in both branches of each `#if` (`jaic::module_files::declarations`, the same files `jacket doc` reads, including those of the `internal/` modules that a facade module such as `Windows` re-exports):

- `[name]` and `[name.member]` resolve when the documented file's module declares `name` where that file can see it.
- `[Module.name]` resolves when that module exports `name`.
- Members of such a declaration are not checked.

A bare `[name]` is also accepted when a module the documented file imports exports `name` (`module_files::publishing_modules`, as the doc site resolves it).

## context_spelling

Finds `Context` where `#Context` names the context's type.

Category `style`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    current: Context;
    print("%\n", size_of(#Context) > 0);
}
```

*Diagnostic*

```text
warning[context_spelling]: `Context` is the older spelling of `#Context`
  --> example.jai:4:14
   |
 4 |     current: Context;
   |              ^^^^^^^
   |
help: write `#Context`
   |
 4 ~     current: #Context;
   |
   = note: `context_spelling` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    current: #Context;
    print("%\n", size_of(#Context) > 0);
}
```

Only a `Context` that no declaration provides. A `Context` the program declares or imports is left alone.

## enum_member_prefix

Finds every member of an enum starts with the enum's name.

Category `style`, `warn` by default.

*Example*

```jai
#import "Basic";

Color :: enum {
    COLOR_RED;
    COLOR_GREEN;
    COLOR_BLUE;
}

main :: () {
    print("%\n", Color.COLOR_GREEN);
}
```

*Diagnostic*

```text
warning[enum_member_prefix]: every member of `Color` starts with `Color`
  --> example.jai:3:1
   |
 3 | Color :: enum {
   | ^^^^^
   |
   = help: members are used as `Color.NAME`, so the prefix repeats the enum's name: drop it
   = note: `enum_member_prefix` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

Color :: enum {
    RED;
    GREEN;
    BLUE;
}

main :: () {
    print("%\n", Color.GREEN);
}
```

Two or more members, all beginning with the enum's name once case and `_` are ignored (`Token_Kind` and `TOKEN_KIND_IDENT`), and each with something left after it.

## mixed_case_hex_literals

Finds a hex literal with both upper and lower case digits (`0xDeadbeef`).

Category `style`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    mask := 0xFFfF;
    print("%\n", mask);
}
```

*Diagnostic*

```text
warning[mixed_case_hex_literals]: `0xFFfF` mixes upper and lower case digits
  --> example.jai:4:13
   |
 4 |     mask := 0xFFfF;
   |             ^^^^^^
   |
help: write `0xFFFF`
   |
 4 ~     mask := 0xFFFF;
   |
   = note: `mixed_case_hex_literals` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    mask := 0xFFFF;
    print("%\n", mask);
}
```

Read from the tokens, so it needs no types. Literals in macros and generated files are skipped.

## needless_continue

Finds a `continue` as the last thing a loop body does.

Category `style`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    items := int.[1, 2, 3, 4];
    total := 0;

    for items {
        total += it;
        continue;
    }

    print("%\n", total);
}
```

*Diagnostic*

```text
warning[needless_continue]: this `continue` is the last thing the loop does
  --> example.jai:9:9
   |
 9 |         continue;
   |         ^^^^^^^^^
   |
help: remove it
   |
 9 -         continue;
   |
   = note: `needless_continue` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    items := int.[1, 2, 3, 4];
    total := 0;

    for items {
        total += it;
    }

    print("%\n", total);
}
```

An unlabelled `continue` that ends a `for` or `while` body, or ends a branch of an `if` that is the body's last statement.

## neg_multiply

Finds `x * -1`, which is `-x`.

Category `style`, `warn` by default.

*Example*

```jai
#import "Basic";

flip :: (x: int) -> int {
    return x * -1;
}

main :: () {
    print("%\n", flip(5));
}
```

*Diagnostic*

```text
warning[neg_multiply]: `x * -1` is a negation
  --> example.jai:4:12
   |
 4 |     return x * -1;
   |            ^^^^^^
   |
help: write `-x`
   |
 4 ~     return -x;
   |
   = note: `neg_multiply` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

flip :: (x: int) -> int {
    return -x;
}

main :: () {
    print("%\n", flip(5));
}
```

Signed integers and floats only, and only the literals `-1` and `-1.0`.

## single_case_switch

Finds a `switch` with a single case, which is an `if`.

Category `style`, `warn` by default.

*Example*

```jai
#import "Basic";

Mode :: enum {
    QUIET;
    VERBOSE;
    DEBUG;
}

announce :: (mode: Mode) {
    if mode == {
        case .VERBOSE;
            print("loud\n");
    }
}

main :: () {
    announce(.VERBOSE);
}
```

*Diagnostic*

```text
warning[single_case_switch]: this `switch` has a single case
  --> example.jai:10:5
   |
10 |     if mode == {
   |     ^^^^^^^^^^^^
   |
help: write an `if` instead
   |
10 -     if mode == {
11 -         case .VERBOSE;
12 -             print("loud\n");
10 +     if mode == .VERBOSE {
11 +         print("loud\n");
   |
   = note: `single_case_switch` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

Mode :: enum {
    QUIET;
    VERBOSE;
    DEBUG;
}

announce :: (mode: Mode) {
    if mode == .VERBOSE print("loud\n");
}

main :: () {
    announce(.VERBOSE);
}
```

One case of one value, plus at most a default case.

## unnecessary_semicolon

Finds a `;` that ends nothing (`x = 1;;`, `if c { ... };`).

Category `style`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    total := 0;;
    total += 1;
    print("%\n", total);
}
```

*Diagnostic*

```text
warning[unnecessary_semicolon]: this `;` ends nothing
  --> example.jai:4:16
   |
 4 |     total := 0;;
   |                ^
   |
help: remove it
   |
 4 ~     total := 0;
   |
   = note: `unnecessary_semicolon` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    total := 0;
    total += 1;
    print("%\n", total);
}
```

An empty statement in a block, a `case`, a procedure body or at the top level of a file.

## unused_import

Finds an `#import` nothing in its scope uses.

Category `style`, `warn` by default.

An editor fades the code it marks.

*Example*

```jai
#import "Basic";
#import "Math";

main :: () {
    print("hello\n");
}
```

*Diagnostic*

```text
warning[unused_import]: unused import "Math"
  --> example.jai:2:1
   |
 2 | #import "Math";
   | ^^^^^^^^^^^^^^
   |
help: remove it
   |
 2 - #import "Math";
   |
   = note: `unused_import` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    print("hello\n");
}
```

Unnamed imports count as used when any lookup went through them, or (as a guard for unchecked code) when the module's files mention a name it exports.

## unused_parameter

Finds a parameter the procedure never uses.

Category `style`, `warn` by default.

An editor fades the code it marks.

*Example*

```jai
#import "Basic";

area_of :: (value: int, factor: int, label: string) -> int {
    return value * factor;
}

main :: () {
    print("%\n", area_of(2, 3, "six"));
}
```

*Diagnostic*

```text
warning[unused_parameter]: unused parameter `label`
  --> example.jai:3:38
   |
 3 | area_of :: (value: int, factor: int, label: string) -> int {
   |                                      ^^^^^
   |
help: start its name with `_` if the signature must stay, or remove it
   |
 3 ~ area_of :: (value: int, factor: int, _label: string) -> int {
   |
   = note: `unused_parameter` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

area_of :: (value: int, factor: int) -> int {
    return value * factor;
}

main :: () {
    print("%\n", area_of(2, 3));
}
```

`jaic` reports this rule too, from what its own compile recorded; `jailint` runs the same check.

Only for procedures whose every caller is in view: named, only called (never taken as a value), called at least once, not overloaded or exported, and with no `#c_call`, `#foreign`, `#expand` or notes.

## unused_variable

Finds a local variable that is never used.

Category `style`, `warn` by default.

An editor fades the code it marks.

*Example*

```jai
#import "Basic";

main :: () {
    leftover := 5;
    print("hello\n");
}
```

*Diagnostic*

```text
warning[unused_variable]: unused variable `leftover`
  --> example.jai:4:5
   |
 4 |     leftover := 5;
   |     ^^^^^^^^
   |
help: remove it
   |
 4 -     leftover := 5;
   |
   = note: `unused_variable` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    print("hello\n");
}
```

`jaic` reports this rule too, from what its own compile recorded; `jailint` runs the same check.

A name that appears anywhere else in its block is never reported (this covers `#if`-excluded code and `#asm`).

## zero_ptr

Finds `cast(*T) 0`, which is `null`.

Category `style`, `warn` by default.

*Example*

```jai
#import "Basic";

main :: () {
    p := cast(*u8) 0;
    print("%\n", p);
}
```

*Diagnostic*

```text
warning[zero_ptr]: `cast(*u8) 0` is a null pointer
  --> example.jai:4:10
   |
 4 |     p := cast(*u8) 0;
   |          ^^^^^^^^^^^
   |
help: write `null`
   |
 4 ~     p := null;
   |
   = note: `zero_ptr` is `warn` by default
```

*Fixed*

```jai
#import "Basic";

main :: () {
    p: *u8 = null;
    print("%\n", p);
}
```

Only `cast(*T) 0` (also `0x0`) without cast modifiers.

---

Generated from [`docs/reference/lint-rules.md`](https://github.com/matteopolak/jacket/blob/main/docs/reference/lint-rules.md).
