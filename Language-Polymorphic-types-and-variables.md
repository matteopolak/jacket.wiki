Polymorphic type parameters, `$` variables, autopoly and size polymorphism.

## Polymorph variables

A name prefixed by `$` introduces a polymorph variable, and the `$` marker is accepted only inside a procedure's argument list. A polymorph variable is stored in a types scope that sits one scope above the procedure's arguments and before the procedure's parent scope. An inner procedure may return a polymorph variable that belongs to an outer procedure. <sup>[1](https://www.youtube.com/watch?v=VnsVsbRxcYo&t=4147s "jblow-stream-2020-06-22-morning-compiler-improvement, 1:09:07") [2](https://www.youtube.com/watch?v=O62-wj9gDkI&t=6984s "jblow-stream-2020-06-22-game-programming-animation-related-stuff-7, 1:56:24") [3](https://www.youtube.com/watch?v=rvgiKDB3eUw&t=3440s "jblow-2017-06-26-compiler-programming-prep-polymorphism-cleanup, 0:57:20") [4](https://www.youtube.com/watch?v=6mK6vXDWai4&t=4368s "jblow-stream-2019-09-04-compiler-cleanup-patrol, 1:12:48")</sup>

## Type variables

`$T` both introduces and refers to a polymorphic parameter. A parameter whose type is written with `$` is a type variable, and the type it takes is fixed when the procedure is called. A `$t` type parameter takes its type from the argument where `$t` first appears in the parameter list, and that type is used to check the other parameters and the return type. The declaration below places `$T` on `p`, which determines the type checked for `q` and the return type. <sup>[1](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38mp3/ "reddit-2025-05-19-why-dont-jai-users-share-their-mt38mp3") [2](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=228s "jblow-2015-04-01-polymorphic-procedures-part-1, 0:03:48") [3](https://www.youtube.com/watch?v=jjtR4CAsz84&t=667s "judah-2024-04-22-jai-w-judah-003-modify, 0:11:07") [4](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=363s "jblow-2015-04-01-polymorphic-procedures-part-1, 0:06:03")</sup>

```jai
add :: (p: $T, q: T) -> T
```

## Type restrictions

A `$T/substruct` constraint requires the matched struct to relate to the struct that `T` represents. Type restrictions are checked while a polymorphic procedure is processed. <sup>[1](https://www.youtube.com/watch?v=un9RUfItj9M&t=10444s "jblow-stream-2020-12-03-programming-3, 2:54:04") [2](https://www.youtube.com/watch?v=wHHgWk3pZoE&t=701s "jblow-stream-2026-02-07-slow-day-lets-get-it-done, 0:11:41")</sup>

## Polymorphic types

A type definition that carries the polymorphic flag counts as polymorphic. Polymorphism applies only to structs and procedures. A procedure call can instantiate a polymorphic type, and its polymorphic variables may be supplied in varying orders. Calling a procedure with concrete type arguments makes the polymorphic type it uses more specific. A pointer cannot refer to polymorphic data. <sup>[1](https://www.youtube.com/watch?v=f-EYCk689Ds&t=9054s "jblow-stream-2020-07-23-compiler-pro-gramming-code-deletion-party, 2:30:54") [2](https://www.youtube.com/watch?v=JizdzTOkgjM&t=874s "jblow-2018-05-29-wrong-turn-part-2, 0:14:34") [3](https://www.youtube.com/watch?v=u5dhsdEU39k&t=2280s "jblow-stream-2019-01-29-compiler-profilin, 0:38:00") [4](https://www.youtube.com/watch?v=8fl8Xo7AGG4&t=371s "jblow-2018-05-27-compiler-refactoring-removing-bad-thing-about, 0:06:11") [5](https://www.youtube.com/watch?v=yA832ZjouoA&t=7796s "jblow-stream-2019-01-29-big-structural-change-again-compiler-uh, 2:09:56")</sup>

### Matching and type checking

Matching a procedure that has polymorphic variables follows the regular type-matching rules. Array dimensions take part in the matching of polymorph variables. During type checking, a polymorphic value receives a special type that marks its type as unknown. When polymorphic variables in a signature are solved, constants may be baked into the resulting procedure. <sup>[1](https://www.youtube.com/watch?v=FtlRerAJkrA&t=2580s "jblow-stream-2019-01-29-compiler-programming-tired-stream-just-looking, 0:43:00") [2](https://www.youtube.com/watch?v=uQOLoEoOaic&t=4965s "jblow-stream-2021-06-06-editing-text-files, 1:22:45") [3](https://www.youtube.com/watch?v=rvgiKDB3eUw&t=1044s "jblow-2017-06-26-compiler-programming-prep-polymorphism-cleanup, 0:17:24") [4](https://www.youtube.com/watch?v=i6KVMGT5kRE&t=772s "jblow-clips-2024-07-25-jonathan-blow-design-jai, 0:12:52")</sup>

## Autopoly

With autopoly, a polymorphic struct is passed as if it were an ordinary struct, and the compiler supplies its polymorphic arguments. Autopoly structs are instantiated without a declaration written by the programmer. A polymorphic procedure that takes an auto-poly declaration is called in the same way as a procedure whose struct takes polymorphic parameters. A parameter whose struct has default arguments is not auto-polymorphized. A struct being polymorphed has its member types treated as available, provided its parameters and its polymorphic definition are both known. <sup>[1](https://www.youtube.com/watch?v=gTtykZ8IHXQ&t=7025s "jblow-2018-05-29-wrong-turn-part-1, 1:57:05") [2](https://www.youtube.com/watch?v=yA832ZjouoA&t=7928s "jblow-stream-2019-01-29-big-structural-change-again-compiler-uh, 2:12:08") [3](https://www.youtube.com/watch?v=-fqhg2wb8QE&t=11746s "jblow-stream-2020-01-08-programming-compiler-stuff, 3:15:46") [4](https://www.youtube.com/watch?v=7C2X9KH-alM&t=2983s "jblow-stream-2019-01-29-robustness-weird-polymorphism-cases, 0:49:43") [5](https://www.youtube.com/watch?v=d0spnJhes2E&t=857s "jblow-2018-05-27-compiler-debugging-experimenting-eye-tracker, 0:14:17")</sup>

## Inline assembly

In inline assembly, a `?bits` suffix on a mnemonic makes its operand size count in bits. <sup>[1](https://www.youtube.com/watch?v=kv3vV9Fc1bU&t=6399s "valigo-2025-02-12-jai-enterprizzze-xml-opengl-edition-part, 1:46:39")</sup>

## Errors

Referring to a polymorph variable outside a procedure is an error. Illegal polymorph variable declarations are errors, whether they come from parsing or are added to a syntax tree directly. Storing polymorphic values in global data is an error. Matching against `$T/interface Poly` is an error when `Poly` is a polymorphic type. <sup>[1](https://www.youtube.com/watch?v=eGAFLhOEH48&t=672s "jblow-stream-2021-06-07-editing-text-files-2, 0:11:12") [2](https://www.youtube.com/watch?v=29GUoTkn_kw&t=2855s "jblow-stream-2019-01-29-compiler-programming-polymorphism-cleanup, 0:47:35") [3](https://www.youtube.com/watch?v=HiXWDFa8oM8&t=18089s "jblow-stream-2021-03-22-compiler-fixins, 5:01:29") [4](https://www.youtube.com/watch?v=-36xXarIGlg&t=3439s "jblow-stream-2021-12-19-delivering-value-people-short-stream, 0:57:19")</sup>

---

Generated from [`docs/language/polymorphic-types.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/polymorphic-types.md). Fix the source, not this page.
