Structs with `$` parameters and how they are instantiated.

## Declaration

A struct may declare parameters, and it is not usable as a concrete type until they are supplied, though it may still be specialized further. A struct declaration can have an argument list, as a procedure declaration can. A polymorphic argument is written with `$` in front of its type parameter, as it is for procedures. A struct parameter may use `$T` as its polymorphic type, as in the declaration below. <sup>[1](https://www.youtube.com/watch?v=8fl8Xo7AGG4&t=379s "jblow-2018-05-27-compiler-refactoring-removing-bad-thing-about, 0:06:19") [2](https://www.youtube.com/watch?v=7Qppd4sieP4&t=408s "jblow-2017-10-05-compiler-debugging-2, 0:06:48") [3](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=4322s "jblow-stream-2021-03-21-morning-compiler-programming, 1:12:02") [4](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=1297s "jblow-stream-2021-12-10-documenting-continued, 0:21:37") [5](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=6460s "jblow-stream-2021-12-10-documenting-continued, 1:47:40") [6](https://www.youtube.com/watch?v=73IWI0nSYUk&t=21585s "jblow-stream-2025-05-03-gaming-now-compiler-later, 5:59:45")</sup>

```jai
Tagged_Union :: struct (fields: .. Tag_To_Type($T))
```

## Meaning and constants block

At compile time, a polymorphic struct works like a function: it receives type arguments and yields a new type. A polymorphic struct has a constants block that holds its arguments. The body of the struct is in its own scope, which is nested inside the constants block. <sup>[1](https://www.youtube.com/watch?v=tA1RH4gq1zA&t=751s "jblow-stream-2019-01-29-compiler-programming-4, 0:12:31") [2](https://www.youtube.com/watch?v=eGAFLhOEH48&t=873s "jblow-stream-2021-06-07-editing-text-files-2, 0:14:33") [3](https://www.youtube.com/watch?v=tPUXbxH2AFA&t=3644s "tsoding-daily-2022-06-27-custom-hot-reloading-jai, 1:00:44")</sup>

## Parameters

Parameters of a polymorphic struct can be values, not only types. A pointer type can be passed as a type argument without the `type` keyword. Each parameter of a struct is a compile-time constant, fixed once its type is instantiated, and its arguments have to be known at compile time. A parameter's type may be a type parameter declared after it, as in `struct($T: Type, $N: I, $I: Type = u32)`. <sup>[1](https://www.youtube.com/watch?v=9nx08aBjG5s&t=15904s "jblow-stream-2019-01-29-saturday-night-compiler-improvement-stream-party, 4:25:04") [2](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=2913s "jblow-stream-2019-01-29-compiler-demo-small-features-improvements, 0:48:33") [3](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=6715s "jblow-stream-2021-12-10-documenting-continued, 1:51:55") [4](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=1343s "jblow-stream-2021-12-10-documenting-continued, 0:22:23") [5](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=6788s "jblow-stream-2021-12-10-documenting-continued, 1:53:08") [6](https://github.com/shadowcurse/tempest/blob/60bbbd539c8acfdea2f4b112800df76527e220c0/src/fixed_array.jai#L1 "shadowcurse/tempest, src/fixed_array.jai:1")</sup>

The body of a struct may refer to its arguments and use them to set the types and values of its members. Inside a polymorphic struct, `this` is a compile-time constant that stands for the enclosing struct type. Adding polymorphic arguments with default values to a struct that was not polymorphic can leave procedures that take that struct compiling unchanged. <sup>[1](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=1369s "jblow-stream-2021-12-10-documenting-continued, 0:22:49") [2](https://www.youtube.com/watch?v=l9qU4DPiazQ&t=2410s "jblow-stream-2021-11-28-delivering-bitter-herb-people, 0:40:10") [3](https://www.youtube.com/watch?v=Kyx21X6zWDQ&t=7310s "jblow-stream-2020-06-22-programming-compiler-stuff, 2:01:50")</sup>

## Instantiation

A polymorphic struct is instantiated with the same call syntax as a procedure call. Instantiating a polymorphic struct yields a copy of the struct, and its body is copied when it is specialized. Instantiation must supply every parameter, and leaving one out is an error. When the arguments match an earlier instantiation, the existing struct is returned. <sup>[1](https://www.youtube.com/watch?v=Kyx21X6zWDQ&t=7440s "jblow-stream-2020-06-22-programming-compiler-stuff, 2:04:00") [2](https://www.youtube.com/watch?v=4iTVHb-0ULQ&t=464s "jblow-stream-2019-01-29-compiler-debugging-time, 0:07:44") [3](https://www.youtube.com/watch?v=yA832ZjouoA&t=8483s "jblow-stream-2019-01-29-big-structural-change-again-compiler-uh, 2:21:23") [4](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=2793s "jblow-stream-2021-12-10-documenting-continued, 0:46:33") [5](https://www.youtube.com/watch?v=tA1RH4gq1zA&t=4613s "jblow-stream-2019-01-29-compiler-programming-4, 1:16:53")</sup>

## Incomplete structs

### Runtime use

A polymorphic struct cannot serve as a runtime value until every parameter is specified, and at runtime it cannot be made concrete unless the missing parameters are supplied. Executable code cannot dereference a polymorphic struct until every parameter is supplied and the struct is concrete. <sup>[1](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=2429s "jblow-stream-2021-12-10-documenting-continued, 0:40:29") [2](https://www.youtube.com/watch?v=7C2X9KH-alM&t=7776s "jblow-stream-2019-01-29-robustness-weird-polymorphism-cases, 2:09:36") [3](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=4378s "jblow-stream-2021-03-21-morning-compiler-programming, 1:12:58") [4](https://www.youtube.com/watch?v=enVTi7sWCmU&t=7589s "jblow-stream-2021-07-30-harvey-dent-can-we-trust-him-envti7swcmu, 2:06:29")</sup>

A void pointer does not supply the information needed to identify the parameters of a polymorphic struct. Code inside a struct body which relies on a polymorphic type parameter is not run until the type becomes known. The print facility cannot print polymorphic structs. <sup>[1](https://www.youtube.com/watch?v=ud6pEI8fkII&t=1988s "jblow-stream-2021-11-01-compilers-can-compile-programs, 0:33:08") [2](https://www.youtube.com/watch?v=ok99l_Qmve0&t=4236s "jblow-stream-2021-06-18-bugsnax-involving-polymorphic-structs, 1:10:36") [3](https://www.youtube.com/watch?v=zgoqZtu15kI&t=874s "jblow-2019-11-02-implementing-user-level-soa-functionality-part, 0:14:34")</sup>

### Size

While some of its parameters remain unfixed, a polymorphic struct has no known size in memory. A polymorphic struct cannot be sized before its arguments have known sizes. <sup>[1](https://www.youtube.com/watch?v=tA1RH4gq1zA&t=954s "jblow-stream-2019-01-29-compiler-programming-4, 0:15:54") [2](https://www.youtube.com/watch?v=Sbaml-WZhcg&t=1809s "jblow-2017-10-05-compiler-debugging-3, 0:30:09")</sup>

### Fields

The field types of a polymorphic struct are determined once its arguments are supplied. Each polymorphic member of such a struct has to be determined by the arguments or by some other source. <sup>[1](https://www.youtube.com/watch?v=Kyx21X6zWDQ&t=7241s "jblow-stream-2020-06-22-programming-compiler-stuff, 2:00:41") [2](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=8896s "jblow-stream-2021-03-21-morning-compiler-programming, 2:28:16")</sup>

## Procedure headers

In a procedure header, a polymorphic struct type that omits its parameters matches arguments carrying any values for them. A procedure may take any instantiation of a polymorphic struct and work on its values generically. In a header, the compiler implicitly converts a polymorphic struct type as shorthand for spelling out its type parameters. <sup>[1](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=5340s "jblow-stream-2021-12-10-documenting-continued, 1:29:00") [2](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=4933s "jblow-stream-2021-12-10-documenting-continued, 1:22:13") [3](https://www.youtube.com/watch?v=gTtykZ8IHXQ&t=969s "jblow-2018-05-29-wrong-turn-part-1, 0:16:09")</sup>

Struct polymorphs accept varargs, whereas procedure polymorphs do not. Matching a polymorphic struct does not cover a polymorphic procedure passed into another polymorphic procedure, whereas function matching does. <sup>[1](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12103s "jblow-stream-2019-01-29-compiler-programming-tired-stream-just-looking, 3:21:43") [2](https://www.youtube.com/watch?v=eGAFLhOEH48&t=3343s "jblow-stream-2021-06-07-editing-text-files-2, 0:55:43")</sup>

## Non-polymorphic structs

A struct with no parameters may still contain a constant procedure member that is polymorphic. A struct with no parameters is rejected by the compiler when it has a polymorphic data member. A struct with no parameters cannot hold a lambda whose type depends on the size of its captures. <sup>[1](https://www.youtube.com/watch?v=LiraiTbXTPE&t=6345s "jblow-stream-2019-09-04-learning-adts-clojure-transpiled-wasm-aws, 1:45:45") [2](https://www.youtube.com/watch?v=ud6pEI8fkII&t=3040s "jblow-stream-2021-11-01-compilers-can-compile-programs, 0:50:40") [3](https://x.com/Jonathan_Blow/status/1235291894130905088 "x-2020-03-04-1235291894130905088")</sup>

## Errors

When a struct parameter expects a constant type and receives something else, the compiler reports an error. The compiler detects infinite recursion among struct polymorphs. <sup>[1](https://www.youtube.com/watch?v=9nx08aBjG5s&t=15922s "jblow-stream-2019-01-29-saturday-night-compiler-improvement-stream-party, 4:25:22") [2](https://www.youtube.com/watch?v=T-zZoQMHNQc&t=16586s "jblow-stream-2021-06-24-bugsnax-little-old-place-where, 4:36:26")</sup>

---

Generated from [`docs/language/polymorphic-structs.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/polymorphic-structs.md).
