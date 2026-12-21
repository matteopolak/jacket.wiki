[Specification](Specification) › [Expressions and operators](Specification#expressions-and-operators) › Operator overloading

Defining operators for your own types.

## Declaring an overload

An overload begins with `operator`, followed by the operator itself (`operator +`, `operator []`, `operator +=`); the rest is written like a procedure: a parameter list and a result type.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Overloadable operators

An overload is possible only for an operator the language already provides, and overloading does not alter parsing. Every such operator may be overloaded except a small set that is excluded. Some overloads are also restricted in the values they may return.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

The subscript operator can be overloaded. Its argument is limited to integers, and no other argument type is accepted.<sup>[\[10\]](#ref-10)</sup>

## Operand types

User-defined struct types support operator overloading, and overload lookup happens only if one of the operands is a struct. A built-in type such as an integer or a string cannot have operators overloaded for it, and `+` cannot be overloaded for integers. A `+` whose operands have the types `Position3` and `Velocity3` resolves to the `+` of `Vector3`, because both types cast down to `Vector3`.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

```jai
p := pa + pb;
v := va + vb;
```

## Overload selection

For a compound assignment such as `a += b`, the compiler first looks for an `operator +=` that fits and, if there is none, uses `operator +`. If both exist, `operator +=` is selected. Likewise `!=` falls back to `==`. Declaring `operator ==` at global scope does not make it visible to other code automatically.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## Evaluation

Procedure-call rules govern an overloaded operator, because overloads are implemented as procedure calls. Polymorphic matching for overloaded operators is handled the same way as for ordinary procedure calls. Overloading `&&` does not, by default, give short-circuit evaluation.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## Equality

Overloads of `==` do not call constructors or destructors. `operator ==` on a struct type works like any other overload, and `!=` uses it.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

## See also

- [Operators and expressions](Specification-Operators-and-expressions)
- [Operator precedence](Specification-Operator-precedence)
- [Comparison and assignment](Specification-Comparison-and-assignment)
- [Bitwise operators and shifts](Specification-Bitwise-operators-and-shifts)
- [or_else and or_return](Specification-or_else-and-or_return)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:03:08](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=188s)
2. <a id="ref-2"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:15:27](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=4527s)
3. <a id="ref-3"></a>[Discussion: Making Programming Language Parsers, etc (Q\&A is in separate video). (Jonathan Blow, 2020), at 2:02:03](https://www.youtube.com/watch?v=MnctEW1oL-E&t=7323s)
4. <a id="ref-4"></a>[Compiler Enhancement (short morning stream) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:07:30](https://www.youtube.com/watch?v=FXqgRffwP_U&t=4050s)
5. <a id="ref-5"></a>[Compiler Progress Report (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:40:52](https://www.youtube.com/watch?v=1b6dWlmc6pA&t=2452s)
6. <a id="ref-6"></a>[Working on that compiler stuff. (3) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:19:19](https://www.youtube.com/watch?v=ZNIF_QEgjaQ&t=4759s)
7. <a id="ref-7"></a>[Working on that compiler stuff. (3) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:19:01](https://www.youtube.com/watch?v=ZNIF_QEgjaQ&t=4741s)
8. <a id="ref-8"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:36:22](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=2182s)
9. <a id="ref-9"></a>[AI, jai, and the Future of Programming (Valentin Ignatev, 2026), at 0:36:44](https://www.youtube.com/watch?v=oa5hJ4bTCoc&t=2204s)
10. <a id="ref-10"></a>[Jonathan Blow on Why Jai Avoids Fixed SIMD Syntax (Jonathan Blow Clips, 2026), at 0:15:47](https://www.youtube.com/watch?v=j5f58F5lmMo&t=947s)
11. <a id="ref-11"></a>[Game Engine Programming Undo system rewrite (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:23:32](https://www.youtube.com/watch?v=PeF-9H6d7Lg&t=1412s)
12. <a id="ref-12"></a>[Hoax Compiler EZ Sadge (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:54:00](https://www.youtube.com/watch?v=_1t38MSu7i0&t=3240s)
13. <a id="ref-13"></a>[Game Engine Programming Undo system rewrite (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:23:39](https://www.youtube.com/watch?v=PeF-9H6d7Lg&t=1419s)
14. <a id="ref-14"></a>[Hoax Compiler EZ Sadge (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:54:10](https://www.youtube.com/watch?v=_1t38MSu7i0&t=3250s)
15. <a id="ref-15"></a>[Blast Processing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:02:02](https://www.youtube.com/watch?v=ok-4_Ybu150&t=122s)
16. <a id="ref-16"></a>[Chillaxed Compiler Working Stream (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:47:34](https://www.youtube.com/watch?v=FjsLxRyfUsw&t=2854s)
17. <a id="ref-17"></a>[Compiler Enhancement (short morning stream) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:07:35](https://www.youtube.com/watch?v=FXqgRffwP_U&t=4055s)
18. <a id="ref-18"></a>[Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:13:34](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=4414s)
19. <a id="ref-19"></a>[A Wrong Turn, part 1 (Jonathan Blow, 2018), at 0:31:53](https://www.youtube.com/watch?v=gTtykZ8IHXQ&t=1913s)
20. <a id="ref-20"></a>[Compiler profilin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:43:05](https://www.youtube.com/watch?v=u5dhsdEU39k&t=2585s)
21. <a id="ref-21"></a>[Q\&A: Operator Overloading (Jonathan Blow, 2016), at 0:48:07](https://www.youtube.com/watch?v=Q2O7UckAv0k&t=2887s)
22. <a id="ref-22"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:27:08](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=5228s)
23. <a id="ref-23"></a>[Treemap Viewer, part 5 (short stream) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:05:32](https://www.youtube.com/watch?v=8A5nqFCBiqQ&t=332s)

---

Source: [`docs/spec/expressions/operator-overloading.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/expressions/operator-overloading.md), published with its references linked.
