Checks that forbid things a project may choose to avoid. Default: `allow`.

## autocast_in_arg

Finds `xx`, the automatic cast, written as an argument of a call.

Category `restriction`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

draw :: (x: s32, y: s32) -> s32 {
    return x + y;
}

main :: () {
    width: s64 = 640;

    print("%\n", draw(xx width, 10));
}
```

*Diagnostic*

```text
warning[autocast_in_arg]: `xx` leaves the target type to the parameter (`s64` to `s32`)
  --> example.jai:10:23
   |
10 |     print("%\n", draw(xx width, 10));
   |                       ^^
   |
help: write `cast(s32)` to say so
   |
10 ~     print("%\n", draw(cast(s32) width, 10));
   |
```

*Fixed*

```jai
#import "Basic";

draw :: (x: s32, y: s32) -> s32 {
    return x + y;
}

main :: () {
    width: s64 = 640;

    print("%\n", draw(cast(s32) width, 10));
}
```

The call site then depends on the parameter types. Changing `draw` to take a `float` instead of an `s32` changes what `xx` does at every call, and nothing there says so.

## autocast_used

Finds `xx`, the automatic cast, outside a call's arguments.

Category `restriction`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

main :: () {
    big: s64 = 200;
    small: u8 = xx big;

    print("%\n", small);
}
```

*Diagnostic*

```text
warning[autocast_used]: `xx` leaves the target type to the context (`s64` to `u8`)
  --> example.jai:5:17
   |
 5 |     small: u8 = xx big;
   |                 ^^
   |
help: write `cast(u8)` to say so
   |
 5 ~     small: u8 = cast(u8) big;
   |
```

*Fixed*

```jai
#import "Basic";

main :: () {
    big: s64 = 200;
    small := cast(u8) big;

    print("%\n", small);
}
```

`xx` takes its target type from the context, so the line does not say what the value becomes. Changing the type on the left silently changes the conversion on the right.

## excessive_bools

Finds a procedure with more `bool` parameters than `max-bools` (default 3).

Category `restriction`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

open :: (path: string, read: bool, write: bool, create: bool, truncate: bool) -> int {
    return path.count;
}

