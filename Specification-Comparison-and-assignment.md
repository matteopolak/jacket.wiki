[Specification](Specification) › [Expressions and operators](Specification#expressions-and-operators) › Comparison and assignment

Comparison, equality and assignment operators.

## Assignment

### Statement form

Jai accepts `:=` as an assignment form. An assignment does not return a value. The `=` operator is accepted only at statement level and cannot appear inside an expression, so the compiler rejects the chained assignment below.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

```jai
d[dp + 55] = d[dp + 41] = -t04;
```

### Meaning of assignment

An assignment copies memory from the source to the destination. The assigning operator is called with a pointer to the value it sets. A declaration does not perform the same operations as an assignment.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

### Conversions

Assigning a pointer to a destination of its pointee type makes Jai dereference the pointer automatically. The bit-op assignment operators do not dereference pointers implicitly. Arrays built locally can be stored into a destination, and the cast is applied automatically. Such an array can be created with `[..]` on the stack.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

### Comma-separated assignment

Variables that already exist can be listed in a comma-separated assignment with no colon and no type. The form is handled in syntax alone, and it creates no tuple or other runtime value. One declaration may bind two variables to the two results of a single expression.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

Each listed variable receives the value when the right-hand side is one value and not a list. A single right-hand value is accepted when it is a literal or a constant identifier. Comma-separated assignment works with every assignment operator, so a compound operator applies to each listed variable. The form `x, y = y, x` does not swap two variables.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

### Compound assignment operators

Each compound assignment operator is the compound form of a binary operator. The result is stored back into the left operand.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

- `+=` adds its right operand to the left operand and stores the sum there.<sup>[\[20\]](#ref-20)</sup>
- `-=` subtracts the right operand from the variable, so `x -= 1` turns 5 into 4.<sup>[\[17\]](#ref-17)</sup>
- `*=` multiplies the variable by the right operand and stores the product; on a vector, it multiplies every component.<sup>[\[21\]](#ref-21)</sup>
- `/=` divides the variable by the right operand and stores the quotient, so `pixelation /= 2` turns 8 into 4.<sup>[\[22\]](#ref-22)</sup>
- `%=` stores the remainder of `w` divided by `size`, so `w %= size` leaves 2 when `w` is 7 and `size` is 5.<sup>[\[18\]](#ref-18)</sup>
- `&=` keeps only the bits set in both values, so `cpu.psr &= 0x00ffffff` turns 0x12345678 into 0x345678.<sup>[\[23\]](#ref-23)</sup>
- `|=` turns on every bit present in either value, so `win.flags |= flags` combines 0b0101 and 0b0010 into 0b0111, which is 7.<sup>[\[19\]](#ref-19)</sup>
- `^=` stores the bitwise exclusive-or of the variable and the right operand, so `a ^= b` turns 6 into 5 when `b` is 3.<sup>[\[24\]](#ref-24)</sup>
- `<<=` shifts the variable left by the amount on its right, so `cpu.ee_read <<= 1` turns 3 into 6.<sup>[\[25\]](#ref-25)</sup>
- `||=` stores true in the variable when either operand holds true, and stores false only when neither does.<sup>[\[26\]](#ref-26)</sup>

## Comparison

### Results and equality

Comparison operators produce a boolean result. The `!=` operator yields true if its two operands differ.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

A comparison between values of unlike types is reported as a type mismatch error. Number types form the exception, so an integer may be compared with a float. The integer 1 and the float 1.0 compare equal, as the following shows.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

```jai
print("Are 1 and 1.0 equal? %\n", 1 == 1.0); // => Are 1 and 1.0 equal? true
```

### Ordering

The `<` operator gives true when its left operand is below its right operand, and `>` gives true when the left operand is above the right. Equal operands satisfy neither operator. The `<=` operator gives true when the left operand is below the right one or equal to it. The `>=` operator holds when the left operand is not less than the right one.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

Comparisons are evaluated before the `&&` that joins them. With M equal to 5, the condition `i >= 0 && i < M && j >= 0 && j < M` holds for i = 0 with j = 2, and fails for i = -1 with j = 2 or for i = 5 with j = 0.<sup>[\[33\]](#ref-33)</sup>

### Strings and arrays

The `==` and `!=` operators apply to strings. Two strings with the same length are equal, and two strings of different lengths are unequal. At present the compiler rejects an `==` comparison between arrays.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup>

### Struct types

Two struct types compare equal exactly when they are the same struct. A comparison of two different struct types produces a compile-time error.<sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup>

## Errors

Reassigning a constant is reported as an error by the compiler. An invalid lvalue on the left of an assignment is an error, regardless of how large that lvalue is.<sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup>

## See also

- [Operators and expressions](Specification-Operators-and-expressions)
- [Operator precedence](Specification-Operator-precedence)
- [Bitwise operators and shifts](Specification-Bitwise-operators-and-shifts)
- [Operator overloading](Specification-Operator-overloading)
- [or_else and or_return](Specification-or_else-and-or_return)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Treemap Viewer, part 3 (Jonathan Blow, 2023), at 1:50:47](https://www.youtube.com/watch?v=DN6kY5iH8ys&t=6647s)
2. <a id="ref-2"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:20:52](https://www.youtube.com/watch?v=hx8laU_uyB4&t=12052s)
3. <a id="ref-3"></a>[Making Gains. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:17:14](https://www.youtube.com/watch?v=-jUlUKPlIEw&t=15434s)
4. <a id="ref-4"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:52:08](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=3128s)
5. <a id="ref-5"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:14:27](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=867s)
6. <a id="ref-6"></a>[Compiler Debugging and Simplification (nov 27 c) (Jonathan Blow, 2017), at 1:57:19](https://www.youtube.com/watch?v=tIoiTbYGzA0&t=7039s)
7. <a id="ref-7"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 0:00:23](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=23s)
8. <a id="ref-8"></a>[r/Jai threads (yanchith, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38sf7/)
9. <a id="ref-9"></a>[Do Things, Document, Ship Beta (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:41:20](https://www.youtube.com/watch?v=_D1YlyKDC4o&t=6080s)
10. <a id="ref-10"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:43:29](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2609s)
11. <a id="ref-11"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:33:05](https://www.youtube.com/watch?v=CttIYXCUeVY&t=1985s)
12. <a id="ref-12"></a>[Treemap Viewer, part 3 (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:50:04](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=3004s)
13. <a id="ref-13"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:42:44](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2564s)
14. <a id="ref-14"></a>[Compiler Debugging and Simplification (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:29:20](https://www.youtube.com/watch?v=kA5uhuAWsrg&t=1760s)
15. <a id="ref-15"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:44:07](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2647s)
16. <a id="ref-16"></a>[Someday we will have created enough value for the people, but that day is not yet today. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:48:03](https://www.youtube.com/watch?v=cZURS_OuS4I&t=2883s)
17. <a id="ref-17"></a>[44434241/editool, motions.jai:89](https://github.com/44434241/editool/blob/85d947d9500d99410c0e75e82128653bcb68b9c9/motions.jai#L89)
18. <a id="ref-18"></a>[wz-wahffle/gba, source/ring\_buffer.jai:6](https://github.com/wz-wahffle/gba/blob/d5fb1baeaa73c7d02f269eb230cb92aae62b1179/source/ring_buffer.jai#L6)
19. <a id="ref-19"></a>[44434241/editool, window.jai:680](https://github.com/44434241/editool/blob/85d947d9500d99410c0e75e82128653bcb68b9c9/window.jai#L680)
20. <a id="ref-20"></a>["The line must be drawn HERE!!" - Jean-Luc Bresenham (5) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:54:00](https://www.youtube.com/watch?v=-ebAElUDnfc&t=17640s)
21. <a id="ref-21"></a>[ivo-balbaert/the\_way\_to\_jai, examples/17/17.19\_parameter\_reference.jai:7](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/17/17.19_parameter_reference.jai#L7)
22. <a id="ref-22"></a>[byteron/zeon, src/main.jai:161](https://github.com/byteron/zeon/blob/c30cf7f775874b1cf6b6794903080eb1ec580d01/src/main.jai#L161)
23. <a id="ref-23"></a>[wz-wahffle/gba, source/arm.jai:308](https://github.com/wz-wahffle/gba/blob/d5fb1baeaa73c7d02f269eb230cb92aae62b1179/source/arm.jai#L308)
24. <a id="ref-24"></a>[franciscozacarias/imgui-jai-presentation, Source/Engine/Imgui/Core.jai:948](https://github.com/franciscozacarias/imgui-jai-presentation/blob/0d64eeb76feeb3fce4824e52af1286d8f3be5b4c/Source/Engine/Imgui/Core.jai#L948)
25. <a id="ref-25"></a>[wz-wahffle/gba, source/cart.jai:30](https://github.com/wz-wahffle/gba/blob/d5fb1baeaa73c7d02f269eb230cb92aae62b1179/source/cart.jai#L30)
26. <a id="ref-26"></a>[44434241/editool, main.jai:684](https://github.com/44434241/editool/blob/85d947d9500d99410c0e75e82128653bcb68b9c9/main.jai#L684)
27. <a id="ref-27"></a>[Proof That My Language is Turing Complete (Tsoding Daily, 2021), at 1:33:10](https://www.youtube.com/watch?v=HqfvWjoyDXs&t=5590s)
28. <a id="ref-28"></a>[ivo-balbaert/the\_way\_to\_jai, examples/06/6.1\_bools.jai:13](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/06/6.1_bools.jai#L13)
29. <a id="ref-29"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:04:08](https://www.youtube.com/watch?v=BFSemTDX9Go&t=248s)
30. <a id="ref-30"></a>[ivo-balbaert/the\_way\_to\_jai, examples/06/6.1\_bools.jai:8](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/06/6.1_bools.jai#L8)
31. <a id="ref-31"></a>[ivo-balbaert/the\_way\_to\_jai, examples/50/50.1\_guessing\_game\_linux.jai:61](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/50/50.1_guessing_game_linux.jai#L61)
32. <a id="ref-32"></a>[44434241/editool, utils.jai:75](https://github.com/44434241/editool/blob/85d947d9500d99410c0e75e82128653bcb68b9c9/utils.jai#L75)
33. <a id="ref-33"></a>[ivo-balbaert/the\_way\_to\_jai, examples/51/51.2\_game\_of\_life\_gui.jai:237](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/51/51.2_game_of_life_gui.jai#L237)
34. <a id="ref-34"></a>[The Re-Gains of the Day (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:10:18](https://www.youtube.com/watch?v=clSaRCBnAfs&t=4218s)
35. <a id="ref-35"></a>[The Re-Gains of the Day (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:57:04](https://www.youtube.com/watch?v=clSaRCBnAfs&t=10624s)
36. <a id="ref-36"></a>[r/Jai threads (yanchith, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38wxd/)
37. <a id="ref-37"></a>[Game Programming: Animation Related Stuff (7) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:47:08](https://www.youtube.com/watch?v=O62-wj9gDkI&t=6428s)
38. <a id="ref-38"></a>[Game Programming: Animation Related Stuff (7) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:44:07](https://www.youtube.com/watch?v=O62-wj9gDkI&t=6247s)
39. <a id="ref-39"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:02:49](https://www.youtube.com/watch?v=7xrskLZe0OY&t=169s)
40. <a id="ref-40"></a>[Sidney Coleman Tuesdays (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:12:48](https://www.youtube.com/watch?v=uxOpCSx9t6A&t=768s)

---

Source: [`docs/spec/expressions/comparison.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/expressions/comparison.md), published with its references linked.
