Bitwise operators, shifts and swizzling.

[Spec](Spec) › [Expressions and operators](Spec#expressions-and-operators) › Bitwise operators and shifts

## Bitwise operators

Bitwise AND, OR and XOR accept boolean operands. The compiler has no logical XOR operator. Bitwise unary operators share precedence with unary negation.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

## Shift and rotate operators

The shift operators are `<<` and `>>`. Integer rotation uses `<<<` and `>>>`.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

Shift semantics are defined by the language itself, independent of C. A shift whose amount is at least the word size yields a correct, defined result rather than undefined behavior.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

### Right shifts

Shifting a signed value right copies the sign bit into the high-order positions. The `,logical` modifier on `>>` makes the right shift logical on signed types. The logical form also applies to shift-assignment, as in the line below.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

```jai
x >>=,logical 1;
```

### Shift amounts

For a variable shift amount, the compiler guarantees that the amount does not exceed the word size. A constant shift amount does not need `,small`. The `,small` modifier on a shift operator turns off that check for variable shift amounts.<sup>[\[12\]](#ref-12)</sup><sup>[\[7\]](#ref-7)</sup>

```jai
x ;= a <<,small b;
```

## Vector swizzling

Place members of a vector type can group components, so that `XY` and `YZ` are two-component values.<sup>[\[13\]](#ref-13)</sup>

## See also

- [Operators and expressions](Spec-Operators-and-expressions)
- [Comparison and assignment](Spec-Comparison-and-assignment)
- [Operator overloading](Spec-Operator-overloading)
- [or_else and or_return](Spec-or_else-and-or_return)
- [Keyword index](Spec-Keyword-index)
- [Directive index](Spec-Directive-index)
- [Operator index](Spec-Operator-index)
- [Symbol index](Spec-Symbol-index)

## References

1. <a id="ref-1"></a>[Compiler EZ Claps (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:08:32](https://www.youtube.com/watch?v=TWIlpYoRlPo&t=512s)
2. <a id="ref-2"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:35:16](https://www.youtube.com/watch?v=yO6vyTKXBoE&t=12916s)
3. <a id="ref-3"></a>[Late Night Compiler Bugsnax (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:42:49](https://www.youtube.com/watch?v=HSSTqjOS1oU&t=2569s)
4. <a id="ref-4"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:10:46](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=4246s)
5. <a id="ref-5"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:10:23](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=4223s)
6. <a id="ref-6"></a>[Compiler Pro Gramming: Various Operator Stuff (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:59:03](https://www.youtube.com/watch?v=P5d08UAYfuI&t=10743s)
7. <a id="ref-7"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:26:11](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=1571s)
8. <a id="ref-8"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:36:41](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=9401s)
9. <a id="ref-9"></a>[Creating Tests, Patriotically (tired late night) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:35:46](https://www.youtube.com/watch?v=5Z4tsESuURo&t=2146s)
10. <a id="ref-10"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:09:36](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=7776s)
11. <a id="ref-11"></a>[Creating Tests, Patriotically (tired late night) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:30:44](https://www.youtube.com/watch?v=5Z4tsESuURo&t=1844s)
12. <a id="ref-12"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:09:02](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=7742s)
13. <a id="ref-13"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 0:59:46](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=3586s)

---

Generated from [`docs/language/bit-operators.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/bit-operators.md).
