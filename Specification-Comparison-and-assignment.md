[Specification](Specification) › [Expressions and operators](Specification#expressions-and-operators) › Comparison and assignment

Comparison, equality and assignment operators.

## Assignment

### Form

`=` is valid only as a statement and cannot be nested inside an expression. An assignment produces no result. Equality `==` is likewise not an expression, and the compiler reports an error when it appears where an expression is required. A chained assignment, in which one `=` is placed inside another, is rejected. The statement below is an example of a chained assignment that the compiler does not accept.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

```jai
d[dp + 55] = d[dp + 41] = -t04;
```

### Meaning and special cases

Declarations do not do the same thing as assignments: assignment performs a memory-to-memory copy of the value into the destination. Assigning a pointer to a destination of its pointee type dereferences the pointer automatically. Bit-op assignment operators do not dereference pointers automatically. An assigning operator receives a pointer to the value it assigns.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

A locally created array can be assigned to a destination, and the array is converted by an automatic cast. Compile-time global array elements can be assigned by code without a dedicated directive.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

### Errors

Reassigning a constant is an error reported by the compiler. The compiler also detects an invalid lvalue in an assignment, even when the lvalue is large.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

## Multiple assignment

A comma-separated assignment assigns to several existing variables, and those variables need no colon or type. The construct is purely syntactic and adds no runtime overhead such as a tuple. A declaration can also bind two variables to the two values produced by a single expression.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

Comma-separated assignment works with every assignment operator, including compound operators, which apply to each listed variable. The form `x, y = y, x` is not supported as a swap.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

When the right-hand side of a comma-separated assignment is a single value, that value is accepted only when it is a literal or an identifier defined as a constant. Such a single value assigns to a scalar and creates no activation record.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

## Compound assignment

Compound assignment operators combine the current value of the variable on their left with the right operand and store the result back in that variable. `+=` adds its operand. `*=` multiplies each component of a vector by the operand and stores the product back.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## Comparison operators

A comparison such as `>=` produces a `boolean` result. `<` is true only when the left value is below the right, and `>=` is true when the left value is not below the right. `<=` also holds when the two values are equal. `>` is true when the left value is above the right, and neither `<` nor `>` holds when the values are equal. Comparisons are evaluated before `&&` and `||`.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

## Equality

Comparing values of different types produces a type mismatch error, except that number types may be compared with each other. An integer can be compared with a float, and the integer 1 and the float 1.0 compare equal. `!=` gives true when two values differ. The example below shows `==` giving true for 1 and 1.0.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

```jai
print("Are 1 and 1.0 equal? %\n", 1 == 1.0); // => Are 1 and 1.0 equal? true
```

## Type equality

Two struct types compare as equal if and only if they are exactly the same struct. Comparing two different struct types at compile time produces a compile-time error. The compiler does not currently allow arrays to be compared with `==`.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

## String comparison

Strings support the `==` and `!=` binary operators. Strings are judged equal when their lengths match, and unequal when their lengths differ.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup>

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

1. <a id="ref-1"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:20:52](https://www.youtube.com/watch?v=hx8laU_uyB4&t=12052s)
2. <a id="ref-2"></a>[Making Gains. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:17:14](https://www.youtube.com/watch?v=-jUlUKPlIEw&t=15434s)
3. <a id="ref-3"></a>[Livestream: Asynchronous ogg decompression, ADPCM handling (Jonathan Blow, 2015), at 0:43:20](https://www.youtube.com/watch?v=ZhQF7QqeKN4&t=2600s)
4. <a id="ref-4"></a>[Compiler Debugging and Simplification (nov 27 c) (Jonathan Blow, 2017), at 1:57:19](https://www.youtube.com/watch?v=tIoiTbYGzA0&t=7039s)
5. <a id="ref-5"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:52:08](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=3128s)
6. <a id="ref-6"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 0:00:23](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=23s)
7. <a id="ref-7"></a>[r/Jai threads (yanchith, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38sf7/)
8. <a id="ref-8"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:14:27](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=867s)
9. <a id="ref-9"></a>[Do Things, Document, Ship Beta (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:41:20](https://www.youtube.com/watch?v=_D1YlyKDC4o&t=6080s)
10. <a id="ref-10"></a>[Compiler and Chill (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:37:52](https://www.youtube.com/watch?v=gyMs4NfzwXg&t=9472s)
11. <a id="ref-11"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:02:49](https://www.youtube.com/watch?v=7xrskLZe0OY&t=169s)
12. <a id="ref-12"></a>[Sidney Coleman Tuesdays (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:12:48](https://www.youtube.com/watch?v=uxOpCSx9t6A&t=768s)
13. <a id="ref-13"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:43:29](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2609s)
14. <a id="ref-14"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:33:05](https://www.youtube.com/watch?v=CttIYXCUeVY&t=1985s)
15. <a id="ref-15"></a>[Treemap Viewer, part 3 (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:50:04](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=3004s)
16. <a id="ref-16"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:44:07](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2647s)
17. <a id="ref-17"></a>[Someday we will have created enough value for the people, but that day is not yet today. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:48:03](https://www.youtube.com/watch?v=cZURS_OuS4I&t=2883s)
18. <a id="ref-18"></a>[Compiler Debugging and Simplification (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:29:20](https://www.youtube.com/watch?v=kA5uhuAWsrg&t=1760s)
19. <a id="ref-19"></a>[Compiler Debugging and Simplification (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:47:30](https://www.youtube.com/watch?v=kA5uhuAWsrg&t=2850s)
20. <a id="ref-20"></a>["The line must be drawn HERE!!" - Jean-Luc Bresenham (5) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:54:00](https://www.youtube.com/watch?v=-ebAElUDnfc&t=17640s)
21. <a id="ref-21"></a>[ivo-balbaert/the\_way\_to\_jai, examples/17/17.19\_parameter\_reference.jai:7](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/17/17.19_parameter_reference.jai#L7)
22. <a id="ref-22"></a>[Proof That My Language is Turing Complete (Tsoding Daily, 2021), at 1:33:10](https://www.youtube.com/watch?v=HqfvWjoyDXs&t=5590s)
23. <a id="ref-23"></a>[ivo-balbaert/the\_way\_to\_jai, examples/51/51.2\_game\_of\_life\_gui.jai:237](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/51/51.2_game_of_life_gui.jai#L237)
24. <a id="ref-24"></a>[44434241/editool, utils.jai:75](https://github.com/44434241/editool/blob/85d947d9500d99410c0e75e82128653bcb68b9c9/utils.jai#L75)
25. <a id="ref-25"></a>[ivo-balbaert/the\_way\_to\_jai, examples/50/50.1\_guessing\_game\_linux.jai:61](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/50/50.1_guessing_game_linux.jai#L61)
26. <a id="ref-26"></a>[ivo-balbaert/the\_way\_to\_jai, examples/51/51.1\_game\_of\_life.jai:28](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/51/51.1_game_of_life.jai#L28)
27. <a id="ref-27"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:04:08](https://www.youtube.com/watch?v=BFSemTDX9Go&t=248s)
28. <a id="ref-28"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:04:26](https://www.youtube.com/watch?v=BFSemTDX9Go&t=266s)
29. <a id="ref-29"></a>[ivo-balbaert/the\_way\_to\_jai, examples/06/6.1\_bools.jai:8](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/06/6.1_bools.jai#L8)
30. <a id="ref-30"></a>[ivo-balbaert/the\_way\_to\_jai, examples/06/6.1\_bools.jai:13](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/06/6.1_bools.jai#L13)
31. <a id="ref-31"></a>[Game Programming: Animation Related Stuff (7) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:47:08](https://www.youtube.com/watch?v=O62-wj9gDkI&t=6428s)
32. <a id="ref-32"></a>[Game Programming: Animation Related Stuff (7) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:44:07](https://www.youtube.com/watch?v=O62-wj9gDkI&t=6247s)
33. <a id="ref-33"></a>[r/Jai threads (yanchith, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38wxd/)
34. <a id="ref-34"></a>[The Re-Gains of the Day (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:10:18](https://www.youtube.com/watch?v=clSaRCBnAfs&t=4218s)
35. <a id="ref-35"></a>[The Re-Gains of the Day (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:57:04](https://www.youtube.com/watch?v=clSaRCBnAfs&t=10624s)

---

Source: [`docs/spec/expressions/comparison.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/expressions/comparison.md), published with its references linked.
