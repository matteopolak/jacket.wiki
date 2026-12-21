[Specification](Specification) › [Expressions and operators](Specification#expressions-and-operators) › or_else and or_return

The `or_else` and `or_return` macros for handling failure values.

## or_else

### Form and evaluation

The `or_else` behaviour is implemented as a macro in user code. Its argument must be a procedure call, and giving any other expression is reported as an error. The argument is taken as code, and it is not evaluated at the call site.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

### Behaviour

The macro reads the second return value of the call, and when that value is false it yields the default result. The macro can turn a procedure call into code that returns early from the target procedure.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

### Type checking

The macro keeps type checking intact, so an argument of the wrong expected type is a compile error. The example below checks that the call's second return value is a `bool` and takes `T` from the type of the first.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

```
if second_return_type != bool {
return false, tprint("Expected second return type to be bool, but it was %", second_return_type);
}
T = first_return_type;
```

## or_return

### Definition and argument

`or_return` is a metaprogram that wraps procedure calls and processes the values they return. `or_return` accepts procedure calls as its argument, and applying `or_return` to an expression that is not a call is a compile error, as the line below shows.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

```
or return foo
```

### Behaviour and result

When the last return value of the wrapped call evaluates to false, the macro returns from the surrounding procedure. The result of `or_return` can be assigned to a variable, as the line below shows with `destination`.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

```
destination = or_return of this
```

### Return values

The surrounding procedure may have named or unnamed return values, with no restriction between the two. The macro can check whether each return value of the surrounding procedure has a name. `or_return` supports up to ten return values.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

### Expansion

At runtime only the expansion of the macro is present; the macro itself is not. The expansion is checked for syntax and fully type-checked.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

### Restrictions

A procedure that returns `void` cannot contain `or_return`, and doing so is a compile error. The meta program behind `or_return` must be executed in the build file.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## See also

- [Operators and expressions](Specification-Operators-and-expressions)
- [Operator precedence](Specification-Operator-precedence)
- [Comparison and assignment](Specification-Comparison-and-assignment)
- [Bitwise operators and shifts](Specification-Bitwise-operators-and-shifts)
- [Operator overloading](Specification-Operator-overloading)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 3:18:55](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=11935s)
2. <a id="ref-2"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 1:56:09](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=6969s)
3. <a id="ref-3"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 1:57:00](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=7020s)
4. <a id="ref-4"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 1:51:54](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=6714s)
5. <a id="ref-5"></a>[Metaprogramming in Jai - implementing Odin's or\_return as Jai macro \[part 1\] (Valigo, 2024), at 2:22:22](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=8542s)
6. <a id="ref-6"></a>[Metaprogramming in Jai - implementing Odin's or\_return as Jai macro \[part 1\] (Valigo, 2024), at 2:20:43](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=8443s)
7. <a id="ref-7"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 3:47:19](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=13639s)
8. <a id="ref-8"></a>[Valigo’s cursed jai macros (Wookash Podcast, 2026), at 0:01:12](https://www.youtube.com/watch?v=mBih2m_jNmE&t=72s)
9. <a id="ref-9"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 3:43:44](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=13424s)
10. <a id="ref-10"></a>[Valigo’s cursed jai macros (Wookash Podcast, 2026), at 0:19:01](https://www.youtube.com/watch?v=mBih2m_jNmE&t=1141s)
11. <a id="ref-11"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 2:58:20](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=10700s)
12. <a id="ref-12"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 3:39:54](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=13194s)
13. <a id="ref-13"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 1:10:17](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=4217s)
14. <a id="ref-14"></a>[Jai game tools programming, Windows edition \[took a massive W\] (Valigo, 2025), at 0:16:30](https://www.youtube.com/watch?v=GOVgPaLyHE0&t=990s)
15. <a id="ref-15"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 3:37:37](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=13057s)
16. <a id="ref-16"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 1:13:21](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=4401s)
17. <a id="ref-17"></a>[Valigo’s cursed jai macros (Wookash Podcast, 2026), at 0:07:38](https://www.youtube.com/watch?v=mBih2m_jNmE&t=458s)
18. <a id="ref-18"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 1:11:29](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=4289s)
19. <a id="ref-19"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 1:14:34](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=4474s)
20. <a id="ref-20"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 2:01:49](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=7309s)
21. <a id="ref-21"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 4:14:44](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=15284s)

---

Source: [`docs/spec/expressions/or-operators.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/expressions/or-operators.md), published with its references linked.
