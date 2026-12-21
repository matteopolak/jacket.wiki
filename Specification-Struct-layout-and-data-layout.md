[Specification](Specification) › [Structs](Specification#structs) › Struct layout and data layout

Alignment, padding, packing, size, placement, SOA and bitfields.

## Field order

Jai does not optimize struct layout. The compiler may insert padding between fields but does not reorder them, so the declared field order is the memory order. The order of members can affect alignment.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Padding and alignment

Structs are padded so that their fields are aligned. The padding is C-style, so a field can occupy existing padding without increasing the size of the struct. Compiler directives can control struct padding and alignment manually.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

## Size

The byte size of a struct counts the storage for every member plus any padding between members. The target platform does not determine that size. A struct cannot be sized until the types of all its members are known, and the compiler derives the size from those member types.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

## Placement

`#place` places a struct field at a specified storage location, and it can also place a contained struct.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

```jai
#place _11; floats: [9]
```

A `#place a` directive within a struct makes the following declaration overlap the storage starting at member `a`, which gives a second view of that same storage.<sup>[\[15\]](#ref-15)</sup>

jaic still accepts `#place` but warns that it is deprecated. The current spelling is `#overlay(a)` written before the member that shares the storage, as in `#overlay(_11) floats: [9] float;`.

## Packing and bit fields

Smaller member types are not packed together. Bit fields in the C style are absent from the language.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

## Internal and exposed layout

The compiler keeps an internal layout for struct values and converts between it and a separately defined layout that the language exposes. The offsets of struct fields must match the offsets that type info reports.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

## Struct of arrays

The language has no built-in struct-of-arrays or array-of-structs layout, because the original SOA/AOS feature was removed.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## See also

- [Structs](Specification-Structs)
- [Struct members and access](Specification-Struct-members-and-access)
- [Struct literals and initialization](Specification-Struct-literals-and-initialization)
- [Constructors and destructors](Specification-Constructors-and-destructors)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Q\&A for Iteration and arrays, uninitialized values, enums (Jonathan Blow, 2014), at 0:18:30](https://www.youtube.com/watch?v=K45J_9jns7w&t=1110s)
2. <a id="ref-2"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 2:38:23](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=9503s)
3. <a id="ref-3"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 6:26:08](https://www.youtube.com/watch?v=RWQhXr24vr8&t=23168s)
4. <a id="ref-4"></a>[Compiler: Let's Documenting! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:24:37](https://www.youtube.com/watch?v=cmvLQWdukh0&t=1477s)
5. <a id="ref-5"></a>[Game Engine Programming Animation Improvements (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:30:11](https://www.youtube.com/watch?v=qdFzCKriWuM&t=1811s)
6. <a id="ref-6"></a>[Do we even need Garbage Collector anymore? (Tsoding Daily, 2023), at 1:30:08](https://www.youtube.com/watch?v=UYLHA_Ey8Ys&t=5408s)
7. <a id="ref-7"></a>[New Rewind UI (streaming as long as it takes to get it done) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:05:34](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=11134s)
8. <a id="ref-8"></a>[Compiler: Let's Documenting! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:31:14](https://www.youtube.com/watch?v=cmvLQWdukh0&t=5474s)
9. <a id="ref-9"></a>[Compiler: Let's Documenting! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:29:42](https://www.youtube.com/watch?v=cmvLQWdukh0&t=5382s)
10. <a id="ref-10"></a>[Compiler: Let's Documenting! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:30:07](https://www.youtube.com/watch?v=cmvLQWdukh0&t=5407s)
11. <a id="ref-11"></a>[Working on that compiler stuff. (3) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:42:16](https://www.youtube.com/watch?v=ZNIF_QEgjaQ&t=13336s)
12. <a id="ref-12"></a>[Compiler Work. (sorry for fake news, marathon is Sunday, not today). (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:30:51](https://www.youtube.com/watch?v=juXdhS_erNQ&t=12651s)
13. <a id="ref-13"></a>[Treemap Viewer, part 3 (Jonathan Blow, 2023), at 3:33:05](https://www.youtube.com/watch?v=DN6kY5iH8ys&t=12785s)
14. <a id="ref-14"></a>[Let's experiment with the most scary TeaRunners flavors in my backlog. (Also, Bananas: Resurrections (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:29:02](https://www.youtube.com/watch?v=rau24i4w0V4&t=1742s)
15. <a id="ref-15"></a>[r/Jai threads (Limeox, 2023)](https://www.reddit.com/r/Jai/comments/18cv6ed/im_porting_a_piece_of_code_that_was_written_in/kcdcdrs/)
16. <a id="ref-16"></a>[Q\&A for Iteration and arrays, uninitialized values, enums (Jonathan Blow, 2014), at 0:18:43](https://www.youtube.com/watch?v=K45J_9jns7w&t=1123s)
17. <a id="ref-17"></a>[r/Jai threads (Dancymcgee, 2026)](https://www.reddit.com/r/Jai/comments/1s4srr8/does_jai_have_anything_like_bit_fields_or_bit_sets/ocqemk0/)
18. <a id="ref-18"></a>[Value. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:04:12](https://www.youtube.com/watch?v=tP3T5cJ8Jo4&t=3852s)
19. <a id="ref-19"></a>[Compiler: Big Structural Changes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:03:11](https://www.youtube.com/watch?v=1PhTtrRfnW8&t=7391s)
20. <a id="ref-20"></a>[We have been kicking compiler butt; let's do a little more ... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:23:14](https://www.youtube.com/watch?v=aD9gdTr98YU&t=1394s)
21. <a id="ref-21"></a>[Documentholio (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:38:37](https://www.youtube.com/watch?v=f9VZpoRsq_Q&t=5917s)

---

Source: [`docs/spec/structs/struct-layout.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/structs/struct-layout.md), published with its references linked.
