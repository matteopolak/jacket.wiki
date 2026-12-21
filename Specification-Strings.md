[Specification](Specification) › [Types](Specification#types) › Strings

The `string` type: data, comparison and conversion.

## Representation

A string is a struct of two members, a count and a data pointer, and it is more than a bare data pointer. The compiler gives `string` special handling, so it is not an ordinary struct defined in source code. The type name is the lowercase identifier `string`. The contents of a string can be changed after it is created.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Length and bounds

Each string carries its length in its count. The length and the data pointer are linked, which lets the compiler reason about both, and reading either one neither allocates nor copies the string's data. Debug builds check string operations against bounds as a default setting.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

## Terminator

Strings need no terminating zero byte. A compile-time string constant is given a terminating zero, and compiler-generated strings also carry a trailing zero by default. For C interoperability, the compiler can add a zero byte to compile-time strings, and this has no runtime cost.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Substrings

A substring's count is its length, and it does not require a zero terminator. The example below shows how a substring is built from `trimmed`: its data pointer is moved forward by `start`, and its count is set to `len`.<sup>[\[12\]](#ref-12)</sup>

```jai
sub.data = trimmed.data + start;
sub.count = len;
```

## Constant strings

A constant string is declared with `::` in a data scope. The data member of a constant string is not declared constant. The example below shows the declaration of a constant string named `a_string`.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

```jai
a_string :: "Hello, Sailor!";
```

## Relative-pointer strings

jaic does not implement relative pointers yet: `~` is rejected by the parser, so the rule below describes Jai but is not checked by the spec tests.

Values of type `string~s8` are equivalent to structs whose data member has type `pointer~s8 u8` and whose count member has type `s8`. The example below shows the declaration of an array of three such values.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

```jai
strings: [3] string~s8;
```

## Format strings and interpolation

Format strings mark each value position with a bare `%`, and the C `%s` convention is not used. The compiler checks each `print` format string at compile time and warns about a call whose argument count is wrong; a call that still runs with too few arguments prints an error message for the missing value at run time. The language has no built-in string interpolation, but a user can implement interpolation as a macro.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

Each `%` in a print format string takes the next argument, and `%0` acts exactly as a bare `%` does. The example below shows that `%0` and `%` each consume one argument.<sup>[\[20\]](#ref-20)</sup>

```jai
print("My favorite fruit is %0%.", "Juice", "Berry");
```

A literal percent sign is written `\%` in the string. The escape stores byte 31, which the format procedures print as `%` without taking an argument. `%%` is two value positions, not an escape.

```jai
print("% is 50\% done\n", "upload");   // upload is 50% done
```

## Conversion to code

Compile-time string values can be turned into code, which is then placed in the macro system or other locations. Code composed from a string literal is parsed and type-checked before it is inserted.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

## Build string

When called from metaprogram code, the build-string operation inserts its code into the top-level scope of the main program. The target argument determines the insertion scope, and passing null as the target puts the code in the module scope of the main program. When the target is a message, the code goes into that message file's scope. When the target is a message import, the code goes into that import's module scope. Passing any other kind of target is an error.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup>

## See also

- [Types](Specification-Types)
- [Pointers](Specification-Pointers)
- [Arrays and slices](Specification-Arrays-and-slices)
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

1. <a id="ref-1"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:16:54](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1014s)
2. <a id="ref-2"></a>[Adding sound to a sample game. (Jonathan Blow, 2015), at 2:14:17](https://www.youtube.com/watch?v=SAzlo-baNB0&t=8057s)
3. <a id="ref-3"></a>[Prematurely optimizing left pad js (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:01:26](https://www.youtube.com/watch?v=H9ie6ZfurO0&t=7286s)
4. <a id="ref-4"></a>[PONG from scratch in JAI - #2 and final (AndreHerman, 2026), at 1:21:23](https://www.youtube.com/watch?v=iLemkiSEyhU&t=4883s)
5. <a id="ref-5"></a>[Sidney Coleman Tuesdays (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:54:59](https://www.youtube.com/watch?v=uxOpCSx9t6A&t=6899s)
6. <a id="ref-6"></a>[Demo: Bounds check, here strings, overloading. (Jonathan Blow, 2015), at 1:15:39](https://www.youtube.com/watch?v=4h-0Sc2jK88&t=4539s)
7. <a id="ref-7"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:24:11](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=1451s)
8. <a id="ref-8"></a>[Systems programming On Linux with Jai, test runner edition (Valigo, 2025), at 1:56:06](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=6966s)
9. <a id="ref-9"></a>[Animation Enhancements Variables, Turning Change (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:06:55](https://www.youtube.com/watch?v=ep_vyaogEHw&t=7615s)
10. <a id="ref-10"></a>[Demo: Arguments after varargs, array-to-bool, C string ergonomics (Jonathan Blow, 2018), at 0:34:08](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=2048s)
11. <a id="ref-11"></a>[Compiler Bug Fixin', maybe String Surgery if we get that far. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:43:48](https://www.youtube.com/watch?v=F98DvzBbZOo&t=2628s)
12. <a id="ref-12"></a>[I took today "off" to do something weird, and it has been and is still very grindy... (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:15:39](https://www.youtube.com/watch?v=bZrVZ98mZQE&t=4539s)
13. <a id="ref-13"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:28:16](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=5296s)
14. <a id="ref-14"></a>[Programming: Compiler stuff, maybe ship beta (UNOFFICIAL Jonathan Blow stream archive, 2020), at 7:39:24](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27564s)
15. <a id="ref-15"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:37:01](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5821s)
16. <a id="ref-16"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:36:10](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5770s)
17. <a id="ref-17"></a>[Game Engine Programming: Console commands, Cool metaprogramming (Jonathan Blow, 2017), at 0:29:12](https://www.youtube.com/watch?v=N2UdveBwWY4&t=1752s)
18. <a id="ref-18"></a>[Library so BAD they Created a Language to fix it (Tsoding Daily, 2026), at 1:05:17](https://www.youtube.com/watch?v=t4any72mFR0&t=3917s)
19. <a id="ref-19"></a>[Documentholio (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:31:20](https://www.youtube.com/watch?v=f9VZpoRsq_Q&t=5480s)
20. <a id="ref-20"></a>[Documentholio (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:26:54](https://www.youtube.com/watch?v=f9VZpoRsq_Q&t=5214s)
21. <a id="ref-21"></a>[Focus: A simple and fast text editor written in Jai (vblanco, 2023)](https://news.ycombinator.com/item?id=37368898)
22. <a id="ref-22"></a>[Valigo’s cursed jai macros (Wookash Podcast, 2026), at 0:22:10](https://www.youtube.com/watch?v=mBih2m_jNmE&t=1330s)
23. <a id="ref-23"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 0:16:31](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=991s)
24. <a id="ref-24"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 0:17:08](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=1028s)
25. <a id="ref-25"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 0:16:57](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=1017s)
26. <a id="ref-26"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 0:17:03](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=1023s)
27. <a id="ref-27"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 0:17:14](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=1034s)

---

Source: [`docs/spec/types/strings.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/types/strings.md), published with its references linked.
