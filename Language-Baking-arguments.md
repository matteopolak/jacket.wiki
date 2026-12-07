`#bake_arguments`, `#bake_values` and baked constants.

## Argument baking

Applying `#bake_arguments` to a call yields a procedure in which the specified compile-time arguments are fixed. Argument baking can produce a procedure that takes fewer arguments than the original, which is essentially currying, and it can reduce one procedure to another with some of its arguments substituted, yielding simpler procedures. The declaration below sets `x` to 33 in `proc`. <sup>[1](https://www.youtube.com/watch?v=9nx08aBjG5s&t=18155s "jblow-stream-2019-01-29-saturday-night-compiler-improvement-stream-party, 5:02:35") [2](https://www.youtube.com/watch?v=hx8laU_uyB4&t=10613s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 2:56:53") [3](https://www.youtube.com/watch?v=JizdzTOkgjM&t=5358s "jblow-2018-05-29-wrong-turn-part-2, 1:29:18") [4](https://www.youtube.com/watch?v=yA832ZjouoA&t=6054s "jblow-stream-2019-01-29-big-structural-change-again-compiler-uh, 1:40:54") [5](https://www.youtube.com/watch?v=gwwHZflJ13o&t=8486s "jblow-stream-2020-12-03-programming-compiler-stuff-not-enough-sleep, 2:21:26")</sup>

```jai
proc2 := #bake_arguments proc(x = 33);
```

### Named arguments

Named arguments may be passed to `#bake_arguments` when it bakes a polymorphic procedure, and they may be written in any order, as in a regular procedure call. The declaration below passes `N` and `T` by name. <sup>[1](https://www.youtube.com/watch?v=9nx08aBjG5s&t=17845s "jblow-stream-2019-01-29-saturday-night-compiler-improvement-stream-party, 4:57:25") [2](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=2422s "jblow-2015-04-01-polymorphic-procedures-part-1, 0:40:22")</sup>

```jai
bar := #bake_arguments foo(N = 4, T = float);
```

## Value baking

A named argument may be supplied to `#bake_values` for a parameter of the procedure being baked. Arguments to a value bake can each be omitted. A `#bake_values` directive yields a procedure in which a specified argument is pre-applied, so the caller no longer supplies a baked value when the procedure is called. The declaration below gives the `b` parameter of `multiplier` the value `-9`. <sup>[1](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=6874s "jblow-stream-2019-01-29-compiler-debugging-simplification-programming, 1:54:34") [2](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=5266s "jblow-stream-2019-01-29-compiler-debugging-simplification-programming, 1:27:46") [3](https://www.youtube.com/watch?v=7Fsy2WaxLOY&t=2898s "jblow-2015-04-02-polymorphic-procedures-part-2, 0:48:18") [4](https://www.youtube.com/watch?v=9MDGVqOeVIE&t=6141s "jblow-stream-2019-01-29-compiler-programming-more-polymorphism-cleanup, 1:42:21")</sup>

```jai
muller :: #bake_values multiplier(b = -9);
```

## Polymorphic baking

A bake yields a procedure by giving values to type parameters. Polymorphic variables can be baked selectively, and `procedure of call` supplies whichever remain. The `bake` directive yields a procedure that is compiled and non-polymorphic, since its polymorphic type variables are fixed during compilation. <sup>[1](https://www.youtube.com/watch?v=7C2X9KH-alM&t=3343s "jblow-stream-2019-01-29-robustness-weird-polymorphism-cases, 0:55:43") [2](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=5547s "jblow-stream-2019-01-29-compiler-demo-small-features-improvements, 1:32:27") [3](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=2170s "jblow-2015-04-01-polymorphic-procedures-part-1, 0:36:10")</sup>

A bake call can omit some arguments, and that complicates overload resolution. Calling a polymorphic procedure that has value bakes may polymorph that procedure twice. A lambda's baked values are recorded in its types scope. A source lambda of a polymorphic procedure may carry an `auto-value bake`. <sup>[1](https://www.youtube.com/watch?v=F98DvzBbZOo&t=8274s "jblow-stream-2020-12-03-compiler-bug-fixin-maybe-string-surgery, 2:17:54") [2](https://www.youtube.com/watch?v=eG1IBlUtxIo&t=93s "jblow-2017-06-27-polymorphism-cleanup-5, 0:01:33") [3](https://www.youtube.com/watch?v=K2rvoCQksG8&t=8751s "jblow-2017-06-26-compiler-programming-polymorphism-cleanup-1, 2:25:51") [4](https://www.youtube.com/watch?v=9MDGVqOeVIE&t=5964s "jblow-stream-2019-01-29-compiler-programming-more-polymorphism-cleanup, 1:39:24")</sup>

## Compile-time behaviour

Calling a procedure with a constant argument for `y` under `#bake` makes the compiler specialize that procedure. `bake` runs at compile time, and the procedure it produces is compiled ahead of time rather than generated while the program runs. A baked procedure is separately compiled and does not call the procedure it was made from. <sup>[1](https://www.youtube.com/watch?v=gwwHZflJ13o&t=9514s "jblow-stream-2020-12-03-programming-compiler-stuff-not-enough-sleep, 2:38:34") [2](https://www.youtube.com/watch?v=F98DvzBbZOo&t=4869s "jblow-stream-2020-12-03-compiler-bug-fixin-maybe-string-surgery, 1:21:09") [3](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=2175s "jblow-2015-04-01-polymorphic-procedures-part-1, 0:36:15") [4](https://www.youtube.com/watch?v=_tLk-JNGD60&t=106s "jblow-2018-06-06-q-after-compiler-demo-small-features, 0:01:46")</sup>

A value baked into a procedure yields a newly compiled copy of that procedure at compile time, and no closure is created. A procedure produced by `bake` is not placed in the current stack frame. A bake compiles to an optimized procedure that a debugger can step through. <sup>[1](https://www.youtube.com/watch?v=7Fsy2WaxLOY&t=2937s "jblow-2015-04-02-polymorphic-procedures-part-2, 0:48:57") [2](https://www.youtube.com/watch?v=F98DvzBbZOo&t=4727s "jblow-stream-2020-12-03-compiler-bug-fixin-maybe-string-surgery, 1:18:47") [3](https://www.youtube.com/watch?v=hx8laU_uyB4&t=10637s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 2:57:17")</sup>

## Baking structs

Argument baking applies to structs, and a struct literal is baked by default. A bake directive may partly bake a struct, and the parameters left over are provided afterwards. Giving a struct its arguments, to obtain its baked-down form, is done wholly at compile time, and those arguments must be constant. <sup>[1](https://www.youtube.com/watch?v=HiXWDFa8oM8&t=18089s "jblow-stream-2021-03-22-compiler-fixins, 5:01:29") [2](https://www.youtube.com/watch?v=9fTFsNB0yx4&t=2660s "kevin-finn-2021-08-02-experimenting-before-after-hooks-writing-specs, 0:44:20") [3](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=2796s "jblow-stream-2021-12-10-documenting-continued, 0:46:36") [4](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=1583s "jblow-stream-2021-12-10-documenting-continued, 0:26:23")</sup>

## Errors and constraints

Arguments given to `bake` have to be constants, an expression that evaluates to a constant qualifies, and a non-constant argument is rejected with an error. Applying a bake to something that is not a procedure produces a user-facing error. A baked procedure takes arguments whose types agree with those fixed at bake time, and an argument of a non-matching type is an error. <sup>[1](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=2866s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 0:47:46") [2](https://www.youtube.com/watch?v=9nx08aBjG5s&t=17917s "jblow-stream-2019-01-29-saturday-night-compiler-improvement-stream-party, 4:58:37") [3](https://www.youtube.com/watch?v=F98DvzBbZOo&t=5442s "jblow-stream-2020-12-03-compiler-bug-fixin-maybe-string-surgery, 1:30:42") [4](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=2209s "jblow-2015-04-01-polymorphic-procedures-part-1, 0:36:49")</sup>

The compiler checks named value-bake arguments during type checking, and a mismatch between an argument's type and its parameter's type is reported at that argument. The compiler also detects type mismatches that involve auto-bakes. The declaration below passes a string to the `b` parameter, which has type `float`. <sup>[1](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=5537s "jblow-stream-2019-01-29-compiler-debugging-simplification-programming, 1:32:17") [2](https://www.youtube.com/watch?v=-36xXarIGlg&t=3439s "jblow-stream-2021-12-19-delivering-value-people-short-stream, 0:57:19")</sup>

```jai
multiplier :: (a: float, b: float) -> float { return a * b; }
muller :: #bake_values multiplier(b = "hello")
```

---

Generated from [`docs/language/baking.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/baking.md). Fix the source, not this page.
