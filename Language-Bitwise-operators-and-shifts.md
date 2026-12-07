Bitwise operators, shifts and swizzling.

## Bitwise operators

Bitwise AND, OR and XOR accept boolean operands. The compiler has no logical XOR operator. Bitwise unary operators share precedence with unary negation. <sup>[1](https://www.youtube.com/watch?v=TWIlpYoRlPo&t=512s "jblow-stream-2022-09-11-compiler-ez-claps, 0:08:32") [2](https://www.youtube.com/watch?v=yO6vyTKXBoE&t=12916s "jblow-stream-2019-01-29-compiler-bug-fixin-yo6vytkxboe, 3:35:16") [3](https://www.youtube.com/watch?v=HSSTqjOS1oU&t=2569s "jblow-stream-2021-10-24-late-night-compiler-bugsnax, 0:42:49")</sup>

## Shift and rotate operators

The shift operators are `<<` and `>>`. Integer rotation uses `<<<` and `>>>`. <sup>[1](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=4246s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by, 1:10:46") [2](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=4223s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by, 1:10:23")</sup>

Shift semantics are defined by the language itself, independent of C. A shift whose amount is at least the word size yields a correct, defined result rather than undefined behavior. <sup>[1](https://www.youtube.com/watch?v=P5d08UAYfuI&t=10743s "jblow-stream-2020-07-23-compiler-pro-gramming-various-operator-stuff, 2:59:03") [2](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=1571s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by, 0:26:11") [3](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=9401s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by, 2:36:41")</sup>

### Right shifts

Shifting a signed value right copies the sign bit into the high-order positions. The `,logical` modifier on `>>` makes the right shift logical on signed types. The logical form also applies to shift-assignment, as in the line below. <sup>[1](https://www.youtube.com/watch?v=5Z4tsESuURo&t=2146s "jblow-stream-2023-09-03-creating-tests-patriotically-tired-late-night, 0:35:46") [2](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=7776s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by-kuemxj1hb4, 2:09:36") [3](https://www.youtube.com/watch?v=5Z4tsESuURo&t=1844s "jblow-stream-2023-09-03-creating-tests-patriotically-tired-late-night, 0:30:44")</sup>

```jai
x >>=,logical 1;
```

### Shift amounts

For a variable shift amount, the compiler guarantees that the amount does not exceed the word size. A constant shift amount does not need `,small`. The `,small` modifier on a shift operator turns off that check for variable shift amounts. <sup>[1](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=7742s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by-kuemxj1hb4, 2:09:02") [2](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=1571s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by, 0:26:11")</sup>

```jai
x ;= a <<,small b;
```

## Vector swizzling

Place members of a vector type can group components, so that `XY` and `YZ` are two-component values. <sup>[1](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=3586s "valigo-2025-11-23-opengl-work-will-continue-until-morale, 0:59:46")</sup>

---

Generated from [`docs/language/bit-operators.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/bit-operators.md). Fix the source, not this page.
