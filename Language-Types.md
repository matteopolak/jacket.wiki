Built-in and user-defined types: integers, floats, bool, `any`, optional, aliases and `size_of`.

## Static typing

Constants, variables and expressions each carry a type, which is settled during compilation because Jai is statically typed. A value's type fixes how the value is represented and which operations can be applied to it. Type decisions are made at compile time, not at run time, and every type must be known at compile time. Jai has no type classes. <sup>[1](https://www.youtube.com/watch?v=bSoT14x2iZE&t=261s "data-types-variables-2026-11-20-learning-jai-programming-episode-3, 0:04:21") [2](https://www.youtube.com/watch?v=bSoT14x2iZE&t=110s "data-types-variables-2026-11-20-learning-jai-programming-episode-3, 0:01:50") [3](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=5040s "jblow-stream-2019-01-29-libraries-discussion, 1:24:00") [4](https://www.youtube.com/watch?v=_buMXq9AKfg&t=2937s "jblow-stream-2025-02-25-compiler-work-cool-inline-assembly-feature-bumxq9akfg, 0:48:57") [5](https://www.youtube.com/watch?v=bQOg-Xun38Q&t=733s "jblow-stream-2019-01-29-compiler-debugging, 0:12:13")</sup>

## Types as values

Every type has the type `type`, and `type` itself has the type `type`. Types are first-class values that can be passed by value, including anonymous struct and enum types. Arrays may contain types, and a type such as `s32` can be stored in a variable. <sup>[1](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1885s "steven-mccauley-2026-11-22-learning-jai-programming-episode-5, 0:31:25") [2](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1871s "steven-mccauley-2026-11-22-learning-jai-programming-episode-5, 0:31:11") [3](https://www.youtube.com/watch?v=DAZ2naafvB4&t=3342s "jblow-stream-2019-01-29-compiler-progress-report-demo, 0:55:42") [4](https://www.youtube.com/watch?v=nP0m1KVsYLQ&t=5581s "valigo-2025-02-28-bootstrapping-my-jai-opengl-loader, 1:33:01") [5](https://www.youtube.com/watch?v=nP0m1KVsYLQ&t=5591s "valigo-2025-02-28-bootstrapping-my-jai-opengl-loader, 1:33:11")</sup>

## Types at run time

A type can be used both at compile time and at run time. At run time, a type value is an integer that identifies one of the compiler's types. Types can be inspected at run time as well as at compile time, and no new types come into existence while the program runs. <sup>[1](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12652s "jblow-stream-2019-01-29-compiler-programming-tired-stream-just-looking, 3:30:52") [2](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12774s "jblow-stream-2019-01-29-compiler-programming-tired-stream-just-looking, 3:32:54") [3](https://www.reddit.com/r/Jai/comments/lrjvcy/is_soa_memory_layout_still_a_focus_of_jai/gsqmqbi/ "reddit-2021-03-29-soa-memory-layout-still-focus-jai-gsqmqbi") [4](https://www.youtube.com/watch?v=IMQy_H4FWlI&t=390s "jblow-clips-2026-10-19-why-cs-typedef-makes-parsing-harder, 0:06:30")</sup>

## Literals

Literals have sensible default types. A non-constant literal is allowed only at imperative scope. <sup>[1](https://www.youtube.com/watch?v=bfXC4md50bM&t=5753s "jblow-stream-2024-10-05-vrholio, 1:35:53") [2](https://www.youtube.com/watch?v=HuYK8V_tWjI&t=1097s "jblow-stream-2023-08-23-compiler-short-stream, 0:18:17")</sup>

## Type definitions

Types are symbols, and the parser reads them as expressions. The compiler can tell from an expression's position that it names a type, even when that type's definition has not yet been processed. A procedure type may be preceded by `#type`, which marks the expression as a type and not a function pointer. <sup>[1](https://www.youtube.com/watch?v=4q0cgjXhhTo&t=2417s "jblow-2015-04-09-rewriting-dependency-system, 0:40:17") [2](https://www.youtube.com/watch?v=1blhmslxkWg&t=8071s "wookash-podcast-2026-01-24-jonathan-blow-sips-golden-monkey-talks, 2:14:31") [3](https://www.reddit.com/r/Jai/comments/xrj2qv/questions_about_jai_pt_3/iqitir7/ "reddit-2022-09-30-questions-about-jai-pt-3-iqitir7")</sup>

### Named definitions

A type definition places `::` between the name and the type it names. The example below shows `Pid` defined as `u32`. <sup>[1](https://www.youtube.com/watch?v=6c7PCy9JAAA&t=6212s "jblow-2018-07-29-game-engine-programming-undo-system-improvements, 1:43:32")</sup>

```jai
Pid :: u32;
```

### Struct types

A struct type is declared as `struct` followed by a body in braces that contains its members. The example below shows `Lily_Move_Info` declared with a pointer member `lily` and a `Vector3` member `target_position`. <sup>[1](https://www.youtube.com/watch?v=jatkiFy_HMQ&t=765s "jblow-stream-2025-09-29-kick-out-jams, 0:12:45")</sup>

```jai
Lily_Move_Info :: struct {
    lily: *Lily;
    target_position: Vector3;
}
```

### Anonymous types

Any type may be anonymous, so a type does not need a name. Built-in types are not restricted to structs: procedures, integers, floats, arrays and pointers are also built-in types. <sup>[1](https://www.youtube.com/watch?v=7kprB4ZkP84&t=27s "jblow-stream-2021-03-21-compiler-attacc-bacc-end-2, 0:00:27") [2](https://www.youtube.com/watch?v=37a5GuliCNg&t=6251s "jblow-stream-2021-05-08-how-make-gems-hover-stuff, 1:44:11")</sup>

## Declarations

The type position of a declaration expects a constant type. A variable declared from an instance of a struct takes that struct's type. A type may be computed during compilation, and a variable can then be declared with it. <sup>[1](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=3107s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by-kuemxj1hb4, 0:51:47") [2](https://www.youtube.com/watch?v=_YoS6DXR8DU&t=5731s "jblow-stream-2019-09-04-compiler-cleanups-restructurings, 1:35:31") [3](https://www.youtube.com/watch?v=tDTrTUxoSME&t=5373s "jblow-stream-2021-09-20-value-4, 1:29:33")</sup>

## Type identity and aliases

Type checking compares types themselves, not the names attached to them. The language has no nominal typing rule, so a shared name never makes two types equal. <sup>[1](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=6967s "jblow-stream-2022-10-21-finishing-documenting-compiler-stuff-starbucks, 1:56:07") [2](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=10670s "jblow-stream-2021-12-10-documenting-continued, 2:57:50")</sup>

Type aliases that reach the same underlying type form no separate type during type checking. `S64` is the type that `int` abbreviates. The example below binds `Foo` to `int`, so `Foo` names that type. <sup>[1](https://www.youtube.com/watch?v=9nx08aBjG5s&t=8540s "jblow-stream-2019-01-29-saturday-night-compiler-improvement-stream-party, 2:22:20") [2](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=17039s "jblow-stream-2020-06-22-programming-discussion-making-programming, 4:43:59") [3](https://handmade.network/ "handmade-deciding-upon-odins-general-declaration-syntax-hmn-02")</sup>

```jai
Foo :: int;
```

## Distinct types

A type declared with `#type, distinct` is separate from the type it is based on. Numeric literals convert implicitly to such a type, but a value of it does not convert implicitly to or from `u32`. The example below declares `Handle` as a distinct `u32` and assigns the literal `5` to a variable of that type. <sup>[1](https://www.youtube.com/watch?v=ok-4_Ybu150&t=6042s "jblow-stream-2021-11-27-blast-processing, 1:40:42")</sup>

```jai
Handle :: #type, distinct u32;
a: Handle = 5;
```

Built-in math operators accept integer literals alongside a distinct integer without a cast. A value that is not a literal does not convert implicitly to a distinct type such as `Handle`, so an explicit cast is required. The example below shows an explicit cast of `b` to `Handle`. <sup>[1](https://www.youtube.com/watch?v=ok-4_Ybu150&t=6042s "jblow-stream-2021-11-27-blast-processing, 1:40:42")</sup>

```jai
a = cast(Handle) b;
```

## Implicit conversions

`Velocity3` and `Position3` each convert implicitly to `Vector3`, but neither converts implicitly to the other. `Fully_Pathed` converts implicitly to `Filename`, which converts implicitly to `string`. A value of type `Fully_Pathed` cannot be created by casting the integer `3`. The example below shows `Fully_Pathed` declared with `isa` as a type based on `Filename`. <sup>[1](https://www.youtube.com/watch?v=ok-4_Ybu150&t=6042s "jblow-stream-2021-11-27-blast-processing, 1:40:42") [2](https://www.youtube.com/watch?v=ok-4_Ybu150&t=122s "jblow-stream-2021-11-27-blast-processing, 0:02:02")</sup>

```jai
Fully_Pathed :: #type, isa Filename;
```

A cast to `Filename` applied to a string literal creates a `Filename` value. The example below shows the string literal `"*/cake"` cast to `Filename` and bound to `name`. <sup>[1](https://www.youtube.com/watch?v=ok-4_Ybu150&t=122s "jblow-stream-2021-11-27-blast-processing, 0:02:02")</sup>

```jai
name := cast(Filename) "*/cake";
```

## Integers

Operands of different integer types may be combined. Integer types widen automatically. <sup>[1](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1775s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 0:29:35") [2](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38mp3/ "reddit-2025-05-19-why-dont-jai-users-share-their-mt38mp3")</sup>

Integer division truncates its result. The minus operator is strict about signedness mismatches between its operands. A value of an unsigned type is never less than zero. <sup>[1](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1745s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 0:29:05") [2](https://www.youtube.com/watch?v=TwqXTf7VfZk&t=6590s "jblow-2019-10-31-livestream-metaprogramming-use-case-command-line-twqxtf7vfzk, 1:49:50") [3](https://www.youtube.com/watch?v=1_xdU-aa8m4&t=3900s "jblow-stream-2025-03-28-late-night-overhead-map-club, 1:05:00")</sup>

Arithmetic overflow checks are enabled, and they can be triggered during compile-time execution. The language specifies which integer operations may wrap; wrapping in those operations is not undefined behavior. <sup>[1](https://www.youtube.com/watch?v=9Rzw8blgN4s&t=5463s "jblow-stream-2023-09-16-nightpiler, 1:31:03") [2](https://www.youtube.com/watch?v=K5874b09sVY&t=2396s "jblow-stream-2023-09-01-morning-compiler, 0:39:56") [3](https://x.com/Jonathan_Blow/status/1695482639350907300 "x-2023-08-26-1695482639350907300")</sup>

## Floating-point numbers

Float constants are written without an `F` suffix. Integer and floating-point types cannot be mixed. <sup>[1](https://www.youtube.com/watch?v=hx8laU_uyB4&t=6876s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 1:54:36") [2](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1775s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 0:29:35")</sup>

A variable, parameter or member declared from an untyped float constant (`x := 1.0;`) is a `float32`. A constant declaration (`X :: 1.0;`) stays untyped and keeps `float64` precision, and a declared type wins. See [untyped float constants](https://github.com/matteopolak/jacket/blob/main/docs/extensions/float-locals.md).

A `0h` bit pattern is not an untyped constant: its digit count gives its type and its bits are kept exactly. 4 digits are a `float16`, 8 a `float32`, 16 a `float64` and 32 a `float128`, so `x := 0h3FF0_0000_0000_0000;` is a `float64`. Other digit counts are an error.

```jai
x := 1.0;           // float32
X :: 0.1;           // untyped: cast(float64) X == 0.1
y: float64 = 1.0;   // float64
```

## Booleans

Boolean AND yields true solely if both operands hold true. Boolean OR yields false solely if both operands are false. Boolean negation flips the value: true becomes false, and false becomes true. <sup>[1](https://www.youtube.com/watch?v=BFSemTDX9Go&t=311s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 0:05:11") [2](https://www.youtube.com/watch?v=BFSemTDX9Go&t=316s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 0:05:16") [3](https://www.youtube.com/watch?v=BFSemTDX9Go&t=301s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 0:05:01")</sup>

Booleans and integers cannot be added together. The compiler rejects `signed` when it is applied to `bool`. A `bool` cannot be initialized directly from the integer literal `0`. The example below shows that rejected initialization. <sup>[1](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=6204s "jblow-2019-10-31-livestream-metaprogramming-use-case-command-line, 1:43:24") [2](https://www.youtube.com/watch?v=RYbTcNPatdc&t=8567s "jblow-stream-2021-03-25-crank-session-lets-make-bytecode-debugger, 2:22:47") [3](https://www.reddit.com/r/Jai/comments/1avpzrd/can_booleans_be_declared_as_0_and_1_instead_of/krc9zlx/ "reddit-2024-02-20-can-booleans-be-declared-as-0-krc9zlx")</sup>

```jai
value : bool = 0;
```

## any

A value whose type is unknown until run time can be stored in `any`. A single `any` can hold a string as well as values of other types. Its type information is stored in `any.type`, and the address of its value is stored in `any.value_pointer`. <sup>[1](https://www.youtube.com/watch?v=0eYESiqMUmw&t=1494s "jblow-stream-2019-01-29-demo-implicit-polymorphism-stronger-type-info, 0:24:54") [2](https://www.youtube.com/watch?v=JWIregr388Y&t=622s "tsoding-daily-2026-06-11-stealing-ideas-from-nixos, 0:10:22") [3](https://www.youtube.com/watch?v=JWIregr388Y&t=706s "tsoding-daily-2026-06-11-stealing-ideas-from-nixos, 0:11:46") [4](https://www.youtube.com/watch?v=ue5MOTCaqSw&t=5975s "jblow-2015-05-08-replacing-printf-part-3, 1:39:35")</sup>

The compiler treats `any` as a struct with special handling. Any value converts implicitly to `any`, and the first field holds a pointer to type information while the second is an untyped pointer to the data. <sup>[1](https://www.youtube.com/watch?v=F98DvzBbZOo&t=3050s "jblow-stream-2020-12-03-compiler-bug-fixin-maybe-string-surgery, 0:50:50") [2](https://www.youtube.com/watch?v=JoNkttD_MUs&t=768s "jblow-2015-02-12-demo-run-time-compile-time-type, 0:12:48") [3](https://www.youtube.com/watch?v=JoNkttD_MUs&t=754s "jblow-2015-02-12-demo-run-time-compile-time-type, 0:12:34")</sup>

A procedure parameter of type `any` does not make the procedure polymorphic. The argument is passed as two pointers, one to the data and one to the type information. Code can also construct a pointer to type information and fill it in, even when it matches no type the program knows. <sup>[1](https://www.youtube.com/watch?v=MXNkQ5L4pLo&t=1249s "jblow-2017-07-23-demo-implicit-polymorphism-stronger-type-info, 0:20:49") [2](https://www.youtube.com/watch?v=OAIqCpqszVw&t=1406s "jblow-2022-12-21-programming-language-q-december-2022, 0:23:26")</sup>

In embedded builds without run-time type information, the type information carried by an `any` argument is opaque. Its contents do not disclose which struct it describes or what members that struct has. <sup>[1](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=3250s "jblow-2018-02-13-demo-arguments-after-varargs-array-bool, 0:54:10")</sup>

## optional

`optional` is not predefined: naming it without a declaration is an unknown identifier. A program can write such a helper itself; given a `Code` argument, it produces a result whose type is the type of that argument. The example below shows the signature of `optional`, whose result type is `code.type`. <sup>[1](https://www.reddit.com/r/Jai/comments/1v1ljmd/optional_chaining_in_jai/ "reddit-2026-07-20-optional-chaining-jai-1v1ljmd")</sup>

```jai
optional :: ($code: Code) -> code.type
```

If the receiver or a member along the access chain is a null pointer, the result is a zeroed value whose type matches the last member. The example below applies `optional` to the access chain `person.address.country.name`. <sup>[1](https://www.reddit.com/r/Jai/comments/1v1ljmd/optional_chaining_in_jai/ "reddit-2026-07-20-optional-chaining-jai-1v1ljmd")</sup>

```jai
optional(person.address.country.name)
```

## size_of

The operand of `size_of` must be a type. Element types have a size fixed at compile time, and that size is used when an element's address is computed. <sup>[1](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=8736s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 2:25:36") [2](https://www.youtube.com/watch?v=itu8DarE5tU&t=3680s "jblow-stream-2020-12-04-debug-then-maybe-lets-documenting-then, 1:01:20")</sup>

---

Generated from [`docs/language/types.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/types.md).
