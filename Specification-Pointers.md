[Specification](Specification) › [Types](Specification#types) › Pointers

Pointers, dereferencing, relative pointers and null.

## Pointer types

The `*` symbol precedes the pointed-to type in a pointer type. A pointer type may be formed from a type known during compilation. Declaring a pointer type does not require the size of the pointed-to type, and pointers in Jai occupy 8 bytes. The declaration below gives `manager` the type `*Entity_Manager`.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

```jai
manager: *Entity_Manager
```

## Address-taking and dereference

Jai uses the `*` symbol for both pointer types and address-taking. Taking a pointer to a value lets code change the pointed-to value, and otherwise the code works on a copy of the value.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

The `*` operator applied to a pointer yields the value at the location the pointer refers to, and an explicit dereference is a unary operator. Writing `*value_pointer` on the left of an assignment stores into that location.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

```jai
value := *value_pointer;
if value < 0 value = 0;
*value_pointer = value;
```

## Null

A struct declared without a value gives each of its pointer members the value null. An empty array literal has a count of 0, and its data pointer is null.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

Setting a `*s64` variable to `null` clears it. An [`if`](Specification-Control-flow#if-statements) condition can test a pointer against `null` with `==`, and an assertion using `!=` passes for any pointer that is not `null`.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

```jai
if window == null {
```

## Passing pointers to functions

When a parameter has a pointer type, the argument at the call site must be a pointer. A pointer parameter lets the callee change the state it receives, because writing through the pointer changes the original value. To let a callee alter an array, the parameter has a pointer type that refers to a fixed-size array.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## Implicit dereference and casts

Only struct types are auto-dereferenced. Pointers to strings and arrays are not auto-dereferenced.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

Calling a function with a parameter that is dereferenced automatically is an implicit dereference. A void pointer performs implicit casts on pointers of other types. Using an expression of type `u8` where `[] u8` is expected is an error, which the compiler reports as a mismatch in levels of indirection.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

## Constant pointers

A pointer is treated as known at compile time if its value is fixed by then, or if the linker fills it in later. Casting a constant pointer to another pointer type keeps it constant. Reading the value a constant pointer refers to gives a non-constant result.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

## Pointer arithmetic

Adding a constant to a pointer, or subtracting one, produces a constant. The result of pointer subtraction does not count as a constant. Subtracting pointers may give an integer expressing how far apart they are. The `+=` operator can increment `cursor.data`.<sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

```jai
cursor.data += one
```

## Relative pointers

### Declaration and storage

A relative pointer holds a signed integer that measures the distance from its own storage location to its target, so the target can lie before or after the pointer. Because the stored value is an integer, loading or transmitting data containing it requires no fixup. The `*~` form is followed by the offset type and then the pointed-to type, and `*~$32` makes the offset an `s32`. The declaration below gives `p` a relative pointer to `float`.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

```jai
p: *~$32 float;
```

### Range

With a signed 32-bit offset, a relative pointer reaches 2GB in either direction from its storage location. With a signed 16-bit offset, it reaches 32767 bytes in either direction.<sup>[\[31\]](#ref-31)</sup><sup>[\[33\]](#ref-33)</sup>

### Assignment

Assignments to a relative pointer are not checked for overflow. An out-of-range assignment can fail silently, and the fault is noticed only on a later read of the value.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup>

### Null values

A relative pointer whose stored integer is zero points at null. A relative pointer prints the same way a non-relative pointer does, and printing a null relative pointer shows `null`.<sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

```jai
p: *~$32 float = null;
print("p is %\n", p);
```

### Dereference and casts

Dereferencing a relative pointer gives access to the value it targets, and dereferencing one held as a struct member produces a non-relative pointer. A relative pointer converted to a float pointer gives the same value a full-size pointer would give. Applying `*` to `p` and casting the result to `*s32` exposes the integer that `p` stores.<sup>[\[32\]](#ref-32)</sup><sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup><sup>[\[29\]](#ref-29)</sup>

```jai
spy := cast(*s32) *p;
```

### Restrictions

Relative pointers cannot be used with fixed arrays. A value that has no memory location cannot be a relative pointer.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup>

## Relative strings

A string or array may take a relative representation when it holds pointers. A string whose type is not marked as relative is treated as an ordinary string. A cast converts a full-sized string to a relative string, and the reverse cast is supported. A relative string converts implicitly to an absolute string.<sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup>

```jai
s: string = holder.names[2];
```

## Smart pointers

Jai has no smart pointer types. It also provides no automatic error handling, so the programmer remains responsible for those concerns.<sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup>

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
2. <a id="ref-2"></a>[Compiler Demo Small Features + Improvements (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:49:20](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=2960s)
3. <a id="ref-3"></a>[Working on that compiler stuff. (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:39:50](https://www.youtube.com/watch?v=ZjWx6HoFcos&t=5990s)
4. <a id="ref-4"></a>[Jai compiler: figuring out the WASM situation #4. (Raphael Luba, 2023), at 1:45:18](https://www.youtube.com/watch?v=JfadhZh_gE8&t=6318s)
5. <a id="ref-5"></a>[PONG from scratch in JAI #1 (AndreHerman, 2026), at 1:02:52](https://www.youtube.com/watch?v=LZ0GZU7mcwc&t=3772s)
6. <a id="ref-6"></a>[Drilling Holes in the Ocean (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:18:07](https://www.youtube.com/watch?v=Ovan3HbYuW8&t=4687s)
7. <a id="ref-7"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:30:41](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1841s)
8. <a id="ref-8"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 0:22:16](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=1336s)
9. <a id="ref-9"></a>[Improving Invaders (part 1) (Jonathan Blow, 2023), at 1:04:51](https://www.youtube.com/watch?v=As5XL0C4rR4&t=3891s)
10. <a id="ref-10"></a>[ivo-balbaert/the\_way\_to\_jai, examples/17/17.16\_recursive\_this.jai:15](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/17/17.16_recursive_this.jai#L15)
11. <a id="ref-11"></a>[ivo-balbaert/the\_way\_to\_jai, examples/18/18.1\_array\_literals.jai:38](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/18/18.1_array_literals.jai#L38)
12. <a id="ref-12"></a>[ivo-balbaert/the\_way\_to\_jai, examples/11/11.4\_memory.jai:23](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/11/11.4_memory.jai#L23)
13. <a id="ref-13"></a>[ivo-balbaert/the\_way\_to\_jai, examples/33/33.5\_gl\_sdl.jai:15](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/33/33.5_gl_sdl.jai#L15)
14. <a id="ref-14"></a>[ivo-balbaert/the\_way\_to\_jai, examples/33/33.8\_load\_font.jai:10](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/33/33.8_load_font.jai#L10)
15. <a id="ref-15"></a>[PONG from scratch in JAI - #2 and final (AndreHerman, 2026), at 0:53:18](https://www.youtube.com/watch?v=iLemkiSEyhU&t=3198s)
16. <a id="ref-16"></a>[Space invaders from scratch in JAI - part 1 (AndreHerman, 2026), at 0:22:08](https://www.youtube.com/watch?v=EijHr5oLxjI&t=1328s)
17. <a id="ref-17"></a>[PONG from scratch in JAI - #2 and final (AndreHerman, 2026), at 0:53:10](https://www.youtube.com/watch?v=iLemkiSEyhU&t=3190s)
18. <a id="ref-18"></a>[Random: Compile-time Bindings Generator (in Jai + Go) (Judah, 2024), at 0:05:24](https://www.youtube.com/watch?v=q5k4ZGFBbxw&t=324s)
19. <a id="ref-19"></a>[Improving Invaders (part 3) (Jonathan Blow, 2023), at 0:09:32](https://www.youtube.com/watch?v=sz6M4lZvnEc&t=572s)
20. <a id="ref-20"></a>[We have been kicking compiler butt; let's do a little more ... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:22:39](https://www.youtube.com/watch?v=aD9gdTr98YU&t=1359s)
21. <a id="ref-21"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 1:14:30](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=4470s)
22. <a id="ref-22"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:48:02](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=2882s)
23. <a id="ref-23"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:10:02](https://www.youtube.com/watch?v=hx8laU_uyB4&t=15002s)
24. <a id="ref-24"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:18:53](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=26333s)
25. <a id="ref-25"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:00:33](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=25233s)
26. <a id="ref-26"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:39:24](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27564s)
27. <a id="ref-27"></a>[Compiler Livestream: Using Metaprogramming to scan for pointer math. (Jonathan Blow, 2020), at 0:16:27](https://www.youtube.com/watch?v=0mQbBayzDPI&t=987s)
28. <a id="ref-28"></a>["The line must be drawn HERE!!" - Jean-Luc Bresenham (5) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:54:12](https://www.youtube.com/watch?v=-ebAElUDnfc&t=17652s)
29. <a id="ref-29"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:50:02](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=3002s)
30. <a id="ref-30"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:44:17](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=6257s)
31. <a id="ref-31"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:47:01](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=2821s)
32. <a id="ref-32"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:00:30](https://www.youtube.com/watch?v=Hc54pB7IXak&t=7230s)
33. <a id="ref-33"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:33:57](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5637s)
34. <a id="ref-34"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:06:42](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=7602s)
35. <a id="ref-35"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:07:05](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=7625s)
36. <a id="ref-36"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:13:09](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=4389s)
37. <a id="ref-37"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:47:22](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=2842s)
38. <a id="ref-38"></a>[Jonathan Blow on Why C's Declaration Syntax Is a Mess (Jonathan Blow Clips, 2026), at 0:09:18](https://www.youtube.com/watch?v=RIJtKO8Bywc&t=558s)
39. <a id="ref-39"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:29:37](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5377s)
40. <a id="ref-40"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:26:19](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=8779s)
41. <a id="ref-41"></a>[Compiler Debugging and Simplification (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:57:31](https://www.youtube.com/watch?v=OXO5kjwteh8&t=3451s)
42. <a id="ref-42"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:34:53](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5693s)
43. <a id="ref-43"></a>[Q\&A: Relative Pointers (Jonathan Blow, 2017), at 0:11:56](https://www.youtube.com/watch?v=GQj8fzxpdrk&t=716s)
44. <a id="ref-44"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:12:55](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=15175s)
45. <a id="ref-45"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:46:19](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=9979s)
46. <a id="ref-46"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 0:41:46](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=2506s)
47. <a id="ref-47"></a>[Jai enterprise OpenGL - can we actually use our bindings today??? \[live 2025-02-21\] (Valigo, 2025), at 5:36:35](https://www.youtube.com/watch?v=jnmEJIxybK0&t=20195s)

---

Source: [`docs/spec/types/pointers.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/types/pointers.md), published with its references linked.