main :: () {
    print("%\n", open("a.txt", true, false, true, false));
}
```

*Diagnostic*

```text
warning[excessive_bools]: `open` takes 4 `bool` parameters, past the limit of 3
  --> example.jai:3:1
   |
 3 | open :: (path: string, read: bool, write: bool, create: bool, truncate: bool) -> int {
   | ^^^^
   |
   = help: use an enum or a `#flags` enum so each argument says what it sets, or split the procedure
```

*Fixed*

```jai
#import "Basic";

Open_Flags :: enum_flags u8 {
    READ;
    WRITE;
    CREATE;
    TRUNCATE;
}

open :: (path: string, flags: Open_Flags) -> int {
    return path.count;
}

main :: () {
    print("%\n", open("a.txt", .READ | .CREATE));
}
```

A parameter counts when its type is written `bool`, or it has no type and defaults to `true` or `false`.

## exit_in_module

Finds a module ends the process.

Category `restriction`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

open_config :: (path: string) -> int {
    if path.count == 0 {
        exit(1);
    }

    return path.count;
}
```

*Diagnostic*

```text
warning[exit_in_module]: a module should not end the process
  --> example.jai:5:9
   |
 5 |         exit(1);
   |         ^^^^^^^
   |
   = help: return an error and let the program decide whether to exit
```

*Fixed*

```jai
#import "Basic";

open_config :: (path: string) -> int, bool {
    if path.count == 0 return 0, false;

    return path.count, true;
}
```

A file belongs to a module when it or a directory above it holds a `module.jai`, with no `tests` or `test` folder in between (those hold programs that use the module).

## freestanding

Finds code that cannot work, or misbehaves, with no operating system or on a microcontroller.

Category `restriction`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

main :: () {
    names: [..] string;
    array_add(*names, "ada");

    print("%\n", names.count);
}
```

*Diagnostic*

```text
warning[freestanding]: `array_add` allocates with the default allocator
  --> example.jai:5:5
   |
 5 |     array_add(*names, "ada");
   |     ^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = help: the default allocator has no heap here: wrap the call in `push_allocator(...)`, or `push_context` with an allocator set
```

*Fixed*

```jai
#import "Basic";

main :: () {
    push_allocator(temp);
    names: [..] string;
    array_add(*names, "ada");

    print("%\n", names.count);
}
```

Off by default (`restriction`). It is for code that is meant to run with no operating system, on `OS == .NONE`. It reads the code the way it is written, so it works for any linted target. It does not replace compiling for the target (`jailint -target aarch64-none-elf`), which reports what simply fails to build.

```jai
main :: () {
    names: [..] string;
    array_add(*names, "ada");       // the default allocator has no heap here
}
```

It reports:

- **OS-only modules.** An `#import` of a module that asserts its systems and leaves out `NONE` (`Thread`, `Process`, `POSIX`), or that loads or imports one at its top level (`File`, through its unix bindings). The systems are the ones `jacket doc` shows, read from the `#assert`, so there is no list to maintain. A top-level `#if` is followed on the branch that holds for `NONE`. An import under `#if` is skipped. A module that fails for `NONE` without any `#assert` on `OS` in what it pulls in is not found.
- **Allocation through the default allocator.** `alloc`, `New`, `NewArray`, `array_add` and `tprint` reached from `main`, a `#program_export` procedure or an `@Interrupt` procedure with no `push_allocator` or `push_context` (naming a context) around the call. Calls into other files are followed, and the finding is at the call in the linted file that leads there. Calls into the standard library are not followed.
- **Interrupt handlers that do too much.** In an `@Interrupt` procedure and what it calls: allocation (even with an allocator pushed), `print`, `write_string`, `log`, locks, and calls that block (`sleep_milliseconds`, `wait`, `wait_for`).
- **Unbounded stack.** A procedure in a call cycle (once per cycle, at the first member in the file), and a procedure whose locals add up to more than `max-frame-bytes`.
- **Work the CPU cannot do.** `float64` arithmetic, or `s64` division in a loop, when the target is freestanding and its CPU has no double-precision float unit or 64-bit divide. AArch64 has both, so this is quiet until the 32-bit microcontroller CPUs are added.

Turn it on with `-W freestanding` or `[lint.rules] freestanding = "warn"`. The frame limit is `[lint.freestanding] max_frame_bytes`, 1024 by default:

```toml
[lint.rules]
freestanding = "warn"

[lint.freestanding]
max-frame-bytes = 512
```

## jaic_numeric_type

Finds `s128`, `u128`, `float16` or `float128`, jaic extension number types.

Category `restriction`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

main :: () {
    total: u128 = 0;
    for 1..10 total += cast(u64) it;
    print("%\n", total);
}
```

*Diagnostic*

```text
warning[jaic_numeric_type]: `u128` is a jaic extension type
  --> example.jai:4:12
   |
 4 |     total: u128 = 0;
   |            ^^^^
   |
   = help: use a 64-bit integer, or Basic's `S128` and `U128` records
```

`s128`, `u128`, `float16` and `float128` are jaic extension types. Flag them in code that wants to avoid extensions. Off by default (`restriction`).

## missing_doc

Finds an exported procedure, struct or enum with no doc comment.

Category `restriction`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

parse :: (text: string) -> int {
    return text.count;
}

main :: () {
    print("%\n", parse("abc"));
}
```

*Diagnostic*

```text
warning[missing_doc]: the exported procedure `parse` has no doc comment
  --> example.jai:3:1
   |
 3 | parse :: (text: string) -> int {
   | ^^^^^
   |
   = help: describe it in a `//` comment on the lines above
```

*Fixed*

```jai
#import "Basic";

// Counts the bytes in `text`.
parse :: (text: string) -> int {
    return text.count;
}

main :: () {
    print("%\n", parse("abc"));
}
```

A procedure, struct, enum or union declared at the top level of a file while the scope is exported (the default, until a `#scope_file` or `#scope_module`) needs a doc: the comment directly above it.

## narrow_pointers

Finds code that assumes 8-byte pointers (high-bit tagging, `*u64` over a pointer).

Category `restriction`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

Node :: struct {
    next: *Node;
    value: s32;
}

// A 16-bit tag in the top of the pointer.
tag_of :: (node: *Node) -> u64 {
    return (cast(u64) node) >> 48;
}

main :: () {
    node: Node;
    print("%\n", tag_of(*node));
}
```

*Diagnostic*

```text
warning[narrow_pointers]: this changes the high half of a 64-bit pointer: the bits do not exist on 32-bit targets
  --> example.jai:10:13
   |
10 |     return (cast(u64) node) >> 48;
   |             ^^^^^^^^^^^^^^^^^^^^^
   |
   = help: a pointer is 4 bytes on 32-bit targets: keep tags in the low bits, or store them next to the pointer
```

*Fixed*

```jai
#import "Basic";

Node :: struct {
    next: *Node;
    value: s32;
    tag: u16;
}

// The tag lives next to the pointer.
tag_of :: (node: *Node) -> u16 {
    return node.tag;
}

main :: () {
    node: Node;
    print("%\n", tag_of(*node));
}
```

Off by default. Turn it on for a project that builds for a 32-bit or 16-bit CPU (`[lint.rules] narrow_pointers = "warn"`). It flags:

- a bit operation that reaches bit 32 or above of a value made from a pointer;
- `cast(*u64)` or `cast(*s64)` of a `**T`;
- an integer constant of 2³² or more cast to a pointer.

It reads types only, so it does not depend on `--target`. It does not yet re-evaluate `size_of` constants under a 4-byte pointer, or compare `#foreign` integer widths with the C aliases.

## platform_leak

Finds portable code imports something that asserts an operating system it is not built for.

Category `restriction`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
P :: #import "POSIX";

main :: () {
    P.getpid();
}
```

*Diagnostic*

```text
warning[platform_leak]: POSIX is not available on windows
 --> example.jai:1:1
  |
1 | P :: #import "POSIX";
  | ^^^^^^^^^^^^^^^^^^^^ only builds on linux and macos
  |
  = help: guard the import with an `#if OS ==` check, or list this file under `[lint.portability.platforms]`
  = note: the `#assert` at stdlib/POSIX/module.jai:6:9 fails on windows: POSIX requires its documented native platform
```

Code meant to build everywhere that imports a module asserting an operating system it is not built for (`#assert OS == .LINUX || OS == .MACOS` in `POSIX`). The problem shows up only when someone builds for that system.

## pointer_lifetime

Finds a pointer used after its storage moves or its element becomes invalid.

Category `restriction`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

main :: () {
    xs: [..] int;

    defer array_free(xs);

    array_add(*xs, 1);
    xs.count = xs.allocated;
    p := *xs[0];

    array_add(*xs, 2);

    print("%\n", p.*);
}
```

*Diagnostic*

```text
warning[pointer_lifetime]: `p` points into `xs`, which may be resized: array_add(*xs, 2)
  --> example.jai:14:18
   |
10 |     p := *xs[0];
   |          ------ pointer derived here
   ...
12 |     array_add(*xs, 2);
   |     ----------------- `xs` storage invalidated here
   ...
14 |     print("%\n", p.*);
   |                  ^ pointer used here after its storage was invalidated
   |
   = help: take the pointer again after growth, or store an index instead
```

*Fixed*

```jai
#import "Basic";

main :: () {
    xs: [..] int;

    defer array_free(xs);

    array_add(*xs, 1);
    first := xs[0];

    array_add(*xs, 2);

    print("%\n", first);
}
```

@experimental. Off by default (`-W pointer_lifetime` turns it on). The successor to `pointer_into_resizable`. It follows the checked control flow, so it sees every branch, loop, `defer`, labelled jump, `#if` choice and macro expansion the compiler took, per polymorphic instance.

It fires only when every path to a use of `p := *xs[i]` passes a call that grows `xs` after `p` was taken. The linter infers what a procedure does to its arguments from its body and the bodies it calls (through allocator calls, wrappers and recursion). So `push :: (s: *Stack, v: int) { array_add(*s.items, v); }` counts as growing `s.items` with no note. A call grows only if it does so on every path that returns. One that grows only when out of capacity is a "may", which strict mode reports. `@GrowsArray` still works as a stated contract.

When the growth is several calls deep, the finding lists the chain (up to seven calls, eliding the middle). A path that re-takes the pointer, replaces `xs`, or runs inline assembly makes the use unknown, and unknown is quiet. The finding points at the use, with labels at the derivation and at the last invalidating call on each path:

```
12 |     p := *xs[0];
   |          ------ pointer derived here
14 |     grow(*xs);
   |     --------- `xs` storage invalidated here
15 |     sink(p);
   |          ^ pointer used here after its storage was invalidated
```

The pointer is followed through copies: other locals, struct fields, pointer arithmetic, casts, and views or strings made from the array (`v: []int = xs;` then `v.data`).

- `*outer[0].inner[0]` points into the inner array, so growing `outer` leaves it alone.
- `*outer[0].inner` points into `outer` and is invalidated.
- A `@GrowsArray` call that returns a pointer into its argument (`p := array_add(*xs);`) counts as a fresh derivation.
- Reading `v.count` or replacing `v.data` after growth is not a use.

Anything reached through a pointer the lint can't resolve is unknown, so it stays quiet. That covers a heap field a callee could rebind, an overlapping union field, and a struct passed as a different struct type with `cast(*B) *a` whose member has no twin of the same type at the same byte offset. A callee that keeps or writes through a pointer argument in a way the lint can't follow makes only that argument unknown.

`JAILINT_LIFETIME_STATS=1` prints per-file counts of bodies analysed and why others were skipped.

## print_in_module

Finds a module writes to the program's output.

Category `restriction`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

parse :: (text: string) -> int {
    print("parsing %\n", text);
    return text.count;
}
```

*Diagnostic*

```text
warning[print_in_module]: a module should not write to the program's output
  --> example.jai:4:5
   |
 4 |     print("parsing %\n", text);
   |     ^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = help: return the text or an error, or log it, and let the program decide what to print
```

*Fixed*

```jai
#import "Basic";

parse :: (text: string) -> int {
    return text.count;
}
```

A file belongs to a module when it or a directory above it holds a `module.jai`, with no `tests` or `test` folder in between (those hold programs that use the module).

## todo_marker

Finds a comment with a `TODO`, `FIXME`, `XXX` or `HACK` marker.

Category `restriction`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

// TODO: handle the empty list
first :: (items: [] int) -> int {
    return items[0];
}

main :: () {
    print("%\n", first(.[1, 2]));
}
```

*Diagnostic*

```text
warning[todo_marker]: this comment has a `TODO` marker
  --> example.jai:3:1
   |
 3 | // TODO: handle the empty list
   | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = help: finish it, or track it outside the source and remove the marker
```

*Fixed*

```jai
#import "Basic";

first :: (items: [] int) -> int {
    if items.count == 0 return 0;
    return items[0];
}

main :: () {
    print("%\n", first(.[1, 2]));
}
```

A marker is `TODO`, `FIXME`, `XXX` or `HACK` in capitals, standing alone (`TODO:` and `(FIXME)` count. `todo`, `TODOS` and `AUTODOC` do not).

## too_many_arguments

Finds a procedure with more parameters than `max-arguments` (default 7).

Category `restriction`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

draw :: (x: int, y: int, w: int, h: int, r: u8, g: u8, b: u8, a: u8) -> int {
    return x + y + w + h + r + g + b + a;
}

main :: () {
    print("%\n", draw(0, 0, 10, 10, 255, 0, 0, 255));
}
```

*Diagnostic*

```text
warning[too_many_arguments]: `draw` takes 8 parameters, past the limit of 7
  --> example.jai:3:1
   |
 3 | draw :: (x: int, y: int, w: int, h: int, r: u8, g: u8, b: u8, a: u8) -> int {
   | ^^^^
   |
   = help: group parameters that belong together in a struct and pass that
```

*Fixed*

```jai
#import "Basic";

Rect :: struct {
    x, y, w, h: int;
}

Color :: struct {
    r, g, b, a: u8;
}

draw :: (rect: Rect, color: Color) -> int {
    return rect.x + rect.y + rect.w + rect.h + color.r + color.g + color.b + color.a;
}

main :: () {
    print("%\n", draw(.{ 0, 0, 10, 10 }, .{ 255, 0, 0, 255 }));
}
```

Every parameter counts, defaulted, baked (`$T`) and variadic ones included.

## unchecked_directive

Finds `#no_abc`, `#no_aoc` or `#asm` with no comment saying why.

Category `restriction`, `allow` by default.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

sum :: (items: [] int) -> int #no_abc {
    total := 0;
    for items total += it;
    return total;
}

main :: () {
    print("%\n", sum(.[1, 2, 3]));
}
```

*Diagnostic*

```text
warning[unchecked_directive]: `#no_abc` has no comment saying why it is needed
  --> example.jai:3:31
   |
 3 | sum :: (items: [] int) -> int #no_abc {
   |                               ^^^^^^^
   |
   = help: add a `//` comment on this line or the line above: why the checks are not needed here
```

*Fixed*

```jai
#import "Basic";

sum :: (items: [] int) -> int {
    total := 0;
    for items total += it;
    return total;
}

main :: () {
    print("%\n", sum(.[1, 2, 3]));
}
```

Each `#no_abc`, `#no_aoc` and `#asm` needs a comment on its own line or the line just above.

## unused_note

Finds a note that no compile-time code read.

Category `restriction`, `allow` by default.

An editor fades the code it marks.

Off by default; the example is shown with the rule enabled.

*Example*

```jai
#import "Basic";

// Nothing in the build reads `@Exported`: the metaprogram that collected these was removed.
answer :: () -> int {
    return 42;
} @Exported

main :: () {
    print("%\n", answer());
}
```

*Diagnostic*

```text
warning[unused_note]: no compile-time code read the note `@Exported`
  --> example.jai:6:3
   |
 6 | } @Exported
   |   ^^^^^^^^^
   |
help: remove it, or make the metaprogram that reads it part of the check
   |
 6 ~ }
   |
```

*Fixed*

```jai
#import "Basic";

answer :: () -> int {
    return 42;
}

main :: () {
    print("%\n", answer());
}
```

Off by default. A note counts as read when compile-time code of the check loaded, copied or compared equal its text ([note readers](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/compiler/note-readers.md)). These notes are not reported:

- notes the compiler reads;
- the [declaration notes](Tools-jailint#declaration-notes);
- the notes `jacket test` and the native library build read (`@test`, `@native`);
- `@jailint_allow`;
- notes in a check that did not finish or ran no compile-time code (untrusted).

A note in a file several programs load counts as read when any of them read it.

The editor offers to remove the note. `--fix` leaves it, since whether the note or the metaprogram is wrong is the author's call.

---

Generated from [`docs/reference/lint-rules.md`](https://github.com/matteopolak/jacket/blob/main/docs/reference/lint-rules.md).
