Tokens, literals, comments, identifiers, keywords and statement terminators.

## Tokens

A declaration splits its colon and its equals sign into distinct tokens. A pair of dashes is never lexed as one token: the lexer emits either a single dash or three dashes. <sup>[1](https://www.youtube.com/watch?v=CSWNiZqsSUw&t=42s "absolute-bajoding-2026-11-19-how-declare-variables-jai, 0:00:42") [2](https://www.youtube.com/watch?v=R5mRsTIzVA8&t=7393s "jblow-2018-05-31-livestream-improving-code-positions-reported, 2:03:13")</sup>

A variable declared with the triple-dash form is left uninitialized. The example below shows the triple-dash form by itself. <sup>[1](https://www.youtube.com/watch?v=NbEYVULmHnk&t=3979s "jblow-stream-2019-01-29-game-engine-programming-animation-control, 1:06:19")</sup>

```jai
---
```

## Statement terminators

A statement ends with a semicolon, so a declaration or expression statement that has none is an error. A statement that ends in a block, such as an `if`, a loop or a procedure body, needs no semicolon after the closing brace, and a stray extra semicolon is accepted. <sup>[1](https://www.reddit.com/r/Jai/comments/y4a825/is_it_weird_to_be_fluent_in_a_language_that/ise9mnz/ "reddit-2022-10-15-it-weird-be-fluent-language-that-ise9mnz")</sup>

## Integer literals

A binary integer literal begins with the prefix `0b`. Hexadecimal notation can express values outside the range the lexer accepts. <sup>[1](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=9424s "jblow-stream-2022-01-10-delivering-value-people, 2:37:04") [2](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=16501s "jblow-stream-rescuing-sidney-coleman-from-purgatory-3, 4:35:01")</sup>

An integer literal may be as large as 18446744073709551615, the largest `u64`; a larger one is an error. A literal that does not fit the type it is given is an error too, so `x: u8 = 256;` is rejected. <sup>[1](https://www.youtube.com/watch?v=HiXWDFa8oM8&t=18049s "jblow-stream-2021-03-22-compiler-fixins, 5:00:49") [2](https://www.youtube.com/watch?v=uxOpCSx9t6A&t=651s "jblow-stream-2021-03-22-sidney-coleman-tuesdays, 0:10:51") [3](https://www.youtube.com/watch?v=HiXWDFa8oM8&t=18086s "jblow-stream-2021-03-22-compiler-fixins, 5:01:26")</sup>

An integer literal determines its type independently. A cast can then change that type. <sup>[1](https://www.youtube.com/watch?v=CnFF_G8wvjM&t=3022s "jblow-stream-2020-06-22-programming-compiler-stuff-struct-literals, 0:50:22")</sup>

## Character literals

A character literal is written as `#char` followed by a quoted character. It behaves as a numeric literal, and the context in which it appears fixes its concrete type. The example below applies `cast,no_check` to a `#char` literal, converting it to `Key_Code` before it is passed to `is_key_down`. <sup>[1](https://www.youtube.com/watch?v=ue5MOTCaqSw&t=2262s "jblow-2015-05-08-replacing-printf-part-3, 0:37:42") [2](https://www.youtube.com/watch?v=4MBXWFfGYpo&t=6197s "jblow-stream-2022-07-31-value-go-brrrrrrr, 1:43:17")</sup>

```jai
is_key_down(cast,no_check(Key_Code) #char "D")
```

## String literals

Double quotes delimit a string literal. Two string literals written next to each other are not joined at compile time. <sup>[1](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=5443s "writing-my-first-2026-11-18-learning-jai-programming-episode-1, 1:30:43") [2](https://www.youtube.com/watch?v=_tLk-JNGD60&t=2140s "jblow-2018-06-06-q-after-compiler-demo-small-features, 0:35:40")</sup>

The compiler guarantees that every string literal is zero-terminated. A string literal cannot be modified, and this holds for a string literal evaluated at compile time. The characters of a C string literal cannot be changed either. <sup>[1](https://www.youtube.com/watch?v=F34nl5G1ZYM&t=4252s "jblow-stream-2021-05-25-editing-text-files-2, 1:10:52") [2](https://www.youtube.com/watch?v=gi6CnDAGZDA&t=4313s "jblow-stream-2020-01-08-thanksevening-game-programming-movement-stuff, 1:11:53") [3](https://www.youtube.com/watch?v=TWIlpYoRlPo&t=8936s "jblow-stream-2022-09-11-compiler-ez-claps, 2:28:56") [4](https://www.youtube.com/watch?v=cOoOuIsVGsk&t=2984s "jblow-stream-2023-05-13-highlight-compiler-q-plus-chai-ice, 0:49:44") [5](https://www.youtube.com/watch?v=7a_YKCeMCMA&t=1418s "tsoding-daily-2021-05-18-my-own-programming-language-2-hours, 0:23:38")</sup>

## Pointer literals

A pointer literal obtained from compile-time execution may not be associated with a global variable. Such a literal can be used during compilation but not at runtime, and using it at runtime is likely to crash. <sup>[1](https://www.youtube.com/watch?v=Kr4UJDJ6Zic&t=2779s "jblow-stream-2026-01-30-compilerino, 0:46:19") [2](https://www.youtube.com/watch?v=Kr4UJDJ6Zic&t=2883s "jblow-stream-2026-01-30-compilerino, 0:48:03")</sup>

---

Generated from [`docs/language/lexical.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/lexical.md).
