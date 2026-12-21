[Specification](Specification) › [Structs](Specification#structs) › Struct members and access

Members, fields, member access and dereferencing struct pointers.

## Declaration

A member declaration gives the member's name, then a colon, then its type. The line below declares a member named `position` of type `Vector2`.<sup>[\[1\]](#ref-1)</sup>

```jai
position: Vector2
```

A struct may hold members whose types are other structs, and no [`using`](Specification-using#statements) is needed for this. Members are constructed one after another, following their order of appearance in the struct.<sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

## Default values

A struct member, or field, may have a default value, given with `:=` in its declaration. The line below gives the member `first_move` the default value [`true`](Specification-Types#booleans).<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

```jai
first_move := true;
```

Struct bodies may contain assignment statements. An assignment to a member written in a struct body normally runs as code, and it can override that member's default value.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

## Constant members

A constant member takes no storage in a struct instance; its storage is global, so instances do not hold their own copy of it. A struct whose members are all `const` is accepted without an error. Reading a non-constant member through the struct's name, with no instance, is rejected by the compiler; `type_of(Piece.rank)` is allowed because it asks only for the member's type.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

## Memory layout

Members are laid out in memory following the order in which they are declared. Deleting an unused member can break code that depends on how the struct is arranged in memory. A deprecated member stays in the struct and enlarges it when the program runs.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

A member whose size is zero, such as one of type `void` or a `[0]` array, may occupy no bytes. `#overlay(name)` before a member makes it start at the same offset as the member `name`, so the two share storage; the older [`#place`](Specification-Struct-layout-and-data-layout#placement) directive is deprecated in its favor. The line below overlays `mi` on `whole`.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

```jai
#overlay(whole) mi: u16;
```

## Member access

The dot operator reaches members of a struct held through a pointer as well as members of a struct held directly, and pointers to structs are dereferenced automatically. Struct subscripting takes precedence, so `s.a[b]` subscripts the array field `a` of `s`. A struct's type information lists its members, and each can be reached by its index. Fields of a struct can be iterated over. Accessing a member that the type does not define is an error reported by the compiler.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

## Pointers to structs

A pointer member may refer to a struct whose definition is not complete yet, so two structs can point to each other. Compilation of a procedure waits until the compiler has the definitions for the structs behind its pointers. A struct member access is deferred until the definition of that struct is resolved.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

## Using

Applying [`using`](Specification-using#statements) to a substruct member lets that substruct's fields be referred to alongside the other members of the enclosing struct. Jai has no private struct fields as a language feature. A `using` that brings in a member whose name is already in use is a compile-time error. At top-level scope, a struct declared with `using` places its members into that scope, where procedures may read them as globals.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

## See also

- [Structs](Specification-Structs)
- [Struct literals and initialization](Specification-Struct-literals-and-initialization)
- [Struct layout and data layout](Specification-Struct-layout-and-data-layout)
- [Constructors and destructors](Specification-Constructors-and-destructors)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Space invaders from scratch in JAI - part 1 (AndreHerman, 2026), at 0:16:00](https://www.youtube.com/watch?v=EijHr5oLxjI&t=960s)
2. <a id="ref-2"></a>[Compiler programming: Trying to ask where the Visual Studio libraries are stored. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:32:03](https://www.youtube.com/watch?v=10yQSpqYU6o&t=5523s)
3. <a id="ref-3"></a>[Q\&A: Constructors, Destructors (Jonathan Blow, 2017), at 0:18:30](https://www.youtube.com/watch?v=wfG2mCPzIA4&t=1110s)
4. <a id="ref-4"></a>[Compiler Pro Gramming: Fixing problems. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:54:48](https://www.youtube.com/watch?v=OAcE3-LyVBQ&t=14088s)
5. <a id="ref-5"></a>[River Diversion stuff (hope I don't get raided by EPA agent Walter Peck) (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:50:04](https://www.youtube.com/watch?v=Dqb2nOGsljw&t=3004s)
6. <a id="ref-6"></a>[Programming: Oceananigans (8) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:16:29](https://www.youtube.com/watch?v=wgBubNXQlZw&t=4589s)
7. <a id="ref-7"></a>[Compiler Programming (6) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:09:26](https://www.youtube.com/watch?v=X6JC3JC8dyQ&t=4166s)
8. <a id="ref-8"></a>[Compiler: Big Structural Changes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:24:01](https://www.youtube.com/watch?v=1PhTtrRfnW8&t=1441s)
9. <a id="ref-9"></a>[Learning ADTs in Clojure transpiled to WASM on AWS Lambda. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:41:25](https://www.youtube.com/watch?v=LiraiTbXTPE&t=6085s)
10. <a id="ref-10"></a>[Demo: Structs with Parameters (Jonathan Blow, 2016), at 0:53:11](https://www.youtube.com/watch?v=2IBr0XZOPsk&t=3191s)
11. <a id="ref-11"></a>[Super Stream Sunday: Compiler Debugging (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:53:54](https://www.youtube.com/watch?v=r36pSmvIIfE&t=3234s)
12. <a id="ref-12"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:17:11](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=8231s)
13. <a id="ref-13"></a>[Compiler Restructuration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:15:03](https://www.youtube.com/watch?v=b7L-TGEosZ8&t=903s)
14. <a id="ref-14"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 8:40:08](https://www.youtube.com/watch?v=RWQhXr24vr8&t=31208s)
15. <a id="ref-15"></a>[Game Development To Do List: Infinity Minus Two War (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:28:01](https://www.youtube.com/watch?v=YzdQge3BG08&t=8881s)
16. <a id="ref-16"></a>[Jonathan Blow posts 208770 (Jonathan\_Blow, 2026)](https://x.com/Jonathan_Blow/status/2087703915341176917)
17. <a id="ref-17"></a>[Jai game tools programming, Windows edition \[took a massive W\] (Valigo, 2025), at 5:28:37](https://www.youtube.com/watch?v=GOVgPaLyHE0&t=19717s)
18. <a id="ref-18"></a>[ChowDSP Coding LIvestream #9 (Jai and Real-Time Contexts) (The Audio Programmer, 2023), at 1:23:26](https://www.youtube.com/watch?v=5lMzqgrzOpw&t=5006s)
19. <a id="ref-19"></a>[We have been kicking compiler butt; let's do a little more ... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:22:06](https://www.youtube.com/watch?v=aD9gdTr98YU&t=1326s)
20. <a id="ref-20"></a>[Discussion with Casey Muratori about how easy precedence is... (Jonathan Blow, 2024), at 0:55:35](https://www.youtube.com/watch?v=fIPO4G42wYE&t=3335s)
21. <a id="ref-21"></a>[Jonathan Blow posts 119127 (Jonathan\_Blow, 2019)](https://x.com/Jonathan_Blow/status/1191276319297830913)
22. <a id="ref-22"></a>[Juicing... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:07:58](https://www.youtube.com/watch?v=QIaVIYaxTbA&t=14878s)
23. <a id="ref-23"></a>[Treemap Viewer, part 3 (Jonathan Blow, 2023), at 0:01:41](https://www.youtube.com/watch?v=DN6kY5iH8ys&t=101s)
24. <a id="ref-24"></a>[Delivering Value to the People (also tea) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:37:46](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=2266s)
25. <a id="ref-25"></a>[Livestream: Compiler Debugging (Jonathan Blow, 2017), at 0:22:06](https://www.youtube.com/watch?v=qxFXX4prrYk&t=1326s)
26. <a id="ref-26"></a>[Q\&A: Temporary Storage, Expandable Context, Placeholders (Jonathan Blow, 2017), at 0:11:20](https://www.youtube.com/watch?v=FCbUV8oSDgI&t=680s)
27. <a id="ref-27"></a>[double tap EZ clap (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:54:05](https://www.youtube.com/watch?v=sNjQtMURp7g&t=6845s)
28. <a id="ref-28"></a>[double tap EZ clap (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:57:23](https://www.youtube.com/watch?v=sNjQtMURp7g&t=7043s)
29. <a id="ref-29"></a>[Game Engine Programming: Compile-Time Checks in user code #programming #gamedev (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:21:54](https://www.youtube.com/watch?v=VUvYxlHDWV0&t=1314s)
30. <a id="ref-30"></a>[Finishing + Documenting Compiler Stuff in a Starbucks, Yay (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:13:30](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=11610s)

---

Source: [`docs/spec/structs/struct-members.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/structs/struct-members.md), published with its references linked.
