[Specification](Specification) › [Polymorphism](Specification#polymorphism) › Polymorphic structs

Structs with `$` parameters and how they are instantiated.

## Declaration

A struct may declare parameters, and it is not usable as a concrete type until they are supplied, though it may still be specialized further. A struct declaration can have an argument list, as a procedure declaration can. A polymorphic argument is written with `$` in front of its type parameter, as it is for procedures. A struct parameter may use `$T` as its polymorphic type, as in the declaration below.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

```jai
Tagged_Union :: struct (fields: .. Tag_To_Type($T))
```

## Meaning and constants block

At compile time, a polymorphic struct works like a function: it receives type arguments and yields a new type. A polymorphic struct has a constants block that holds its arguments. The body of the struct is in its own scope, which is nested inside the constants block.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

## Parameters

Parameters of a polymorphic struct can be values, not only types. A pointer type can be passed as a type argument without the `type` keyword. Each parameter of a struct is a compile-time constant, fixed once its type is instantiated, and its arguments have to be known at compile time.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup> A parameter's type may be a type parameter declared after it, as in `struct($T: Type, $N: I, $I: Type = u32)`.<sup>[\[15\]](#ref-15)</sup>

The body of a struct may refer to its arguments and use them to set the types and values of its members. Inside a polymorphic struct, `this` is a compile-time constant that stands for the enclosing struct type. Adding polymorphic arguments with default values to a struct that was not polymorphic can leave procedures that take that struct compiling unchanged.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## Instantiation

A polymorphic struct is instantiated with the same call syntax as a procedure call. Instantiating a polymorphic struct yields a copy of the struct, and its body is copied when it is specialized. Instantiation must supply every parameter, and leaving one out is an error. When the arguments match an earlier instantiation, the existing struct is returned.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

## Incomplete structs

### Runtime use

A polymorphic struct cannot serve as a runtime value until every parameter is specified, and at runtime it cannot be made concrete unless the missing parameters are supplied. Executable code cannot dereference a polymorphic struct until every parameter is supplied and the struct is concrete.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup>

A void pointer does not supply the information needed to identify the parameters of a polymorphic struct. Code inside a struct body which relies on a polymorphic type parameter is not run until the type becomes known. The print facility cannot print polymorphic structs.<sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

### Size

While some of its parameters remain unfixed, a polymorphic struct has no known size in memory. A polymorphic struct cannot be sized before its arguments have known sizes.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

### Fields

The field types of a polymorphic struct are determined once its arguments are supplied. Each polymorphic member of such a struct has to be determined by the arguments or by some other source.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

## Procedure headers

In a procedure header, a polymorphic struct type that omits its parameters matches arguments carrying any values for them. A procedure may take any instantiation of a polymorphic struct and work on its values generically. In a header, the compiler implicitly converts a polymorphic struct type as shorthand for spelling out its type parameters.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

Struct polymorphs accept varargs, whereas procedure polymorphs do not. Matching a polymorphic struct does not cover a polymorphic procedure passed into another polymorphic procedure, whereas function matching does.<sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

## Non-polymorphic structs

A struct with no parameters may still contain a constant procedure member that is polymorphic. A struct with no parameters is rejected by the compiler when it has a polymorphic data member. A struct with no parameters cannot hold a lambda whose type depends on the size of its captures.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

## Errors

When a struct parameter expects a constant type and receives something else, the compiler reports an error. The compiler detects infinite recursion among struct polymorphs.<sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

## See also

- [Polymorphic procedures](Specification-Polymorphic-procedures)
- [Polymorphic types and variables](Specification-Polymorphic-types-and-variables)
- [Polymorphic parameters](Specification-Polymorphic-parameters)
- [Polymorphic functions](Specification-Polymorphic-functions)
- [How polymorphic calls are matched](Specification-How-polymorphic-calls-are-matched)
- [#modify](Specification-modify)
- [Baking arguments](Specification-Baking-arguments)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Compiler Refactoring: Removing a bad thing about type matching. (Jonathan Blow, 2018), at 0:06:19](https://www.youtube.com/watch?v=8fl8Xo7AGG4&t=379s)
2. <a id="ref-2"></a>[Compiler Debugging 2 (Jonathan Blow, 2017), at 0:06:48](https://www.youtube.com/watch?v=7Qppd4sieP4&t=408s)
3. <a id="ref-3"></a>[Morning Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:12:02](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=4322s)
4. <a id="ref-4"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:21:37](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=1297s)
5. <a id="ref-5"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:47:40](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=6460s)
6. <a id="ref-6"></a>[Gaming now; compiler later? (UNOFFICIAL Jonathan Blow stream archive, 2025), at 5:59:45](https://www.youtube.com/watch?v=73IWI0nSYUk&t=21585s)
7. <a id="ref-7"></a>[Compiler Programming (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:12:31](https://www.youtube.com/watch?v=tA1RH4gq1zA&t=751s)
8. <a id="ref-8"></a>[Editing Text Files (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:14:33](https://www.youtube.com/watch?v=eGAFLhOEH48&t=873s)
9. <a id="ref-9"></a>[Custom Hot Reloading in Jai (Tsoding Daily, 2022), at 1:00:44](https://www.youtube.com/watch?v=tPUXbxH2AFA&t=3644s)
10. <a id="ref-10"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:25:04](https://www.youtube.com/watch?v=9nx08aBjG5s&t=15904s)
11. <a id="ref-11"></a>[Compiler Demo Small Features + Improvements (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:48:33](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=2913s)
12. <a id="ref-12"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:51:55](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=6715s)
13. <a id="ref-13"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:22:23](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=1343s)
14. <a id="ref-14"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:53:08](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=6788s)
15. <a id="ref-15"></a>[shadowcurse/tempest, src/fixed\_array.jai:1](https://github.com/shadowcurse/tempest/blob/60bbbd539c8acfdea2f4b112800df76527e220c0/src/fixed_array.jai#L1)
16. <a id="ref-16"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:22:49](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=1369s)
17. <a id="ref-17"></a>[Delivering the Bitter Herb to the People (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:40:10](https://www.youtube.com/watch?v=l9qU4DPiazQ&t=2410s)
18. <a id="ref-18"></a>[Programming: Compiler Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:01:50](https://www.youtube.com/watch?v=Kyx21X6zWDQ&t=7310s)
19. <a id="ref-19"></a>[Programming: Compiler Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:04:00](https://www.youtube.com/watch?v=Kyx21X6zWDQ&t=7440s)
20. <a id="ref-20"></a>[Compiler Debugging Time (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:07:44](https://www.youtube.com/watch?v=4iTVHb-0ULQ&t=464s)
21. <a id="ref-21"></a>[Big structural change again on the compiler ... uh oh!!! (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:21:23](https://www.youtube.com/watch?v=yA832ZjouoA&t=8483s)
22. <a id="ref-22"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:46:33](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=2793s)
23. <a id="ref-23"></a>[Compiler Programming (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:16:53](https://www.youtube.com/watch?v=tA1RH4gq1zA&t=4613s)
24. <a id="ref-24"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:40:29](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=2429s)
25. <a id="ref-25"></a>[Robustness of weird polymorphism cases (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:09:36](https://www.youtube.com/watch?v=7C2X9KH-alM&t=7776s)
26. <a id="ref-26"></a>[Morning Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:12:58](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=4378s)
27. <a id="ref-27"></a>[Harvey Dent, can we trust him? (6) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:06:29](https://www.youtube.com/watch?v=enVTi7sWCmU&t=7589s)
28. <a id="ref-28"></a>[Compilers can compile programs. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:33:08](https://www.youtube.com/watch?v=ud6pEI8fkII&t=1988s)
29. <a id="ref-29"></a>[Bugsnax involving Polymorphic Structs (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:10:36](https://www.youtube.com/watch?v=ok99l_Qmve0&t=4236s)
30. <a id="ref-30"></a>[Implementing User-Level SOA functionality, part 1. (Jonathan Blow, 2019), at 0:14:34](https://www.youtube.com/watch?v=zgoqZtu15kI&t=874s)
31. <a id="ref-31"></a>[Compiler Programming (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:15:54](https://www.youtube.com/watch?v=tA1RH4gq1zA&t=954s)
32. <a id="ref-32"></a>[Compiler Debugging 3 (Jonathan Blow, 2017), at 0:30:09](https://www.youtube.com/watch?v=Sbaml-WZhcg&t=1809s)
33. <a id="ref-33"></a>[Programming: Compiler Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:00:41](https://www.youtube.com/watch?v=Kyx21X6zWDQ&t=7241s)
34. <a id="ref-34"></a>[Morning Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:28:16](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=8896s)
35. <a id="ref-35"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:29:00](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=5340s)
36. <a id="ref-36"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:22:13](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=4933s)
37. <a id="ref-37"></a>[A Wrong Turn, part 1 (Jonathan Blow, 2018), at 0:16:09](https://www.youtube.com/watch?v=gTtykZ8IHXQ&t=969s)
38. <a id="ref-38"></a>[Compiler Programming: Tired Stream, just looking at polymorphism and thinking about what to do. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:21:43](https://www.youtube.com/watch?v=FtlRerAJkrA&t=12103s)
39. <a id="ref-39"></a>[Editing Text Files (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:55:43](https://www.youtube.com/watch?v=eGAFLhOEH48&t=3343s)
40. <a id="ref-40"></a>[Learning ADTs in Clojure transpiled to WASM on AWS Lambda. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:45:45](https://www.youtube.com/watch?v=LiraiTbXTPE&t=6345s)
41. <a id="ref-41"></a>[Compilers can compile programs. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:50:40](https://www.youtube.com/watch?v=ud6pEI8fkII&t=3040s)
42. <a id="ref-42"></a>[Jonathan Blow posts 123529 (Jonathan\_Blow, 2020)](https://x.com/Jonathan_Blow/status/1235291894130905088)
43. <a id="ref-43"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:25:22](https://www.youtube.com/watch?v=9nx08aBjG5s&t=15922s)
44. <a id="ref-44"></a>[The Bugsnax is a little old place where (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:36:26](https://www.youtube.com/watch?v=T-zZoQMHNQc&t=16586s)

---

Source: [`docs/spec/polymorphism/polymorphic-structs.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/polymorphism/polymorphic-structs.md), published with its references linked.
