Operators, precedence and the conditional expression `ifx`.

## Operator declarations

Programmers may introduce operators of their own. The parser classifies each operator occurrence as unary or binary and selects the matching operator. Operators are lowered to procedure calls, and the compiler can choose an implementation based on the types of the operands. <sup>[1](https://www.youtube.com/watch?v=Fl3CV7L6faQ&t=9364s "jblow-2017-01-29-livestream-hotloaded-variable-tweak-file, 2:36:04") [2](https://www.youtube.com/watch?v=dzhmIyyZ7XE&t=4710s "jblow-stream-2019-01-29-happy-fun-compiler-bug-time, 1:18:30") [3](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=363s "jblow-2016-08-23-demo-operator-overloading, 0:06:03") [4](https://www.youtube.com/watch?v=f1Ljrpee6IU&t=2179s "jblow-2015-04-20-hammering-font-code-1-2, 0:36:19") [5](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=1789s "jblow-2016-08-23-demo-operator-overloading, 0:29:49")</sup>

## Named infix operators

An arbitrary identifier can be used as an infix operator once it is quoted in the required way. A named infix operator takes a single tick in its syntax. A binary infix operator may also be written as an operator name in single quotes between its two operands. <sup>[1](https://www.youtube.com/watch?v=eQouWcMqEoE&t=7888s "jblow-stream-2019-01-29-big-compiler-refactor, 2:11:28") [2](https://www.youtube.com/watch?v=dKqujbVGvFM&t=3044s "jblow-stream-2019-01-29-super-stream-sunday-compiler-debugging-2, 0:50:44") [3](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=1280s "jblow-2016-08-23-demo-operator-overloading, 0:21:20")</sup>

## Operand checks

Binary operators check their operands peer to peer, so the literal in `mask = 1` is checked against the type of `mask`. Division with a `U8` and an `S64` operand implicitly upcasts the `U8` operand to `S64` before dividing. For the minus operator, the compiler checks the signedness of the operands strictly. A binary operator that the compiler does not support is reported as an error, and a mismatch between the arguments of `operator +` is reported as an error. A declaration cannot be the right operand of a binary operator, and the parser reports an error when one appears. <sup>[1](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/ "reddit-2023-02-10-transcript-december-2022-qa-10yion6-l1, 98") [2](https://www.youtube.com/watch?v=cuQ2Ity88Ag&t=2766s "jblow-stream-2021-03-21-compiler-programming-polymorphisthmus, 0:46:06") [3](https://www.youtube.com/watch?v=c0y6oym1U_Y&t=7815s "jblow-stream-2020-01-07-metaprogramming-stuff-2, 2:10:15") [4](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=6823s "valigo-2025-10-28-even-amazon-cant-lay-me-off, 1:53:43") [5](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=23049s "jblow-stream-2020-12-03-programming-compiler-stuff-maybe-ship, 6:24:09") [6](https://www.youtube.com/watch?v=2DoZXOuuTXw&t=6120s "jblow-stream-2019-01-29-night-time-compiler-crash-fixes, 1:42:00")</sup>

## Operator overloading

The compile-time `operator*` derives the unit of its returned `Quantity` from the types of both operands. An overloaded `operator +` declaration may take `#symmetric` after its parameter list. An overloaded operator may take a type parameter, and its return type may be that same parameter. <sup>[1](https://www.youtube.com/watch?v=2wBWC1FsueQ&t=4630s "jblow-stream-2025-03-19-overtime-contingency-protocol, 1:17:10") [2](https://www.youtube.com/watch?v=ok-4_Ybu150&t=122s "jblow-stream-2021-11-27-blast-processing, 0:02:02")</sup>

```jai
operator+ :: (a: $Q1/Quantity, b: Q1) -> Q1 { return .{a.value+b.value}; }
```

Overloading the assignment operator `=` is not permitted, and the compiler does not allow overloading the dot operator. Overloading `operator ()` has no implementation at present. Code that uses an `operator *` overload for a type without one is reported as an error. <sup>[1](https://www.youtube.com/watch?v=oa5hJ4bTCoc&t=2214s "valentin-ignatev-2026-04-16-ai-jai-future-programming, 0:36:54") [2](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=2200s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by-kuemxj1hb4, 0:36:40") [3](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=3159s "jblow-2016-08-23-demo-operator-overloading, 0:52:39") [4](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=3177s "jblow-2016-08-23-demo-operator-overloading, 0:52:57") [5](https://www.youtube.com/watch?v=DKL-8EmqoIU&t=1166s "jblow-2017-07-30-animation-blending-improvement-1, 0:19:26")</sup>

## Assignment operators

Without a user definition of `operator *=`, the compiler falls back to `operator *` and then an implicit assignment. The compound `||=` evaluates its right-hand expression only when the left side requires it. <sup>[1](https://www.youtube.com/watch?v=cpPsfcxP4lg&t=699s "jblow-2016-08-23-demo-operator-overloading, 0:11:39") [2](https://www.youtube.com/watch?v=T45_0H727_4&t=10512s "jblow-stream-2021-07-28-harvey-dent-can-we-trust-him, 2:55:12")</sup>

```jai
dragging ||= maybe_drag_ghost(*red_ghost);
```

## Arithmetic

Runtime arithmetic is unchecked by default, and overflow checks for binary `+`, `-` and `*` are disabled by default and can be enabled in the compiler. With checks on, generated code tests results at run time and invokes the overflow handler once a value exceeds its type. Overflow detection applies to all types, back ends and supported operations. Assigning `.FATAL` to `options.arithmetic_overflow_check` makes an arithmetic overflow panic at run time. <sup>[1](https://www.youtube.com/watch?v=K5874b09sVY&t=2685s "jblow-stream-2023-09-01-morning-compiler, 0:44:45") [2](https://www.youtube.com/watch?v=t0ZewyXHmmw&t=4035s "jblow-stream-2023-09-02-going-over-sokoban-looking-arithmetic-overflows, 1:07:15") [3](https://www.youtube.com/watch?v=1J29gpd8lP4&t=11688s "jblow-stream-2023-09-02-i-hate-x86-instruction-encoding, 3:14:48") [4](https://www.youtube.com/watch?v=K5874b09sVY&t=9166s "jblow-stream-2023-09-01-morning-compiler, 2:32:46") [5](https://www.youtube.com/watch?v=5Z4tsESuURo&t=1255s "jblow-stream-2023-09-03-creating-tests-patriotically-tired-late-night, 0:20:55") [6](https://www.youtube.com/watch?v=5Z4tsESuURo&t=1874s "jblow-stream-2023-09-03-creating-tests-patriotically-tired-late-night, 0:31:14")</sup>

```jai
options.arithmetic_overflow_check = .FATAL;
```

## Addition, concatenation and increment

The addition operator applies to numbers and does not apply to strings. Jai has no string concatenation operator. Jai has no increment operator and no decrement operator, so `++` and `--` are not part of the language. <sup>[1](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1784s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 0:29:44") [2](https://www.youtube.com/watch?v=FduMy4UB9yA&t=6432s "jblow-stream-2019-01-29-super-stream-sunday-launcher-box, 1:47:12") [3](https://www.youtube.com/watch?v=8WRXIveOQm4&t=6246s "jblow-2018-02-05-super-stream-sunday-launcher-box-2, 1:44:06") [4](https://www.youtube.com/watch?v=BFSemTDX9Go&t=1753s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 0:29:13") [5](https://www.youtube.com/watch?v=yP3Me4LzEik&t=7988s "jblow-stream-2019-01-29-compiler-work-yp3me4lzeik, 2:13:08") [6](https://www.youtube.com/watch?v=aD9gdTr98YU&t=2793s "jblow-stream-2025-02-27-we-have-been-kicking-compiler-butt, 0:46:33")</sup>

## Equality

Comparisons of struct or array operands do not call an overloaded `==`. The language does not generate `==` for structs automatically. A `==` whose left side is `float64` and whose right side is `int` is reported as an error. <sup>[1](https://www.youtube.com/watch?v=nnEyR5DleQs&t=7677s "jblow-stream-2021-11-13-late-night-compiler-fixprovements, 2:07:57") [2](https://www.youtube.com/watch?v=xNZr6wqm3Ik&t=85s "jblow-2023-05-15-treemap-viewer-part-5, 0:01:25") [3](https://www.youtube.com/watch?v=wys4hGQTFvo&t=4309s "jblow-2017-02-01-game-engine-programming-animation-playback, 1:11:49")</sup>

## Boolean and logical operators

Boolean operators use short-circuit evaluation. Logical operators test each operand for truth on its own. Applying `not` requires an explicit cast to `bool`. An overloaded `!` may turn a value into a boolean, and the overload's return type must be `bool`. <sup>[1](https://www.youtube.com/watch?v=BFSemTDX9Go&t=322s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 0:05:22") [2](https://www.youtube.com/watch?v=yO6vyTKXBoE&t=12894s "jblow-stream-2019-01-29-compiler-bug-fixin-yo6vytkxboe, 3:34:54") [3](https://www.youtube.com/watch?v=xAadhTR8P7g&t=7270s "jblow-stream-2021-03-24-making-gains, 2:01:10") [4](https://www.youtube.com/watch?v=oa5hJ4bTCoc&t=2191s "valentin-ignatev-2026-04-16-ai-jai-future-programming, 0:36:31")</sup>

## Rotations

The language provides bitwise rotate operators. A rotation is valid when its amount exceeds the word size. <sup>[1](https://www.youtube.com/watch?v=XmmAYPxT3vo&t=9441s "jblow-stream-2020-07-23-programming-night-time-compiler-programming, 2:37:21") [2](https://www.youtube.com/watch?v=DnzHZHzRJq8&t=1850s "jblow-stream-2020-07-23-compiler-pro-gramming-various-operator-stuff-dnzhzhzrjq8, 0:30:50")</sup>

## Constant expressions

Constant expressions are always evaluated at compile time. A unary or binary operator applied to constants yields a constant. <sup>[1](https://www.youtube.com/watch?v=-U76rEVymZE&t=3501s "jblow-stream-2021-11-12-late-night-compiler-tweaks, 0:58:21") [2](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27454s "jblow-stream-2020-12-03-programming-compiler-stuff-maybe-ship, 7:37:34") [3](https://www.youtube.com/watch?v=juXdhS_erNQ&t=7836s "jblow-stream-2021-11-25-compiler-work-sorry-fake-news-marathon, 2:10:36")</sup>

## Addresses and pointers

Taking an address uses a star attached to the operand, not one attached to the declaration. The compiler supplies storage automatically for some values whose address is taken. Applying the address operator to a field of a global struct, or to a struct literal, gives a pointer that is constant at compile time. <sup>[1](https://www.youtube.com/watch?v=RIJtKO8Bywc&t=815s "jblow-clips-2026-11-20-jonathan-blow-why-cs-declaration-syntax, 0:13:35") [2](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=3595s "jblow-stream-2023-05-03-compiler-q-plus-chai-ice-cream, 0:59:55") [3](https://www.youtube.com/watch?v=gwwHZflJ13o&t=2161s "jblow-stream-2020-12-03-programming-compiler-stuff-not-enough-sleep, 0:36:01")</sup>

The unary `*` also applies to types, not only to values. The postfix `.*` operator is unary. Use of the superseded dereference form is an error. <sup>[1](https://www.youtube.com/watch?v=0lGSTBqJ2nM&t=255s "jblow-clips-2026-02-09-jonathan-blow-metaprogramming, 0:04:15") [2](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=20203s "jblow-stream-2020-12-03-programming-compiler-stuff-maybe-ship, 5:36:43") [3](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=3935s "valigo-2025-02-02-jai-metaprogramming-detecting-implicit, 1:05:35")</sup>

## Pointer arithmetic and casts

Arithmetic on pointers is supported. Adding or subtracting a constant from a pointer is treated as a constant. A pointer written as the right operand of `+` is rejected as incorrect pointer arithmetic. A pointer to `Bar` converts to a pointer to `Foo` when all of `Foo`'s fields appear first in `Bar`'s struct. <sup>[1](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/mt38sf7/ "reddit-2025-05-19-why-dont-jai-users-share-their-mt38sf7") [2](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=25279s "jblow-stream-2020-12-03-programming-compiler-stuff-maybe-ship, 7:01:19") [3](https://www.youtube.com/watch?v=Hc54pB7IXak&t=6634s "jblow-stream-2021-05-15-bugsnax-from-mailbag, 1:50:34") [4](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=1963s "valigo-2026-06-16-power-simplicity-jai, 0:32:43")</sup>

## Member access and subscripts

The dot operator reaches members through a pointer, and the language has no separate arrow operator. A dot whose right side is a field name accesses a field and does not by itself make the expression a dereference. The dot operator may be applied to a namespace. Array subscripts accept enum values as indices. <sup>[1](https://www.youtube.com/watch?v=RWQhXr24vr8&t=33129s "jblow-stream-2019-01-29-christmastream-compiler-programming-1, 9:12:09") [2](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=3350s "valigo-2025-02-02-jai-metaprogramming-detecting-implicit, 0:55:50") [3](https://www.youtube.com/watch?v=XJsgTjxSCcc&t=4199s "jblow-2015-04-26-char-directive-starting-operator, 1:09:59") [4](https://www.youtube.com/watch?v=LPdMNsL5MgI&t=7527s "jblow-2024-09-16-compiler-q-september-2024, 2:05:27")</sup>

## Comma operator

In a comma-separated assignment, each target may be any expression, such as an array element. A variable cannot be declared within the comma operator. Within an argument list, the comma operator sets the context for the duration of the call, the same effect as pushing that context by hand. End users cannot give operators new comma modifiers. <sup>[1](https://www.youtube.com/watch?v=CttIYXCUeVY&t=2120s "jblow-2015-03-10-arguments-return-values, 0:35:20") [2](https://www.youtube.com/watch?v=0lzLYyagy20&t=13805s "jblow-stream-2020-07-23-programming-ocean-antics, 3:50:05") [3](https://www.youtube.com/watch?v=f9VZpoRsq_Q&t=10602s "jblow-stream-2025-03-17-documentholio, 2:56:42") [4](https://www.youtube.com/watch?v=IKhtfalenr4&t=572s "jblow-stream-2020-12-04-game-programming-bard-situation, 0:09:32")</sup>

## Precedence and associativity

Almost all operators are left-associative, and the parser has no right-associative operators. Parentheses override the evaluation order, so the enclosed expressions are evaluated first. Parentheses are not required around every subexpression. A cast binds more loosely than a bit shift, and more loosely than `&`. Precedence 10 belongs to the dot operator in its binary form. <sup>[1](https://www.reddit.com/r/Jai/comments/1ac8mym/leftassociative_exponentiation/ "reddit-2024-01-27-leftassociative-exponentiation-1ac8mym") [2](https://www.youtube.com/watch?v=fIPO4G42wYE&t=3716s "jblow-2024-01-26-discussion-casey-muratori-about-how-easy, 1:01:56") [3](https://www.youtube.com/watch?v=BFSemTDX9Go&t=2313s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 0:38:33") [4](https://www.youtube.com/watch?v=nxU9ihdxC-8&t=2791s "onelivesleft-2021-12-05-advent-code-2021-day-5-jai, 0:46:31") [5](https://www.youtube.com/watch?v=LwXqaiSI-1Y&t=21026s "jblow-stream-2020-12-04-improve-compiler-libraries, 5:50:26") [6](https://www.youtube.com/watch?v=XJsgTjxSCcc&t=4128s "jblow-2015-04-26-char-directive-starting-operator, 1:08:48")</sup>

```jai
x.y
```

---

Generated from [`docs/language/operators.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/operators.md). Fix the source, not this page.
