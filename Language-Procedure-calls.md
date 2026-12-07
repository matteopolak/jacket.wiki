Calling procedures: call syntax, resolution and evaluation.

## Call syntax

A call is written as a procedure name followed by parentheses that hold its arguments. The declaration of a procedure takes the form `my_func :: ()`, and a call takes the form `my_func()`, so the two are distinct in source text. The example below shows a call to a procedure with no arguments. <sup>[1](https://www.reddit.com/r/Jai/comments/1xtk5vt/sell_me_on_jai/19shfl0t9dx36/ "reddit-2026-11-11-sell-me-jai-19shfl0t9dx36")</sup>

```jai
my_func()
```

## Placement

Calls, along with other imperative expressions, are permitted only within the bodies of procedures. Placing a call anywhere outside a procedure body is an error. <sup>[1](https://www.youtube.com/watch?v=AwbLjR46HkY&t=4733s "tsoding-daily-2022-06-21-trying-jai-language-first-time, 1:18:53") [2](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=5312s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 1:28:32")</sup>

## Call-like expressions

A name followed by parenthesised arguments can denote a procedure call, a macro invocation, or the instantiation of a struct type. The parser records such an expression without deciding which of these it is. The compiler can settle the question later, once it knows what the name refers to. At the end of parsing, the compiler may still be unable to tell a struct invocation from a procedure call. <sup>[1](https://www.youtube.com/watch?v=-fqhg2wb8QE&t=3416s "jblow-stream-2020-01-08-programming-compiler-stuff, 0:56:56") [2](https://www.youtube.com/watch?v=IMQy_H4FWlI&t=613s "jblow-clips-2026-10-19-why-cs-typedef-makes-parsing-harder, 0:10:13") [3](https://www.youtube.com/watch?v=IMQy_H4FWlI&t=625s "jblow-clips-2026-10-19-why-cs-typedef-makes-parsing-harder, 0:10:25") [4](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=4463s "jblow-stream-2020-06-22-programming-discussion-making-programming, 1:14:23")</sup>

## Resolution

The compiler resolves a call by searching for its name among compiled procedures, and it generates the call once a matching procedure is found. When several procedures visible at the call share a name, the compiler performs overload resolution among them. Calling an overloaded procedure in the ordinary way requires no type annotations. Resolution may involve overloaded operators and polymorphic procedures. For a simple arithmetic operation, the procedure that is called is fixed at compile time. <sup>[1](https://www.youtube.com/watch?v=kslvmVyf8f8&t=6967s "tsoding-daily-2021-06-03-what-functions-actually-compile, 1:56:07") [2](https://www.youtube.com/watch?v=F98DvzBbZOo&t=8227s "jblow-stream-2020-12-03-compiler-bug-fixin-maybe-string-surgery, 2:17:07") [3](https://www.youtube.com/watch?v=F98DvzBbZOo&t=8926s "jblow-stream-2020-12-03-compiler-bug-fixin-maybe-string-surgery, 2:28:46") [4](https://www.youtube.com/watch?v=dphFII2exy4&t=919s "jblow-clips-2026-10-24-hidden-cost-sharing-compilers-syntax-tree, 0:15:19") [5](https://www.youtube.com/watch?v=3TwEaRZ4H3w&t=3962s "jblow-2018-01-13-libraries-discussion, 1:06:02")</sup>

## Evaluation

A procedure's behaviour does not take place unless the procedure is called. A procedure counts as used once a second procedure invokes it directly, or stores it in a variable. <sup>[1](https://www.youtube.com/watch?v=kAOYy-AaYHQ&t=2835s "jblow-stream-2020-06-22-programming-player-turning-transaction-system-2, 0:47:15") [2](https://www.youtube.com/watch?v=RBBtsXBCAVI&t=1508s "jblow-stream-2020-07-23-programming-lets-compiler-fixing-problems, 0:25:08")</sup>

When a call is used in an expression, its value is the procedure's first return value. A declaration or assignment may take a procedure call as its right-hand side. <sup>[1](https://www.youtube.com/watch?v=vvSdRs06lhM&t=2126s "jblow-stream-2021-06-25-compiler-quality-improvement, 0:35:26") [2](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=7270s "valigo-2025-10-28-even-amazon-cant-lay-me-off, 2:01:10")</sup>

## Compile-time calls

A function call prefixed with `#run` is evaluated at compile time. The expression yields the value returned by the procedure. <sup>[1](https://www.youtube.com/watch?v=Y1RQHM9G4AM&t=351s "judah-2023-04-14-jai-w-judah-001-insert-run, 0:05:51")</sup>

## Argument passing

When a procedure accepts a struct value, passing a pointer to that struct can cause an implicit dereference, and a pointer to a `Format` struct is implicitly dereferenced when handed to a procedure taking that struct. <sup>[1](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=9396s "valigo-2025-02-02-jai-metaprogramming-detecting-implicit, 2:36:36") [2](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=9530s "valigo-2025-02-02-jai-metaprogramming-detecting-implicit, 2:38:50")</sup>

## The `procedure_of` operator

The `procedure_of` form, applied to a call expression, resolves the call to a particular procedure without executing it. Applying it to a procedure that does not exist is a compiler error. The example below shows `procedure_of` applied to the call `B of five`. <sup>[1](https://www.youtube.com/watch?v=gwwHZflJ13o&t=11562s "jblow-stream-2020-12-03-programming-compiler-stuff-not-enough-sleep, 3:12:42") [2](https://www.youtube.com/watch?v=y-d6GXNsbX4&t=3249s "jblow-2018-06-06-compiler-demo-small-features-improvements, 0:54:09") [3](https://www.youtube.com/watch?v=y-d6GXNsbX4&t=3174s "jblow-2018-06-06-compiler-demo-small-features-improvements, 0:52:54")</sup>

```jai
resolved is procedure of call B of five
```

## Errors

A call that leaves out a required argument is an error. The compiler can report a call that did not match. A call through a pointer that the compiler knows to be null is rejected during code generation, even when the call would otherwise run at runtime. <sup>[1](https://www.youtube.com/watch?v=4nXew3l2sfg&t=1522s "jblow-2018-09-20-game-engine-programming-animation-graph-features, 0:25:22") [2](https://www.youtube.com/watch?v=Xe3Ze0rMwsE&t=10272s "jblow-stream-2019-01-29-new-years-streamve-compiler-programming, 2:51:12") [3](https://www.youtube.com/watch?v=RWQhXr24vr8&t=12616s "jblow-stream-2019-01-29-christmastream-compiler-programming-1, 3:30:16")</sup>

---

Generated from [`docs/language/procedure-calls.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/procedure-calls.md). Fix the source, not this page.
