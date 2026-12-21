[Specification](Specification) › [Basic concepts](Specification#basic-concepts) › Errors and diagnostics

What the compiler reports as an error, how programs report errors, and the error-return idiom.

## Compile-time errors and warnings

A compile-time error stops compilation, and no executable is produced. A warning does not stop compilation. The compiler has no general built-in warnings, so most warnings are supplied by libraries that use metaprogramming, with a few exceptions.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

The compiler can warn when some control path through a procedure does not return a value. It also warns when a struct generates a large amount of `Type_Info` data, and that warning reports the generated size in bytes. The size measures the debug information and runtime type information for the struct, not the struct itself. The warning suggests `#type_info none`, which removes almost all of that data when member type information is not needed.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

## Error messages

The error code is followed by the file path, the line, and the column. The reported position is not always the place where the mistake was made. In the log output, errors are shown in red, whereas the file output begins each error with the prefix `error:`.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

An error report can be accompanied by related context. `show error context` prints selected lines of a file, in the same form the compiler uses for its automatic context of an error. The compiler tries to omit context that contains many blank lines, and in doing so it can name the wrong line. A procedure type printed in an error message appears as [`#c_call`](Specification-Foreign-procedures-and-C-calls#calling-convention).<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

Because the compiler knows what a feature built into it does, its messages about that feature can be more precise. An error about a struct can refer to the struct declaration itself.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## Error ranges

For a unary or binary operator, the parser places the error position on the operator token, not on the rightmost part of the expression. An operator expression may have only its operator underlined, whereas a procedure call or declaration is meant to be underlined across its whole construct. When an identifier is built with incorrect location data, the caret can land at the wrong place.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## Workspace errors

A workspace can be reported as containing errors while the errors themselves are not listed. The compiler does not always exit with an error exit code when a workspace reports an error. When a workspace exists, a compiler message about a procedure includes the workspace name as well as the number.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

## Errors reported from code

`compiler report error` terminates compilation. The error it reports consists of a file name, a line number, a character number, and an error string.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

Metaprograms can perform error checks beyond those the compiler performs on its own. A compile-time error raised by a metaprogram points to the source line and column of the call site. A metaprogram cannot resolve a type-check error by inserting code that lets compilation succeed. `compiler_report` can abort compilation when a linter finds violations.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup>

## Undeclared identifiers

An identifier used without a declaration in scope is a compile-time error, and an undeclared identifier on its own is rejected with an error. The example below consists of one such identifier, with no declaration for it, and it shows that the compiler reports the bare name as an error.<sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

```jai
ship_v_shot_target_angle
```

A name that cannot be found as a variable triggers a fuzzy string match, and the closest name is shown in the message. For a file-scope placeholder that has no value, the compiler looks for near-miss declarations that would have filled it and includes them in the report.<sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

An undeclared identifier postpones compilation of the function that contains it. When no further progress is possible, the compiler reports the undeclared identifiers. Inside a struct body, an undeclared name can go unreported, because being inside the struct suppresses that diagnostic. An undeclared name that shares a scope with a compound declaration can produce a misleading message.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

## Declaration order

The compiler detects a use that precedes its declaration by comparing the positions of the two in the file. Declaring a name that already exists is a redeclaration error, and the error indicates where the first declaration is.<sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

## Parse and syntax errors

Parse errors are reported for each file separately. Within a file, only the first parse error is reported, and the compiler then stops parsing that file.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup>

A missing closing parenthesis is reported when the parser finds different syntax where it expects that parenthesis. A declaration without a semicolon is reported as a missing semicolon; jaic words it as ``expected `;` after statement``. When the position is known, the highlighted range ends at the declaration's last token.<sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup>

When an expression occupies the type position of a declaration where a constant `Type` is required, the compiler reports that a constant `Type` is needed and states the type of the expression. A missing colon or equals sign in a declaration commonly causes this error.<sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup>

## Macro expansion errors

Macro expansion happens after parsing, so an error that depends on expansion is not raised during parsing. A syntax error in code given to a macro is reported at the position where the parser expected that syntax. An undeclared identifier, by contrast, can only appear once expansion has taken place.<sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup>

An undeclared identifier that originates in a macro is reported with the file and line of the macro call. The report does not say which macro-use scope the identifier was expected to come from. A failed compile-time assertion can be reported as having occurred while an unnamed macro was being expanded.<sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup><sup>[\[57\]](#ref-57)</sup>

## Procedure call arguments

A procedure call that omits a required argument is an error. The message reports that a value for the omitted argument is missing. A call that supplies more arguments than the procedure declares is an error. The message can display the declaration that the argument name refers to.<sup>[\[58\]](#ref-58)</sup><sup>[\[59\]](#ref-59)</sup><sup>[\[60\]](#ref-60)</sup><sup>[\[61\]](#ref-61)</sup>

## Type errors

Type mistakes are reported at compile time. Some type-error reports are not implemented, and the compiler may print a request that such a report be implemented.<sup>[\[62\]](#ref-62)</sup><sup>[\[63\]](#ref-63)</sup>

An argument of the wrong type produces a type mismatch error at the point where the type is checked. In a comma-separated assignment, a type mismatch is reported against the argument that caused it, and the error gives that argument's position in the list as an argument number.<sup>[\[64\]](#ref-64)</sup><sup>[\[65\]](#ref-65)</sup><sup>[\[66\]](#ref-66)</sup>

A value that must be a struct but is not one is an error. Accessing a member that the named type does not define is an error, and so is calling a value that is not a procedure. An enum value too big for its type produces a message that states the value and the limit.<sup>[\[67\]](#ref-67)</sup><sup>[\[68\]](#ref-68)</sup><sup>[\[69\]](#ref-69)</sup><sup>[\[70\]](#ref-70)</sup>

Constructing a polymorphic struct without its required arguments is an error, although the message may be unclear. When a constructor call has a type mismatch, the construction site is left out of the report. Type mismatches inside a struct literal are reported with improved messages.<sup>[\[71\]](#ref-71)</sup><sup>[\[72\]](#ref-72)</sup><sup>[\[73\]](#ref-73)</sup>

## Silent checks

A silent check suppresses the error that a failed type match would otherwise raise. A probe that determines whether an operation is valid runs silently, so a failed probe reports nothing. A silent check can also test whether a procedure is a matching overload, without instantiating it.<sup>[\[74\]](#ref-74)</sup><sup>[\[75\]](#ref-75)</sup><sup>[\[76\]](#ref-76)</sup>

Overload matching on polymorphic procedures runs in silent mode, so a mismatch there is not reported to the user as an error. Where the compiler must handle and report an error, it uses a non-silent type check.<sup>[\[77\]](#ref-77)</sup><sup>[\[78\]](#ref-78)</sup>

## Overload resolution

Procedure-call overloads are tried in silent mode, and a mismatch is reported only when every candidate fails. An invalid candidate yields [`false`](Specification-Types#booleans) during matching. When no overload works, procedure-call checking runs again with error reporting enabled, which explains why the calls failed.<sup>[\[79\]](#ref-79)</sup><sup>[\[80\]](#ref-80)</sup><sup>[\[81\]](#ref-81)</sup><sup>[\[82\]](#ref-82)</sup>

Calling an overloaded procedure with bad arguments produces an overload resolution message, and a procedure-call error can list the candidate overloads. That message does not show the input types of the candidates. For overload failures, the location shown is the definition site, so the actual overload appears. The message gives the location of every candidate match, which is intended behaviour.<sup>[\[83\]](#ref-83)</sup><sup>[\[84\]](#ref-84)</sup><sup>[\[85\]](#ref-85)</sup><sup>[\[86\]](#ref-86)</sup><sup>[\[87\]](#ref-87)</sup>

Each overload entry records which import brought it into a namespace, so an error can explain why several overloads are present. A procedure name may be missing from the message when the procedure expression has no identifier.<sup>[\[88\]](#ref-88)</sup><sup>[\[89\]](#ref-89)</sup>

Redundant messages about overloaded procedures are not printed twice. For overloaded procedures with identical argument lists that are linked by hand through constant expressions, the messages contain extra information.<sup>[\[90\]](#ref-90)</sup><sup>[\[91\]](#ref-91)</sup>

## Polymorphic procedure errors

When an error arises at the end of a chain of function polymorphs, the output includes the polymorph parameters. The compiler does not currently report the chain of compile-time polymorphs that led to the error.<sup>[\[92\]](#ref-92)</sup><sup>[\[93\]](#ref-93)</sup>

An error raised while a polymorph is being solved makes the compiler search upward for the polymorph under solution, and that polymorph supplies the calling-site information. An error for an unresolved polymorphic procedure is delayed until polymorphing fails, so earlier binding steps can still succeed.<sup>[\[94\]](#ref-94)</sup><sup>[\[95\]](#ref-95)</sup>

## Runtime errors

At runtime, an abnormal condition, such as an out-of-bounds array or string index or a division by zero, may stop the program with a runtime error. A divisor written as a literal zero is a compile-time error. A divisor held in a variable that is zero produces a runtime panic, which carries a stack trace.<sup>[\[96\]](#ref-96)</sup><sup>[\[97\]](#ref-97)</sup>

## Internal compiler errors

The compiler can emit an internal compiler error that has no proper error message. For an input that may be legitimate, the compiler can fall back on an internal compiler error as a safety valve. If a crash occurs during compile-time execution, the compiler reports that the fault may lie in the user-level program rather than in the compiler.<sup>[\[98\]](#ref-98)</sup><sup>[\[99\]](#ref-99)</sup><sup>[\[100\]](#ref-100)</sup>

## Error values

Errors are represented as values, and procedures report them by returning values rather than by exception handling. A struct can be returned to include further details about an error.<sup>[\[101\]](#ref-101)</sup><sup>[\[102\]](#ref-102)</sup><sup>[\[103\]](#ref-103)</sup>

## Link errors

A reference to a function that has no definition produces a link error. If a dynamic library fails to load, the report lists the full chain of imports that led to the failure.<sup>[\[104\]](#ref-104)</sup><sup>[\[105\]](#ref-105)</sup>

## See also

- [Lexical structure](Specification-Lexical-structure)
- [Variable declarations](Specification-Variable-declarations)
- [Constants](Specification-Constants)
- [Initialization](Specification-Initialization)
- [Scopes and identifiers](Specification-Scopes-and-identifiers)
- [Scope export and visibility](Specification-Scope-export-and-visibility)
- [using](Specification-using)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:36:23](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=5783s)
2. <a id="ref-2"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:36:28](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=5788s)
3. <a id="ref-3"></a>[Compiler Work (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:54:38](https://www.youtube.com/watch?v=yP3Me4LzEik&t=3278s)
4. <a id="ref-4"></a>[Livestream: Improving the code positions reported in error messages (part 1) (Jonathan Blow, 2018), at 0:48:02](https://www.youtube.com/watch?v=R5mRsTIzVA8&t=2882s)
5. <a id="ref-5"></a>[Compiler Debugging and Simplification #programming #gamedev (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:54:45](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=6885s)
6. <a id="ref-6"></a>[Juicing... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:15:44](https://www.youtube.com/watch?v=QIaVIYaxTbA&t=4544s)
7. <a id="ref-7"></a>[Compiler Programming: Intrinsic for compare-and-swap. (Jonathan Blow, 2019), at 2:11:27](https://www.youtube.com/watch?v=s0Dk45RvMas&t=7887s)
8. <a id="ref-8"></a>[Harvey Dent, can we trust him? (7) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:21:04](https://www.youtube.com/watch?v=yHLOCM7h0NY&t=4864s)
9. <a id="ref-9"></a>[Animation Control 6 (Jonathan Blow, 2017), at 0:24:35](https://www.youtube.com/watch?v=No_YUmlzQXE&t=1475s)
10. <a id="ref-10"></a>[Learning Jai Programming – Episode 2 (Compiler Options \& Memory Basics, 2026), at 0:06:21](https://www.youtube.com/watch?v=uM3MVgmin-s&t=381s)
11. <a id="ref-11"></a>[Learning Jai Programming – Episode 2 (Compiler Options \& Memory Basics, 2026), at 0:05:25](https://www.youtube.com/watch?v=uM3MVgmin-s&t=325s)
12. <a id="ref-12"></a>[Late Night Tired Sokoban Error Log Reduction (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:19:45](https://www.youtube.com/watch?v=7EewJ3jrsbE&t=1185s)
13. <a id="ref-13"></a>[Q\&A, Arguments and Return Values (Jonathan Blow, 2015), at 0:07:25](https://www.youtube.com/watch?v=OdmlCAVUYlM&t=445s)
14. <a id="ref-14"></a>[Livestream: Improving the code positions reported in error messages (part 1) (Jonathan Blow, 2018), at 2:10:14](https://www.youtube.com/watch?v=R5mRsTIzVA8&t=7814s)
15. <a id="ref-15"></a>[Game Engine Programming: Sound HUD (Jonathan Blow, 2018), at 0:39:30](https://www.youtube.com/watch?v=6ajukJj5ImI&t=2370s)
16. <a id="ref-16"></a>[Harvey Dent, can we trust him? (8) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:05:25](https://www.youtube.com/watch?v=0dnr6IbeGZE&t=7525s)
17. <a id="ref-17"></a>[Compiler Demo Small Features + Improvements (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:50:12](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=6612s)
18. <a id="ref-18"></a>[Polymorphism Cleanup 5 (Jonathan Blow, 2017), at 0:52:02](https://www.youtube.com/watch?v=eG1IBlUtxIo&t=3122s)
19. <a id="ref-19"></a>[Compiler work improving the recent error message stuff (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:09:25](https://www.youtube.com/watch?v=Nd8d3rdRRYA&t=4165s)
20. <a id="ref-20"></a>[Morning Compiler Work Syntax Tree Location In File Improvement (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:43:13](https://www.youtube.com/watch?v=Tef_6J1JFfM&t=2593s)
21. <a id="ref-21"></a>[Morning Compiler Work Syntax Tree Location In File Improvement (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:33:24](https://www.youtube.com/watch?v=Tef_6J1JFfM&t=2004s)
22. <a id="ref-22"></a>["The line must be drawn HERE!!" - Jean-Luc Bresenham (5) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:27:10](https://www.youtube.com/watch?v=-ebAElUDnfc&t=8830s)
23. <a id="ref-23"></a>[Late Night Compiler Fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:12:15](https://www.youtube.com/watch?v=GfbSjS6wTfM&t=735s)
24. <a id="ref-24"></a>[High Bitrate Pro Compiler Streamer (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:24:24](https://www.youtube.com/watch?v=Qi2leGzE2NI&t=15864s)
25. <a id="ref-25"></a>[Metaprogramming: Further work on command line arguments module. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:50:40](https://www.youtube.com/watch?v=WUdOcgSASJo&t=3040s)
26. <a id="ref-26"></a>[Game Engine Programming: Compile-Time Checks in user code #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:22:36](https://www.youtube.com/watch?v=bh_GBcJIAq8&t=4956s)
27. <a id="ref-27"></a>[Slideshow Program (part 1) (Jonathan Blow, 2017), at 0:12:46](https://www.youtube.com/watch?v=t2nkimbPphY&t=766s)
28. <a id="ref-28"></a>[Default\_Metaparty (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:31:17](https://www.youtube.com/watch?v=cZ_c7ynBWKs&t=1877s)
29. <a id="ref-29"></a>[Valigo’s cursed jai macros (Wookash Podcast, 2026), at 0:19:27](https://www.youtube.com/watch?v=mBih2m_jNmE&t=1167s)
30. <a id="ref-30"></a>[Valigo’s cursed jai macros (Wookash Podcast, 2026), at 0:10:19](https://www.youtube.com/watch?v=mBih2m_jNmE&t=619s)
31. <a id="ref-31"></a>[The power and simplicity of Jai (Valigo, 2026), at 0:32:00](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=1920s)
32. <a id="ref-32"></a>[Treemap Viewer, part 3 (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:19:19](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=8359s)
33. <a id="ref-33"></a>[2mpeg4yuv — Part 2 (Tsoding Daily, 2021), at 1:55:22](https://www.youtube.com/watch?v=Zn3yHU09YwE&t=6922s)
34. <a id="ref-34"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:15:39](https://www.youtube.com/watch?v=0JNYCWXvl3Y&t=4539s)
35. <a id="ref-35"></a>[Harvey Dent, can we trust him? (9) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:20:00](https://www.youtube.com/watch?v=EmulLcXt9hE&t=8400s)
36. <a id="ref-36"></a>[Consolation Prize (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:51:17](https://www.youtube.com/watch?v=Z8sU0J5AHZM&t=3077s)
37. <a id="ref-37"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:21:29](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=4889s)
38. <a id="ref-38"></a>[Game Engine Programming: Particle Debugging (Jonathan Blow, 2018), at 1:07:18](https://www.youtube.com/watch?v=ybf9Luy1NA4&t=4038s)
39. <a id="ref-39"></a>[Quality Craftsmanship (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:33:43](https://www.youtube.com/watch?v=Sj12afDCKFc&t=9223s)
40. <a id="ref-40"></a>[Replacing printf, part 3 (Jonathan Blow, 2015), at 0:02:33](https://www.youtube.com/watch?v=ue5MOTCaqSw&t=153s)
41. <a id="ref-41"></a>[Night Time Compiler Crash Fixes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:40:14](https://www.youtube.com/watch?v=2DoZXOuuTXw&t=2414s)
42. <a id="ref-42"></a>[Late Night Compiler (powered by eggs and ham) (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:50:20](https://www.youtube.com/watch?v=8in7s_Wj13g&t=3020s)
43. <a id="ref-43"></a>[Compiler refactor optimization Scope Representation (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:42:37](https://www.youtube.com/watch?v=UoqC8HdPPPk&t=2557s)
44. <a id="ref-44"></a>[Learning Jai Programming – Episode 3 (Data Types, Variables \& Constants, 2026), at 0:28:27](https://www.youtube.com/watch?v=bSoT14x2iZE&t=1707s)
45. <a id="ref-45"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:30:57](https://www.youtube.com/watch?v=hx8laU_uyB4&t=1857s)
46. <a id="ref-46"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:10:18](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=11418s)
47. <a id="ref-47"></a>[Q\&A with Programming Language Beta Users (Jonathan Blow, 2020), at 2:37:00](https://www.youtube.com/watch?v=Wp9XD5FKZ2c&t=9420s)
48. <a id="ref-48"></a>[Compiler + Game Programming (UNOFFICIAL Jonathan Blow stream archive, 2025), at 4:09:04](https://www.youtube.com/watch?v=KY8v1dtzImA&t=14944s)
49. <a id="ref-49"></a>[Compiler work improving the recent error message stuff (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:58:32](https://www.youtube.com/watch?v=Nd8d3rdRRYA&t=3512s)
50. <a id="ref-50"></a>[Compiler work improving the recent error message stuff (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:58:46](https://www.youtube.com/watch?v=Nd8d3rdRRYA&t=3526s)
51. <a id="ref-51"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:11:37](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=697s)
52. <a id="ref-52"></a>[Compiler: Let's Fixing Bugs found by Beta Users! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:13:26](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=806s)
53. <a id="ref-53"></a>[Compiler Programming: Better Error Messages inside Macros (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:36:11](https://www.youtube.com/watch?v=aMqgFrx98Go&t=2171s)
54. <a id="ref-54"></a>[Compiler Q\&A: Macros and Iteration (Jonathan Blow, 2019), at 0:36:06](https://www.youtube.com/watch?v=6qkL_DmHOuo&t=2166s)
55. <a id="ref-55"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:39:14](https://www.youtube.com/watch?v=TpulrP96Dls&t=9554s)
56. <a id="ref-56"></a>[Compiler Programming: Better Error Messages inside Macros (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:07:50](https://www.youtube.com/watch?v=aMqgFrx98Go&t=470s)
57. <a id="ref-57"></a>[Compiler Programming: Better Error Messages inside Macros (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:12:30](https://www.youtube.com/watch?v=aMqgFrx98Go&t=4350s)
58. <a id="ref-58"></a>[Consolation Prize (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:26:13](https://www.youtube.com/watch?v=Z8sU0J5AHZM&t=1573s)
59. <a id="ref-59"></a>[Metaprogramming stuff. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:09:09](https://www.youtube.com/watch?v=c0y6oym1U_Y&t=11349s)
60. <a id="ref-60"></a>[Compiler Fixprovements (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:06:46](https://www.youtube.com/watch?v=pgGgwxjKEy8&t=406s)
61. <a id="ref-61"></a>[Compiler Fixprovements (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:18:06](https://www.youtube.com/watch?v=pgGgwxjKEy8&t=1086s)
62. <a id="ref-62"></a>[No-GPU graphics - Near Clipping Plane (Tsoding Daily, 2025), at 1:33:19](https://www.youtube.com/watch?v=MMB6pfJsx64&t=5599s)
63. <a id="ref-63"></a>[We need Faster Assembler (Tsoding Daily, 2021), at 0:01:37](https://www.youtube.com/watch?v=vOEbLg51Veg&t=97s)
64. <a id="ref-64"></a>[GetRect (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:09:13](https://www.youtube.com/watch?v=mbThrrDUXGI&t=4153s)
65. <a id="ref-65"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:28:23](https://www.youtube.com/watch?v=CttIYXCUeVY&t=1703s)
66. <a id="ref-66"></a>[Arguments and Return Values (Jonathan Blow, 2015), at 0:46:44](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2804s)
67. <a id="ref-67"></a>[Compiler Bug Fixin', maybe String Surgery if we get that far. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:05:13](https://www.youtube.com/watch?v=F98DvzBbZOo&t=11113s)
68. <a id="ref-68"></a>[Delivering Value To the Playtesters (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:03:24](https://www.youtube.com/watch?v=CfjvpKKMarI&t=204s)
69. <a id="ref-69"></a>[Harvey Dent, can we trust him? (11) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:56:33](https://www.youtube.com/watch?v=lg0PA2vOlUI&t=3393s)
70. <a id="ref-70"></a>[Programming: Compiler Bug Hunt (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:24:06](https://www.youtube.com/watch?v=mQj2EYmQ7_c&t=1446s)
71. <a id="ref-71"></a>[Compilers can compile programs. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:32:51](https://www.youtube.com/watch?v=ud6pEI8fkII&t=1971s)
72. <a id="ref-72"></a>[Sunday Night Error Message Improvement Stream (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:46:13](https://www.youtube.com/watch?v=YuvUTFwGc8M&t=2773s)
73. <a id="ref-73"></a>[Compiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:01:13](https://www.youtube.com/watch?v=X9VuZATCA5c&t=3673s)
74. <a id="ref-74"></a>[Compiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:06:35](https://www.youtube.com/watch?v=BFLHKkXJCnw&t=395s)
75. <a id="ref-75"></a>[Auto-cast (Jonathan Blow, 2015), at 0:36:22](https://www.youtube.com/watch?v=NNvaT1lpvkk&t=2182s)
76. <a id="ref-76"></a>[Compiler Programming: Polymorphism Cleanup #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:29:08](https://www.youtube.com/watch?v=29GUoTkn_kw&t=5348s)
77. <a id="ref-77"></a>[Compiler Debugging and Simplification (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:51:30](https://www.youtube.com/watch?v=kA5uhuAWsrg&t=6690s)
78. <a id="ref-78"></a>[Auto-cast (Jonathan Blow, 2015), at 0:38:30](https://www.youtube.com/watch?v=NNvaT1lpvkk&t=2310s)
79. <a id="ref-79"></a>[Compiler Situation (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:45:44](https://www.youtube.com/watch?v=jr5vcBLpp8w&t=2744s)
80. <a id="ref-80"></a>[Pressing keys on computer keyboard. (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:18:15](https://www.youtube.com/watch?v=LnWkZB7_Vbk&t=1095s)
81. <a id="ref-81"></a>[Pressing keys on computer keyboard. (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:18:23](https://www.youtube.com/watch?v=-uyWEc9l-A0&t=1103s)
82. <a id="ref-82"></a>[UI Situation (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:21:54](https://www.youtube.com/watch?v=Aw6P0qYyZE0&t=1314s)
83. <a id="ref-83"></a>[Jonathan Blow on Function Naming (Jonathan Blow Clips, 2024), at 0:04:13](https://www.youtube.com/watch?v=a2B_izyma58&t=253s)
84. <a id="ref-84"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:24:18](https://www.youtube.com/watch?v=b7HAxbhsatI&t=1458s)
85. <a id="ref-85"></a>[VRholio (UNOFFICIAL Jonathan Blow stream archive, 2024), at 0:19:52](https://www.youtube.com/watch?v=bfXC4md50bM&t=1192s)
86. <a id="ref-86"></a>[Pressing keys on computer keyboard. (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:21:39](https://www.youtube.com/watch?v=-uyWEc9l-A0&t=4899s)
87. <a id="ref-87"></a>[Jonathan Blow on Function Naming (Jonathan Blow Clips, 2024), at 0:04:43](https://www.youtube.com/watch?v=a2B_izyma58&t=283s)
88. <a id="ref-88"></a>[Compiler Programming over hotel wifi... we'll see how it goes. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:42:16](https://www.youtube.com/watch?v=IZu2p8d2Tbg&t=2536s)
89. <a id="ref-89"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:36:41](https://www.youtube.com/watch?v=RWQhXr24vr8&t=13001s)
90. <a id="ref-90"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:49:00](https://www.youtube.com/watch?v=Hc54pB7IXak&t=10140s)
91. <a id="ref-91"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:39:16](https://www.youtube.com/watch?v=Hc54pB7IXak&t=9556s)
92. <a id="ref-92"></a>[Highlight: Programming Language Beta Q\&A (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:02:24](https://www.youtube.com/watch?v=8PknIuByV2k&t=3744s)
93. <a id="ref-93"></a>[Metaprogramming: Further work on command line arguments module. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:11:05](https://www.youtube.com/watch?v=WUdOcgSASJo&t=4265s)
94. <a id="ref-94"></a>[Compiler (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:03:01](https://www.youtube.com/watch?v=X9VuZATCA5c&t=3781s)
95. <a id="ref-95"></a>[Happy Fun Compiler Bug Time (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:52:09](https://www.youtube.com/watch?v=dzhmIyyZ7XE&t=6729s)
96. <a id="ref-96"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:36:38](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=5798s)
97. <a id="ref-97"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 0:29:17](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1757s)
98. <a id="ref-98"></a>[Integrating more OpenGL - live Jai programming (Valigo, 2025), at 0:50:30](https://www.youtube.com/watch?v=uuQE4qBPPNw&t=3030s)
99. <a id="ref-99"></a>[Compiler Debugging and Simplification (4) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:27:20](https://www.youtube.com/watch?v=OXO5kjwteh8&t=1640s)
100. <a id="ref-100"></a>[Value. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:30:02](https://www.youtube.com/watch?v=tP3T5cJ8Jo4&t=9002s)
101. <a id="ref-101"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 0:04:43](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=283s)
102. <a id="ref-102"></a>[Super Stream Sunday: Q\&A, Compiler Debugging (Jonathan Blow, 2018), at 2:48:55](https://www.youtube.com/watch?v=0qgpeeMnRJ4&t=10135s)
103. <a id="ref-103"></a>[r/Jai threads (NoelWidmer, 2025)](https://www.reddit.com/r/Jai/comments/1keet4e/how_are_errors_idiomatically_predominantly/mt4j1co/)
104. <a id="ref-104"></a>[Compiler livestream: Overhauling custom link commands (Jonathan Blow, 2018), at 0:25:15](https://www.youtube.com/watch?v=AdoShhhnsQA&t=1515s)
105. <a id="ref-105"></a>[Programming: Compiler Improvementing. Also Chai. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:39:34](https://www.youtube.com/watch?v=CHm6BnaKc2E&t=13174s)

---

Source: [`docs/spec/basics/errors.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/basics/errors.md), published with its references linked.
