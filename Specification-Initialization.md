[Specification](Specification) › [Basic concepts](Specification#basic-concepts) › Initialization

Default initialization, initializers, `---` and zero values.

## Default initialization

Variables are initialized by default unless a declaration states otherwise. A variable is zero-initialized when it is declared, and every element of a struct is set to zero. A null pointer marks a pointer as unavailable. When a structure is zero-initialized, its pointer members are set to null.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

## Uninitialized declarations

A declaration whose initializer is `---` is explicitly uninitialized. Clearing its memory is skipped. The declaration therefore has no default value, and a zero shown in its memory does not mean the language set it to zero. An uninitialized value cannot be destructed safely. When an array element holds a copy, that element must be destructed before another value is written over it.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

## Initializers

`initializer_of` is a compiler query kind, and the compiler creates each such query on the fly instead of finding it declared in a source file. For a struct, `#initializer_of` yields a procedure that supplies default values. When that procedure is called for a primitive type, it supplies no default, and in particular no value such as [`false`](Specification-Types#booleans). Generated initializers place zero into each gap in a struct.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Non-zero initialization data

A struct marked with non-zero init data skips its initializer whenever all of its contents are zero. A struct that carries no non-zero initialization content takes the zeroing path.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

## Global initialization

Outside an imperative scope, a non-constant declaration accepts only a constant initial value. The compiler determines how to initialize a global value after type checking. Loading an executable runs its initialization code in an order that is not arbitrary.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

## Inline initialization

Initialization logic can be written in line. The default initial values of a stack-allocated value are spelled out in code.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## See also

- [Lexical structure](Specification-Lexical-structure)
- [Variable declarations](Specification-Variable-declarations)
- [Constants](Specification-Constants)
- [Scopes and identifiers](Specification-Scopes-and-identifiers)
- [Scope export and visibility](Specification-Scope-export-and-visibility)
- [using](Specification-using)
- [Errors and diagnostics](Specification-Errors-and-diagnostics)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Compilerrrrrr (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:51:00](https://www.youtube.com/watch?v=dOOSZt8gU9k&t=6660s)
2. <a id="ref-2"></a>[PONG from scratch in JAI #1 (AndreHerman, 2026), at 0:52:47](https://www.youtube.com/watch?v=LZ0GZU7mcwc&t=3167s)
3. <a id="ref-3"></a>[Why uninitialized variables are so extremely dangerous in low-level programming (Valigo, 2026), at 0:22:50](https://www.youtube.com/watch?v=ZUWICLjAiH0&t=1370s)
4. <a id="ref-4"></a>[Compiler is All You Need - Refactoring Without IDE (Tsoding Daily, 2023), at 0:30:38](https://www.youtube.com/watch?v=ZLJzykUVN10&t=1838s)
5. <a id="ref-5"></a>[Default values, explicit uninitialization (Part 1) (Jonathan Blow, 2014), at 1:25:05](https://www.youtube.com/watch?v=wWTon5J2uhs&t=5105s)
6. <a id="ref-6"></a>[Learning Jai Programming – Episode 3 (Data Types, Variables \& Constants, 2026), at 0:40:04](https://www.youtube.com/watch?v=bSoT14x2iZE&t=2404s)
7. <a id="ref-7"></a>[Compiler Progress Report (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:01:43](https://www.youtube.com/watch?v=1b6dWlmc6pA&t=3703s)
8. <a id="ref-8"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 2:14:26](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=8066s)
9. <a id="ref-9"></a>[Epic metaprogramming - maybe wrapping it up? (Valigo, 2024), at 0:43:04](https://www.youtube.com/watch?v=cA0qzsnmiQE&t=2584s)
10. <a id="ref-10"></a>[Epic metaprogramming - maybe wrapping it up? (Valigo, 2024), at 0:43:18](https://www.youtube.com/watch?v=cA0qzsnmiQE&t=2598s)
11. <a id="ref-11"></a>[Deleting Code (VERY short stream before Go Out Have Fun) (UNOFFICIAL Jonathan Blow stream archive, 2026), at 0:13:17](https://www.youtube.com/watch?v=gOza1FoTMqo&t=797s)
12. <a id="ref-12"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:19:36](https://www.youtube.com/watch?v=u7twMK0W9Bg&t=8376s)
13. <a id="ref-13"></a>[Dank Compiler Improvement Memes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:57:01](https://www.youtube.com/watch?v=A3qFlth_Y8I&t=3421s)
14. <a id="ref-14"></a>[Super Stream Sunday: More Compiler Debugging, Launcher Box 1 (retry) (Jonathan Blow, 2018), at 0:04:34](https://www.youtube.com/watch?v=z-BShQ92aiw&t=274s)
15. <a id="ref-15"></a>[Super Stream Sunday: More Compiler Debugging, Launcher Box 1 (retry) (Jonathan Blow, 2018), at 0:09:03](https://www.youtube.com/watch?v=z-BShQ92aiw&t=543s)
16. <a id="ref-16"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:38:06](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=9486s)
17. <a id="ref-17"></a>[Ideas about a new programming language for games. (Jonathan Blow, 2014), at 0:48:30](https://www.youtube.com/watch?v=TH9VCN6UkyQ&t=2910s)
18. <a id="ref-18"></a>[Demo: enum\_flags, unions, anonymous structs (Jonathan Blow, 2018), at 0:30:17](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=1817s)

---

Source: [`docs/spec/basics/initialization.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/basics/initialization.md), published with its references linked.
