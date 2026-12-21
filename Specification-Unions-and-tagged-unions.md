[Specification](Specification) › [Types](Specification#types) › Unions and tagged unions

Union and tagged-union declarations and use.

## Declaration

A union is declared with the keyword `union` where a struct declaration would use [`struct`](Specification-Structs#declaration). A union declaration may appear inside a procedure or at top level. Anonymous unions are supported, and a union may contain anonymous structs, including nested ones.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Memory layout

The fields of a union share memory, so only one of them is active at a time. A struct, by contrast, holds all of its fields at the same time. Local variables of union type overlap one another. An empty union has a size of 4.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

Offset union notation restarts the layout at the member it specifies. When a struct contains a union value, copying the struct copies the whole union.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Initialization

### Constructors and initializer lists

A union can have a constructor, and that constructor can initialize one of the union's members. The inferred type of the constructor's `x` parameter is a pointer to the union type. An initializer list for a union must contain exactly one member, and that member sets the first non-static data member of the union.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

### Unioned arrays

For unioned arrays, the compiler emits an extra overwrite. The compiler also initializes every specified member, even if an array-like member overlaps smaller ones, so storage shared by them may be initialized more than once.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

## Tagged unions

A tagged union is represented as a struct, and its tag value is not part of the struct's type. Code must explicitly switch on the tag to tell the variants apart. Tagged union bindings are exported.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

### Tags and literals

Each tag in a tagged union literal is resolved at compile time, which lets the compiler pick the value slot to assign. A literal that names a tag lacking a value slot in the declaration is rejected with an error.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

## Compile-time values

A union returned by compile-time code that holds a pointer forces the compiler to choose between converting that pointer into a runtime pointer and keeping the contents as a plain number. Such a union leaves it unclear how the compiler should read its contents when a compile-time value is converted for runtime storage.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

## See also

- [Types](Specification-Types)
- [Pointers](Specification-Pointers)
- [Arrays and slices](Specification-Arrays-and-slices)
- [Strings](Specification-Strings)
- [Enums](Specification-Enums)
- [Casts and conversions](Specification-Casts-and-conversions)
- [Type inference](Specification-Type-inference)
- [Type information and reflection](Specification-Type-information-and-reflection)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[You finally understand what a pointer is (absolute\_bajoding, 2026), at 0:01:41](https://www.youtube.com/watch?v=FJgQudVsmYg&t=101s)
2. <a id="ref-2"></a>[Learning Jai Programming (Episode 7 – Unions and Enums, 2026), at 0:27:34](https://www.youtube.com/watch?v=WCo58d1ou78&t=1654s)
3. <a id="ref-3"></a>[Compiler Progress Report + Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:52:40](https://www.youtube.com/watch?v=DAZ2naafvB4&t=3160s)
4. <a id="ref-4"></a>[Compiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:22:44](https://www.youtube.com/watch?v=X9VuZATCA5c&t=1364s)
5. <a id="ref-5"></a>[1. Jai Wednesday - Language Basics (UNOFFICIAL Abner Coimbre, 2019), at 0:51:06](https://www.youtube.com/watch?v=Q-nI_tn8b3M&t=3066s)
6. <a id="ref-6"></a>[Learning Jai Programming (Episode 7 – Unions and Enums, 2026), at 0:26:23](https://www.youtube.com/watch?v=WCo58d1ou78&t=1583s)
7. <a id="ref-7"></a>[Learning Jai Programming (Episode 7 – Unions and Enums, 2026), at 0:27:40](https://www.youtube.com/watch?v=WCo58d1ou78&t=1660s)
8. <a id="ref-8"></a>[Compiler Progress Report + Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:52:56](https://www.youtube.com/watch?v=DAZ2naafvB4&t=3176s)
9. <a id="ref-9"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:08:10](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=490s)
10. <a id="ref-10"></a>[Harvey Dent, can we trust him? (12) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:05:24](https://www.youtube.com/watch?v=TamWO0cYRzk&t=3924s)
11. <a id="ref-11"></a>[Debug then maybe Let's Documenting then SHIP \*\*private\*\* beta! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:06:40](https://www.youtube.com/watch?v=itu8DarE5tU&t=7600s)
12. <a id="ref-12"></a>[Demo: enum\_flags, unions, anonymous structs (Jonathan Blow, 2018), at 0:12:51](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=771s)
13. <a id="ref-13"></a>[Compiler Progress Report + Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:51:48](https://www.youtube.com/watch?v=DAZ2naafvB4&t=3108s)
14. <a id="ref-14"></a>[Compiler: Working on Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:20:11](https://www.youtube.com/watch?v=KKrBwpiMyFA&t=1211s)
15. <a id="ref-15"></a>[Debug then maybe Let's Documenting then SHIP \*\*private\*\* beta! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:54:16](https://www.youtube.com/watch?v=itu8DarE5tU&t=10456s)
16. <a id="ref-16"></a>[Programming: Compiler Stuff: struct literals? (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:03:23](https://www.youtube.com/watch?v=CnFF_G8wvjM&t=203s)
17. <a id="ref-17"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:10:20](https://www.youtube.com/watch?v=9nx08aBjG5s&t=7820s)
18. <a id="ref-18"></a>[Compiler for a bit, then game debugging... (UNOFFICIAL Jonathan Blow stream archive, 2026), at 0:41:37](https://www.youtube.com/watch?v=AtR48jdAATE&t=2497s)
19. <a id="ref-19"></a>[Automatic error handling with crazy Jai metaprogramming (Valigo, 2025), at 1:21:33](https://www.youtube.com/watch?v=9k8m5KSc_yE&t=4893s)
20. <a id="ref-20"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 2:35:58](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=9358s)
21. <a id="ref-21"></a>[Compiler for a bit, then game debugging... (UNOFFICIAL Jonathan Blow stream archive, 2026), at 2:16:01](https://www.youtube.com/watch?v=AtR48jdAATE&t=8161s)
22. <a id="ref-22"></a>[Compilerrrrr (UNOFFICIAL Jonathan Blow stream archive, 2026), at 0:39:00](https://www.youtube.com/watch?v=Q8zrLJzo1S0&t=2340s)
23. <a id="ref-23"></a>[Compilerrrrr (UNOFFICIAL Jonathan Blow stream archive, 2026), at 0:34:01](https://www.youtube.com/watch?v=Q8zrLJzo1S0&t=2041s)
24. <a id="ref-24"></a>[Jai bindings generator, episode #69,105 (Raphael Luba, 2026), at 0:36:04](https://www.youtube.com/watch?v=thihT0x7THE&t=2164s)
25. <a id="ref-25"></a>[Jai bindings generator, episode #69,105 (Raphael Luba, 2026), at 0:37:11](https://www.youtube.com/watch?v=thihT0x7THE&t=2231s)

---

Source: [`docs/spec/types/unions.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/types/unions.md), published with its references linked.
