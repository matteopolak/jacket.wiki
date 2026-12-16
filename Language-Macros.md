Macros and `#expand`: declarations, parameters, arguments and return.

## Declaration

A macro is a procedure whose declaration carries the `#expand` directive. The directive is written after the parameter list, and after the return type when the procedure has one. The body of such a procedure is expanded at the call site of each use. <sup>[1](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=608s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 0:10:08") [2](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=8845s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club, 2:27:25") [3](https://www.youtube.com/watch?v=0JNYCWXvl3Y&t=10503s "jblow-stream-2023-07-06-blowing-off-steam-by-working-stupid, 2:55:03")</sup>

A macro with an empty parameter list places the directive after the parentheses. The declaration below shows this form. <sup>[1](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=4508s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by, 1:15:08") [2](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=8845s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club, 2:27:25")</sup>

```jai
test :: () #expand {
    // ...
}
```

A procedure with a `bool` return type may carry the directive after the arrow, and its body then returns a boolean value. The declaration below shows such a macro. <sup>[1](https://www.youtube.com/watch?v=aHyxcGo-Ipw&t=9231s "jblow-stream-2026-07-08-mirror-beam-stream-maybe-pizza, 2:33:51")</sup>

```jai
is_ready :: () -> bool #expand {
    return ready_state != .NOT_READY;
}
```

## Parameters and arguments

A parameter of type `Code` receives the code supplied as its argument, and the expansion uses that code. A declaration may combine a `Code` parameter with other typed parameters. <sup>[1](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=1380s "jblow-stream-rescuing-sidney-coleman-from-purgatory-3, 0:23:00") [2](https://www.youtube.com/watch?v=0JNYCWXvl3Y&t=10503s "jblow-stream-2023-07-06-blowing-off-steam-by-working-stupid, 2:55:03")</sup>

Macro parameters are polymorphic over the types of their arguments. Each expansion binds every parameter to its supplied expression, inside a scope that contains the macro body. <sup>[1](https://www.youtube.com/watch?v=QX46eLqq1ps&t=2606s "jblow-2019-08-18-compiler-demo-macros-iteration, 0:43:26") [2](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=2388s "jblow-stream-2023-05-03-compiler-q-plus-chai-ice-cream, 0:39:48")</sup>

Passing an identifier evaluates it and yields the procedure it names, so the argument alone gives no access to the identifier's name as a string. A procedure call can be given to a parameter that accepts code without a `code` prefix. Parentheses are handled specially when commas separate the arguments of a macro call. Parameters are substituted directly into the body, so a macro that accepts general expressions must parenthesize them. <sup>[1](https://www.youtube.com/watch?v=dZ61jRlGSNU&t=3791s "jblow-stream-2021-07-29-harvey-dent-can-we-trust-him, 1:03:11") [2](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=7900s "valigo-2025-10-28-even-amazon-cant-lay-me-off, 2:11:40") [3](https://www.youtube.com/watch?v=IA-QzNmn_i8&t=4015s "tsoding-daily-2025-11-28-i-streamed-programming-kick, 1:06:55") [4](https://www.youtube.com/watch?v=DnzHZHzRJq8&t=7271s "jblow-stream-2020-07-23-compiler-pro-gramming-various-operator-stuff-dnzhzhzrjq8, 2:01:11")</sup>

A parameter may be declared with the type `reg`, and it can then be passed a register value. The example below declares a `reg` parameter and a `_reg` parameter, and its `#asm` body uses both. <sup>[1](https://www.youtube.com/watch?v=BdpCscUNxo4&t=12000s "jblow-stream-2022-01-01-making-value-people, 3:20:00")</sup>

```jai
add_regs :: (c: reg, d: _reg) #expand {
    #asm {
        add c, d;
    }
}
```

A procedure declared with `#expand` can be supplied as an argument through a compile-time constant parameter. The example below passes `add2` to `foo` in this way. <sup>[1](https://www.reddit.com/r/Jai/comments/wrtjwi/some_new_questions_about_jai/il2z0dj/ "reddit-2022-08-20-some-new-questions-about-jai-il2z0dj")</sup>

```jai
foo :: ($f: (u32) -> u32, a: u32) -> u32 { return f(f(a)); }
add2 :: (a: u32) -> u32 #expand { return a + 2; }

result := foo(add2, 0);
```

## Expansion

Each use of a macro is expanded separately at its call site, so expansions are not shared or deduplicated between uses, unlike instances of a polymorphic procedure. A macro used twice in one function therefore produces two distinct expansions. <sup>[1](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=2670s "valigo-2025-11-23-opengl-work-will-continue-until-morale, 0:44:30") [2](https://www.youtube.com/watch?v=6qkL_DmHOuo&t=1715s "jblow-2019-08-18-compiler-q-macros-iteration, 0:28:35") [3](https://www.youtube.com/watch?v=XJpDfu7zjYY&t=5529s "jblow-stream-2021-07-28-harvey-dent-can-we-trust-him-xjpdfu7zjyy, 1:32:09")</sup>

The body is copied to each call site, and its statements land at that call site rather than in a separate procedure body. Because the body is copied into the caller, frequent use increases the size of the calling function. A macro can factor parts of its code into functions to limit that growth. <sup>[1](https://www.youtube.com/watch?v=omHf0HePl8I&t=293s "absolute-bajoding-2026-11-19-computers-dont-need-line-numbers-humans, 0:04:53") [2](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=2055s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 0:34:15") [3](https://x.com/Jonathan_Blow/status/1235036007092764672 "x-2020-03-04-1235036007092764672")</sup>

A macro is processed as an insertion of syntax tree nodes, not as text substitution. The compiler duplicates the nodes of the macro body and places the duplicates in the function that contains the call. The input to a macro is parsed code that has not yet been type checked, and ordinary Jai code can inspect and modify its syntax tree nodes. <sup>[1](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=2270s "jblow-stream-2023-05-03-compiler-q-plus-chai-ice-cream, 0:37:50") [2](https://www.youtube.com/watch?v=emprEAqSC1c&t=5350s "jblow-stream-2025-02-22-compiler-refactoring-improving-some-internal, 1:29:10") [3](https://www.youtube.com/watch?v=n4HzpVrlOwk&t=858s "jblow-clips-2026-09-08-jonathan-blow-who-controls-open-source, 0:14:18") [4](https://www.youtube.com/watch?v=ZWr9NnGx5Oc&t=8030s "valigo-2025-10-28-even-amazon-cant-lay-me-off, 2:13:50") [5](https://www.youtube.com/watch?v=16F0PAWNVxo&t=501s "jblow-stream-2019-09-04-compiler-pro-gramming, 0:08:21")</sup>

A macro can expand into a `switch` statement, and its body may contain an import, which the compiler processes. A macro can refer to the procedure that contains it, so the code it expands into can use that procedure. Placing `$` in front of a macro name is unnecessary and leaves the result unchanged. <sup>[1](https://www.youtube.com/watch?v=ywtiRIcta-I&t=7465s "jblow-stream-2020-12-03-programming, 2:04:25") [2](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=5403s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by, 1:30:03") [3](https://www.youtube.com/watch?v=NhceGp6VMhg&t=2098s "tsoding-daily-2026-08-19-frequency-modulation-dimooper-ii-ep-04, 0:34:58") [4](https://www.youtube.com/watch?v=qbuINVcm8Bc&t=5716s "jblow-stream-2025-02-24-christmas-compiler-cleanup-club, 1:35:16")</sup>

## Compile-time execution

A macro is baked in during compilation and is never called as a procedure at runtime. A call to a macro has the form of a procedure call, but the macro manipulates its arguments symbolically. <sup>[1](https://www.youtube.com/watch?v=D6ajlE5J5aE&t=16695s "jblow-stream-2019-09-04-compiler-pro-gramming-d6ajle5j5ae, 4:38:15") [2](https://www.youtube.com/watch?v=V1ZGPkJL-d8&t=1415s "jblow-stream-2021-03-21-compiler-attacc-bacc-end-4, 0:23:35")</sup>

A macro may run code at compile time, combine what that code produces, and insert the result into the program. Arbitrary compile-time execution can determine which code a macro inserts. A macro that generates code reinserts the newly generated code, with no string rewriting. <sup>[1](https://www.youtube.com/watch?v=jamU6SQBtxk&t=1987s "wookash-podcast-2025-01-18-jonathan-blow-his-programming-language-jai, 0:33:07") [2](https://www.youtube.com/watch?v=o9VWajFL-ds&t=467s "jblow-stream-2025-02-21-thinking-about-macros-how-they-currently, 0:07:47") [3](https://www.youtube.com/watch?v=jamU6SQBtxk&t=947s "wookash-podcast-2025-01-18-jonathan-blow-his-programming-language-jai, 0:15:47")</sup>

A `#run` directive inside a macro is not executed before the macro's expansion places it in a function body. It runs once for each expansion of the macro, at the place where it is inserted. <sup>[1](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=8238s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 2:17:18") [2](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=8249s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 2:17:29") [3](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=8241s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 2:17:21")</sup>

## Overloading and recursion

A macro can be overloaded with other macros and with functions, and call resolution selects either a macro or a function. A macro can call another macro. Macros have no declaration-order constraints. Compile-time recursion inside a macro is valid only when its expansion is bounded, because unbounded recursion would expand infinitely. <sup>[1](https://www.youtube.com/watch?v=jamU6SQBtxk&t=928s "wookash-podcast-2025-01-18-jonathan-blow-his-programming-language-jai, 0:15:28") [2](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=2277s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 0:37:57") [3](https://www.youtube.com/watch?v=QX46eLqq1ps&t=4993s "jblow-2019-08-18-compiler-demo-macros-iteration, 1:23:13") [4](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=2274s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 0:37:54") [5](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=9402s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 2:36:42") [6](https://www.youtube.com/watch?v=6qkL_DmHOuo&t=2844s "jblow-2019-08-18-compiler-q-macros-iteration, 0:47:24")</sup>

## Scope and hygiene

Identifiers in a macro body are hygienic: they are lexically scoped to the macro and do not collide with identically named identifiers at the call site. A macro's declarations live in a local scope of their own, so temporary variables declared inside a macro are not visible outside it. Symbols declared inside an expansion stay out of the caller's scope, so the caller can reuse those names. Nested macro scopes are flattened and do not persist as nested layers. <sup>[1](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=2165s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 0:36:05") [2](https://www.youtube.com/watch?v=hx8laU_uyB4&t=11092s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 3:04:52") [3](https://www.youtube.com/watch?v=juXdhS_erNQ&t=9351s "jblow-stream-2021-11-25-compiler-work-sorry-fake-news-marathon, 2:35:51") [4](https://www.youtube.com/watch?v=16F0PAWNVxo&t=462s "jblow-stream-2019-09-04-compiler-pro-gramming, 0:07:42") [5](https://www.youtube.com/watch?v=IUIGvN_XeKg&t=1140s "jblow-stream-2019-10-01-compiler-programming-better-error-messages, 0:19:00")</sup>

A macro can read variables of the scope in which it expands, and a macro defined inside a procedure can use variables of the scope enclosing that procedure. Variables declared in a macro are scoped like variables in a function, while pasted code keeps the scope it came from. Mechanisms exist for a macro to read the local variables of its calling site. <sup>[1](https://www.youtube.com/watch?v=OpoxlJ9e3Qg&t=3359s "tsoding-daily-2025-07-19-jai-meta-programming-wild, 0:55:59") [2](https://www.youtube.com/watch?v=sFW7OSHOwiA&t=2842s "tsoding-daily-2026-05-27-i-rewrote-my-entire-project-jai, 0:47:22") [3](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=2578s "jblow-stream-2023-05-03-compiler-q-plus-chai-ice-cream, 0:42:58") [4](https://www.youtube.com/watch?v=qGHodUPV7OU&t=5211s "jblow-stream-2021-11-14-pre-dinner-compiler-fixing, 1:26:51") [5](https://www.youtube.com/watch?v=jamU6SQBtxk&t=897s "wookash-podcast-2025-01-18-jonathan-blow-his-programming-language-jai, 0:14:57") [6](https://x.com/Jonathan_Blow/status/1235035675973390337 "x-2020-03-04-1235035675973390337")</sup>

Identifiers declared inside a macro reach an enclosing scope only when the macro names them as exports. A type declared in a macro cannot be used outside that macro. A macro cannot shadow a declaration that was already passed to the current context. <sup>[1](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=9031s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 2:30:31") [2](https://www.youtube.com/watch?v=wLMxGSRnONQ&t=964s "jblow-stream-2021-03-25-bugsnax-from-mailbag, 0:16:04") [3](https://www.youtube.com/watch?v=9fTFsNB0yx4&t=2503s "kevin-finn-2021-08-02-experimenting-before-after-hooks-writing-specs, 0:41:43")</sup>

## Return

A `return` statement inside a macro transfers control to the end of the macro and does not return from the enclosing function. A macro can return values in the same way as a regular procedure, and it can also modify code outside itself. A macro can return another macro, and the returned macro must be applied during compilation. <sup>[1](https://www.youtube.com/watch?v=XJpDfu7zjYY&t=2862s "jblow-stream-2021-07-28-harvey-dent-can-we-trust-him-xjpdfu7zjyy, 0:47:42") [2](https://www.youtube.com/watch?v=mBih2m_jNmE&t=1966s "wookash-podcast-2026-04-22-valigos-cursed-jai-macros, 0:32:46") [3](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=2984s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 0:49:44")</sup>

## Restrictions and errors

Macros are not usable where a runtime value is needed. A macro cannot serve as a runtime argument to a procedure, and it cannot be stored in a variable. <sup>[1](https://www.reddit.com/r/Jai/comments/wrtjwi/some_new_questions_about_jai/il2z0dj/ "reddit-2022-08-20-some-new-questions-about-jai-il2z0dj")</sup>

A macro can be declared at file scope or inside a procedure body, and a macro declared in a procedure can use that procedure's variables. Declaring a macro `foreign` is an error. Calling a macro that is not a compile-time constant is an error. <sup>[1](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=18790s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 5:13:10") [2](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=5487s "jblow-stream-2019-09-04-compiler-pro-gramming-bwmv4sox3re, 1:31:27") [3](https://www.youtube.com/watch?v=OpoxlJ9e3Qg&t=3396s "tsoding-daily-2025-07-19-jai-meta-programming-wild, 0:56:36")</sup>

---

Generated from [`docs/language/macros.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/macros.md).
