[Specification](Specification) › [Statements and control flow](Specification#statements-and-control-flow) › for_expansion and iterator macros

`for_expansion` macros, iterator names and loop controls.

## Definition

A for expansion is a special macro through which a [`for`](Specification-for-loops-and-for_expansion#loop-form) loop interacts with the value it iterates, and it is implemented as a macro rather than a function. When a `for` loop looks for a custom definition, the compiler looks up a `for_expansion` definition unless the loop supplies another name. The definition does not have to carry that name: `for_expansion` is not a reserved word, so it can name another entity, such as a macro with different arguments.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

## Overload resolution

Overload resolution for the expansion works as it does for ordinary functions, and the iterated value's type counts as the first parameter. For macro overloads, the implicit cast to `code` and its casting distance are taken into account, so a closer match is preferred.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

## Signature

The first parameter of a `for_expansion` macro is the iterated value, and it may be passed by value. The compiler also looks for expansions that take it by pointer, and auto-dereference makes such expansions callable with a value. Two `Scope` parameters follow `body: Code` and `flags: For_Flags`, conventionally named `iterators` and `body_scope`. Written on one line, the signature is `(array: *$T/NSArray, body: Code, flags: For_Flags, iterators: Scope, body_scope: Scope)`.<sup>[\[10\]](#ref-10)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[11\]](#ref-11)</sup> When a type has expansions for both the value and the pointer, a loop over a variable or member uses the pointer one, and a loop over a value with no address, such as a call's result, uses the by-value one.<sup>[\[12\]](#ref-12)</sup>

## Loop syntax

A [`for`](Specification-for-loops-and-for_expansion#loop-form) loop over a table can take the form `for table;` when a for expansion handles the table. A for expansion can also iterate over a hash table. A `for` loop can name its iterator with a colon after the name.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

```jai
for foo: VALUES { ... }
```

## Loop body insertion

The expanded body becomes code that is part of the loop, rather than the result of an automatic function call. A `for_expansion` macro inserts its loop body with [`#insert body;`](Specification-insert-and-body-text#insert).<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

```jai
#insert body;
```

A [`for`](Specification-for-loops-and-for_expansion#loop-form) loop over a custom type is turned directly into the expansion, with no scope placed around the call. The expansion may also choose different generated code at compile time from a value passed to it. A for expansion copies the array when it is called.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

## Named iteration variables

A for expansion renames declarations named [`it`](Specification-for-loops-and-for_expansion#names-and-direction) or `it_index` so that they correspond to the loop variables. Names such as `it` and `it_index` exist at the expansion site, and outside the expansion they are not known by those names unless the backtick notation is used. An expansion may also rename a variable introduced by its own declaration.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

The compiler still accepts the backtick form alongside the form that uses `Scope` parameters. An expansion can define `it` and `it_index` before a [`while`](Specification-Control-flow#while-loops) loop and use them in the loop body.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

```jai
it := (slot & bit) != 0;
it_index := base_index + i;
#insert body;
```

## Loop controls

Code in a `for_expansion` that contains no loop and does not map the loop controls can cause an infinite loop. Replacements for loop controls are passed to [`#insert`](Specification-insert-and-body-text#insert) as named arguments, written in parentheses before the code value.<sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup>

```jai
#insert (break = {break bucket;}, remove = {bucket.occupied[i]=false; bucket.count-=1;}) body;
```

## Joint children

A for expansion can iterate over the children of a joint with `:children`, naming the child and its index as [`it`](Specification-for-loops-and-for_expansion#names-and-direction) and `it_index`. Iteration over joint children advances through the child chain by a deferred assignment, and `it_index` is incremented once for each child.<sup>[\[28\]](#ref-28)</sup>

```jai
defer current = current.next_sibling;
defer it_index += 1;
```

## Iterator blocks and scope

Each [`for`](Specification-for-loops-and-for_expansion#loop-form) loop has an iterator block. Iterator declarations are added to that block only when the compiler enters the typer, and a macro-expanded loop can keep vestigial iterator declarations that are not added to any scope. Iterator declarations in a `for` loop live in a scope between the body scope and the parent scope. The body of a for expansion is not pushed as the parent of the iterator block.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

A for-loop expansion can lift the iterator and index variables into the parent scope, so the outer loop can access them. Nested `for` macro index iterators shadow outer iterators because they sit at different scope levels.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup>

## Custom iterators

A custom iterator is a set of user-defined functions that create an iterator, advance it, and retrieve its current value. A custom iterator can replace the default iterator that a [`for`](Specification-for-loops-and-for_expansion#loop-form) loop uses. A custom iterator can be implemented by wrapping a data structure in a polymorphic struct that points to it and supplies a different iterator.<sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup>

When a `for` loop iterates over a struct with a custom iterator, the compiler inserts a preamble that calls `iterator_make`. The loop condition calls `iterator_get_value` and breaks when the value is invalid. How a collection handles modifications made during iteration is determined by the iterator implementation.<sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup>

## Errors

If no expansion is defined for the iterated value, the compiler reports an error. A type restriction applied to a source type that is not a struct is an error. The compiler reports an error when an iterator declaration is not tied to a statement.<sup>[\[4\]](#ref-4)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

If a call to `iterator_next` matches none of the available overloads, the compiler reports that no possible overload matches. If it resolves to an overload for a different iterator type, the compiler reports a type mismatch.<sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

## See also

- [Control flow](Specification-Control-flow)
- [for loops and for_expansion](Specification-for-loops-and-for_expansion)
- [defer](Specification-defer)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Programming Language Q\&A, December 2022 (Jonathan Blow, 2022), at 1:31:41](https://www.youtube.com/watch?v=OAIqCpqszVw&t=5501s)
2. <a id="ref-2"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:38:04](https://www.youtube.com/watch?v=D6ajlE5J5aE&t=16684s)
3. <a id="ref-3"></a>[Automatic error handling with crazy Jai metaprogramming (Valigo, 2025), at 1:34:40](https://www.youtube.com/watch?v=9k8m5KSc_yE&t=5680s)
4. <a id="ref-4"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:44:06](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=9846s)
5. <a id="ref-5"></a>[Compiler Q\&A: Macros and Iteration (Jonathan Blow, 2019), at 0:54:55](https://www.youtube.com/watch?v=6qkL_DmHOuo&t=3295s)
6. <a id="ref-6"></a>[Crank Session: Implementing Bit Intrinsics (UNOFFICIAL Jonathan Blow stream archive, 2021), at 6:00:12](https://www.youtube.com/watch?v=ln-mbzqJxm0&t=21612s)
7. <a id="ref-7"></a>[Compiler Demo: Macros and Iteration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:59:49](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=7189s)
8. <a id="ref-8"></a>[Compiler Q\&A: Macros and Iteration (Jonathan Blow, 2019), at 0:37:09](https://www.youtube.com/watch?v=6qkL_DmHOuo&t=2229s)
9. <a id="ref-9"></a>[The Joy of Programming in Jai - Part 9: Macros \& Iteration (Nuno Afonso, 2020), at 0:11:48](https://www.youtube.com/watch?v=uZuEmv_YDgk&t=708s)
10. <a id="ref-10"></a>[update for big jai beta \<version\> (Kevin Watters, 2026)](https://github.com/kevinw/peel/commit/c94c182cff8c36f127ec5371050f993b85e91075)
11. <a id="ref-11"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:13:52](https://www.youtube.com/watch?v=D6ajlE5J5aE&t=15232s)
12. <a id="ref-12"></a>[shadowcurse/tempest, src/main.jai:760](https://github.com/shadowcurse/tempest/blob/60bbbd539c8acfdea2f4b112800df76527e220c0/src/main.jai#L760)
13. <a id="ref-13"></a>[Custom Hot Reloading in Jai (Tsoding Daily, 2022), at 1:04:12](https://www.youtube.com/watch?v=tPUXbxH2AFA&t=3852s)
14. <a id="ref-14"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:24:39](https://www.youtube.com/watch?v=o2CilboGtXs&t=5079s)
15. <a id="ref-15"></a>[Focus: A simple and fast text editor written in Jai (ReleaseCandidat, 2023)](https://news.ycombinator.com/item?id=37369114)
16. <a id="ref-16"></a>[Programming: Compiler Bugs then Maybe Game Shadow Mapping Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 4:12:02](https://www.youtube.com/watch?v=KCwOHX0W0JM&t=15122s)
17. <a id="ref-17"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:03:14](https://www.youtube.com/watch?v=16F0PAWNVxo&t=10994s)
18. <a id="ref-18"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:10:52](https://www.youtube.com/watch?v=16F0PAWNVxo&t=4252s)
19. <a id="ref-19"></a>[The Joy of Programming in Jai - Part 9: Macros \& Iteration (Nuno Afonso, 2020), at 0:17:02](https://www.youtube.com/watch?v=uZuEmv_YDgk&t=1022s)
20. <a id="ref-20"></a>[Metaprogramming: SOA Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:58:54](https://www.youtube.com/watch?v=NUjsvUaB9jo&t=10734s)
21. <a id="ref-21"></a>[Highlight: Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:38:14](https://www.youtube.com/watch?v=cOoOuIsVGsk&t=2294s)
22. <a id="ref-22"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:40:21](https://www.youtube.com/watch?v=0JNYCWXvl3Y&t=9621s)
23. <a id="ref-23"></a>[Compiler Q\&A: Macros and Iteration (Jonathan Blow, 2019), at 0:24:17](https://www.youtube.com/watch?v=6qkL_DmHOuo&t=1457s)
24. <a id="ref-24"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:37:57](https://www.youtube.com/watch?v=0JNYCWXvl3Y&t=9477s)
25. <a id="ref-25"></a>[Support Jai \<version\> first-class scopes (Grant Horner, 2026)](https://github.com/hgranthorner/Jails/commit/9968fed5c737ce85edf5bc36a1f3899e6bf3b1f0)
26. <a id="ref-26"></a>[Harvey Dent, can we trust him? (8) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:05:25](https://www.youtube.com/watch?v=0dnr6IbeGZE&t=7525s)
27. <a id="ref-27"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 5:09:47](https://www.youtube.com/watch?v=16F0PAWNVxo&t=18587s)
28. <a id="ref-28"></a>[Value go brrrrrrr (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:20:42](https://www.youtube.com/watch?v=4MBXWFfGYpo&t=4842s)
29. <a id="ref-29"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:49:44](https://www.youtube.com/watch?v=D6ajlE5J5aE&t=6584s)
30. <a id="ref-30"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:51:23](https://www.youtube.com/watch?v=16F0PAWNVxo&t=6683s)
31. <a id="ref-31"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:50:14](https://www.youtube.com/watch?v=16F0PAWNVxo&t=6614s)
32. <a id="ref-32"></a>[Game Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:47:57](https://www.youtube.com/watch?v=cRzJ6JkdGqs&t=6477s)
33. <a id="ref-33"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:33:35](https://www.youtube.com/watch?v=D6ajlE5J5aE&t=9215s)
34. <a id="ref-34"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:54:06](https://www.youtube.com/watch?v=o2CilboGtXs&t=6846s)
35. <a id="ref-35"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:26:51](https://www.youtube.com/watch?v=16F0PAWNVxo&t=8811s)
36. <a id="ref-36"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:05:53](https://www.youtube.com/watch?v=16F0PAWNVxo&t=353s)
37. <a id="ref-37"></a>[Programming: Ocean Antics (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:15:49](https://www.youtube.com/watch?v=0lzLYyagy20&t=949s)
38. <a id="ref-38"></a>[Q\&A: Iterators, (Overloading x Polymorphism) (Jonathan Blow, 2016), at 0:14:29](https://www.youtube.com/watch?v=a2f-TRdlWHY&t=869s)
39. <a id="ref-39"></a>[Working on that compiler stuff. (3) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:29:34](https://www.youtube.com/watch?v=ZNIF_QEgjaQ&t=1774s)
40. <a id="ref-40"></a>[Q\&A: Iterators, (Overloading x Polymorphism) (Jonathan Blow, 2016), at 0:33:29](https://www.youtube.com/watch?v=a2f-TRdlWHY&t=2009s)
41. <a id="ref-41"></a>[Automatic error handling with crazy Jai metaprogramming (Valigo, 2025), at 0:29:12](https://www.youtube.com/watch?v=9k8m5KSc_yE&t=1752s)
42. <a id="ref-42"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:15:36](https://www.youtube.com/watch?v=mt6es5EcXTc&t=4536s)
43. <a id="ref-43"></a>[Q\&A: Iterators, (Overloading x Polymorphism) (Jonathan Blow, 2016), at 0:28:11](https://www.youtube.com/watch?v=a2f-TRdlWHY&t=1691s)
44. <a id="ref-44"></a>[Q\&A: Iterators, (Overloading x Polymorphism) (Jonathan Blow, 2016), at 0:27:36](https://www.youtube.com/watch?v=a2f-TRdlWHY&t=1656s)

---

Source: [`docs/spec/statements/for-expansion.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/statements/for-expansion.md), published with its references linked.
