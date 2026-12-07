Comparison, equality and assignment operators.

## Assignment

### Statement form

The `=` operator performs assignment and is accepted only at statement level, so it cannot appear inside an expression. Chained assignments are rejected for the same reason. The example below chains two assignments, and the compiler rejects it. <sup>[1](https://www.youtube.com/watch?v=hx8laU_uyB4&t=12052s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 3:20:52")</sup>

```jai
d[dp + 55] = d[dp + 41] = -t04;
```

### Assignment operators

Jai supports `:=` for assignment. The `+=` operator can increment a variable by one. The example below assigns the sum of `fill_weight_total` and `child.size` to `new_fill_weight` using `:=`. <sup>[1](https://www.youtube.com/watch?v=DN6kY5iH8ys&t=6647s "jblow-2023-05-15-treemap-viewer-part-3, 1:50:47") [2](https://www.youtube.com/watch?v=-ebAElUDnfc&t=17640s "jblow-stream-2021-10-02-line-must-be-drawn-here-jean, 4:54:00")</sup>

```jai
new_fill_weight := fill_weight_total + child.size;
```

### Assignment semantics

Assignment copies memory from the source to the destination. Assignments do not return values. A locally created array can be assigned to a destination with an automatic cast. Code can assign the elements of a compile-time global array, with no dedicated directive. <sup>[1](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=3128s "jblow-2016-08-23-demo-operator-overloading, 0:52:08") [2](https://www.youtube.com/watch?v=-jUlUKPlIEw&t=15434s "jblow-stream-2021-03-22-making-gains, 4:17:14") [3](https://www.youtube.com/watch?v=_D1YlyKDC4o&t=6080s "jblow-stream-2021-04-17-do-things-document-ship, 1:41:20") [4](https://www.youtube.com/watch?v=gyMs4NfzwXg&t=9472s "jblow-stream-2025-10-03-compiler-chill, 2:37:52")</sup>

### Pointers and assignment operators

An assigning operator receives a pointer to the value being assigned. When a pointer is assigned to a destination whose type is the pointee type, Jai dereferences the pointer automatically. The bit-op family of assignment operators does not perform automatic dereferencing of pointers. <sup>[1](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=867s "jblow-2016-08-23-demo-operator-overloading, 0:14:27") [2](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=23s "valigo-2025-02-02-jai-metaprogramming-detecting-implicit, 0:00:23") [3](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38sf7/ "reddit-2025-05-19-why-dont-jai-users-share-their-mt38sf7")</sup>

### Invalid assignments

The compiler checks the left-hand side of an assignment, and it detects an invalid lvalue regardless of how large that lvalue is. Attempting to reassign a constant produces a compiler error. <sup>[1](https://www.youtube.com/watch?v=uxOpCSx9t6A&t=768s "jblow-stream-2021-03-22-sidney-coleman-tuesdays, 0:12:48") [2](https://www.youtube.com/watch?v=7xrskLZe0OY&t=169s "valigo-2026-05-19-world-not-ready-jai, 0:02:49")</sup>

## Multiple assignment

### Comma-separated form

Comma-separated assignment is syntax only and creates no tuple at runtime. This form is also valid when every name refers to an existing variable and no colon or type is written. It works with every assignment operator, including compound operators, which act on each listed variable. <sup>[1](https://www.youtube.com/watch?v=CttIYXCUeVY&t=1985s "jblow-2015-03-10-arguments-return-values, 0:33:05") [2](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2609s "jblow-2015-03-10-arguments-return-values, 0:43:29") [3](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2647s "jblow-2015-03-10-arguments-return-values, 0:44:07")</sup>

### Single right-hand value and swap

A comma-separated assignment whose right-hand side is one value is accepted when that value is a literal or a named constant. The form `x, y = y, x` is not supported as a swap. <sup>[1](https://www.youtube.com/watch?v=kA5uhuAWsrg&t=1760s "jblow-stream-2019-01-29-compiler-debugging-simplification-2, 0:29:20") [2](https://www.youtube.com/watch?v=cZURS_OuS4I&t=2883s "jblow-stream-2021-07-11-someday-we-will-have-created-enough, 0:48:03")</sup>

## Comparison

### Mixed-type comparison

Comparing values of different types is a type mismatch error, except between number types. The compiler does not accept arrays as operands of `==`. The example below compares an integer with a float, which Jai allows. <sup>[1](https://www.youtube.com/watch?v=BFSemTDX9Go&t=248s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 0:04:08") [2](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38wxd/ "reddit-2025-05-19-why-dont-jai-users-share-their-mt38wxd") [3](https://www.youtube.com/watch?v=BFSemTDX9Go&t=266s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 0:04:26")</sup>

```jai
1 equals 2 float
```

### Strings

Strings support the `==` and `!=` operators. Equality on strings checks whether two strings are byte-for-byte identical. Strings of different lengths compare unequal, and the string data is read only if the lengths are equal. <sup>[1](https://www.youtube.com/watch?v=clSaRCBnAfs&t=4218s "jblow-stream-2021-03-25-re-gains-day, 1:10:18") [2](https://www.youtube.com/watch?v=12dweiJvMXk&t=5378s "jblow-stream-2019-01-29-compiler-programming-better-procedure-calls-2, 1:29:38") [3](https://www.youtube.com/watch?v=clSaRCBnAfs&t=10624s "jblow-stream-2021-03-25-re-gains-day, 2:57:04") [4](https://www.youtube.com/watch?v=52Tp3wuAuOw&t=1234s "jblow-stream-2018-08-28-compiler-programming-jon-blow-plays-dead, 0:20:34")</sup>

### Struct types

Two struct types compare equal exactly when they denote one and the same struct. A compile-time comparison between two distinct struct types is an error reported by the compiler. <sup>[1](https://www.youtube.com/watch?v=O62-wj9gDkI&t=6428s "jblow-stream-2020-06-22-game-programming-animation-related-stuff-7, 1:47:08") [2](https://www.youtube.com/watch?v=O62-wj9gDkI&t=6247s "jblow-stream-2020-06-22-game-programming-animation-related-stuff-7, 1:44:07")</sup>

## Inline assembly

### Register binding

In `#asm` code, `x === c` associates the name `x` with the C register. <sup>[1](https://www.youtube.com/watch?v=FjJDyIxIC5U&t=4580s "jblow-stream-2022-05-07-late-night-apollo-time, 1:16:20")</sup>

```jai
x === c;
```

---

Generated from [`docs/language/comparison.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/comparison.md). Fix the source, not this page.
