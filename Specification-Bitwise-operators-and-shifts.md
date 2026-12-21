[Specification](Specification) › [Expressions and operators](Specification#expressions-and-operators) › Bitwise operators and shifts

Bitwise operators, shifts and swizzling.

## Bitwise operators

The operators `&`, `|` and `^` are bitwise AND, OR and XOR, and they also apply to booleans. Applying `&` to 0b11001100 and 0b10001000 yields 136, which equals 0b10001000. A result bit is one only when both operands have a one in that position.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

Applying `|` to 0b11001100 and 0b10000011 yields 207, which equals 0b11001111. A bit of the result is set wherever either operand has that bit.<sup>[\[4\]](#ref-4)</sup>

The unary `~` operator inverts every bit of its operand. With e as 0xF0F0F0F0, f as 0x12345678 and g as 0x9ABCDEF0, all of type u32, the expression `(e & f) ^ (~e & g)` produces 0x1A3C5E70.<sup>[\[5\]](#ref-5)</sup>

## Shift operators

In infix position the left shift operator is spelled `<<`, and `>>` is the right shift. The same `<<` token also serves as a pointer-to-reference operator.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

Applying a left shift by one to the integer 1 produces 2, and a right shift by one applied to that 2 produces 1. On a signed value, `>>` copies the sign bit into the top bit and the intermediate bits. Adding the `,logical` modifier to `>>` makes the shift a logical right shift, which also applies to signed types.<sup>[\[9\]](#ref-9)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

The `>>=` form applies right shift to a variable and writes the outcome back into it. The `>>=` form accepts the same modifier, written as follows.<sup>[\[12\]](#ref-12)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

```jai
x >>=,logical 1;
```

## Rotate operators

Jai has bitwise integer rotate operators, written `<<<` and `>>>`. They are also written with the glyphs ‹‹‹ and »»». The integer 1 rotated left by one with `<<<` yields 2.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

The expression `(cast(s32) 1) >>> 1` yields -2147483648, the smallest s32 value. In this case the lowest bit wraps around to the most significant position, which is the sign bit.<sup>[\[16\]](#ref-16)</sup>

## Shift amounts

For a shift with a variable amount, the compiler guarantees that the count does not exceed the word size. A shift whose count is at least the word size gives a defined result and not undefined behaviour. Jai's shift operators define their own results rather than following C. An autocast on either operand of a shift or rotate operator is handled correctly.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

The `,small` modifier turns off the compiler's check that a variable shift count does not exceed the word size. Constant shift counts do not need it. The left shift operator accepts this modifier.<sup>[\[17\]](#ref-17)</sup><sup>[\[14\]](#ref-14)</sup>

```jai
x := a ‹‹,small b;
```

## Operator precedence

Unary bitwise operators share their precedence with unary minus. The `~` operator is one of them.<sup>[\[21\]](#ref-21)</sup><sup>[\[5\]](#ref-5)</sup>

The `&` operator binds more tightly than `==`, so in `n & 1 == 0` the `&` is evaluated first and its result is compared with 0. With n set to 8, the expression evaluates to true. The `<<` operator binds more tightly than `+`. Setting l to 10 and h to 5, `l << 4 + h` yields 165, the sum of 10 shifted left by 4 and 5.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

## Swizzling

Declaring `place` members in a vector type exposes combinations of its components, such as `XY`, `YZ` and `ZW`, each as a vector of two.<sup>[\[25\]](#ref-25)</sup>

## See also

- [Operators and expressions](Specification-Operators-and-expressions)
- [Operator precedence](Specification-Operator-precedence)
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
3. <a id="ref-3"></a>[ivo-balbaert/the\_way\_to\_jai, examples/06/6.4\_bitwise.jai:13](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/06/6.4_bitwise.jai#L13)
4. <a id="ref-4"></a>[ivo-balbaert/the\_way\_to\_jai, examples/06/6.4\_bitwise.jai:14](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/06/6.4_bitwise.jai#L14)
5. <a id="ref-5"></a>[gothamor/tokimeki-memorial-english-patch, native/src/toolchain/sha256.jai:43](https://github.com/gothamor/tokimeki-memorial-english-patch/blob/b5390b5bb2e669aea67af12c567b2649846f1171/native/src/toolchain/sha256.jai#L43)
6. <a id="ref-6"></a>[Jonathan Blow on Jai Release Plans and Compile-Time Code Rewriting (Jonathan Blow Clips, 2026), at 0:07:52](https://www.youtube.com/watch?v=0nwZ2jdFrMg&t=472s)
7. <a id="ref-7"></a>[Super Stream Sunday: Launcher Box 2 (Jonathan Blow, 2018), at 0:27:08](https://www.youtube.com/watch?v=8WRXIveOQm4&t=1628s)
8. <a id="ref-8"></a>[Creating Tests, Patriotically (tired late night) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:35:46](https://www.youtube.com/watch?v=5Z4tsESuURo&t=2146s)
9. <a id="ref-9"></a>[ivo-balbaert/the\_way\_to\_jai, examples/06/6.4\_bitwise.jai:6](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/06/6.4_bitwise.jai#L6)
10. <a id="ref-10"></a>[Creating Tests, Patriotically (tired late night) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:30:44](https://www.youtube.com/watch?v=5Z4tsESuURo&t=1844s)
11. <a id="ref-11"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:09:36](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=7776s)
12. <a id="ref-12"></a>[asu4net/stb\_image\_jai, modules/stb\_image\_jai/module.jai:4215](https://github.com/asu4net/stb_image_jai/blob/ea48f1023983d9cdcfa39159e3464913f95068c0/modules/stb_image_jai/module.jai#L4215)
13. <a id="ref-13"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:10:23](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=4223s)
14. <a id="ref-14"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:26:11](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=1571s)
15. <a id="ref-15"></a>[ivo-balbaert/the\_way\_to\_jai, examples/06/6.4\_bitwise.jai:10](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/06/6.4_bitwise.jai#L10)
16. <a id="ref-16"></a>[goldhorizon/focal, src/editors.jai:4572](https://github.com/goldhorizon/focal/blob/b6e32802084369c0a25e31709e13cc462a4be3ee/src/editors.jai#L4572)
17. <a id="ref-17"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (1) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:09:02](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=7742s)
18. <a id="ref-18"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:36:41](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=9401s)
19. <a id="ref-19"></a>[Compiler Pro Gramming: Various Operator Stuff (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:59:03](https://www.youtube.com/watch?v=P5d08UAYfuI&t=10743s)
20. <a id="ref-20"></a>[Compilersgiving (UNOFFICIAL Jonathan Blow stream archive, 2026), at 0:38:11](https://www.youtube.com/watch?v=b42YANnRsns&t=2291s)
21. <a id="ref-21"></a>[Late Night Compiler Bugsnax (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:42:49](https://www.youtube.com/watch?v=HSSTqjOS1oU&t=2569s)
22. <a id="ref-22"></a>[ivo-balbaert/the\_way\_to\_jai, examples/06/6.4\_bitwise.jai:19](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/06/6.4_bitwise.jai#L19)
23. <a id="ref-23"></a>[gmoshkin/log\_viewer, main.jai:3930](https://github.com/gmoshkin/log_viewer/blob/88b1a8166718fffad53f588fdde4d25b89df7838/main.jai#L3930)
24. <a id="ref-24"></a>[44434241/editool, main.jai:823](https://github.com/44434241/editool/blob/85d947d9500d99410c0e75e82128653bcb68b9c9/main.jai#L823)
25. <a id="ref-25"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 0:59:46](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=3586s)

---

Source: [`docs/spec/expressions/bit-operators.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/expressions/bit-operators.md), published with its references linked.
