[Specification](Specification) › [Polymorphism](Specification#polymorphism) › #modify

The `#modify` directive on procedures and structs.

## Placement and evaluation

A `#modify` block sits between the header of a procedure or struct and its body. Whenever the compiler type checks a call to the function, the block runs at compile time as bytecode, with the type of the value under inspection passed in. The block is shared by all polymorphs of a function and is not re-polymorphed on each polymorph. The directive also takes effect when a type block expression is evaluated. Modify directives do not accept usings.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

## Return values

A modify block must return [`true`](Specification-Types#booleans) or [`false`](Specification-Types#booleans). Returning `true` accepts the polymorph, and returning `false` rejects it. The block can also return an error message, which is reported when compilation of the function fails. The example below shows a procedure whose modify block returns `true` unconditionally.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[1\]](#ref-1)</sup>

```jai
proc :: (a : $T)
#modify
return true;
```

## Modify procedures

Whatever a modify directive names must be a procedure. For a modify procedure, the compiler determines each parameter's meaning from its name: `#modify name` calls `name`, passing each parameter the polymorph variable of the same name, or its address for a pointer parameter. `#modify check(T)` of a `bool` procedure rejects the polymorph when it returns [`false`](Specification-Types#booleans). The directive maps the types the caller supplies onto the types of the procedure it generates. When the caller leaves a polymorphic variable unspecified, a modify procedure can supply a default type for it. The compiler holds off on reporting a missing type declaration until it has checked whether a modify procedure supplies one.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

## Polymorph variables

A modify block can change the value of a polymorph variable by re-declaring it in a constants block. Once it has changed such a variable, the rest of the call uses the changed value. It can also change the types of a polymorphic procedure's input variables, and it can inject a polymorph tied to several variables considered together. Changes can target a constant but not a value that is not polymorphic. Each modify procedure receives the prior expressions as values and may alter them.<sup>[\[15\]](#ref-15)</sup><sup>[\[1\]](#ref-1)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

## Structs

The directive can also be applied to structs. In a polymorphic struct, the modify block is plain code whose [`true`](Specification-Types#booleans) or [`false`](Specification-Types#booleans) result admits or refuses the polymorph. A struct's modify block receives types as its parameters, while a lambda's receives type infos. The block runs before the struct exists, so it cannot inspect the struct as its constructor.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

A struct that [`#add_context`](Specification-The-context#adding-members-with-add_context) names through a pointer, as in `#add_context buffer: *Buffer(Action);`, needs only the instance to exist during the layout of `Context`, so its `#modify` block runs once `Context` is complete. The block can reject the arguments or accept them as written; a block that changes them is an error there.

## Constraints

A modify block constrains a polymorphic procedure or struct by inspecting its type parameters and deciding whether the constraints hold. Several modify checks may be chained, and they run in sequence.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

## See also

- [Polymorphic procedures](Specification-Polymorphic-procedures)
- [Polymorphic types and variables](Specification-Polymorphic-types-and-variables)
- [Polymorphic parameters](Specification-Polymorphic-parameters)
- [Polymorphic functions](Specification-Polymorphic-functions)
- [Polymorphic structs](Specification-Polymorphic-structs)
- [How polymorphic calls are matched](Specification-How-polymorphic-calls-are-matched)
- [Baking arguments](Specification-Baking-arguments)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 1:40:03](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=6003s)
2. <a id="ref-2"></a>[My approach to Parsing Command Line Arguments (Tsoding Daily, 2026), at 1:06:03](https://www.youtube.com/watch?v=DMuahT5Ae08&t=3963s)
3. <a id="ref-3"></a>[Compiler Programming: Polymorphism Cleanup 3 (Jonathan Blow, 2017), at 2:53:53](https://www.youtube.com/watch?v=vMVGH2c_AVs&t=10433s)
4. <a id="ref-4"></a>[Macrodata Refinement (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:07:26](https://www.youtube.com/watch?v=0CU_f43ETD8&t=7646s)
5. <a id="ref-5"></a>[Compiler Programming: Tired Stream, just looking at polymorphism and thinking about what to do. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:47:59](https://www.youtube.com/watch?v=FtlRerAJkrA&t=10079s)
6. <a id="ref-6"></a>[Compiler Cleanups and Restructurings (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:00:36](https://www.youtube.com/watch?v=wMj36Y8yu_k&t=10836s)
7. <a id="ref-7"></a>[My approach to Parsing Command Line Arguments (Tsoding Daily, 2026), at 1:05:58](https://www.youtube.com/watch?v=DMuahT5Ae08&t=3958s)
8. <a id="ref-8"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 3:27:17](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=12437s)
9. <a id="ref-9"></a>[Productive Programming with the JAI Programming Language (NWCPP - Northwest C++ Users Group, 2024), at 0:28:46](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=1726s)
10. <a id="ref-10"></a>[Polymorphic Procedures, part 2 (Jonathan Blow, 2015), at 0:30:53](https://www.youtube.com/watch?v=7Fsy2WaxLOY&t=1853s)
11. <a id="ref-11"></a>[Polymorphic Procedures, part 2 (Jonathan Blow, 2015), at 0:38:56](https://www.youtube.com/watch?v=7Fsy2WaxLOY&t=2336s)
12. <a id="ref-12"></a>[Polymorphic Procedures, part 1 (Jonathan Blow, 2015), at 0:46:48](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=2808s)
13. <a id="ref-13"></a>[Polymorphic Procedures, part 1 (Jonathan Blow, 2015), at 0:43:21](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=2601s)
14. <a id="ref-14"></a>[Better Procedure Calls 1 (Jonathan Blow, 2018), at 0:43:38](https://www.youtube.com/watch?v=SBlnVlTCsB4&t=2618s)
15. <a id="ref-15"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:30:00](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=5400s)
16. <a id="ref-16"></a>[Livestream: Metaprogramming Use Case: Command-Line Argument Parsing, part 2 (Jonathan Blow, 2019), at 1:07:54](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=4074s)
17. <a id="ref-17"></a>[Migrating from Zig to Jai (Tsoding Daily, 2022), at 0:49:13](https://www.youtube.com/watch?v=CDCU6b-WzAw&t=2953s)
18. <a id="ref-18"></a>[Metaprogramming in Jai - implementing Odin's or\_return as Jai macro \[part 1\] (Valigo, 2024), at 0:28:12](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=1692s)
19. <a id="ref-19"></a>[Compiler Programming: Polymorphism Cleanup 3 (Jonathan Blow, 2017), at 2:50:14](https://www.youtube.com/watch?v=vMVGH2c_AVs&t=10214s)
20. <a id="ref-20"></a>[Productive Programming with the JAI Programming Language (NWCPP - Northwest C++ Users Group, 2024), at 0:29:28](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=1768s)
21. <a id="ref-21"></a>[Systems programming On Linux with Jai, test runner edition (Valigo, 2025), at 2:23:08](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=8588s)
22. <a id="ref-22"></a>[is\_constant, #modify for structs (Jonathan Blow, 2018), at 1:31:06](https://www.youtube.com/watch?v=b5ATngfKQP4&t=5466s)
23. <a id="ref-23"></a>[Compiler Debugging, maybe Optimization (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:09:19](https://www.youtube.com/watch?v=RkbarAgH0Ek&t=7759s)
24. <a id="ref-24"></a>[Jai w/ Judah 003: #modify (Judah, 2024), at 0:09:57](https://www.youtube.com/watch?v=jjtR4CAsz84&t=597s)
25. <a id="ref-25"></a>[Programming Language Beta Q\&A (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:02:46](https://www.youtube.com/watch?v=8zkJpwBhj8g&t=3766s)
26. <a id="ref-26"></a>[Jai w/ Judah 003: #modify (Judah, 2024), at 0:06:38](https://www.youtube.com/watch?v=jjtR4CAsz84&t=398s)

---

Source: [`docs/spec/polymorphism/modify.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/polymorphism/modify.md), published with its references linked.
