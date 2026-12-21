[Specification](Specification) › [Basic concepts](Specification#basic-concepts) › Lexical structure

Tokens, literals, comments, identifiers, keywords and statement terminators.

## Tokens

A declaration splits its colon and its equals sign into distinct tokens. A pair of dashes is never lexed as one token: the lexer emits either a single dash or three dashes.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

A variable declared with the triple-dash form is left uninitialized. The example below shows the triple-dash form by itself.<sup>[\[3\]](#ref-3)</sup>

```jai
---
```

## Statement terminators

A statement ends with a semicolon, so a declaration or expression statement that has none is an error. A statement that ends in a block, such as an [`if`](Specification-Control-flow#if-statements), a loop or a procedure body, needs no semicolon after the closing brace, and a stray extra semicolon is accepted.<sup>[\[4\]](#ref-4)</sup>

## Integer literals

A binary integer literal begins with the prefix `0b`. Hexadecimal notation can express values outside the range the lexer accepts.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

An integer literal may be as large as 18446744073709551615, the largest `u64`; a larger one is an error. A literal that does not fit the type it is given is an error too, so `x: u8 = 256;` is rejected.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

An integer literal determines its type independently. A cast can then change that type.<sup>[\[10\]](#ref-10)</sup>

## Character literals

A character literal is written as `#char` followed by a quoted character. It behaves as a numeric literal, and the context in which it appears fixes its concrete type. The example below applies `cast,no_check` to a `#char` literal, converting it to `Key_Code` before it is passed to `is_key_down`.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

```jai
is_key_down(cast,no_check(Key_Code) #char "D")
```

## String literals

Double quotes delimit a string literal. Two string literals written next to each other are not joined at compile time.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

The compiler guarantees that every string literal is zero-terminated. A string literal cannot be modified, and this holds for a string literal evaluated at compile time. The characters of a C string literal cannot be changed either.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

## Pointer literals

A pointer literal obtained from compile-time execution may not be associated with a global variable. Such a literal can be used during compilation but not at runtime, and using it at runtime is likely to crash.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## See also

- [Variable declarations](Specification-Variable-declarations)
- [Constants](Specification-Constants)
- [Initialization](Specification-Initialization)
- [Scopes and identifiers](Specification-Scopes-and-identifiers)
- [Scope export and visibility](Specification-Scope-export-and-visibility)
- [using](Specification-using)
- [Errors and diagnostics](Specification-Errors-and-diagnostics)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[How to declare variables in Jai (absolute\_bajoding, 2026), at 0:00:42](https://www.youtube.com/watch?v=CSWNiZqsSUw&t=42s)
2. <a id="ref-2"></a>[Livestream: Improving the code positions reported in error messages (part 1) (Jonathan Blow, 2018), at 2:03:13](https://www.youtube.com/watch?v=R5mRsTIzVA8&t=7393s)
3. <a id="ref-3"></a>[Game Engine Programming: Animation Control (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:06:19](https://www.youtube.com/watch?v=NbEYVULmHnk&t=3979s)
4. <a id="ref-4"></a>[r/Jai threads (SanianCreations, 2022)](https://www.reddit.com/r/Jai/comments/y4a825/is_it_weird_to_be_fluent_in_a_language_that/ise9mnz/)
5. <a id="ref-5"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:37:04](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=9424s)
6. <a id="ref-6"></a>[Rescuing Sidney Coleman from Purgatory (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:35:01](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=16501s)
7. <a id="ref-7"></a>[Compiler Fixins (UNOFFICIAL Jonathan Blow stream archive, 2021), at 5:00:49](https://www.youtube.com/watch?v=HiXWDFa8oM8&t=18049s)
8. <a id="ref-8"></a>[Sidney Coleman Tuesdays (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:10:51](https://www.youtube.com/watch?v=uxOpCSx9t6A&t=651s)
9. <a id="ref-9"></a>[Compiler Fixins (UNOFFICIAL Jonathan Blow stream archive, 2021), at 5:01:26](https://www.youtube.com/watch?v=HiXWDFa8oM8&t=18086s)
10. <a id="ref-10"></a>[Programming: Compiler Stuff: struct literals? (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:50:22](https://www.youtube.com/watch?v=CnFF_G8wvjM&t=3022s)
11. <a id="ref-11"></a>[Replacing printf, part 3 (Jonathan Blow, 2015), at 0:37:42](https://www.youtube.com/watch?v=ue5MOTCaqSw&t=2262s)
12. <a id="ref-12"></a>[Value go brrrrrrr (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:43:17](https://www.youtube.com/watch?v=4MBXWFfGYpo&t=6197s)
13. <a id="ref-13"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:30:43](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=5443s)
14. <a id="ref-14"></a>[Q\&A after Compiler Demo: Small Features + Improvements (Jonathan Blow, 2018), at 0:35:40](https://www.youtube.com/watch?v=_tLk-JNGD60&t=2140s)
15. <a id="ref-15"></a>[Editing Text Files (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:10:52](https://www.youtube.com/watch?v=F34nl5G1ZYM&t=4252s)
16. <a id="ref-16"></a>[Thanksevening Game Programming: Movement Stuff - Starring New Chai Juice Machine. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:11:53](https://www.youtube.com/watch?v=gi6CnDAGZDA&t=4313s)
17. <a id="ref-17"></a>[Compiler EZ Claps (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:28:56](https://www.youtube.com/watch?v=TWIlpYoRlPo&t=8936s)
18. <a id="ref-18"></a>[Highlight: Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:49:44](https://www.youtube.com/watch?v=cOoOuIsVGsk&t=2984s)
19. <a id="ref-19"></a>[My Own Programming Language in 2 Hours — Offline Stream #08 (Tsoding Daily, 2021), at 0:23:38](https://www.youtube.com/watch?v=7a_YKCeMCMA&t=1418s)
20. <a id="ref-20"></a>[Compilerino (UNOFFICIAL Jonathan Blow stream archive, 2026), at 0:46:19](https://www.youtube.com/watch?v=Kr4UJDJ6Zic&t=2779s)
21. <a id="ref-21"></a>[Compilerino (UNOFFICIAL Jonathan Blow stream archive, 2026), at 0:48:03](https://www.youtube.com/watch?v=Kr4UJDJ6Zic&t=2883s)

---

Source: [`docs/spec/basics/lexical.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/basics/lexical.md), published with its references linked.
