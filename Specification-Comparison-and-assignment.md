[Specification](Specification) › [Expressions and operators](Specification#expressions-and-operators) › Comparison and assignment

Comparison, equality and assignment operators.

## Assignment

### Statement form

An assignment is a statement. It may also be the value of another assignment, and it may be written in parentheses inside an expression. The inner assignment (plain or compound, such as `+=` or `<<=`) runs first, and its value is the target's new value. The target is evaluated once. Chains group to the right.

```jai
d[dp + 55] = d[dp + 41] = -t04;
end = p += 1;
q = -(r = s);
```

### Assignment operators

Jai supports `:=` for assignment. The `+=` operator can increment a variable by one. The example below assigns the sum of `fill_weight_total` and `child.size` to `new_fill_weight` using `:=`.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

```jai
new_fill_weight := fill_weight_total + child.size;
```

### Assignment semantics

Assignment copies memory from the source to the destination. A locally created array can be assigned to a destination with an automatic cast. Code can assign the elements of a compile-time global array, with no dedicated directive.<sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

### Pointers and assignment operators

An assigning operator receives a pointer to the value being assigned. A pointer is not dereferenced automatically: assigning a pointer to a destination of the pointee type is a type mismatch, and the program writes `pointer.*` to read the value.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

### Invalid assignments

The compiler checks the left-hand side of an assignment, and it detects an invalid lvalue regardless of how large that lvalue is. Attempting to reassign a constant produces a compiler error.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Multiple assignment

### Comma-separated form

Comma-separated assignment is syntax only and creates no tuple at runtime. This form is also valid when every name refers to an existing variable and no colon or type is written. It works with every assignment operator, including compound operators, which act on each listed variable.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

### Single right-hand value and swap

A comma-separated assignment whose right-hand side is one value is accepted when that value is a literal or a named constant. Both right-hand values are read before either target is written, so `x, y = y, x` swaps the two variables.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

## Comparison

### Mixed-type comparison

Comparing values of different types is a type mismatch error, except between number types. The compiler does not accept arrays as operands of `==`. The example below compares an integer with a float, which Jai allows.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

```jai
1 equals 2 float
```

### Strings

Strings support the `==` and `!=` operators. Equality on strings checks whether two strings are byte-for-byte identical. Strings of different lengths compare unequal, and the string data is read only if the lengths are equal.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

### Struct types

Two struct types compare equal exactly when they denote one and the same struct, so a second name for a struct equals the original and two distinct structs are unequal even when their fields match.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

## Inline assembly

### Register binding

In [`#asm`](Specification-Intrinsics-atomics-and-assembly#blocks) code, `x: gpr === c` associates the name `x`, a general-purpose register, with the C register.<sup>[\[26\]](#ref-26)</sup>

```jai
x: gpr === c;
```

## See also

- [Operators and expressions](Specification-Operators-and-expressions)
- [Bitwise operators and shifts](Specification-Bitwise-operators-and-shifts)
- [Operator overloading](Specification-Operator-overloading)
- [or_else and or_return](Specification-or_else-and-or_return)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Treemap Viewer, part 3 (Jonathan Blow, 2023), at 1:50:47](https://www.youtube.com/watch?v=DN6kY5iH8ys&t=6647s)
2. <a id="ref-2"></a>["The line must be drawn HERE!!" - Jean-Luc Bresenham (5) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:54:00](https://www.youtube.com/watch?v=-ebAElUDnfc&t=17640s)
3. <a id="ref-3"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:52:08](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=3128s)
4. <a id="ref-4"></a>[Making Gains. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:17:14](https://www.youtube.com/watch?v=-jUlUKPlIEw&t=15434s)
5. <a id="ref-5"></a>[Do Things, Document, Ship Beta (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:41:20](https://www.youtube.com/watch?v=_D1YlyKDC4o&t=6080s)
6. <a id="ref-6"></a>[Compiler and Chill (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:37:52](https://www.youtube.com/watch?v=gyMs4NfzwXg&t=9472s)
7. <a id="ref-7"></a>[Demo: Operator Overloading (Jonathan Blow, 2016), at 0:14:27](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=867s)
8. <a id="ref-8"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 0:00:23](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=23s)
9. <a id="ref-9"></a>[r/Jai threads (yanchith, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38sf7/)
10. <a id="ref-10"></a>[Sidney Coleman Tuesdays (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:12:48](https://www.youtube.com/watch?v=uxOpCSx9t6A&t=768s)
11. <a id="ref-11"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:02:49](https://www.youtube.com/watch?v=7xrskLZe0OY&t=169s)
12. <a id="ref-12"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:33:05](https://www.youtube.com/watch?v=CttIYXCUeVY&t=1985s)
13. <a id="ref-13"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:43:29](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2609s)
14. <a id="ref-14"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:44:07](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2647s)
15. <a id="ref-15"></a>[Compiler Debugging and Simplification (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:29:20](https://www.youtube.com/watch?v=kA5uhuAWsrg&t=1760s)
16. <a id="ref-16"></a>[Someday we will have created enough value for the people, but that day is not yet today. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:48:03](https://www.youtube.com/watch?v=cZURS_OuS4I&t=2883s)
17. <a id="ref-17"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:04:08](https://www.youtube.com/watch?v=BFSemTDX9Go&t=248s)
18. <a id="ref-18"></a>[r/Jai threads (yanchith, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38wxd/)
19. <a id="ref-19"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:04:26](https://www.youtube.com/watch?v=BFSemTDX9Go&t=266s)
20. <a id="ref-20"></a>[The Re-Gains of the Day (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:10:18](https://www.youtube.com/watch?v=clSaRCBnAfs&t=4218s)
21. <a id="ref-21"></a>[Compiler Programming: Better Procedure Calls (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:29:38](https://www.youtube.com/watch?v=12dweiJvMXk&t=5378s)
22. <a id="ref-22"></a>[The Re-Gains of the Day (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:57:04](https://www.youtube.com/watch?v=clSaRCBnAfs&t=10624s)
23. <a id="ref-23"></a>[Compiler Programming \& Jon Blow plays Dead Cells (UNOFFICIAL Jonathan Blow stream archive, 2018), at 0:20:34](https://www.youtube.com/watch?v=52Tp3wuAuOw&t=1234s)
24. <a id="ref-24"></a>[Game Programming: Animation Related Stuff (7) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:47:08](https://www.youtube.com/watch?v=O62-wj9gDkI&t=6428s)
25. <a id="ref-25"></a>[Game Programming: Animation Related Stuff (7) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:44:07](https://www.youtube.com/watch?v=O62-wj9gDkI&t=6247s)
26. <a id="ref-26"></a>[Late Night Apollo Time (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:16:20](https://www.youtube.com/watch?v=FjJDyIxIC5U&t=4580s)

---

Source: [`docs/spec/expressions/comparison.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/expressions/comparison.md), published with its references linked.
