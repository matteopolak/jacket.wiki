[Specification](Specification) › [Types](Specification#types) › Pointers

Pointers, dereferencing, relative pointers and null.

## Pointer types

The `*` symbol is placed in front of the pointed-to type to form a pointer type. Declaring such a pointer type does not require knowing the size of the type it points to. A pointer type can be built on a type that is fixed at compile time. The example declares `manager` as a variable of pointer type to `Entity_Manager`.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

```jai
manager: *Entity_Manager
```

Every pointer occupies 8 bytes. A void pointer accepts any other pointer through an implicit conversion, so assigning one to it needs no explicit cast.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Addresses and parameters

Jai uses one symbol for both pointers and taking addresses. Taking a pointer to a value allows code to modify the value through it, while otherwise the code works on a copy.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

Calls must supply a pointer for every parameter declared with a pointer type. Passing a pointer lets the callee change the value it refers to. A parameter that lets a procedure alter an array's contents takes the form of a fixed-size array reached through a pointer.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

## Dereferencing

The postfix `.*` operator dereferences a pointer (`*x` takes an address, and `<<p` is a deprecated older spelling of `p.*`). Placing a dereference on the left of an assignment stores into the pointed-to value. The example below reads the value through `value_pointer`, replaces a negative value with zero, and writes the result back through the same pointer.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

```jai
value := value_pointer.*;
if value < 0 value = 0;
value_pointer.* = value;
```

## Implicit dereference

An implicit dereference is associated with a call to a function whose parameter is automatically dereferenced. In an assignment, an implicit dereference takes the form of an implicit cast combined with a pointer-dereference operation. An expression of type `u8` used where `[] u8` is expected is reported as a mismatch in levels of indirection. Only structs are auto-dereferenced.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

## Pointer arithmetic

Subtracting one pointer from another may produce an integer giving the distance between them. The `+=` operator can be applied to `cursor.data`, as the example below shows.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

```jai
cursor.data += one
```

## Constant pointers

A pointer counts as known at compile time if its value is fixed at that point, or if the linker will later rewrite it. Adding a constant to a pointer, or subtracting one, produces a constant. An offset added to a constant pointer may still keep that pointer known during compilation. Casting a constant pointer to another pointer type keeps the result constant.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

Dereferencing a constant pointer does not produce a constant. The result of subtracting one pointer from another is not constant either.<sup>[\[21\]](#ref-21)</sup>

## Ownership

The ownership mark is not part of the language: `*!` is rejected. It was an early design idea in which a pointer carrying an exclamation mark denotes ownership and the compiler can find some ownership errors statically. Jai has no smart pointer types.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

## Relative pointers

jaic does not implement relative pointers yet: `*~` is rejected by the parser, so the rules below describe Jai but are not checked by the spec tests.

### Representation

A relative pointer holds a signed integer offset, measured from the address of the pointer's own storage, to its target. Because the offset is signed, the target can lie before or after the pointer. Its stored form is an integer, so no fix-up is needed once the data has been loaded or sent. No value that lacks a memory location can be a relative pointer.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

### Range

Writing `*~$32` before the pointed-to type makes the offset a signed 32-bit value. With that offset, the target can lie up to 2GB before or after the pointer's storage location, and a signed 16-bit offset reaches 32767 bytes in either direction.<sup>[\[31\]](#ref-31)</sup><sup>[\[27\]](#ref-27)</sup>

```jai
p: *~$32 float;
```

### Dereference and casts

The result of dereferencing a relative pointer is the value it targets. A relative pointer kept in a struct yields a non-relative pointer when dereferenced. Relative pointers are unavailable for fixed arrays. A relative pointer cast to a pointer to `float` yields the value a full-size pointer would give. Taking the address of `p` with `*` and casting it to `*s32` exposes the stored integer.<sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[28\]](#ref-28)</sup>

```jai
spy := cast(*s32) *p;
```

### Overflow

At present, assigning through a relative pointer is not checked for overflow. An out-of-range assignment can go unnoticed, and its effect surfaces only when a later read occurs.<sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

### Null

A relative pointer whose stored integer is zero points at null. Printing a relative pointer gives the same output as printing an ordinary pointer, and printing a null relative pointer prints `null`.<sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

## Relative strings

A string or an array may use a relative representation when it contains pointers. A full-sized string can be turned into a relative string and returned to full size. A relative string converts implicitly to an absolute string, as the example below shows.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

```jai
s: string = holder.names[2];
```

## See also

- [Types](Specification-Types)
- [Arrays and slices](Specification-Arrays-and-slices)
- [Strings](Specification-Strings)
- [Enums](Specification-Enums)
- [Unions and tagged unions](Specification-Unions-and-tagged-unions)
- [Casts and conversions](Specification-Casts-and-conversions)
- [Type inference](Specification-Type-inference)
- [Type information and reflection](Specification-Type-information-and-reflection)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Mirror Beam Stream (and maybe pizza) (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:59:26](https://www.youtube.com/watch?v=aHyxcGo-Ipw&t=7166s)
2. <a id="ref-2"></a>[Working on that compiler stuff. (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:39:50](https://www.youtube.com/watch?v=ZjWx6HoFcos&t=5990s)
3. <a id="ref-3"></a>[Compiler Demo Small Features + Improvements (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:49:20](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=2960s)
4. <a id="ref-4"></a>[Programming: Oceananigans (8) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:15:13](https://www.youtube.com/watch?v=wgBubNXQlZw&t=4513s)
5. <a id="ref-5"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:48:02](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=2882s)
6. <a id="ref-6"></a>[PONG from scratch in JAI #1 (AndreHerman, 2026), at 1:02:52](https://www.youtube.com/watch?v=LZ0GZU7mcwc&t=3772s)
7. <a id="ref-7"></a>[Drilling Holes in the Ocean (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:18:07](https://www.youtube.com/watch?v=Ovan3HbYuW8&t=4687s)
8. <a id="ref-8"></a>[PONG from scratch in JAI - #2 and final (AndreHerman, 2026), at 0:53:18](https://www.youtube.com/watch?v=iLemkiSEyhU&t=3198s)
9. <a id="ref-9"></a>[PONG from scratch in JAI - #2 and final (AndreHerman, 2026), at 0:53:10](https://www.youtube.com/watch?v=iLemkiSEyhU&t=3190s)
10. <a id="ref-10"></a>[Random: Compile-time Bindings Generator (in Jai + Go) (Judah, 2024), at 0:05:24](https://www.youtube.com/watch?v=q5k4ZGFBbxw&t=324s)
11. <a id="ref-11"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:30:41](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1841s)
12. <a id="ref-12"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 0:22:16](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=1336s)
13. <a id="ref-13"></a>[Improving Invaders (part 1) (Jonathan Blow, 2023), at 1:04:51](https://www.youtube.com/watch?v=As5XL0C4rR4&t=3891s)
14. <a id="ref-14"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 1:14:30](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=4470s)
15. <a id="ref-15"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 0:22:10](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=1330s)
16. <a id="ref-16"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:10:02](https://www.youtube.com/watch?v=hx8laU_uyB4&t=15002s)
17. <a id="ref-17"></a>[Improving Invaders (part 3) (Jonathan Blow, 2023), at 0:09:32](https://www.youtube.com/watch?v=sz6M4lZvnEc&t=572s)
18. <a id="ref-18"></a>[Compiler Livestream: Using Metaprogramming to scan for pointer math. (Jonathan Blow, 2020), at 0:16:27](https://www.youtube.com/watch?v=0mQbBayzDPI&t=987s)
19. <a id="ref-19"></a>["The line must be drawn HERE!!" - Jean-Luc Bresenham (5) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:54:12](https://www.youtube.com/watch?v=-ebAElUDnfc&t=17652s)
20. <a id="ref-20"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:18:53](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=26333s)
21. <a id="ref-21"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:39:24](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27564s)
22. <a id="ref-22"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:20:02](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=26402s)
23. <a id="ref-23"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:00:33](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=25233s)
24. <a id="ref-24"></a>[Ideas about a new programming language for games. (Jonathan Blow, 2014), at 0:53:44](https://www.youtube.com/watch?v=TH9VCN6UkyQ&t=3224s)
25. <a id="ref-25"></a>[Ideas about a new programming language for games. (Jonathan Blow, 2014), at 0:53:32](https://www.youtube.com/watch?v=TH9VCN6UkyQ&t=3212s)
26. <a id="ref-26"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 0:41:46](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=2506s)
27. <a id="ref-27"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:33:57](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5637s)
28. <a id="ref-28"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:50:02](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=3002s)
29. <a id="ref-29"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:44:17](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=6257s)
30. <a id="ref-30"></a>[Compiler Debugging and Simplification (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:57:31](https://www.youtube.com/watch?v=OXO5kjwteh8&t=3451s)
31. <a id="ref-31"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:47:01](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=2821s)
32. <a id="ref-32"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:00:30](https://www.youtube.com/watch?v=Hc54pB7IXak&t=7230s)
33. <a id="ref-33"></a>[Jonathan Blow on Why C's Declaration Syntax Is a Mess (Jonathan Blow Clips, 2026), at 0:09:18](https://www.youtube.com/watch?v=RIJtKO8Bywc&t=558s)
34. <a id="ref-34"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:26:19](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=8779s)
35. <a id="ref-35"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:29:37](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5377s)
36. <a id="ref-36"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:06:42](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=7602s)
37. <a id="ref-37"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:07:05](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=7625s)
38. <a id="ref-38"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:13:09](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=4389s)
39. <a id="ref-39"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:47:22](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=2842s)
40. <a id="ref-40"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:34:53](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5693s)
41. <a id="ref-41"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:12:55](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=15175s)
42. <a id="ref-42"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:46:19](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=9979s)

---

Source: [`docs/spec/types/pointers.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/types/pointers.md), published with its references linked.
