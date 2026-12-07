The `or_else` and `or_return` macros for handling failure values.

## or_else

### Form and evaluation

The `or_else` behaviour is implemented as a macro in user code. Its argument must be a procedure call, and giving any other expression is reported as an error. The argument is taken as code, and it is not evaluated at the call site. <sup>[1](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=11935s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 3:18:55") [2](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=6969s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 1:56:09") [3](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=7020s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 1:57:00")</sup>

### Behaviour

The macro reads the second return value of the call, and when that value is false it yields the default result. The macro can turn a procedure call into code that returns early from the target procedure. <sup>[1](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=6714s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 1:51:54") [2](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=8542s "valigo-2024-12-28-metaprogramming-jai-implementing-odins-return-as, 2:22:22")</sup>

### Type checking

The macro keeps type checking intact, so an argument of the wrong expected type is a compile error. The example below checks that the call's second return value is a `bool` and takes `T` from the type of the first. <sup>[1](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=8443s "valigo-2024-12-28-metaprogramming-jai-implementing-odins-return-as, 2:20:43") [2](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=13639s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 3:47:19")</sup>

```
if second_return_type != bool {
return false, tprint("Expected second return type to be bool, but it was %", second_return_type);
}
T = first_return_type;
```

## or_return

### Definition and argument

`or_return` is a metaprogram that wraps procedure calls and processes the values they return. `or_return` accepts procedure calls as its argument, and applying `or_return` to an expression that is not a call is a compile error, as the line below shows. <sup>[1](https://www.youtube.com/watch?v=mBih2m_jNmE&t=72s "wookash-podcast-2026-04-22-valigos-cursed-jai-macros, 0:01:12") [2](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=13424s "valigo-2025-01-17-releasing-else-return-macros-today, 3:43:44") [3](https://www.youtube.com/watch?v=mBih2m_jNmE&t=1141s "wookash-podcast-2026-04-22-valigos-cursed-jai-macros, 0:19:01") [4](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=10700s "valigo-2025-01-17-releasing-else-return-macros-today, 2:58:20")</sup>

```
or return foo
```

### Behaviour and result

When the last return value of the wrapped call evaluates to false, the macro returns from the surrounding procedure. The result of `or_return` can be assigned to a variable, as the line below shows with `destination`. <sup>[1](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=13194s "valigo-2025-01-17-releasing-else-return-macros-today, 3:39:54") [2](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=4217s "valigo-2025-01-17-releasing-else-return-macros-today, 1:10:17") [3](https://www.youtube.com/watch?v=GOVgPaLyHE0&t=990s "valigo-2025-01-18-jai-game-tools-programming-windows-edition, 0:16:30")</sup>

```
destination = or_return of this
```

### Return values

The surrounding procedure may have named or unnamed return values, with no restriction between the two. The macro can check whether each return value of the surrounding procedure has a name. `or_return` supports up to ten return values. <sup>[1](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=13057s "valigo-2025-01-17-releasing-else-return-macros-today, 3:37:37") [2](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=4401s "valigo-2025-01-17-releasing-else-return-macros-today, 1:13:21") [3](https://www.youtube.com/watch?v=mBih2m_jNmE&t=458s "wookash-podcast-2026-04-22-valigos-cursed-jai-macros, 0:07:38")</sup>

### Expansion

At runtime only the expansion of the macro is present; the macro itself is not. The expansion is checked for syntax and fully type-checked. <sup>[1](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=4289s "valigo-2025-01-17-releasing-else-return-macros-today, 1:11:29") [2](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=4474s "valigo-2025-01-17-releasing-else-return-macros-today, 1:14:34")</sup>

### Restrictions

A procedure that returns `void` cannot contain `or_return`, and doing so is a compile error. The meta program behind `or_return` must be executed in the build file. <sup>[1](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=7309s "valigo-2025-01-17-releasing-else-return-macros-today, 2:01:49") [2](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=15284s "valigo-2025-01-17-releasing-else-return-macros-today, 4:14:44")</sup>

---

Generated from [`docs/language/or-operators.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/or-operators.md). Fix the source, not this page.
