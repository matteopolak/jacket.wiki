Defining operators for your own types.

## Declaring an overload

An overload begins with `operator`, followed by the operator's name; the rest is written like a procedure. The header then gives its parameters and its result type. Each operator is represented by an identifier; `+` is represented by `plus`. Quoting a procedure's name lets the procedure act as a unary operator or a binary operator. <sup>[1](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=188s "jblow-2016-08-23-demo-operator-overloading, 0:03:08") [2](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=4527s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by, 1:15:27") [3](https://www.youtube.com/watch?v=MnctEW1oL-E&t=7323s "jblow-2020-03-30-discussion-making-programming-language-parsers, 2:02:03") [4](https://www.youtube.com/watch?v=FXqgRffwP_U&t=4050s "jblow-stream-2021-11-27-compiler-enhancement-short-morning-stream, 1:07:30") [5](https://www.youtube.com/watch?v=1b6dWlmc6pA&t=2452s "jblow-stream-2019-09-04-compiler-progress-report, 0:40:52")</sup>

## Overloadable operators

An overload is possible only for an operator the language already provides, and overloading does not alter parsing. Every such operator may be overloaded except a small set that is excluded. Some overloads are also restricted in the values they may return. <sup>[1](https://www.youtube.com/watch?v=ZNIF_QEgjaQ&t=4759s "jblow-stream-2019-09-04-working-that-compiler-stuff-3, 1:19:19") [2](https://www.youtube.com/watch?v=ZNIF_QEgjaQ&t=4741s "jblow-stream-2019-09-04-working-that-compiler-stuff-3, 1:19:01") [3](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=2182s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by-kuemxj1hb4, 0:36:22") [4](https://www.youtube.com/watch?v=oa5hJ4bTCoc&t=2204s "valentin-ignatev-2026-04-16-ai-jai-future-programming, 0:36:44")</sup>

The subscript operator can be overloaded. Its argument is limited to integers, and no other argument type is accepted. <sup>[1](https://www.youtube.com/watch?v=j5f58F5lmMo&t=947s "jblow-clips-2026-10-20-jonathan-blow-why-jai-avoids-fixed, 0:15:47")</sup>

## Operand types

User-defined struct types support operator overloading, and overload lookup happens only if one of the operands is a struct. A built-in type such as an integer or a string cannot have operators overloaded for it, and `+` cannot be overloaded for integers. A `+` whose operands have the types `Position3` and `Velocity3` resolves to the `+` of `Vector3`, because both types cast down to `Vector3`. <sup>[1](https://www.youtube.com/watch?v=PeF-9H6d7Lg&t=1412s "jblow-stream-2019-01-29-game-engine-programming-undo-system-rewrite, 0:23:32") [2](https://www.youtube.com/watch?v=_1t38MSu7i0&t=3240s "jblow-stream-2022-01-22-hoax-compiler-ez-sadge, 0:54:00") [3](https://www.youtube.com/watch?v=PeF-9H6d7Lg&t=1419s "jblow-stream-2019-01-29-game-engine-programming-undo-system-rewrite, 0:23:39") [4](https://www.youtube.com/watch?v=_1t38MSu7i0&t=3250s "jblow-stream-2022-01-22-hoax-compiler-ez-sadge, 0:54:10") [5](https://www.youtube.com/watch?v=ok-4_Ybu150&t=122s "jblow-stream-2021-11-27-blast-processing, 0:02:02")</sup>

```jai
p := pa + pb;
v := va + vb;
```

## Overload selection

When an operator is used, the compiler first checks for one of the two operators and, if no overload is found, checks the other. If `operator plus equals` and `operator plus` both exist, the more specific of the two is selected. Declaring `operator ==` at global scope does not make it visible to other code automatically. <sup>[1](https://www.youtube.com/watch?v=FjsLxRyfUsw&t=2854s "jblow-stream-2019-11-06-chillaxed-compiler-working-stream, 0:47:34") [2](https://www.youtube.com/watch?v=FXqgRffwP_U&t=4055s "jblow-stream-2021-11-27-compiler-enhancement-short-morning-stream, 1:07:35") [3](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=4414s "jblow-stream-2023-05-03-compiler-q-plus-chai-ice-cream, 1:13:34")</sup>

## Evaluation

Procedure-call rules govern an overloaded operator, because overloads are implemented as procedure calls. Polymorphic matching for overloaded operators is handled the same way as for ordinary procedure calls. Overloading `&&` does not, by default, give short-circuit evaluation. <sup>[1](https://www.youtube.com/watch?v=gTtykZ8IHXQ&t=1913s "jblow-2018-05-29-wrong-turn-part-1, 0:31:53") [2](https://www.youtube.com/watch?v=u5dhsdEU39k&t=2585s "jblow-stream-2019-01-29-compiler-profilin, 0:43:05") [3](https://www.youtube.com/watch?v=Q2O7UckAv0k&t=2887s "jblow-2016-08-23-q-operator-overloading, 0:48:07")</sup>

## Equality

Overloads of `==` do not call constructors or destructors. Overloading `==` on struct types is not currently supported. <sup>[1](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=5228s "jblow-stream-2019-01-29-demo-constructors-destructors, 1:27:08") [2](https://www.youtube.com/watch?v=8A5nqFCBiqQ&t=332s "jblow-stream-2023-07-13-treemap-viewer-part-5-short-stream, 0:05:32")</sup>

---

Generated from [`docs/language/operator-overloading.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/operator-overloading.md). Fix the source, not this page.
