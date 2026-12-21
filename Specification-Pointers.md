[Specification](Specification) › [Types](Specification#types) › Pointers

Pointers, dereferencing, relative pointers and null.

## Pointer types

A pointer type places `*` in front of the type it points to, and the star belongs to the type rather than to the variable name, which differs from C. The example below declares a variable whose type is a pointer to `Entity_Manager`.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

```jai
manager: *Entity_Manager
```

Declaring a pointer type does not require the size of the type it points to. Pointer types are built on types that are constant at compile time. In Jai, a pointer occupies 8 bytes. A void pointer receives other pointers through implicit conversion.<sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

## Dereference

A pointer is dereferenced by prefixing it with the `*` operator, and an explicit pointer dereference is a unary operator. The same symbol is also used to take the address of a value. After a pointer is retargeted to `uint32`, dereferencing it produces an integer-typed value rather than a float.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

Postfix `.*` is another way to dereference a pointer, and used as an operand it evaluates to the value stored at the pointer's target. The example below copies the value behind `sp` into a new variable `s`.<sup>[\[11\]](#ref-11)</sup>

```jai
s := sp.*;
```

When `.*` stands on the left side of an assignment, the assignment stores through the pointer. The example below writes `pair_index` into the location that `val` refers to.<sup>[\[12\]](#ref-12)</sup>

```jai
val.* = pair_index;
```

Reading and writing through a pointer both use the prefix `*`. The example below reads the value at `value_pointer`, sets it to zero when it is negative, and writes it back through the pointer.<sup>[\[13\]](#ref-13)</sup>

```jai
value := *value_pointer;
if value < 0 value = 0;
*value_pointer = value;
```

## Auto-dereference

Only structs are subject to auto-dereference. A parameter can be marked for automatic dereference, and calling a function with such a parameter is an implicit dereference.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

## Pointer arithmetic and constant pointers

Subtracting one pointer from another may produce an integer giving the difference between the two addresses. A pointer counts as constant if its value is settled during compilation, or if the linker rewrites it afterwards. A constant added to a pointer, or subtracted from one, gives a constant result, and a constant offset applied to a constant pointer keeps it known at compile time. Casting a constant pointer to another pointer type keeps it constant. Reading the value behind a constant pointer yields a non-constant result, and the difference of two pointers is non-constant.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

## Null

Assigning `null` to a pointer clears the value it stored. The example below assigns `null` to a pointer variable of type `*s64`.<sup>[\[21\]](#ref-21)</sup>

```jai
n2 := New(int);   // (5)
n2 = null;  // (7) to really wipe out the previous value in that memory location
```

A pointer is compared with `null` using `==` in an [`if`](Specification-Control-flow#if-statements) condition, and using `!=` in an [`assert`](Specification-Control-flow#assert), which holds when the pointer is not null.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

A struct declared without a value has its pointer members set to `null`, so printing it shows each pointer as null. The count of an empty array literal is 0, and its data pointer is displayed as null.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

## Pointer parameters

Passing a pointer lets the function modify the value the pointer refers to, whereas passing a value gives the function a copy. A call must supply a pointer whenever the parameter type is a pointer. A callee that must modify an array needs an argument typed as a pointer to an array of fixed length.<sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

## Relative pointers

### Declaration

A relative pointer type uses the `*~` modifier, followed by the offset type and then the pointed-to type, as in `*~s16 s64`. With `*~$32`, the offset is a signed 32-bit integer. Relative pointers cannot be used with fixed arrays. The example below declares a relative pointer to `float`.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup>

```jai
p: *~$32 float;
```

### Representation

A relative pointer stores a signed integer offset counted from its own storage address, so the target may precede or follow that address. Since the stored value is an integer, no repair step is needed when the enclosing data is loaded or sent elsewhere.<sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

### Range

A relative pointer with a signed 32-bit offset can address targets up to 2GB away in either direction from its storage location. A signed 16-bit offset limits the target to 32767 bytes before or after the storage location.<sup>[\[30\]](#ref-30)</sup><sup>[\[32\]](#ref-32)</sup>

### Targets, null and printing

A value with no memory location cannot be the target of a relative pointer. A relative pointer whose integer value is zero refers to null. Printing a relative pointer produces the same output as printing an ordinary pointer, and a null one appears as `null`.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

### Reading and casting

Dereferencing a relative pointer yields the value it refers to. Dereferencing a relative pointer that is stored inside a struct yields a non-relative pointer. The example below declares `pint` as a relative pointer to `s64` and initializes it from `*my_int`.<sup>[\[29\]](#ref-29)</sup><sup>[\[38\]](#ref-38)</sup>

```jai
pint : *~s16 s64 = *my_int;
```

A relative pointer's stored integer can be read by casting the address of the pointer to `*s32`. Converting a relative pointer to a `float` pointer yields the same value that a full-size pointer would give. The example below casts `*p` to `*s32` and assigns the result to `spy`.<sup>[\[33\]](#ref-33)</sup><sup>[\[39\]](#ref-39)</sup>

```jai
spy := cast(*s32) *p;
```

## Relative strings

A string or array that contains pointers can use a relative representation. A full-size string converts to a relative string, and the reverse conversion is supported. A string whose type gives no relative-pointer information is handled as an ordinary string. A relative string converts implicitly to an absolute string. The example below assigns `holder.names[2]` to a `string` variable.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup>

```jai
s: string = holder.names[2];
```

## Smart pointers

Jai does not provide smart pointers or automatic error handling. The programmer is responsible for managing these concerns.<sup>[\[44\]](#ref-44)</sup>

## Errors

Supplying a `u8` expression where a `[] u8` is required makes the compiler report a mismatch in levels of indirection. No overflow check is performed on writes through a relative pointer, so an out-of-range write can fail silently and the failure appears only when the value is later read.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup>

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
2. <a id="ref-2"></a>[Jonathan Blow on Why C's Declaration Syntax Is a Mess (Jonathan Blow Clips, 2026), at 0:13:38](https://www.youtube.com/watch?v=RIJtKO8Bywc&t=818s)
3. <a id="ref-3"></a>[Working on that compiler stuff. (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:39:50](https://www.youtube.com/watch?v=ZjWx6HoFcos&t=5990s)
4. <a id="ref-4"></a>[Compiler Demo Small Features + Improvements (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:49:20](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=2960s)
5. <a id="ref-5"></a>[Jai compiler: figuring out the WASM situation #4. (Raphael Luba, 2023), at 1:45:18](https://www.youtube.com/watch?v=JfadhZh_gE8&t=6318s)
6. <a id="ref-6"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:48:02](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=2882s)
7. <a id="ref-7"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:30:41](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1841s)
8. <a id="ref-8"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 0:22:16](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=1336s)
9. <a id="ref-9"></a>[PONG from scratch in JAI #1 (AndreHerman, 2026), at 1:02:52](https://www.youtube.com/watch?v=LZ0GZU7mcwc&t=3772s)
10. <a id="ref-10"></a>[I thought this was IMPOSSIBLE without OpenGL (Olive.c Ep.13 - Depth Buffer a.k.a. Z-buffer) (Tsoding Daily, 2023), at 0:22:25](https://www.youtube.com/watch?v=hntJGPGdgLg&t=1345s)
11. <a id="ref-11"></a>[52gearsent-svg/focus, modules/uniform/parse.jai:2148](https://github.com/52gearsent-svg/focus/blob/05db964d1e1ab0e5f6a41a5bd285b6ef5d83becc/modules/uniform/parse.jai#L2148)
12. <a id="ref-12"></a>[44434241/editool, main.jai:826](https://github.com/44434241/editool/blob/85d947d9500d99410c0e75e82128653bcb68b9c9/main.jai#L826)
13. <a id="ref-13"></a>[Improving Invaders (part 1) (Jonathan Blow, 2023), at 1:04:51](https://www.youtube.com/watch?v=As5XL0C4rR4&t=3891s)
14. <a id="ref-14"></a>[Improving Invaders (part 3) (Jonathan Blow, 2023), at 0:09:32](https://www.youtube.com/watch?v=sz6M4lZvnEc&t=572s)
15. <a id="ref-15"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 1:14:30](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=4470s)
16. <a id="ref-16"></a>[Compiler Livestream: Using Metaprogramming to scan for pointer math. (Jonathan Blow, 2020), at 0:16:27](https://www.youtube.com/watch?v=0mQbBayzDPI&t=987s)
17. <a id="ref-17"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:18:53](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=26333s)
18. <a id="ref-18"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:20:02](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=26402s)
19. <a id="ref-19"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:39:24](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27564s)
20. <a id="ref-20"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:00:33](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=25233s)
21. <a id="ref-21"></a>[ivo-balbaert/the\_way\_to\_jai, examples/11/11.4\_memory.jai:23](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/11/11.4_memory.jai#L23)
22. <a id="ref-22"></a>[ivo-balbaert/the\_way\_to\_jai, examples/33/33.5\_gl\_sdl.jai:15](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/33/33.5_gl_sdl.jai#L15)
23. <a id="ref-23"></a>[ivo-balbaert/the\_way\_to\_jai, examples/33/33.8\_load\_font.jai:10](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/33/33.8_load_font.jai#L10)
24. <a id="ref-24"></a>[ivo-balbaert/the\_way\_to\_jai, examples/17/17.16\_recursive\_this.jai:15](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/17/17.16_recursive_this.jai#L15)
25. <a id="ref-25"></a>[ivo-balbaert/the\_way\_to\_jai, examples/18/18.1\_array\_literals.jai:38](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/18/18.1_array_literals.jai#L38)
26. <a id="ref-26"></a>[Drilling Holes in the Ocean (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:18:07](https://www.youtube.com/watch?v=Ovan3HbYuW8&t=4687s)
27. <a id="ref-27"></a>[PONG from scratch in JAI - #2 and final (AndreHerman, 2026), at 0:53:18](https://www.youtube.com/watch?v=iLemkiSEyhU&t=3198s)
28. <a id="ref-28"></a>[Random: Compile-time Bindings Generator (in Jai + Go) (Judah, 2024), at 0:05:24](https://www.youtube.com/watch?v=q5k4ZGFBbxw&t=324s)
29. <a id="ref-29"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:00:30](https://www.youtube.com/watch?v=Hc54pB7IXak&t=7230s)
30. <a id="ref-30"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:47:01](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=2821s)
31. <a id="ref-31"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:26:19](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=8779s)
32. <a id="ref-32"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:33:57](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5637s)
33. <a id="ref-33"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:50:02](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=3002s)
34. <a id="ref-34"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:44:17](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=6257s)
35. <a id="ref-35"></a>[Compiler Debugging and Simplification (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:57:31](https://www.youtube.com/watch?v=OXO5kjwteh8&t=3451s)
36. <a id="ref-36"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:13:09](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=4389s)
37. <a id="ref-37"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:47:22](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=2842s)
38. <a id="ref-38"></a>[Jonathan Blow on Why C's Declaration Syntax Is a Mess (Jonathan Blow Clips, 2026), at 0:09:18](https://www.youtube.com/watch?v=RIJtKO8Bywc&t=558s)
39. <a id="ref-39"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:29:37](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5377s)
40. <a id="ref-40"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:34:53](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5693s)
41. <a id="ref-41"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:12:55](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=15175s)
42. <a id="ref-42"></a>[Q\&A: Relative Pointers (Jonathan Blow, 2017), at 0:11:56](https://www.youtube.com/watch?v=GQj8fzxpdrk&t=716s)
43. <a id="ref-43"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:46:19](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=9979s)
44. <a id="ref-44"></a>[Jai enterprise OpenGL - can we actually use our bindings today??? \[live 2025-02-21\] (Valigo, 2025), at 5:36:35](https://www.youtube.com/watch?v=jnmEJIxybK0&t=20195s)
45. <a id="ref-45"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:10:02](https://www.youtube.com/watch?v=hx8laU_uyB4&t=15002s)
46. <a id="ref-46"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:06:42](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=7602s)
47. <a id="ref-47"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:07:05](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=7625s)

---

Source: [`docs/spec/types/pointers.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/types/pointers.md), published with its references linked.
