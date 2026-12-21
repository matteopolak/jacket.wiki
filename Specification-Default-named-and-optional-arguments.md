[Specification](Specification) › [Procedures](Specification#procedures) › Default, named and optional arguments

Default values, named arguments and optional arguments.

## Default parameter values

A procedure parameter may carry a default, written in its declaration. The default follows `=` after the parameter's type. A pointer parameter may default to [`null`](Specification-Pointers#null). A default is an ordinary expression that is evaluated at each call that omits the argument, so it may read a variable or [`context`](Specification-The-context#the-context-keyword) (for example `allocator := context.allocator`). The declaration below gives a parameter of type `*[..]string` a default of `null` after a `bool` parameter.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

```jai
start_dumping_level_previews :: (only_newer: bool, level_names: *[..]string = null) {
```

A default may also be written with `:=` in a parameter list. The declaration below places a `:=` default after parameters that have types.<sup>[\[6\]](#ref-6)</sup>

```jai
divert_incoming_flows :: (manager: *Entity_Manager, pos: Vector3, diverter: *Entity, restart := false)
```

The defaults of a procedure are attached to that procedure, and a procedure type does not hold them. The language has no syntax for an optional argument that falls back to its type's default.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

## Optional arguments

An argument counts as optional if its declaration includes a default expression. When a call gives a value for an optional argument, that value is the one used. When a call omits it, an entry for it is added to the arguments passed to the procedure. Omitted optional arguments are supplied by the compiler, and the caller supplies every other argument. If the trailing arguments of a call are left out and their parameters declare defaults, each omitted parameter receives its own declared value.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

## Named arguments

A call can pass a named argument, written with `=`. The arguments of one call may be given in an order that differs from the order in which the parameters are declared. Named arguments may appear after varargs arguments. A positional argument after a named one fills the parameter that follows the named one. Argument mapping is determined per overload of the called procedure.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

Supplying one parameter both by position and by name is an error. A named argument whose name matches no parameter of the called procedure is rejected.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

## Struct parameter defaults

Structures can have default parameters. When an instantiation supplies an argument for a struct parameter that has a default, that argument replaces the default. Struct literals cannot be used as default arguments. When an instantiation leaves out a struct parameter that has a default, the parameter takes that value. The example below creates one value with an explicit argument and one with none.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup>

```jai
p1: Has_One_Default_One_Param(5)
p2: Has_One_Default_One_Param;
```

## See also

- [Procedures](Specification-Procedures)
- [Procedure declarations and bodies](Specification-Procedure-declarations-and-bodies)
- [Procedure calls](Specification-Procedure-calls)
- [Procedure types and values](Specification-Procedure-types-and-values)
- [Parameters and arguments](Specification-Parameters-and-arguments)
- [Variadic arguments](Specification-Variadic-arguments)
- [Return values](Specification-Return-values)
- [Lambdas and nested procedures](Specification-Lambdas-and-nested-procedures)
- [Inlining](Specification-Inlining)
- [Procedure overloading](Specification-Procedure-overloading)
- [The program entry point](Specification-The-program-entry-point)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:02:39](https://www.youtube.com/watch?v=CttIYXCUeVY&t=159s)
2. <a id="ref-2"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:16:20](https://www.youtube.com/watch?v=US8eya3XYiQ&t=4580s)
3. <a id="ref-3"></a>[Finishing reading this long article ... then working on water stuff a bit. (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:50:14](https://www.youtube.com/watch?v=kh6_9Dp6UMw&t=3014s)
4. <a id="ref-4"></a>[Replacing printf, part 2 (Jonathan Blow, 2015), at 1:57:19](https://www.youtube.com/watch?v=1iuy05XQ4IA&t=7039s)
5. <a id="ref-5"></a>[Delivering Value To the Playtesters (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:12:34](https://www.youtube.com/watch?v=CfjvpKKMarI&t=754s)
6. <a id="ref-6"></a>[Kick out the JAMs (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:15:32](https://www.youtube.com/watch?v=jatkiFy_HMQ&t=932s)
7. <a id="ref-7"></a>[Game Engine Programming: Console commands, Cool metaprogramming (Jonathan Blow, 2017), at 1:47:55](https://www.youtube.com/watch?v=N2UdveBwWY4&t=6475s)
8. <a id="ref-8"></a>[Livestream: Asynchronous ogg decompression, ADPCM handling (Jonathan Blow, 2015), at 2:38:24](https://www.youtube.com/watch?v=ZhQF7QqeKN4&t=9504s)
9. <a id="ref-9"></a>[Morning Bugsnax (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:30:21](https://www.youtube.com/watch?v=mVhv0M9WRqs&t=1821s)
10. <a id="ref-10"></a>[Compiler Bug Divestment Program (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:05:56](https://www.youtube.com/watch?v=xsnw-cFcbRE&t=3956s)
11. <a id="ref-11"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:07:03](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=4023s)
12. <a id="ref-12"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:02:50](https://www.youtube.com/watch?v=CttIYXCUeVY&t=170s)
13. <a id="ref-13"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:03:08](https://www.youtube.com/watch?v=CttIYXCUeVY&t=188s)
14. <a id="ref-14"></a>[Harvey Dent, can we trust him? (9) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:06:13](https://www.youtube.com/watch?v=EmulLcXt9hE&t=7573s)
15. <a id="ref-15"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:10:02](https://www.youtube.com/watch?v=CttIYXCUeVY&t=602s)
16. <a id="ref-16"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:20:37](https://www.youtube.com/watch?v=CttIYXCUeVY&t=1237s)
17. <a id="ref-17"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:20:48](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=4848s)
18. <a id="ref-18"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:20:51](https://www.youtube.com/watch?v=CttIYXCUeVY&t=1251s)
19. <a id="ref-19"></a>[rluba/jaison](https://github.com/rluba/jaison)
20. <a id="ref-20"></a>[Programming Discussion: Speed, w/ special guest Sean Barrett (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:05:38](https://www.youtube.com/watch?v=0h05VxdHGpQ&t=3938s)
21. <a id="ref-21"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:08:36](https://www.youtube.com/watch?v=CttIYXCUeVY&t=516s)
22. <a id="ref-22"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:08:54](https://www.youtube.com/watch?v=CttIYXCUeVY&t=534s)
23. <a id="ref-23"></a>[I rewrote my entire project in Jai (Tsoding Daily, 2026), at 1:30:52](https://www.youtube.com/watch?v=sFW7OSHOwiA&t=5452s)
24. <a id="ref-24"></a>[Robustness of weird polymorphism cases (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:58:59](https://www.youtube.com/watch?v=7C2X9KH-alM&t=10739s)
25. <a id="ref-25"></a>[Game Engine Programming Particles (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:34:16](https://www.youtube.com/watch?v=Oy_xs3PJdvM&t=2056s)
26. <a id="ref-26"></a>[Game Engine Programming: Particle System Features (Jonathan Blow, 2018), at 0:29:41](https://www.youtube.com/watch?v=bFY-aOPnqEI&t=1781s)
27. <a id="ref-27"></a>[Robustness of weird polymorphism cases (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:58:31](https://www.youtube.com/watch?v=7C2X9KH-alM&t=10711s)

---

Source: [`docs/spec/procedures/default-arguments.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/procedures/default-arguments.md), published with its references linked.
