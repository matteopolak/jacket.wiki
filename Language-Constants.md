Constant declarations, compile-time constants and `#is_constant`.

## Declaration syntax

A declaration written with `::` defines a named constant, and it stays constant when its value refers to other declarations. The value follows `::`, which follows the name. The block below declares `NUM_COLUMNS` as 4. <sup>[1](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27454s "jblow-stream-2020-12-03-programming-compiler-stuff-maybe-ship, 7:37:34") [2](https://www.youtube.com/watch?v=Aw6P0qYyZE0&t=8202s "jblow-stream-2022-03-13-ui-situation, 2:16:42")</sup>

```jai
NUM_COLUMNS :: 4;
```

The value may be a parenthesized expression. The block below declares `ASPECT` as the quotient of 224.0 and 288.0. <sup>[1](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=1783s "jblow-stream-2023-07-06-blowing-off-steam-by-working-stupid-yejcsohslr0, 0:29:43")</sup>

```jai
ASPECT :: (224.0 / 288.0);
```

### Explicit type

A constant with an explicit type is written as `NAME : type : value`, where the second colon separates the type from the value. The block below declares `MARGIN_X` as a constant of type `s32` with the value 7. <sup>[1](https://www.youtube.com/watch?v=fsAQuDlEdNA&t=4580s "jblow-stream-2025-02-11-ocean-man, 1:16:20") [2](https://www.youtube.com/watch?v=7xrskLZe0OY&t=146s "valigo-2026-05-19-world-not-ready-jai, 0:02:26") [3](https://www.reddit.com/r/Jai/comments/gbp7bv/jai_faq/ "reddit-2020-05-01-jai-faq-gbp7bv")</sup>

```jai
MARGIN_X : s32 : 7;
```

The `::` operator can also give a constant an explicit type, with a struct literal as the value. The block below declares `HEIGHT_OFFSET` as a `Vector3` constant whose field `Z` is 1.1. <sup>[1](https://www.youtube.com/watch?v=gn9cj9LxasU&t=4536s "jblow-stream-2025-04-19-ball-passing, 1:15:36")</sup>

```jai
HEIGHT_OFFSET :: Vector3.{Z=1.1};
```

## Kinds and types

A constant can name a static value, an enum, a struct, or a procedure. Each entry in a constants block is a declaration. <sup>[1](https://www.youtube.com/watch?v=bSoT14x2iZE&t=1824s "data-types-variables-2026-11-20-learning-jai-programming-episode-3, 0:30:24") [2](https://www.youtube.com/watch?v=b7L-TGEosZ8&t=6137s "jblow-stream-2019-09-04-compiler-restructuration, 1:42:17")</sup>

When the expression of a constant declaration introduces a new type, the type of the constant is `type`. A numeric constant's type can be inferred from an argument passed to a call. <sup>[1](https://www.youtube.com/watch?v=_YoS6DXR8DU&t=5745s "jblow-stream-2019-09-04-compiler-cleanups-restructurings, 1:35:45") [2](https://www.youtube.com/watch?v=dKqujbVGvFM&t=8560s "jblow-stream-2019-01-29-super-stream-sunday-compiler-debugging-2, 2:22:40")</sup>

## Placement and use before declaration

In imperative scopes, a constant declaration may appear at the bottom of the scope or at any other point in it. Timeliness does not apply to constant expressions, so inside a procedure a constant can be referenced before its lexical position. <sup>[1](https://www.youtube.com/watch?v=9RN4Q6mt8iA&t=5078s "jblow-stream-2023-07-20-compiler-situation, 1:24:38") [2](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=6298s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 1:44:58")</sup>

## Substitution and folding

At compile time, every use of a constant's name is replaced by the constant's value. After declaration, a constant's value cannot be altered. <sup>[1](https://www.youtube.com/watch?v=bSoT14x2iZE&t=1264s "data-types-variables-2026-11-20-learning-jai-programming-episode-3, 0:21:04") [2](https://www.youtube.com/watch?v=bSoT14x2iZE&t=1772s "data-types-variables-2026-11-20-learning-jai-programming-episode-3, 0:29:32")</sup>

Arithmetic on constants is folded by the compiler, so a constant multiplication inside a procedure is computed at compile time instead of at run time. String and array values are folded too. A member read from a struct literal cannot appear in a constant expression. <sup>[1](https://www.youtube.com/watch?v=2aUs-F13kf8&t=730s "jblow-stream-2019-09-04-compiler-pro-gramming-important-safety-features, 0:12:10") [2](https://www.youtube.com/watch?v=aqK_nRCpcX8&t=1009s "tsoding-daily-2023-04-05-most-powerful-idea-computer-graphics, 0:16:49") [3](https://www.youtube.com/watch?v=xF9XK1DPIX8&t=3645s "jblow-stream-2025-02-20-compiler-work, 1:00:45")</sup>

## Scope and compile-time parameters

Constants and global variables are in scope across the whole code file, including code files that this file loads. A procedure can read a constant in scope without taking it as a parameter. A procedure can require that a given value be available at compile time, and that value may then be used in a later constant expression. <sup>[1](https://www.youtube.com/watch?v=BFSemTDX9Go&t=5016s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 1:23:36") [2](https://www.youtube.com/watch?v=CHm6BnaKc2E&t=13425s "jblow-stream-2020-12-03-programming-compiler-improvementing-also-chai, 3:43:45") [3](https://www.youtube.com/watch?v=mEXk8gnX2u0&t=1252s "jblow-stream-2019-01-29-compiler-demo, 0:20:52")</sup>

## `#is_constant`

The built-in `#is_constant` yields true when an expression is a compile-time constant and false for a value that is not one. Applied to a `bool` cast of `S1`, a fixed array, it yields true; applied to a `bool` cast of `S2`, a runtime array, it yields false. <sup>[1](https://www.youtube.com/watch?v=mGe5d6dPHAU&t=508s "jblow-2018-02-13-demo-arguments-after-varargs-array-bool, 0:08:28") [2](https://www.youtube.com/watch?v=mEXk8gnX2u0&t=1199s "jblow-stream-2019-01-29-compiler-demo, 0:19:59")</sup>

## Errors

Every constant declaration requires a value that is itself constant; when the expression on the right is not constant, the compiler reports an error for that declaration. The same error is reported wherever a constant is expected and a non-constant declaration is found instead. <sup>[1](https://www.youtube.com/watch?v=8D8oQu46O7s&t=6420s "jblow-stream-2019-01-29-compiler-programming-2, 1:47:00") [2](https://www.youtube.com/watch?v=gwwHZflJ13o&t=10685s "jblow-stream-2020-12-03-programming-compiler-stuff-not-enough-sleep, 2:58:05") [3](https://www.youtube.com/watch?v=izptPXizzmk&t=36s "jblow-2018-01-07-bug-fix-program-print-work, 0:00:36")</sup>

---

Generated from [`docs/language/constants.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/constants.md). Fix the source, not this page.
