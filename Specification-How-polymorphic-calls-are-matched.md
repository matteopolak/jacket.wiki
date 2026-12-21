[Specification](Specification) › [Polymorphism](Specification#polymorphism) › How polymorphic calls are matched

How a polymorphic call is matched, instantiated, shared and reused.

## Matching calls

Each argument of a call to a polymorphic procedure is matched against the shape of its declared parameter. Within a type instantiation, a dollar sign refers to a polymorphic variable. Matching uses the ordinary type-matching system, and during pattern matching an identifier is bound to the expression that supplies one variable.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

Considering a polymorphic overload, the compiler checks whether each of its polymorphic variables admits a match. Polymorphic resolution takes output types into account as well as input values, and an argument supplied to a call may itself be polymorphic.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

## Detection of polymorphic procedures

Whether a procedure is polymorphic can be determined once its header has been parsed. The ordinary type-checking pass does not examine a polymorphic procedure until it is instantiated.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

## Stealing polymorphic variables

When a procedure takes another procedure that has polymorphic variables as an argument, the outer procedure takes ownership of those variables. The names of those variables travel outward through each enclosing procedure and stop at the top level, and the variables are moved up into the outermost enclosing procedure. Stealing happens after parsing, and type checking must come after it.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

## Solving and resolution

### Solver

The polymorph solver determines types at a call to a polymorphic function and at each use of a polymorphic struct. Harder cases, such as a polymorphic argument paired with a polymorphic type that sits inside a procedure argument, are handled by a loop solver.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

### Resolution

Compile-time execution may be needed while a polymorphic type is being resolved, and the compiler then returns to that resolution at a later point. If a polymorphic procedure and a plain procedure share one name, the compiler decides which candidate is the better fit. The type of an optional argument is resolved during polymorph resolution, because the compiler needs that type at that point.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## Instantiation

A call that supplies types to a polymorphic procedure produces an instance. The compiler copies the procedure's syntax nodes and assigns type values in the copy, so the original procedure stays unchanged. Before type inference runs, the type to be inferred is bound within a constants block of the copy.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

The compiler makes the copy before it checks whether a candidate instance duplicates one already generated, and it discards the copy when a duplicate is found. The new procedure's syntax tree then goes back through the compiler pipeline.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

Once the copy exists, the procedure's type is inferred again, and inference can have to wait when a type it depends on is not yet ready. If inference fails, the polymorph is rolled back, since it is not ready. A polymorphic procedure is not inferred while polymorph variables remain outstanding after its arguments are applied. After specialization, a procedure value has the ordinary procedure type and not a polymorphic one that carries matching variables.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup>

## Reuse and deduplication

The compiler compiles a particular polymorphic procedure only once for each combination of type variables. A call whose argument types match an existing instance uses that instance instead of creating a new one. Instances generated from one polymorphic procedure carry the same name in the compiled output.<sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

An instantiated polymorphic type that already exists for the same arguments is reused, and matching types are canonicalized. A struct returned by `respecialize` may already exist at the moment a polymorph match is located.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

Different polymorphs of the same procedure text are deduplicated. The compiler does not compare the bodies of different procedures, so separate procedures with identical bodies are not merged. Different polymorphic type signatures can map to the same generated code when that code is equivalent. Generated variants are compared for equivalent bytecode before platform machine code is produced.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup>

## Structs

### Struct instantiation

Supplying arguments to a struct type performs polymorphing and type inference, and an argument list may be empty. An expression whose callee is a type is treated as a struct instantiation.<sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup>

A concrete struct that is usable at runtime has no unspecified members. A polymorph struct, by contrast, exposes its parameters.<sup>[\[39\]](#ref-39)</sup>

Its form alone leaves the type of `f` undetermined, since an expression resembling a call may create a struct or run a macro. Leaving out a required argument in a struct instantiation is an error that the compiler reports, as the example below shows.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup>

```jai
p2: Has_One_Default_One_Param;
```

### Respecialize

`respecialize` runs only at compile time and produces a new struct. Dynamic specialization is restricted to structs. A struct created this way must be completed before a procedure uses it.<sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

## Errors and limits

The compiler can report that polymorph matching failed for the left operand of a binary operator. Polymorphism whose nesting exceeds one level is outside what the compiler supports.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup>

## See also

- [Polymorphic procedures](Specification-Polymorphic-procedures)
- [Polymorphic types and variables](Specification-Polymorphic-types-and-variables)
- [Polymorphic parameters](Specification-Polymorphic-parameters)
- [Polymorphic functions](Specification-Polymorphic-functions)
- [Polymorphic structs](Specification-Polymorphic-structs)
- [#modify](Specification-modify)
- [Baking arguments](Specification-Baking-arguments)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Demo: First-Class (-Ish?) Types (Jonathan Blow, 2016), at 0:17:44](https://www.youtube.com/watch?v=iVN3LLf4wMg&t=1064s)
2. <a id="ref-2"></a>[Compiler Programming: Polymorphism Cleanup 3 (Jonathan Blow, 2017), at 0:37:36](https://www.youtube.com/watch?v=vMVGH2c_AVs&t=2256s)
3. <a id="ref-3"></a>[A Wrong Turn, part 2 (Jonathan Blow, 2018), at 0:05:49](https://www.youtube.com/watch?v=JizdzTOkgjM&t=349s)
4. <a id="ref-4"></a>[Compiler Programming: Polymorphism Cleanup #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:18:01](https://www.youtube.com/watch?v=29GUoTkn_kw&t=1081s)
5. <a id="ref-5"></a>[Compiler profilin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:30:43](https://www.youtube.com/watch?v=u5dhsdEU39k&t=1843s)
6. <a id="ref-6"></a>[Advanced Jai metaprogramming (Valigo, 2025), at 2:42:52](https://www.youtube.com/watch?v=xq-rts3Uqws&t=9772s)
7. <a id="ref-7"></a>[Compiler Bug Divestment Program (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:35:41](https://www.youtube.com/watch?v=xsnw-cFcbRE&t=5741s)
8. <a id="ref-8"></a>[Compiler Programming: Polymorphism Cleanup #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:08:22](https://www.youtube.com/watch?v=29GUoTkn_kw&t=502s)
9. <a id="ref-9"></a>[Compiler Programming: Prep for Polymorphism Cleanup (Jonathan Blow, 2017), at 0:10:42](https://www.youtube.com/watch?v=rvgiKDB3eUw&t=642s)
10. <a id="ref-10"></a>[Robustness of advanced polymorphism cases (recovering after the Wrong Turn) (Jonathan Blow, 2018), at 1:07:38](https://www.youtube.com/watch?v=g1vCmFx6Rpg&t=4058s)
11. <a id="ref-11"></a>[Robustness of advanced polymorphism cases (recovering after the Wrong Turn) (Jonathan Blow, 2018), at 1:07:31](https://www.youtube.com/watch?v=g1vCmFx6Rpg&t=4051s)
12. <a id="ref-12"></a>[A Wrong Turn, part 1 (Jonathan Blow, 2018), at 0:13:34](https://www.youtube.com/watch?v=gTtykZ8IHXQ&t=814s)
13. <a id="ref-13"></a>[Robustness of advanced polymorphism cases (recovering after the Wrong Turn) (Jonathan Blow, 2018), at 1:08:14](https://www.youtube.com/watch?v=g1vCmFx6Rpg&t=4094s)
14. <a id="ref-14"></a>[Compiler: Let's Do Annoying Restructuring That I Wish I Did Not Have To Do (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:18:11](https://www.youtube.com/watch?v=4k0GF92XhVs&t=1091s)
15. <a id="ref-15"></a>[Demo: Quick Lambdas, Looping Polymorph Solver (Jonathan Blow, 2016), at 0:41:09](https://www.youtube.com/watch?v=Mo6_tJFeNMM&t=2469s)
16. <a id="ref-16"></a>[Compiler: Let's Do Annoying Restructuring That I Wish I Did Not Have To Do (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:21:25](https://www.youtube.com/watch?v=4k0GF92XhVs&t=1285s)
17. <a id="ref-17"></a>[Jonathan Blow - Jai Demo and Design Explanation (KEYNOTE) - Updated (LambdaConf, 2025), at 0:47:13](https://www.youtube.com/watch?v=IdpD5QIVOKQ&t=2833s)
18. <a id="ref-18"></a>[Compiler Bug Divestment Program (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:13:56](https://www.youtube.com/watch?v=xsnw-cFcbRE&t=4436s)
19. <a id="ref-19"></a>[Compiler Programming: Prep for Polymorphism Cleanup (Jonathan Blow, 2017), at 0:11:35](https://www.youtube.com/watch?v=rvgiKDB3eUw&t=695s)
20. <a id="ref-20"></a>[Compiler Programming: Prep for Polymorphism Cleanup (Jonathan Blow, 2017), at 0:11:55](https://www.youtube.com/watch?v=rvgiKDB3eUw&t=715s)
21. <a id="ref-21"></a>[Compiler profilin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:16:16](https://www.youtube.com/watch?v=u5dhsdEU39k&t=976s)
22. <a id="ref-22"></a>[Compiler profilin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:21:23](https://www.youtube.com/watch?v=u5dhsdEU39k&t=1283s)
23. <a id="ref-23"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:42:40](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=9760s)
24. <a id="ref-24"></a>[A Wrong Turn, part 1 (Jonathan Blow, 2018), at 0:22:29](https://www.youtube.com/watch?v=gTtykZ8IHXQ&t=1349s)
25. <a id="ref-25"></a>[Compiler Debugging (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:47:11](https://www.youtube.com/watch?v=bQOg-Xun38Q&t=2831s)
26. <a id="ref-26"></a>[Polymorphism Cleanup 6 (Jonathan Blow, 2017), at 0:48:27](https://www.youtube.com/watch?v=fXSnJ2WtmII&t=2907s)
27. <a id="ref-27"></a>[Demo: Quick Lambdas, Looping Polymorph Solver (Jonathan Blow, 2016), at 0:47:00](https://www.youtube.com/watch?v=Mo6_tJFeNMM&t=2820s)
28. <a id="ref-28"></a>[Documentapalooza, Day 2 (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:08:40](https://www.youtube.com/watch?v=yke7obG0lQU&t=7720s)
29. <a id="ref-29"></a>[Documentapalooza, Day 2 (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:08:58](https://www.youtube.com/watch?v=yke7obG0lQU&t=7738s)
30. <a id="ref-30"></a>[Treemap Viewer, part 7 The Last (Jonathan Blow, 2023), at 0:03:38](https://www.youtube.com/watch?v=f_TWdyAbKwQ&t=218s)
31. <a id="ref-31"></a>[Compiler Programming (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:14:51](https://www.youtube.com/watch?v=tA1RH4gq1zA&t=891s)
32. <a id="ref-32"></a>[Compiler Debugging 2 (Jonathan Blow, 2017), at 1:07:44](https://www.youtube.com/watch?v=7Qppd4sieP4&t=4064s)
33. <a id="ref-33"></a>[Game Engine Programming Sound HUD (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:57:13](https://www.youtube.com/watch?v=GR4wJEvo3Pc&t=7033s)
34. <a id="ref-34"></a>[Polymorphic Procedures, part 1 (Jonathan Blow, 2015), at 0:32:08](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=1928s)
35. <a id="ref-35"></a>[Polymorphic Procedures, part 1 (Jonathan Blow, 2015), at 0:33:55](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=2035s)
36. <a id="ref-36"></a>[Programming: Compiler Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:57:29](https://www.youtube.com/watch?v=-fqhg2wb8QE&t=3449s)
37. <a id="ref-37"></a>[Editing Text Files (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:53:14](https://www.youtube.com/watch?v=eGAFLhOEH48&t=3194s)
38. <a id="ref-38"></a>[Editing Text Files (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:52:49](https://www.youtube.com/watch?v=eGAFLhOEH48&t=3169s)
39. <a id="ref-39"></a>[Type Reflections in Jai (Tsoding Daily, 2026), at 0:44:52](https://www.youtube.com/watch?v=Mxai0P3rUDk&t=2692s)
40. <a id="ref-40"></a>[More kompilerkleanup. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:21:25](https://www.youtube.com/watch?v=lR1g2Q98zrU&t=1285s)
41. <a id="ref-41"></a>[Robustness of weird polymorphism cases (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:58:33](https://www.youtube.com/watch?v=7C2X9KH-alM&t=10713s)
42. <a id="ref-42"></a>[Compiler Debugging 2 (Jonathan Blow, 2017), at 0:51:57](https://www.youtube.com/watch?v=7Qppd4sieP4&t=3117s)
43. <a id="ref-43"></a>[Compiler Bug Fixin', maybe String Surgery if we get that far. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:27:49](https://www.youtube.com/watch?v=F98DvzBbZOo&t=5269s)
44. <a id="ref-44"></a>[Compiler Programming (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:01:03](https://www.youtube.com/watch?v=tA1RH4gq1zA&t=3663s)
45. <a id="ref-45"></a>[Dangerous Nights Crew (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:16:13](https://www.youtube.com/watch?v=RQZVBT11zlQ&t=4573s)
46. <a id="ref-46"></a>[Big structural change again on the compiler ... uh oh!!! (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:12:09](https://www.youtube.com/watch?v=yA832ZjouoA&t=729s)

---

Source: [`docs/spec/polymorphism/polymorph-solving.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/polymorphism/polymorph-solving.md), published with its references linked.
