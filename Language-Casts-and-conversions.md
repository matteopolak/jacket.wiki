Explicit casts, `xx`, implicit conversions and numeric conversions.

## Cast syntax

A cast takes the form `cast(DestinationType, expression)`, where the first argument names the destination type and the second is the value to convert. `cast` is dedicated syntax, not an intrinsic procedure. The general form of a cast is shown in the following block. <sup>[1](https://www.reddit.com/r/Jai/comments/1rs6z4u/how_would_you_describe_or_compare_jais_complexity/oa6a9hu/ "reddit-2026-03-13-how-would-you-describe-compare-jais-oa6a9hu") [2](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=10430s "jblow-stream-2021-03-21-morning-compiler-programming, 2:53:50") [3](https://www.youtube.com/watch?v=TQGvM273dog&t=6163s "jblow-stream-2022-03-14-ui-situation, 1:42:43")</sup>

```jai
cast(DestinationType, expression)
```

### Precedence

A prefix `cast(T)` or `xx` binds looser than the bitwise and shift operators and tighter than arithmetic. The bit operators `&`, `|`, `^`, `<<` and `>>` that follow its operand belong to the value being converted, and `+`, `-`, `*`, `/`, `%`, comparisons and the logical operators apply to the converted result. Postfix operators (`.`, `[]` and calls) bind before the cast. In `cast(u64) hi << 32` with a `u32` `hi`, the shift happens in `u32` and the high word is lost, so a conversion that must come first is parenthesized: `(cast(u64) hi) << 32`. <sup>[1](https://www.reddit.com/r/Jai/comments/1ac8mym/leftassociative_exponentiation/ "reddit-2024-01-27-leftassociative-exponentiation-1ac8mym") [2](https://www.youtube.com/watch?v=BFSemTDX9Go&t=2313s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 0:38:33") [3](https://github.com/jdiaz97/bombjai/blob/ff24ff801b748b46ffcce721b430d9554f795980/src/core/assets.jai#L27 "jdiaz97/bombjai, src/core/assets.jai:27")</sup>

## Cast modifiers

The `no_check` modifier can be applied to a cast, as in `cast,no_check`. It disables overflow checking, so a value that is out of range for the destination produces no error. The type checker checks combinations of cast modifier flags, because metaprograms can build casts with invalid combinations in the syntax tree. Setting a cast modifier flag redundantly is an error. <sup>[1](https://www.youtube.com/watch?v=4MBXWFfGYpo&t=6203s "jblow-stream-2022-07-31-value-go-brrrrrrr, 1:43:23") [2](https://www.youtube.com/watch?v=Hc54pB7IXak&t=1496s "jblow-stream-2021-05-15-bugsnax-from-mailbag, 0:24:56") [3](https://www.youtube.com/watch?v=Hc54pB7IXak&t=1454s "jblow-stream-2021-05-15-bugsnax-from-mailbag, 0:24:14")</sup>

## Implicit conversions

The compiler does not turn an integer-typed variable into a float implicitly, so a cast written by the programmer is required. A cast that is not an easy cast remains explicit instead of being hidden as an implicit conversion. Jai does not automatically perform conversions that carry a runtime cost. A literal needs no cast where a typed variable does. <sup>[1](https://www.youtube.com/watch?v=dKqujbVGvFM&t=8429s "jblow-stream-2019-01-29-super-stream-sunday-compiler-debugging-2, 2:20:29") [2](https://www.youtube.com/watch?v=FduMy4UB9yA&t=1849s "jblow-stream-2019-01-29-super-stream-sunday-launcher-box, 0:30:49") [3](https://www.youtube.com/watch?v=mEXk8gnX2u0&t=2709s "jblow-stream-2019-01-29-compiler-demo, 0:45:09") [4](https://www.youtube.com/watch?v=3GxLxfmMOc0&t=2283s "jblow-stream-2022-11-01-delivering-value-people, 0:38:03")</sup>

A numeric literal or variable can be assigned implicitly to a larger type that can hold it. A conversion is refused if the target type has too little room, and likewise if a signed integer would become unsigned. <sup>[1](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1789s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 0:29:49") [2](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1813s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 0:30:13")</sup>

Casting a value to `any` stores its type information so the program can handle it. A value can also be cast down to a substruct automatically. <sup>[1](https://www.youtube.com/watch?v=lF1fR0CaGns&t=13536s "jblow-stream-2019-01-29-compiler-programming-splitting-atom-table-remove, 3:45:36") [2](https://www.youtube.com/watch?v=Xe3Ze0rMwsE&t=7951s "jblow-stream-2019-01-29-new-years-streamve-compiler-programming, 2:12:31")</sup>

The type checker can place an implicit cast in an expression slot. The compiler checks implicit array-to-pointer casts in procedure calls and in assignments. <sup>[1](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=4430s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by-kuemxj1hb4, 1:13:50") [2](https://www.youtube.com/watch?v=_MbyhVwSvjU&t=756s "jblow-stream-2021-03-22-metaprogram-stuff, 0:12:36")</sup>

Passing a value of type `Action_Icon` where `u32` is expected is a type mismatch error. The compiler also does not accept an implicit cast of a numeric constant to an integer type alias in this case. <sup>[1](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=13562s "jblow-stream-2021-12-08-new-rewind-ui-streaming-as-long, 3:46:02") [2](https://www.youtube.com/watch?v=52Tp3wuAuOw&t=6820s "jblow-stream-2018-08-28-compiler-programming-jon-blow-plays-dead, 1:53:40")</sup>

## Numeric casts

A floating-point value converted to an integer rounds toward zero, so a nonnegative input produces the same integer that flooring would. <sup>[1](https://www.youtube.com/watch?v=LTDHW-yItjo&t=8221s "jblow-stream-2020-12-04-compiler-lets-make-this-cephes-math, 2:17:01") [2](https://www.youtube.com/watch?v=LTDHW-yItjo&t=3167s "jblow-stream-2020-12-04-compiler-lets-make-this-cephes-math, 0:52:47")</sup>

The compiler can insert a runtime check into every numeric cast when asked to do so at compile time. <sup>[1](https://www.youtube.com/watch?v=2aUs-F13kf8&t=1721s "jblow-stream-2019-09-04-compiler-pro-gramming-important-safety-features, 0:28:41")</sup>

## Pointer casts

A cast can convert an integer into a pointer. A pointer cast makes the compiler interpret a memory address as referring to another type. <sup>[1](https://www.youtube.com/watch?v=RWQhXr24vr8&t=23096s "jblow-stream-2019-01-29-christmastream-compiler-programming-1, 6:24:56") [2](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=3881s "steven-mccauley-2026-11-22-learning-jai-programming-episode-5, 1:04:41") [3](https://www.youtube.com/watch?v=hntJGPGdgLg&t=1334s "tsoding-daily-2023-02-22-i-thought-this-was-impossible-without, 0:22:14")</sup>

A cast from a pointer to an array type yields a stack-allocated copy of the array's contents. Modifications made through that copy do not affect the memory that the original pointer designates. <sup>[1](https://www.youtube.com/watch?v=9nx08aBjG5s&t=2678s "jblow-stream-2019-01-29-saturday-night-compiler-improvement-stream-party, 0:44:38")</sup>

## Conversions to bool

The `xx` operator can turn the literal 1 or the literal 0 into a `bool`. The `!!` operator, applied to an integer, gives a `bool` that is true for any nonzero value. <sup>[1](https://www.reddit.com/r/Jai/comments/1avpzrd/can_booleans_be_declared_as_0_and_1_instead_of/krc9zlx/ "reddit-2024-02-20-can-booleans-be-declared-as-0-krc9zlx")</sup>

```jai
foo : bool = xx 1;
bar : bool = xx 0;
```

Casting an array to `bool` yields false for an empty array and true for a nonempty one. An array cast to `bool` is resolved during compilation when the array is known at that stage. An array is not implicitly converted to `bool` when it is passed to a procedure that expects `bool`, and doing so is a compile-time error. <sup>[1](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=428s "jblow-2018-02-13-demo-arguments-after-varargs-array-bool, 0:07:08") [2](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=502s "jblow-2018-02-13-demo-arguments-after-varargs-array-bool, 0:08:22") [3](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=438s "jblow-2018-02-13-demo-arguments-after-varargs-array-bool, 0:07:18")</sup>

## Auto cast

The destination type of an auto cast, written `xx expression`, is inferred by the compiler. An auto cast behaves as an explicit cast, so the compiler must know how to convert between the two types. <sup>[1](https://www.reddit.com/r/Jai/comments/1rs6z4u/how_would_you_describe_or_compare_jais_complexity/oa6a9hu/ "reddit-2026-03-13-how-would-you-describe-compare-jais-oa6a9hu") [2](https://www.youtube.com/watch?v=GR4wJEvo3Pc&t=4038s "jblow-stream-2019-01-29-game-engine-programming-sound-hud, 1:07:18")</sup>

An auto cast does not currently convert between two structs passed by value, although it works between types that can legitimately be cast. The compiler rejects an auto cast when no conversion between the source and destination types is known. A declaration that writes no type, such as `x := xx y`, has no destination to infer, so `x` keeps the type of `y`. <sup>[1](https://www.youtube.com/watch?v=6ajukJj5ImI&t=3563s "jblow-2018-07-26-game-engine-programming-sound-hud, 0:59:23") [2](https://www.youtube.com/watch?v=kVC4UmPv6ic&t=9617s "jblow-2017-02-07-compiler-debugging-x64-stuff-implicit-cast, 2:40:17") [3](https://www.youtube.com/watch?v=NNvaT1lpvkk&t=4819s "jblow-2015-04-24-auto-cast, 1:20:19")</sup>

---

Generated from [`docs/language/casts.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/casts.md).
