Default values, named arguments and optional arguments.

## Default parameter values

A procedure parameter may carry a default, written in its declaration. The default follows `=` after the parameter's type. A pointer parameter may default to `null`. A default is an ordinary expression that is evaluated at each call that omits the argument, so it may read a variable or `context` (for example `allocator := context.allocator`). The declaration below gives a parameter of type `*[..]string` a default of `null` after a `bool` parameter. <sup>[1](https://www.youtube.com/watch?v=CttIYXCUeVY&t=159s "jblow-2015-03-10-arguments-return-values, 0:02:39") [2](https://www.youtube.com/watch?v=US8eya3XYiQ&t=4580s "jblow-stream-2026-06-25-delivering-value-people, 1:16:20") [3](https://www.youtube.com/watch?v=kh6_9Dp6UMw&t=3014s "jblow-stream-2025-03-05-finishing-reading-this-long-article-then, 0:50:14") [4](https://www.youtube.com/watch?v=1iuy05XQ4IA&t=7039s "jblow-2015-05-08-replacing-printf-part-2, 1:57:19") [5](https://www.youtube.com/watch?v=CfjvpKKMarI&t=754s "jblow-stream-2025-04-06-delivering-value-playtesters, 0:12:34")</sup>

```jai
start_dumping_level_previews :: (only_newer: bool, level_names: *[..]string = null) {
```

A default may also be written with `:=` in a parameter list. The declaration below places a `:=` default after parameters that have types. <sup>[1](https://www.youtube.com/watch?v=jatkiFy_HMQ&t=932s "jblow-stream-2025-09-29-kick-out-jams, 0:15:32")</sup>

```jai
divert_incoming_flows :: (manager: *Entity_Manager, pos: Vector3, diverter: *Entity, restart := false)
```

The defaults of a procedure are attached to that procedure, and a procedure type does not hold them. The language has no syntax for an optional argument that falls back to its type's default. <sup>[1](https://www.youtube.com/watch?v=N2UdveBwWY4&t=6475s "jblow-2017-01-31-game-engine-programming-console-commands-cool, 1:47:55") [2](https://www.youtube.com/watch?v=ZhQF7QqeKN4&t=9504s "jblow-2015-09-28-livestream-asynchronous-ogg-decompression-adpcm, 2:38:24")</sup>

## Optional arguments

An argument counts as optional if its declaration includes a default expression. When a call gives a value for an optional argument, that value is the one used. When a call omits it, an entry for it is added to the arguments passed to the procedure. Omitted optional arguments are supplied by the compiler, and the caller supplies every other argument. If the trailing arguments of a call are left out and their parameters declare defaults, each omitted parameter receives its own declared value. <sup>[1](https://www.youtube.com/watch?v=mVhv0M9WRqs&t=1821s "jblow-stream-2021-06-21-morning-bugsnax, 0:30:21") [2](https://www.youtube.com/watch?v=xsnw-cFcbRE&t=3956s "jblow-stream-2019-09-04-compiler-bug-divestment-program, 1:05:56") [3](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=4023s "jblow-stream-2019-01-29-demo-constructors-destructors, 1:07:03") [4](https://www.youtube.com/watch?v=CttIYXCUeVY&t=170s "jblow-2015-03-10-arguments-return-values, 0:02:50") [5](https://www.youtube.com/watch?v=CttIYXCUeVY&t=188s "jblow-2015-03-10-arguments-return-values, 0:03:08") [6](https://www.youtube.com/watch?v=EmulLcXt9hE&t=7573s "jblow-stream-2021-07-31-harvey-dent-can-we-trust-him, 2:06:13")</sup>

## Named arguments

A call can pass a named argument, written with `=`. The arguments of one call may be given in an order that differs from the order in which the parameters are declared. Named arguments may appear after varargs arguments. A positional argument after a named one fills the parameter that follows the named one. Argument mapping is determined per overload of the called procedure. <sup>[1](https://www.youtube.com/watch?v=CttIYXCUeVY&t=602s "jblow-2015-03-10-arguments-return-values, 0:10:02") [2](https://www.youtube.com/watch?v=CttIYXCUeVY&t=1237s "jblow-2015-03-10-arguments-return-values, 0:20:37") [3](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=4848s "jblow-stream-2019-09-04-compiler-pro-gramming-bwmv4sox3re, 1:20:48") [4](https://www.youtube.com/watch?v=CttIYXCUeVY&t=1251s "jblow-2015-03-10-arguments-return-values, 0:20:51") [5](https://github.com/rluba/jaison "rluba/jaison") [6](https://www.youtube.com/watch?v=0h05VxdHGpQ&t=3938s "jblow-stream-2020-06-22-programming-discussion-speed-w-special-guest, 1:05:38")</sup>

Supplying one parameter both by position and by name is an error. A named argument whose name matches no parameter of the called procedure is rejected. <sup>[1](https://www.youtube.com/watch?v=CttIYXCUeVY&t=516s "jblow-2015-03-10-arguments-return-values, 0:08:36") [2](https://www.youtube.com/watch?v=CttIYXCUeVY&t=534s "jblow-2015-03-10-arguments-return-values, 0:08:54")</sup>

## Struct parameter defaults

Structures can have default parameters. When an instantiation supplies an argument for a struct parameter that has a default, that argument replaces the default. Struct literals cannot be used as default arguments. When an instantiation leaves out a struct parameter that has a default, the parameter takes that value. The example below creates one value with an explicit argument and one with none. <sup>[1](https://www.youtube.com/watch?v=sFW7OSHOwiA&t=5452s "tsoding-daily-2026-05-27-i-rewrote-my-entire-project-jai, 1:30:52") [2](https://www.youtube.com/watch?v=7C2X9KH-alM&t=10739s "jblow-stream-2019-01-29-robustness-weird-polymorphism-cases, 2:58:59") [3](https://www.youtube.com/watch?v=Oy_xs3PJdvM&t=2056s "jblow-stream-2019-01-29-game-engine-programming-particles, 0:34:16") [4](https://www.youtube.com/watch?v=bFY-aOPnqEI&t=1781s "jblow-2018-09-23-game-engine-programming-particle-system-features, 0:29:41") [5](https://www.youtube.com/watch?v=7C2X9KH-alM&t=10711s "jblow-stream-2019-01-29-robustness-weird-polymorphism-cases, 2:58:31")</sup>

```jai
p1: Has_One_Default_One_Param(5)
p2: Has_One_Default_One_Param;
```

---

Generated from [`docs/language/default-arguments.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/default-arguments.md).
