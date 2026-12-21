[Specification](Specification) › [Polymorphism](Specification#polymorphism) › Polymorphic functions

Declaring and calling polymorphic functions and routines.

## Compile-time polymorphism

Jai supports compile-time polymorphism. A polymorphic procedure extends an ordinary procedure without being restricted to particular situations. Polymorphism and generics in Jai rest on overload resolution and are tightly bound up with it.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

## Determining polymorphism

The syntax of a procedure does not reveal whether it counts as polymorphic. A function counts as polymorphic when one of its arguments is polymorphic.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Generic parameters

Generics in Jai are not macros. Within a polymorphic procedure, `$T` may stand for the type of parameters and of the result. A procedure parameter may be declared as `$T`, and an [`#assert`](Specification-Directives-and-notes#assertions) can narrow T to a chosen set of types.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

```jai
slider :: (_r: Rect, value: *$T, min: T, max: T, theme: *Slider_Theme, prefix := "", suffix := "", identifier: s64 = 0, loc := #caller_location) -> bool {
    #assert (T == float) || (T == float64) || (T == int);
```

## Argument types

A single polymorphic procedure may take `U64` or `S64` arguments. A recursive polymorphic procedure can operate on integer or floating-point types.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

## Instantiation

Each polymorphic call yields a procedure that is fully specialized, with its type parameters already settled. The instance does not need the optimizer to match a non-polymorphic version. Instances are generated from type-checking requirements, so an argument can force a polymorphic instance for a particular type. A polymorphic procedure may be instantiated for integer, string, struct, and pointer argument types.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

Instantiating a polymorphic function for a type causes its syntax tree to be built again and passed through the pipeline. Each instance is a separate copy, which lets the types inside it be set differently per instantiation. A polymorphic function is handled once per set of arguments, and the result is kept. Calls supplying identical type arguments share one instance, because the compiler removes duplicate instances of polymorphic functions of the normal kind.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## Passing polymorphic procedures

A polymorphic procedure can be supplied as an argument to another procedure when the call makes every type determinable. A polymorphic procedure passed to a non-polymorphic procedure is specialized at that point, and its type parameter is settled then.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## Interchange with non-polymorphic procedures

In Jai, a polymorphic procedure and a non-polymorphic one can stand in for each other. Constants can be folded into a more general signature at compile time, which gives a fully compile-time form of currying.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

## Restrictions

A type cannot be decided at compile time from a value that is only available at runtime. Resolving a polymorphic procedure may never finish. Code inside a polymorphic procedure gets no bytecode. A non-polymorphic procedure cannot operate on a lambda whose type changes with the size of its captures.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup>

## See also

- [Polymorphic procedures](Specification-Polymorphic-procedures)
- [Polymorphic types and variables](Specification-Polymorphic-types-and-variables)
- [Polymorphic parameters](Specification-Polymorphic-parameters)
- [Polymorphic structs](Specification-Polymorphic-structs)
- [How polymorphic calls are matched](Specification-How-polymorphic-calls-are-matched)
- [#modify](Specification-modify)
- [Baking arguments](Specification-Baking-arguments)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 0:19:10](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=1150s)
2. <a id="ref-2"></a>[Demo: Iterators, (Overloading x Polymorphism) (Jonathan Blow, 2016), at 0:56:10](https://www.youtube.com/watch?v=COQKyOCAxOQ&t=3370s)
3. <a id="ref-3"></a>[Interview with Jonathan Blow at LambdaConf 2024 (LambdaConf, 2024), at 0:12:42](https://www.youtube.com/watch?v=7BaWley751Y&t=762s)
4. <a id="ref-4"></a>[Robustness of advanced polymorphism cases (recovering after the Wrong Turn) (Jonathan Blow, 2018), at 1:15:10](https://www.youtube.com/watch?v=g1vCmFx6Rpg&t=4510s)
5. <a id="ref-5"></a>[Big structural change again on the compiler ... uh oh!!! (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:31:08](https://www.youtube.com/watch?v=yA832ZjouoA&t=1868s)
6. <a id="ref-6"></a>[Namespaces, using (Part 1) (Jonathan Blow, 2014), at 1:12:50](https://www.youtube.com/watch?v=GJhvmNgJFdQ&t=4370s)
7. <a id="ref-7"></a>[Productive Programming with the JAI Programming Language (NWCPP - Northwest C++ Users Group, 2024), at 0:27:36](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=1656s)
8. <a id="ref-8"></a>[Harvey Dent, can we trust him? (9) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:55:06](https://www.youtube.com/watch?v=EmulLcXt9hE&t=10506s)
9. <a id="ref-9"></a>[Livestream: Metaprogramming Use Case: Command-Line Argument Parsing (Jonathan Blow, 2019), at 2:14:51](https://www.youtube.com/watch?v=TwqXTf7VfZk&t=8091s)
10. <a id="ref-10"></a>[Polymorphic Procedures, part 2 (Jonathan Blow, 2015), at 0:28:47](https://www.youtube.com/watch?v=7Fsy2WaxLOY&t=1727s)
11. <a id="ref-11"></a>[Documentapalooza, Day 2 (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:46:42](https://www.youtube.com/watch?v=yke7obG0lQU&t=6402s)
12. <a id="ref-12"></a>[How to Score (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:34:42](https://www.youtube.com/watch?v=eiS_I_uVxm8&t=2082s)
13. <a id="ref-13"></a>[Demo: Iterators, (Overloading x Polymorphism) (Jonathan Blow, 2016), at 0:53:37](https://www.youtube.com/watch?v=COQKyOCAxOQ&t=3217s)
14. <a id="ref-14"></a>[Discussion: Making Programming Language Parsers, etc (Q\&A is in separate video). (Jonathan Blow, 2020), at 2:02:23](https://www.youtube.com/watch?v=MnctEW1oL-E&t=7343s)
15. <a id="ref-15"></a>[Game Engine Programming: Animation Control (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:10:11](https://www.youtube.com/watch?v=NbEYVULmHnk&t=4211s)
16. <a id="ref-16"></a>[Q\&A: Iterators, (Overloading x Polymorphism) (Jonathan Blow, 2016), at 0:16:05](https://www.youtube.com/watch?v=a2f-TRdlWHY&t=965s)
17. <a id="ref-17"></a>[Compiler Q\&A: Macros and Iteration (Jonathan Blow, 2019), at 0:28:24](https://www.youtube.com/watch?v=6qkL_DmHOuo&t=1704s)
18. <a id="ref-18"></a>[Morning Compiler Improvement (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:46:00](https://www.youtube.com/watch?v=VnsVsbRxcYo&t=6360s)
19. <a id="ref-19"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:46:25](https://www.youtube.com/watch?v=u7twMK0W9Bg&t=9985s)
20. <a id="ref-20"></a>[Big structural change again on the compiler ... uh oh!!! (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:33:00](https://www.youtube.com/watch?v=yA832ZjouoA&t=1980s)
21. <a id="ref-21"></a>[Demo: Quick Lambdas, Looping Polymorph Solver (Jonathan Blow, 2016), at 0:11:17](https://www.youtube.com/watch?v=Mo6_tJFeNMM&t=677s)
22. <a id="ref-22"></a>[Interview with Jonathan Blow at LambdaConf 2024 (LambdaConf, 2024), at 0:13:25](https://www.youtube.com/watch?v=7BaWley751Y&t=805s)
23. <a id="ref-23"></a>[Interview with Jonathan Blow at LambdaConf 2024 (LambdaConf, 2024), at 0:13:16](https://www.youtube.com/watch?v=7BaWley751Y&t=796s)
24. <a id="ref-24"></a>[Livestream: Metaprogramming Use Case: Command-Line Argument Parsing (Jonathan Blow, 2019), at 1:29:55](https://www.youtube.com/watch?v=TwqXTf7VfZk&t=5395s)
25. <a id="ref-25"></a>[Discussion: Making Programming Language Parsers, etc (Q\&A is in separate video). (Jonathan Blow, 2020), at 2:02:42](https://www.youtube.com/watch?v=MnctEW1oL-E&t=7362s)
26. <a id="ref-26"></a>[Compiler: @Cleanup Patrol (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:03:10](https://www.youtube.com/watch?v=6mK6vXDWai4&t=7390s)
27. <a id="ref-27"></a>[Jonathan Blow posts 123529 (Jonathan\_Blow, 2020)](https://x.com/Jonathan_Blow/status/1235291894130905088)

---

Source: [`docs/spec/polymorphism/polymorphic-functions.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/polymorphism/polymorphic-functions.md), published with its references linked.
