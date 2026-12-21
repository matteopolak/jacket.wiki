[Specification](Specification) › [Expressions and operators](Specification#expressions-and-operators) › Bitwise operators and shifts

Bitwise operators, shifts and swizzling.

## Bitwise operators

Jai supports bitwise operators. The bitwise AND, OR and XOR operators also accept boolean operands. The compiler has no logical XOR operator.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

Unary bitwise operators rank equal to unary minus in precedence. The compiler accepts bitwise OR on floating-point operands without an error. Such an operation is passed to the LLVM backend, which lacks support for it.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Shift operators

The `<<` and `>>` operators have defined semantics and do not follow C's rules. A shift whose amount is equal to or greater than the word size gives a defined, reasonable result rather than undefined behaviour. For a signed value, a right shift copies the sign bit across the high and intermediate bits.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

## Shift modifiers

A shift operator accepts a `,small` modifier. For a variable shift amount, the compiler ensures that the amount does not exceed the word size, and `,small` disables this check. When the shift amount is a constant, `,small` is unnecessary. The example shows `,small` on a left shift by the variable `b`.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

```jai
x ;= a <<,small b;
```

The `,logical` modifier applied to `>>` performs a logical right shift, including on signed types. The example shows a logical right shift of `x` by `y`.<sup>[\[11\]](#ref-11)</sup>

```jai
x >>,logical y
```

A logical right shift can also be written in assignment form, using `>>=` followed by the `,logical` modifier. The example shows that form shifting `x` right by the constant 1.<sup>[\[12\]](#ref-12)</sup>

```jai
x >>=,logical 1;
```

## Rotate operators

The rotate operators are `<<<` and `>>>`, and both are bitwise integer rotate operators.<sup>[\[13\]](#ref-13)</sup><sup>[\[7\]](#ref-7)</sup>

## Swizzling

A vector type can have `place` members that expose combinations of its components, such as `XY` and `YZ`. Each such combination is a two-component vector, and `ZW` is one too.<sup>[\[14\]](#ref-14)</sup>

## See also

- [Operators and expressions](Specification-Operators-and-expressions)
- [Comparison and assignment](Specification-Comparison-and-assignment)
- [Operator overloading](Specification-Operator-overloading)
- [or_else and or_return](Specification-or_else-and-or_return)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Adding sound to a sample game. (Jonathan Blow, 2015), at 2:23:00](https://www.youtube.com/watch?v=SAzlo-baNB0&t=8580s)
2. <a id="ref-2"></a>[Compiler EZ Claps (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:08:32](https://www.youtube.com/watch?v=TWIlpYoRlPo&t=512s)
3. <a id="ref-3"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:35:16](https://www.youtube.com/watch?v=yO6vyTKXBoE&t=12916s)
4. <a id="ref-4"></a>[Late Night Compiler Bugsnax (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:42:49](https://www.youtube.com/watch?v=HSSTqjOS1oU&t=2569s)
5. <a id="ref-5"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 5:01:44](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=18104s)
6. <a id="ref-6"></a>[Compiler Pro Gramming: Various Operator Stuff (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:59:03](https://www.youtube.com/watch?v=P5d08UAYfuI&t=10743s)
7. <a id="ref-7"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:36:41](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=9401s)
8. <a id="ref-8"></a>[Creating Tests, Patriotically (tired late night) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:35:46](https://www.youtube.com/watch?v=5Z4tsESuURo&t=2146s)
9. <a id="ref-9"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:09:02](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=7742s)
10. <a id="ref-10"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:26:11](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=1571s)
11. <a id="ref-11"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:09:36](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=7776s)
12. <a id="ref-12"></a>[Creating Tests, Patriotically (tired late night) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:30:44](https://www.youtube.com/watch?v=5Z4tsESuURo&t=1844s)
13. <a id="ref-13"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:10:23](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=4223s)
14. <a id="ref-14"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 0:59:46](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=3586s)

---

Source: [`docs/spec/expressions/bit-operators.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/expressions/bit-operators.md), published with its references linked.
