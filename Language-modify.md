The `#modify` directive on procedures and structs.

## Placement and evaluation

A `#modify` block sits between the header of a procedure or struct and its body. Whenever the compiler type checks a call to the function, the block runs at compile time as bytecode, with the type of the value under inspection passed in. The block is shared by all polymorphs of a function and is not re-polymorphed on each polymorph. The directive also takes effect when a type block expression is evaluated. Modify directives do not accept usings. <sup>[1](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=6003s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 1:40:03") [2](https://www.youtube.com/watch?v=DMuahT5Ae08&t=3963s "tsoding-daily-2026-06-30-my-approach-parsing-command-line-arguments, 1:06:03") [3](https://www.youtube.com/watch?v=vMVGH2c_AVs&t=10433s "jblow-2017-06-27-compiler-programming-polymorphism-cleanup-3, 2:53:53") [4](https://www.youtube.com/watch?v=0CU_f43ETD8&t=7646s "jblow-stream-2025-03-19-macrodata-refinement, 2:07:26") [5](https://www.youtube.com/watch?v=FtlRerAJkrA&t=10079s "jblow-stream-2019-01-29-compiler-programming-tired-stream-just-looking, 2:47:59") [6](https://www.youtube.com/watch?v=wMj36Y8yu_k&t=10836s "jblow-stream-2019-09-04-compiler-cleanups-restructurings-wmj36y8yuk, 3:00:36")</sup>

## Return values

A modify block must return `true` or `false`. Returning `true` accepts the polymorph, and returning `false` rejects it. The block can also return an error message, which is reported when compilation of the function fails. The example below shows a procedure whose modify block returns `true` unconditionally. <sup>[1](https://www.youtube.com/watch?v=DMuahT5Ae08&t=3958s "tsoding-daily-2026-06-30-my-approach-parsing-command-line-arguments, 1:05:58") [2](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=12437s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 3:27:17") [3](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=1726s "nwcpp-northwest-c-2024-10-22-productive-programming-jai-programming-language, 0:28:46") [4](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=6003s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 1:40:03")</sup>

```jai
proc :: (a : $T)
#modify
return true;
```

## Modify procedures

Whatever a modify directive names must be a procedure. For a modify procedure, the compiler determines each parameter's meaning from its name. The directive maps the types the caller supplies onto the types of the procedure it generates. When the caller leaves a polymorphic variable unspecified, a modify procedure can supply a default type for it. The compiler holds off on reporting a missing type declaration until it has checked whether a modify procedure supplies one. <sup>[1](https://www.youtube.com/watch?v=7Fsy2WaxLOY&t=1853s "jblow-2015-04-02-polymorphic-procedures-part-2, 0:30:53") [2](https://www.youtube.com/watch?v=7Fsy2WaxLOY&t=2336s "jblow-2015-04-02-polymorphic-procedures-part-2, 0:38:56") [3](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=2808s "jblow-2015-04-01-polymorphic-procedures-part-1, 0:46:48") [4](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=2601s "jblow-2015-04-01-polymorphic-procedures-part-1, 0:43:21") [5](https://www.youtube.com/watch?v=SBlnVlTCsB4&t=2618s "jblow-2018-02-09-better-procedure-calls-1, 0:43:38")</sup>

## Polymorph variables

A modify block can change the value of a polymorph variable by re-declaring it in a constants block. Once it has changed such a variable, the rest of the call uses the changed value. It can also change the types of a polymorphic procedure's input variables, and it can inject a polymorph tied to several variables considered together. Changes can target a constant but not a value that is not polymorphic. Each modify procedure receives the prior expressions as values and may alter them. <sup>[1](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=5400s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by-kuemxj1hb4, 1:30:00") [2](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=6003s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 1:40:03") [3](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=4074s "jblow-2019-10-31-livestream-metaprogramming-use-case-command-line, 1:07:54") [4](https://www.youtube.com/watch?v=CDCU6b-WzAw&t=2953s "tsoding-daily-2022-06-22-migrating-from-zig-jai, 0:49:13") [5](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=1692s "valigo-2024-12-28-metaprogramming-jai-implementing-odins-return-as, 0:28:12") [6](https://www.youtube.com/watch?v=vMVGH2c_AVs&t=10214s "jblow-2017-06-27-compiler-programming-polymorphism-cleanup-3, 2:50:14")</sup>

## Structs

The directive can also be applied to structs. In a polymorphic struct, the modify block is plain code whose `true` or `false` result admits or refuses the polymorph. A struct's modify block receives types as its parameters, while a lambda's receives type infos. The block runs before the struct exists, so it cannot inspect the struct as its constructor. <sup>[1](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=1768s "nwcpp-northwest-c-2024-10-22-productive-programming-jai-programming-language, 0:29:28") [2](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=8588s "valigo-2025-11-05-systems-programming-linux-jai-test-runner, 2:23:08") [3](https://www.youtube.com/watch?v=b5ATngfKQP4&t=5466s "jblow-2018-01-11-constant-modify-structs, 1:31:06") [4](https://www.youtube.com/watch?v=RkbarAgH0Ek&t=7759s "jblow-stream-2019-01-29-compiler-debugging-maybe-optimization-1, 2:09:19")</sup>

A struct that `#add_context` names through a pointer, as in `#add_context buffer: *Buffer(Action);`, needs only the instance to exist during the layout of `Context`, so its `#modify` block runs once `Context` is complete. The block can reject the arguments or accept them as written; a block that changes them is an error there.

## Constraints

A modify block constrains a polymorphic procedure or struct by inspecting its type parameters and deciding whether the constraints hold. Several modify checks may be chained, and they run in sequence. <sup>[1](https://www.youtube.com/watch?v=jjtR4CAsz84&t=597s "judah-2024-04-22-jai-w-judah-003-modify, 0:09:57") [2](https://www.youtube.com/watch?v=8zkJpwBhj8g&t=3766s "jblow-stream-2023-03-29-programming-language-q, 1:02:46") [3](https://www.youtube.com/watch?v=jjtR4CAsz84&t=398s "judah-2024-04-22-jai-w-judah-003-modify, 0:06:38")</sup>

---

Generated from [`docs/language/modify.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/modify.md).
