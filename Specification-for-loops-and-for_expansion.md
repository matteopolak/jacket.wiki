[Specification](Specification) › [Statements and control flow](Specification#statements-and-control-flow) › for loops and for_expansion

The `for` statement over ranges, arrays and custom iterators, and the `for_expansion` macros that define how a type is iterated.

## Loop form

A `for` loop header may be written without parentheses. The body may be written with or without braces, and it has a scope of its own either way.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

## Ranges

### Range form

A range is written as `start..end` with integer bounds, and the loop iterates over the indices the range spans. The bounds may be expressions and may be named constants. A counted loop takes the form `for i: 0..7`. A loop running from an enum's lowest value to its highest value assumes that the enum's whole value space is filled.<sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

### Evaluation

The right-hand side of a numeric range is evaluated a single time, ahead of the first pass. Numeric range loops do not loop endlessly when an endpoint sits at the largest or smallest value the loop variable's type can hold. For signed ranges, the loop tests the endpoint at its start.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Loop variables

The loop variable can be assigned: a range loop's variable is its counter, so the next pass continues from the new value, as a loop that steps past an item it has already read relies on. An inner loop's variable hides a same-named variable of an enclosing loop, as ordinary inner declarations do. An enclosing loop's iterator remains accessible inside a nested loop unless a name shadows it.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

## Collections

A `for` loop over an array or collection takes the form `for item: collection`, and `item` is bound to each element in turn. The form `for value, key: collection` binds a second name in the same way. Members of a [`struct`](Specification-Structs#declaration) can also be visited by a loop.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

### Iterating by value

Iterating by value binds a copy of each element, so changing that name does not alter the array, and without optimization the element is copied out of the array. The example squares each element of `my_list` by writing through `my_list[i]`.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

```jai
for val, i : my_list {
    my_list[i] = val * val;
}
```

### Iterating by pointer

Writing `*` before the element name binds a pointer to each element, and the element is changed by dereferencing that pointer. The `*` marker selects this form for arrays. Removing an element while iterating by pointer can leave the pointer referring to the wrong element. The example reads each element through the pointer and stores its square back.<sup>[\[20\]](#ref-20)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

```jai
for *element : my_list {
    val := element.*;
    element.* = val * val;
}
```

### Filtering

An [`if`](Specification-Control-flow#if-statements) condition may follow the iterated collection in the loop header, and only elements for which the condition holds are visited. The example visits the names in `current_set.level_names` that equal `level`.<sup>[\[24\]](#ref-24)</sup>

```jai
for name: current_set.level_names if name == level {
```

## Custom iterators

### Expansion

Iterating a non-primitive type with `for` uses a default iterator, and a custom iterator can be substituted for it. When a `for` loop iterates over a custom type, it invokes one macro in place of the `make iterator`, `get value` and `next` protocol. The expansion of a `for` loop places the loop body with `insert body`.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

### Names and direction

The name `it` denotes the current iterator object within a loop. The iterator names of a `for` statement can be provided by the iterator in use. Descending iteration over a custom iterator is governed by that iterator's own definition, and a `for` loop that uses `<` iterates backward.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

### Control flow

A [`break`](Specification-Control-flow#break-and-continue) or [`continue`](Specification-Control-flow#break-and-continue) used with an iterator can operate on parent scopes. When `break` and `continue` lack a specified behaviour, an insert inside an iterator can cause a compile-time error.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

## Limits and errors

The header takes no arbitrary clauses of the kind a C `for` header has, and it has no step clause. No iterator in the language distributes its work across threads automatically. The compiler rejects assignments to a large value iterator with an error.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup>

## See also

- [Control flow](Specification-Control-flow)
- [for_expansion and iterator macros](Specification-for_expansion-and-iterator-macros)
- [defer](Specification-defer)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Juicing... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:39:12](https://www.youtube.com/watch?v=QIaVIYaxTbA&t=13152s)
2. <a id="ref-2"></a>[Compiler Cleanups and Restructurings (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:37:09](https://www.youtube.com/watch?v=D_3GiEebkaU&t=2229s)
3. <a id="ref-3"></a>[Improving Invaders (part 1) (Jonathan Blow, 2023), at 2:34:57](https://www.youtube.com/watch?v=As5XL0C4rR4&t=9297s)
4. <a id="ref-4"></a>[New Rewind UI (streaming as long as it takes to get it done) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:30:26](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=9026s)
5. <a id="ref-5"></a>[Treemap Viewer, part 3 (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:51:10](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=3070s)
6. <a id="ref-6"></a>[Late Night Small Amount of Programming (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:15:44](https://www.youtube.com/watch?v=1glMjUtXd78&t=4544s)
7. <a id="ref-7"></a>[Rescuing Sidney Coleman from Purgatory (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:40:08](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=6008s)
8. <a id="ref-8"></a>[Harvey Dent, can we trust him? (5) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 5:20:06](https://www.youtube.com/watch?v=zv-5ws7uZjA&t=19206s)
9. <a id="ref-9"></a>[Sidney Coleman Tuesdays (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:10:29](https://www.youtube.com/watch?v=uxOpCSx9t6A&t=629s)
10. <a id="ref-10"></a>[Rescuing Sidney Coleman from Purgatory (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:14:41](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=15281s)
11. <a id="ref-11"></a>[Making GAINS. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:54:13](https://www.youtube.com/watch?v=xAadhTR8P7g&t=3253s)
12. <a id="ref-12"></a>[rluba/jai-csv, module.jai:142](https://github.com/rluba/jai-csv/blob/df76cdc354c8c216c866ad52999877011876dad2/module.jai#L142)
13. <a id="ref-13"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:54:40](https://www.youtube.com/watch?v=o2CilboGtXs&t=6880s)
14. <a id="ref-14"></a>[Q\&A for Iteration and arrays, uninitialized values, enums (Jonathan Blow, 2014), at 0:26:41](https://www.youtube.com/watch?v=K45J_9jns7w&t=1601s)
15. <a id="ref-15"></a>[Treemap Viewer, part 3 (Jonathan Blow, 2023), at 1:32:29](https://www.youtube.com/watch?v=DN6kY5iH8ys&t=5549s)
16. <a id="ref-16"></a>[Ball Passing (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:10:54](https://www.youtube.com/watch?v=gn9cj9LxasU&t=4254s)
17. <a id="ref-17"></a>[Treemap Viewer, part 3 (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:25:20](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=1520s)
18. <a id="ref-18"></a>[Late Night Small Amount of Programming (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:35:17](https://www.youtube.com/watch?v=1glMjUtXd78&t=2117s)
19. <a id="ref-19"></a>[r/Jai threads (iamfacts, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/msn1uew/)
20. <a id="ref-20"></a>[r/Jai threads (nintendo\_fan\_81, 2024)](https://www.reddit.com/r/Jai/comments/1dna3bz/how_to_square_every_item_in_an_array/)
21. <a id="ref-21"></a>[Q\&A for Iteration and arrays, uninitialized values, enums (Jonathan Blow, 2014), at 0:04:50](https://www.youtube.com/watch?v=K45J_9jns7w&t=290s)
22. <a id="ref-22"></a>[OpenGL bindings from scratch in Jai (Valigo, 2025), at 3:24:38](https://www.youtube.com/watch?v=9VflRBTLzOM&t=12278s)
23. <a id="ref-23"></a>[Q\&A for Iteration and arrays, uninitialized values, enums (Jonathan Blow, 2014), at 0:05:08](https://www.youtube.com/watch?v=K45J_9jns7w&t=308s)
24. <a id="ref-24"></a>[Late Night Tired Sokoban Error Log Reduction (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:15:19](https://www.youtube.com/watch?v=7EewJ3jrsbE&t=4519s)
25. <a id="ref-25"></a>[Programming: Ocean Antics (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:15:35](https://www.youtube.com/watch?v=0lzLYyagy20&t=935s)
26. <a id="ref-26"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:03:53](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=3833s)
27. <a id="ref-27"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:54:00](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=6840s)
28. <a id="ref-28"></a>[Jai w/ Judah 001: #insert \& #run (Judah, 2023), at 0:10:03](https://www.youtube.com/watch?v=Y1RQHM9G4AM&t=603s)
29. <a id="ref-29"></a>[Focus: A simple and fast text editor written in Jai (ReleaseCandidat, 2023)](https://news.ycombinator.com/item?id=37368950)
30. <a id="ref-30"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:40:06](https://www.youtube.com/watch?v=16F0PAWNVxo&t=9606s)
31. <a id="ref-31"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:37:19](https://www.youtube.com/watch?v=o2CilboGtXs&t=9439s)
32. <a id="ref-32"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:37:12](https://www.youtube.com/watch?v=o2CilboGtXs&t=9432s)
33. <a id="ref-33"></a>[Watch an Odin programmer try Jai, live! (Karl Zylinski, 2025), at 3:12:15](https://www.youtube.com/watch?v=Qx2-2IZVIN4&t=11535s)
34. <a id="ref-34"></a>[Compiler Programming: Better Error Messages inside Macros take 2 (UNOFFICIAL Jonathan Blow stream archive, 2019), at 7:36:01](https://www.youtube.com/watch?v=IUIGvN_XeKg&t=27361s)
35. <a id="ref-35"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:40:43](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=9643s)
36. <a id="ref-36"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:53:25](https://www.youtube.com/watch?v=hx8laU_uyB4&t=10405s)
37. <a id="ref-37"></a>[Rewriting Group Handling in the Editor (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:44:08](https://www.youtube.com/watch?v=Ihu2Lav4QIA&t=2648s)
38. <a id="ref-38"></a>[Bootstrapping my Jai OpenGL loader \[live 2025-02-27\] (Valigo, 2025), at 1:42:51](https://www.youtube.com/watch?v=nP0m1KVsYLQ&t=6171s)

---

Source: [`docs/spec/statements/for-loops.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/statements/for-loops.md), published with its references linked.
