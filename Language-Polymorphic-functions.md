Declaring and calling polymorphic functions and routines.

## Compile-time polymorphism

Jai supports compile-time polymorphism. A polymorphic procedure extends an ordinary procedure without being restricted to particular situations. Polymorphism and generics in Jai rest on overload resolution and are tightly bound up with it. <sup>[1](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=1150s "writing-my-first-2026-11-18-learning-jai-programming-episode-1, 0:19:10") [2](https://www.youtube.com/watch?v=COQKyOCAxOQ&t=3370s "jblow-2016-05-21-demo-iterators-overloading-x-polymorphism, 0:56:10") [3](https://www.youtube.com/watch?v=7BaWley751Y&t=762s "lambdaconf-2024-06-13-interview-jonathan-blow-lambdaconf-2024, 0:12:42")</sup>

## Determining polymorphism

The syntax of a procedure does not reveal whether it counts as polymorphic. A function counts as polymorphic when one of its arguments is polymorphic. <sup>[1](https://www.youtube.com/watch?v=g1vCmFx6Rpg&t=4510s "jblow-2018-05-29-robustness-advanced-polymorphism-cases, 1:15:10") [2](https://www.youtube.com/watch?v=yA832ZjouoA&t=1868s "jblow-stream-2019-01-29-big-structural-change-again-compiler-uh, 0:31:08")</sup>

## Generic parameters

Generics in Jai are not macros. Within a polymorphic procedure, `$T` may stand for the type of parameters and of the result. A procedure parameter may be declared as `$T`, and an `#assert` can narrow T to a chosen set of types. <sup>[1](https://www.youtube.com/watch?v=GJhvmNgJFdQ&t=4370s "jblow-2014-11-12-namespaces-using-part-1, 1:12:50") [2](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=1656s "nwcpp-northwest-c-2024-10-22-productive-programming-jai-programming-language, 0:27:36") [3](https://www.youtube.com/watch?v=EmulLcXt9hE&t=10506s "jblow-stream-2021-07-31-harvey-dent-can-we-trust-him, 2:55:06")</sup>

```jai
slider :: (_r: Rect, value: *$T, min: T, max: T, theme: *Slider_Theme, prefix := "", suffix := "", identifier: s64 = 0, loc := #caller_location) -> bool {
    #assert (T == float) || (T == float64) || (T == int);
```

## Argument types

A single polymorphic procedure may take `U64` or `S64` arguments. A recursive polymorphic procedure can operate on integer or floating-point types. <sup>[1](https://www.youtube.com/watch?v=TwqXTf7VfZk&t=8091s "jblow-2019-10-31-livestream-metaprogramming-use-case-command-line-twqxtf7vfzk, 2:14:51") [2](https://www.youtube.com/watch?v=7Fsy2WaxLOY&t=1727s "jblow-2015-04-02-polymorphic-procedures-part-2, 0:28:47")</sup>

## Instantiation

Each polymorphic call yields a procedure that is fully specialized, with its type parameters already settled. The instance does not need the optimizer to match a non-polymorphic version. Instances are generated from type-checking requirements, so an argument can force a polymorphic instance for a particular type. A polymorphic procedure may be instantiated for integer, string, struct, and pointer argument types. <sup>[1](https://www.youtube.com/watch?v=yke7obG0lQU&t=6402s "jblow-stream-2021-11-30-documentapalooza-day-2, 1:46:42") [2](https://www.youtube.com/watch?v=eiS_I_uVxm8&t=2082s "jblow-stream-2021-03-24-how-score, 0:34:42") [3](https://www.youtube.com/watch?v=COQKyOCAxOQ&t=3217s "jblow-2016-05-21-demo-iterators-overloading-x-polymorphism, 0:53:37")</sup>

Instantiating a polymorphic function for a type causes its syntax tree to be built again and passed through the pipeline. Each instance is a separate copy, which lets the types inside it be set differently per instantiation. A polymorphic function is handled once per set of arguments, and the result is kept. Calls supplying identical type arguments share one instance, because the compiler removes duplicate instances of polymorphic functions of the normal kind. <sup>[1](https://www.youtube.com/watch?v=MnctEW1oL-E&t=7343s "jblow-2020-03-30-discussion-making-programming-language-parsers, 2:02:23") [2](https://www.youtube.com/watch?v=NbEYVULmHnk&t=4211s "jblow-stream-2019-01-29-game-engine-programming-animation-control, 1:10:11") [3](https://www.youtube.com/watch?v=a2f-TRdlWHY&t=965s "jblow-2016-05-21-q-iterators-overloading-x-polymorphism, 0:16:05") [4](https://www.youtube.com/watch?v=6qkL_DmHOuo&t=1704s "jblow-2019-08-18-compiler-q-macros-iteration, 0:28:24") [5](https://www.youtube.com/watch?v=VnsVsbRxcYo&t=6360s "jblow-stream-2020-06-22-morning-compiler-improvement, 1:46:00")</sup>

## Passing polymorphic procedures

A polymorphic procedure can be supplied as an argument to another procedure when the call makes every type determinable. A polymorphic procedure passed to a non-polymorphic procedure is specialized at that point, and its type parameter is settled then. <sup>[1](https://www.youtube.com/watch?v=u7twMK0W9Bg&t=9985s "jblow-stream-2019-01-29-compiler-bug-fixin, 2:46:25") [2](https://www.youtube.com/watch?v=yA832ZjouoA&t=1980s "jblow-stream-2019-01-29-big-structural-change-again-compiler-uh, 0:33:00") [3](https://www.youtube.com/watch?v=Mo6_tJFeNMM&t=677s "jblow-2016-09-01-demo-quick-lambdas-looping-polymorph-solver, 0:11:17")</sup>

## Interchange with non-polymorphic procedures

In Jai, a polymorphic procedure and a non-polymorphic one can stand in for each other. Constants can be folded into a more general signature at compile time, which gives a fully compile-time form of currying. <sup>[1](https://www.youtube.com/watch?v=7BaWley751Y&t=805s "lambdaconf-2024-06-13-interview-jonathan-blow-lambdaconf-2024, 0:13:25") [2](https://www.youtube.com/watch?v=7BaWley751Y&t=796s "lambdaconf-2024-06-13-interview-jonathan-blow-lambdaconf-2024, 0:13:16")</sup>

## Restrictions

A type cannot be decided at compile time from a value that is only available at runtime. Resolving a polymorphic procedure may never finish. Code inside a polymorphic procedure gets no bytecode. A non-polymorphic procedure cannot operate on a lambda whose type changes with the size of its captures. <sup>[1](https://www.youtube.com/watch?v=TwqXTf7VfZk&t=5395s "jblow-2019-10-31-livestream-metaprogramming-use-case-command-line-twqxtf7vfzk, 1:29:55") [2](https://www.youtube.com/watch?v=MnctEW1oL-E&t=7362s "jblow-2020-03-30-discussion-making-programming-language-parsers, 2:02:42") [3](https://www.youtube.com/watch?v=6mK6vXDWai4&t=7390s "jblow-stream-2019-09-04-compiler-cleanup-patrol, 2:03:10") [4](https://x.com/Jonathan_Blow/status/1235291894130905088 "x-2020-03-04-1235291894130905088")</sup>

---

Generated from [`docs/language/polymorphic-functions.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/polymorphic-functions.md). Fix the source, not this page.
