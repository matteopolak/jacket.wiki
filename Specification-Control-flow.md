[Specification](Specification) › [Statements and control flow](Specification#statements-and-control-flow) › Control flow

`if`, `ifx`, `switch`, `while`, `goto`, `break`, `continue` and `assert`.

## if statements

An `if` condition does not need parentheses. A block may be empty. The parser rejects an `if` that has neither a `then` body nor an `else` body, even when a semicolon follows it (jaic does not yet: see `negative/control-flow-if-without-body`). The body of an `if` may be a single statement written without braces.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

Stacked conditions are allowed syntactically, and when conditions are stacked, only the first one is checked. The `then` keyword may introduce a single statement as the body of a condition.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

```jai
if x then y;
```

An `if` condition cannot contain a declaration. The braces of an `if` open a scope, so a name declared inside is gone after it. The implicit conversion to `bool` applies only to the condition of an `if`, where an array is converted to `bool`, and no other position performs it.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

The language distinguishes a runtime `if` from a compile-time `if`. The condition of an `if`/`else` may be evaluated at runtime. The `if x == { case ... }` form matches integers, strings, enums, booleans, arrays and floating-point values.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

## if expressions

`if` is a statement and cannot be used as an expression: `x := if flag then 1 else 2;` is an error. The expression form is `ifx`, below. Each branch of an `ifx` may hold several statements, and its final statement has to produce a value.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

The `then` and `else` branches of an `ifx` must have matching types. The `else` clause is optional, and without it the expression gives the default value for the type of its `then` branch.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## ifx

`ifx` is the expression form of a conditional, and it works like a ternary operator. Its clauses are introduced by `then` and `else`. Its value may be used directly, with no variable receiving the result.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

An `ifx` may omit `then`, in which case the condition's value is the result of the `then` branch. An `ifx` may also be written as a condition followed by `else` and an expression, and that expression is selected when the condition is false. When an `ifx` has an `else`, only the selected branch is evaluated, and the result is that branch's value.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

```jai
group_fraction := cast(float) (new_fill_weight / ifx root_weight else 1);
```

Both branch expressions of an `ifx` have to agree in type, and implicit casts are inserted where required. When the branches are blocks, the final statement of each one supplies that block's result.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup>

An `ifx` written as a statement whose block bodies end in statements, such as assignments, runs as an `if` and gives no value.<sup>[\[30\]](#ref-30)</sup>

The `else` part of an `ifx` may be left out. When the condition is false in that case, the `ifx` returns the default value of its `then` expression's type.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

```jai
value := ifx do_it then 24;
```

## switch

A `case` clause consists of the keyword `case` and a value. A case body holds statements up to the next `case` or the end of the enclosing block. Writing `case x` opens its own scope, with no braces required. When a case scope ends, its destructors and deferred statements run, and constructions take place when the scope opens.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

Switch cases break by default, so execution does not continue into the next case. The `through` directive makes a case fall through to the following case.<sup>[\[38\]](#ref-38)</sup>

Case values must be known at compile time, and a case label cannot use the value of a runtime variable. The condition of a `switch` is evaluated even when the `switch` has no cases. A conditional marked `complete` must handle every case of its enum, or the compiler reports an error.<sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

## while loops

A `while` condition may be a declaration, and the loop continues as long as the initializer yields a value, including integer results instead of booleans. The language has no do-while loop: `do { ... } while cond;` is an error.<sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

A variable declared this way can be used with other named loop control, such as `continue`. A variable declared this way can name the loop so that `break` exits it.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup>

```jai
while x := f(5) {
    break x;
}
```

## break and continue

A `break` is valid only within a loop. Without a label, `break` exits the innermost enclosing loop. A labeled `break` names the loop to exit, and it can exit an enclosing loop.<sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup>

```jai
for x: xs_array {

  for y: ys_array {

    break x; //breaks from top array
  }
}
```

`continue` skips what remains of the current iteration and advances to the next one. A `continue` may take a loop label, which selects the enclosing loop that continues.<sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup>

```jai
continue single;
```

## goto

The language has no `goto` statement. Uses of `goto` from C code have no equivalent construct in the language.<sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup><sup>[\[57\]](#ref-57)</sup><sup>[\[58\]](#ref-58)</sup>

## assert

`assert` is declared by the `Basic` module as a macro ([`#expand`](Specification-Macros#declaration)), so it can take an optional message and format arguments, and it records the caller's location.<sup>[\[59\]](#ref-59)</sup><sup>[\[60\]](#ref-60)</sup><sup>[\[61\]](#ref-61)</sup>

`assert` expects a `bool` argument. Passing a `*Entity` value to it is reported as a mismatching-indirection error. When an assertion fails, execution halts, and the report gives the source position and, inside nested calls, a call stack.<sup>[\[62\]](#ref-62)</sup><sup>[\[63\]](#ref-63)</sup>

### Compile-time assertions

Inside a function body, a compile-time assertion may verify a property of a struct. When a compile-time assertion fails, the compiler reports an error and names it a compile-time assertion failure.<sup>[\[64\]](#ref-64)</sup><sup>[\[65\]](#ref-65)</sup><sup>[\[66\]](#ref-66)</sup>

## See also

- [for loops and for_expansion](Specification-for-loops-and-for_expansion)
- [for_expansion and iterator macros](Specification-for_expansion-and-iterator-macros)
- [defer](Specification-defer)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Juicing... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:39:12](https://www.youtube.com/watch?v=QIaVIYaxTbA&t=13152s)
2. <a id="ref-2"></a>[Late Night Tired Sokoban Error Log Reduction (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:50:45](https://www.youtube.com/watch?v=7EewJ3jrsbE&t=3045s)
3. <a id="ref-3"></a>[Let's Improve! Compiler. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:16:19](https://www.youtube.com/watch?v=AHnz1dwBPrE&t=979s)
4. <a id="ref-4"></a>[Rescuing Sidney Coleman from Purgatory (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:14:41](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=15281s)
5. <a id="ref-5"></a>[Coding a rope in a secret language you have no access to (Rope in Jai - Ep.01) (Tsoding Daily, 2022), at 1:08:44](https://www.youtube.com/watch?v=K319-Msy7uI&t=4124s)
6. <a id="ref-6"></a>[Coding a rope in a secret language you have no access to (Rope in Jai - Ep.01) (Tsoding Daily, 2022), at 1:08:40](https://www.youtube.com/watch?v=K319-Msy7uI&t=4120s)
7. <a id="ref-7"></a>[r/Jai threads (o\_stef, 2026)](https://www.reddit.com/r/Jai/comments/1uszgkf/another_jai_ls_formatter_syntaxhighlight/owsutbo/)
8. <a id="ref-8"></a>[r/Jai threads (DustinGadal, 2023)](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ycska/)
9. <a id="ref-9"></a>[Programming Language Q\&A, December 2022 (Jonathan Blow, 2022), at 1:57:03](https://www.youtube.com/watch?v=OAIqCpqszVw&t=7023s)
10. <a id="ref-10"></a>[Documentapalooza, Day 2 (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:12:25](https://www.youtube.com/watch?v=yke7obG0lQU&t=11545s)
11. <a id="ref-11"></a>[Compiler Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:18:45](https://www.youtube.com/watch?v=mEXk8gnX2u0&t=1125s)
12. <a id="ref-12"></a>[Demo: Arguments after varargs, array-to-bool, C string ergonomics (Jonathan Blow, 2018), at 0:07:45](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=465s)
13. <a id="ref-13"></a>[Jonathan Blow on Programming Language Design (Software Unscripted Podcast, 2025), at 0:19:50](https://www.youtube.com/watch?v=e6crOMC9WCE&t=1190s)
14. <a id="ref-14"></a>[Native desktop programming with immediate mode UI with Jai on Linux (Valigo, 2025), at 3:07:24](https://www.youtube.com/watch?v=_zT7FfgDCSI&t=11244s)
15. <a id="ref-15"></a>[Learning Jai Programming – Episode 8 | Conditional Statements (Steven McCauley, 2026), at 0:17:03](https://www.youtube.com/watch?v=Fb-a8ZUVxoQ&t=1023s)
16. <a id="ref-16"></a>[Is Jai Ready for Production? (Tsoding Daily, 2024), at 2:29:04](https://www.youtube.com/watch?v=Gfx7e8WQKCk&t=8944s)
17. <a id="ref-17"></a>[Compiler Work. (sorry for fake news, marathon is Sunday, not today). (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:30:39](https://www.youtube.com/watch?v=juXdhS_erNQ&t=5439s)
18. <a id="ref-18"></a>[Learning Jai Programming – Episode 8 | Conditional Statements (Steven McCauley, 2026), at 0:10:06](https://www.youtube.com/watch?v=Fb-a8ZUVxoQ&t=606s)
19. <a id="ref-19"></a>[Programming: Ocean Antics (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:51:20](https://www.youtube.com/watch?v=0lzLYyagy20&t=13880s)
20. <a id="ref-20"></a>[Changing the laws of the universe. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:18:57](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=11937s)
21. <a id="ref-21"></a>[Changing the laws of the universe. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:19:02](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=11942s)
22. <a id="ref-22"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 2:11:07](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=7867s)
23. <a id="ref-23"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 2:13:04](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=7984s)
24. <a id="ref-24"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 2:15:19](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=8119s)
25. <a id="ref-25"></a>[Treemap Viewer, part 3 (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:07:20](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=7640s)
26. <a id="ref-26"></a>[Changing the laws of the universe. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:44:09](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=13449s)
27. <a id="ref-27"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 2:11:25](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=7885s)
28. <a id="ref-28"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 2:13:37](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=8017s)
29. <a id="ref-29"></a>[Chai Lattes All Day (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:27:54](https://www.youtube.com/watch?v=eHbTD8_-2ak&t=5274s)
30. <a id="ref-30"></a>[mimhufford/adventofcode, 2019/18.jai:14](https://github.com/mimhufford/adventofcode/blob/773bc0b0c30a1882e289b512b67b46598b478464/2019/18.jai#L14)
31. <a id="ref-31"></a>[Changing the laws of the universe. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:43:48](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=13428s)
32. <a id="ref-32"></a>[Changing the laws of the universe. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:47:17](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=13637s)
33. <a id="ref-33"></a>[Changing the laws of the universe. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:44:00](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=13440s)
34. <a id="ref-34"></a>[Coding a rope in a secret language you have no access to (Rope in Jai - Ep.01) (Tsoding Daily, 2022), at 1:05:50](https://www.youtube.com/watch?v=K319-Msy7uI&t=3950s)
35. <a id="ref-35"></a>[1. Jai Wednesday - Language Basics (UNOFFICIAL Abner Coimbre, 2019), at 0:58:34](https://www.youtube.com/watch?v=Q-nI_tn8b3M&t=3514s)
36. <a id="ref-36"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:30:56](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=9056s)
37. <a id="ref-37"></a>[Demo: Switch, For, Location (Jonathan Blow, 2017), at 0:15:44](https://www.youtube.com/watch?v=yJukJS81o-k&t=944s)
38. <a id="ref-38"></a>[The power and simplicity of Jai (Valigo, 2026), at 0:14:46](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=886s)
39. <a id="ref-39"></a>[Native desktop programming with immediate mode UI with Jai on Linux (Valigo, 2025), at 3:07:15](https://www.youtube.com/watch?v=_zT7FfgDCSI&t=11235s)
40. <a id="ref-40"></a>[Q\&A: Switch, For, Location (Jonathan Blow, 2017), at 0:02:38](https://www.youtube.com/watch?v=HXC5ufZf5wc&t=158s)
41. <a id="ref-41"></a>[Value. (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:19:29](https://www.youtube.com/watch?v=hktA9XENKYc&t=4769s)
42. <a id="ref-42"></a>[Let's Debug Gameplay + Maybe More Profile (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:43:00](https://www.youtube.com/watch?v=s05rmOp5Hfg&t=9780s)
43. <a id="ref-43"></a>[Counter-Strike Watch Party (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:17:04](https://www.youtube.com/watch?v=_gjMXkO3v40&t=4624s)
44. <a id="ref-44"></a>[Last Audio Library You'll Need (Tsoding Daily, 2026), at 1:50:49](https://www.youtube.com/watch?v=bW_Y5D5Mm9M&t=6649s)
45. <a id="ref-45"></a>[r/Jai threads (DustinGadal, 2023)](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ycx8x/)
46. <a id="ref-46"></a>[Counter-Strike Watch Party (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:06:50](https://www.youtube.com/watch?v=_gjMXkO3v40&t=410s)
47. <a id="ref-47"></a>[Metaprogramming stuff. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:03:13](https://www.youtube.com/watch?v=c0y6oym1U_Y&t=10993s)
48. <a id="ref-48"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 5:06:59](https://www.youtube.com/watch?v=16F0PAWNVxo&t=18419s)
49. <a id="ref-49"></a>[Compiler Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 5:06:22](https://www.youtube.com/watch?v=16F0PAWNVxo&t=18382s)
50. <a id="ref-50"></a>[Learning Jai Programming– Episode 9 | Loops, Reflection \& Type Information (Steven McCauley, 2026), at 0:09:03](https://www.youtube.com/watch?v=zyq7kNx3SbQ&t=543s)
51. <a id="ref-51"></a>[Compiler Programming: Better Error Messages inside Macros take 2 (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:44:02](https://www.youtube.com/watch?v=IUIGvN_XeKg&t=13442s)
52. <a id="ref-52"></a>[r/Jai threads (bloeys, 2026)](https://www.reddit.com/r/Jai/comments/1t5qefw/why_jai_wont_have_goto/okc0vbv/)
53. <a id="ref-53"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:16:15](https://www.youtube.com/watch?v=US8eya3XYiQ&t=4575s)
54. <a id="ref-54"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:16:17](https://www.youtube.com/watch?v=US8eya3XYiQ&t=4577s)
55. <a id="ref-55"></a>[Learning Jai Programming – Episode 8 | Conditional Statements (Steven McCauley, 2026), at 0:02:04](https://www.youtube.com/watch?v=Fb-a8ZUVxoQ&t=124s)
56. <a id="ref-56"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:01:13](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=7273s)
57. <a id="ref-57"></a>[What do you need select/poll/epoll for (Tsoding Daily, 2025), at 1:26:53](https://www.youtube.com/watch?v=eEHqCZpYtOE&t=5213s)
58. <a id="ref-58"></a>[Livestream: Metaprogramming Use Case: Command-Line Argument Parsing, part 2 (Jonathan Blow, 2019), at 1:47:43](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=6463s)
59. <a id="ref-59"></a>[Compiler Work. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:45:12](https://www.youtube.com/watch?v=trovE-5Z_cI&t=6312s)
60. <a id="ref-60"></a>[Compiler Programming (6) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:54:53](https://www.youtube.com/watch?v=X6JC3JC8dyQ&t=3293s)
61. <a id="ref-61"></a>[Livestream: Asynchronous ogg decompression, ADPCM handling (Jonathan Blow, 2015), at 0:19:13](https://www.youtube.com/watch?v=ZhQF7QqeKN4&t=1153s)
62. <a id="ref-62"></a>[Undo Situation (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:16:10](https://www.youtube.com/watch?v=xamT3Z0N2mM&t=4570s)
63. <a id="ref-63"></a>[Treemap Viewer, part 3 (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:09:37](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=7777s)
64. <a id="ref-64"></a>[Late-Night Chill Compiler Stream (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:38:18](https://www.youtube.com/watch?v=vCw5mqZzjFk&t=5898s)
65. <a id="ref-65"></a>[Animation Export Plugin (UNOFFICIAL Jonathan Blow stream archive, 2021), at 5:19:46](https://www.youtube.com/watch?v=fLFe_Lk80ZQ&t=19186s)
66. <a id="ref-66"></a>[Programming: Compiler stuff, on not enough sleep. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:40:45](https://www.youtube.com/watch?v=gwwHZflJ13o&t=9645s)

---

Source: [`docs/spec/statements/control-flow.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/statements/control-flow.md), published with its references linked.
