The backtick in macros, which names or acts in the caller's scope.

## Form

A backtick may precede an identifier or one of the keywords `defer`, `return`, `operator` and `push_context`. Two consecutive backticks have no defined meaning. For an accepted backticked identifier or keyword, the lexer sets `ident_is_backticked = true`. <sup>[1](https://www.youtube.com/watch?v=pYqbb3Urs3U&t=7282s "jblow-stream-2023-07-27-weekend-project-lexer, 2:01:22") [2](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=8379s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 2:19:39")</sup>

```jai
token->ident_is_backticked = true;
```

## Outside macros

Outside a macro, a backtick has nothing to refer to, and a backticked name there is an error. A backtick on `push_context` is covered below. <sup>[1](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=9861s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 2:44:21") [2](https://www.youtube.com/watch?v=6qkL_DmHOuo&t=655s "jblow-2019-08-18-compiler-q-macros-iteration, 0:10:55")</sup>

## Name resolution in macros

Within a macro, a backticked name starts name lookup in the outer scope where the macro is applied, and a backticked macro-local variable refers to a variable in the enclosing scope. A backtick on an identifier sets its enclosing-scope pointer to the block containing the macro expansion, so lookup skips that block. A backtick on a variable in a macro overrides its normal scoping, so the variable's scope lies outside the macro. <sup>[1](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=8384s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 2:19:44") [2](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=2617s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 0:43:37") [3](https://www.youtube.com/watch?v=QX46eLqq1ps&t=1556s "jblow-2019-08-18-compiler-demo-macros-iteration, 0:25:56") [4](https://www.youtube.com/watch?v=aMqgFrx98Go&t=3469s "jblow-stream-2019-10-01-compiler-programming-better-error-messages-amqgfrx98go, 0:57:49") [5](https://www.youtube.com/watch?v=pg_Wk2GBZDw&t=1716s "jblow-2023-03-14-compiler-q-march-4-2023, 0:28:36")</sup>

## Bypassing scoping and inserting values

A backtick in a macro can bypass ordinary scoping and grammar rules. A backtick before a value inserts that value into the outer scope. <sup>[1](https://www.youtube.com/watch?v=TpulrP96Dls&t=9754s "jblow-stream-2025-02-26-delivering-value-people, 2:42:34") [2](https://www.youtube.com/watch?v=xq-rts3Uqws&t=5147s "valigo-2025-10-22-advanced-jai-metaprogramming, 1:25:47")</sup>

```jai
`something
```

## Declarations in macros

Within a macro, a backticked declaration defines its variable in the scope of the caller, and the variable lives on the stack of the macro's caller. <sup>[1](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=3056s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 0:50:56") [2](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=3108s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 0:51:48")</sup>

```jai
`negation := -value;
```

## Exported names

A backticked name in generated macro code is exported into the surrounding scope and is available in the enclosing macro, and export currently reaches one level outward. In a hygienic macro, a backtick makes a macro value visible to outside code, including code inserted at the macro's use site. <sup>[1](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=7988s "valigo-2025-10-28-even-amazon-cant-lay-me-off, 2:13:08") [2](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=11110s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club, 3:05:10") [3](https://www.youtube.com/watch?v=Kyx21X6zWDQ&t=8630s "jblow-stream-2020-06-22-programming-compiler-stuff, 2:23:50")</sup>

## Loops

In a `for` expansion, backticked code is inserted into the loop's current scope and can affect code outside the loop. In a `for` expansion, a backticked remapped name is available outside the expansion under that name. <sup>[1](https://www.youtube.com/watch?v=16F0PAWNVxo&t=4271s "jblow-stream-2019-09-04-compiler-pro-gramming, 1:11:11") [2](https://www.youtube.com/watch?v=0JNYCWXvl3Y&t=9626s "jblow-stream-2023-07-06-blowing-off-steam-by-working-stupid, 2:40:26")</sup>

## Push context

A backtick on `push_context` makes the push apply to the caller's context. A backticked `push_context` used outside a macro produces an error. <sup>[1](https://www.youtube.com/watch?v=F3d2JnadRso&t=8705s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club-f3d2jnadrso, 2:25:05") [2](https://www.youtube.com/watch?v=F3d2JnadRso&t=9733s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club-f3d2jnadrso, 2:42:13")</sup>

## Errors

A backtick before a keyword that cannot be backticked is a parse error. The compiler reports an error when a backticked declaration is not discarded. <sup>[1](https://www.youtube.com/watch?v=pYqbb3Urs3U&t=7282s "jblow-stream-2023-07-27-weekend-project-lexer, 2:01:22") [2](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=2760s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club, 0:46:00")</sup>

## Status

The backtick is being deprecated. <sup>[1](https://github.com/kevinw/peel/commit/c94c182cff8c36f127ec5371050f993b85e91075 "corpus-commits-2026-12-04-update-big-jai-version-kevinw-peel")</sup>

---

Generated from [`docs/language/backticks.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/backticks.md).
