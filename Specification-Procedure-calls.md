[Specification](Specification) › [Procedures](Specification#procedures) › Procedure calls

Calling procedures: call syntax, resolution and evaluation.

## Call syntax

A call is written as a procedure name followed by parentheses that hold its arguments. The declaration of a procedure takes the form `my_func :: ()`, and a call takes the form `my_func()`, so the two are distinct in source text. The example below shows a call to a procedure with no arguments.<sup>[\[1\]](#ref-1)</sup>

```jai
my_func()
```

## Placement

Calls, along with other imperative expressions, are permitted only within the bodies of procedures. Placing a call anywhere outside a procedure body is an error.<sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

## Call-like expressions

A name followed by parenthesised arguments can denote a procedure call, a macro invocation, or the instantiation of a struct type. The parser records such an expression without deciding which of these it is. The compiler can settle the question later, once it knows what the name refers to. At the end of parsing, the compiler may still be unable to tell a struct invocation from a procedure call.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

## Resolution

The compiler resolves a call by searching for its name among compiled procedures, and it generates the call once a matching procedure is found. When several procedures visible at the call share a name, the compiler performs overload resolution among them. Calling an overloaded procedure in the ordinary way requires no type annotations. Resolution may involve overloaded operators and polymorphic procedures. For a simple arithmetic operation, the procedure that is called is fixed at compile time.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

## Evaluation

A procedure's behaviour does not take place unless the procedure is called. A procedure counts as used once a second procedure invokes it directly, or stores it in a variable.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

When a call is used in an expression, its value is the procedure's first return value. A declaration or assignment may take a procedure call as its right-hand side.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

## Compile-time calls

A function call prefixed with [`#run`](Specification-run#form) is evaluated at compile time. The expression yields the value returned by the procedure.<sup>[\[17\]](#ref-17)</sup>

## Argument passing

When a procedure accepts a struct value, passing a pointer to that struct can cause an implicit dereference, and a pointer to a `Format` struct is implicitly dereferenced when handed to a procedure taking that struct.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

## The `#procedure_of_call` directive

`#procedure_of_call`, applied to a call expression, resolves the call to the procedure it would run, without running it. Applying it to a name that does not exist is a compiler error.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

```jai
resolved :: #procedure_of_call combine("a", "b");
```

## Errors

A call that leaves out a required argument is an error. The compiler can report a call that did not match. A call through a pointer that the compiler knows to be null is rejected during code generation, even when the call would otherwise run at runtime.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

## See also

- [Procedures](Specification-Procedures)
- [Procedure declarations and bodies](Specification-Procedure-declarations-and-bodies)
- [Procedure types and values](Specification-Procedure-types-and-values)
- [Parameters and arguments](Specification-Parameters-and-arguments)
- [Default, named and optional arguments](Specification-Default-named-and-optional-arguments)
- [Variadic arguments](Specification-Variadic-arguments)
- [Return values](Specification-Return-values)
- [Lambdas and nested procedures](Specification-Lambdas-and-nested-procedures)
- [Inlining](Specification-Inlining)
- [Procedure overloading](Specification-Procedure-overloading)
- [The program entry point](Specification-The-program-entry-point)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[r/Jai threads (BananaOfHappiness, 2026)](https://www.reddit.com/r/Jai/comments/1xtk5vt/sell_me_on_jai/19shfl0t9dx36/)
2. <a id="ref-2"></a>[Trying Jai Language for the First Time (Tsoding Daily, 2022), at 1:18:53](https://www.youtube.com/watch?v=AwbLjR46HkY&t=4733s)
3. <a id="ref-3"></a>[Spooky Hallowe'en Documentating with \*snacks\* starring Confetti Party Sugar Cookie (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:28:32](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=5312s)
4. <a id="ref-4"></a>[Programming: Compiler Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:56:56](https://www.youtube.com/watch?v=-fqhg2wb8QE&t=3416s)
5. <a id="ref-5"></a>[Why C's typedef Makes Parsing Harder (Jonathan Blow Clips, 2026), at 0:10:13](https://www.youtube.com/watch?v=IMQy_H4FWlI&t=613s)
6. <a id="ref-6"></a>[Why C's typedef Makes Parsing Harder (Jonathan Blow Clips, 2026), at 0:10:25](https://www.youtube.com/watch?v=IMQy_H4FWlI&t=625s)
7. <a id="ref-7"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:14:23](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=4463s)
8. <a id="ref-8"></a>[what Functions ACTUALLY compile to (Tsoding Daily, 2021), at 1:56:07](https://www.youtube.com/watch?v=kslvmVyf8f8&t=6967s)
9. <a id="ref-9"></a>[Compiler Bug Fixin', maybe String Surgery if we get that far. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:17:07](https://www.youtube.com/watch?v=F98DvzBbZOo&t=8227s)
10. <a id="ref-10"></a>[Compiler Bug Fixin', maybe String Surgery if we get that far. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:28:46](https://www.youtube.com/watch?v=F98DvzBbZOo&t=8926s)
11. <a id="ref-11"></a>[The Hidden Cost of Sharing a Compiler's Syntax Tree (Jonathan Blow Clips, 2026), at 0:15:19](https://www.youtube.com/watch?v=dphFII2exy4&t=919s)
12. <a id="ref-12"></a>[Libraries Discussion (Jonathan Blow, 2018), at 1:06:02](https://www.youtube.com/watch?v=3TwEaRZ4H3w&t=3962s)
13. <a id="ref-13"></a>[Programming: Player Turning and the Transaction System (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:47:15](https://www.youtube.com/watch?v=kAOYy-AaYHQ&t=2835s)
14. <a id="ref-14"></a>[Programming: Let's Compiler Fixing Problems (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:25:08](https://www.youtube.com/watch?v=RBBtsXBCAVI&t=1508s)
15. <a id="ref-15"></a>[Compiler Quality Improvement (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:35:26](https://www.youtube.com/watch?v=vvSdRs06lhM&t=2126s)
16. <a id="ref-16"></a>[Even Amazon can't lay me off and prevent me from working on native Linux applications in Jai (Valigo, 2025), at 2:01:10](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=7270s)
17. <a id="ref-17"></a>[Jai w/ Judah 001: #insert \& #run (Judah, 2023), at 0:05:51](https://www.youtube.com/watch?v=Y1RQHM9G4AM&t=351s)
18. <a id="ref-18"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 2:36:36](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=9396s)
19. <a id="ref-19"></a>[Jai metaprogramming - detecting implicit dereferences (Valigo, 2025), at 2:38:50](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=9530s)
20. <a id="ref-20"></a>[Programming: Compiler stuff, on not enough sleep. (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:12:42](https://www.youtube.com/watch?v=gwwHZflJ13o&t=11562s)
21. <a id="ref-21"></a>[Compiler Demo: Small Features + Improvements (Jonathan Blow, 2018), at 0:54:09](https://www.youtube.com/watch?v=y-d6GXNsbX4&t=3249s)
22. <a id="ref-22"></a>[Compiler Demo: Small Features + Improvements (Jonathan Blow, 2018), at 0:52:54](https://www.youtube.com/watch?v=y-d6GXNsbX4&t=3174s)
23. <a id="ref-23"></a>[Game Engine Programming: Animation Graph Features (Jonathan Blow, 2018), at 0:25:22](https://www.youtube.com/watch?v=4nXew3l2sfg&t=1522s)
24. <a id="ref-24"></a>[New Year's Streamve Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:51:12](https://www.youtube.com/watch?v=Xe3Ze0rMwsE&t=10272s)
25. <a id="ref-25"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:30:16](https://www.youtube.com/watch?v=RWQhXr24vr8&t=12616s)

---

Source: [`docs/spec/procedures/procedure-calls.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/procedures/procedure-calls.md), published with its references linked.
