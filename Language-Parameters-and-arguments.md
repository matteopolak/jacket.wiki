Parameters, default and named arguments, varargs and how arguments are passed.

## Declaring parameters

Procedures declare parameters, and each call supplies arguments for them. Argument lists accept comma-separated declarations, but a semicolon is not valid inside a parameter declaration. A parameter is declared as a name, a colon, and a type, and a pointer type is written with `*` before the type name. The example below declares a pointer parameter `vp` and a `float` parameter `dt`. <sup>[1](https://www.youtube.com/watch?v=pgGgwxjKEy8&t=1360s "jblow-stream-2021-11-12-compiler-fixprovements, 0:22:40") [2](https://www.youtube.com/watch?v=kk1PBZcR0KM&t=2550s "jblow-stream-2019-01-29-compiler-livestream-fixing-bugs-small-tasks, 0:42:30") [3](https://www.youtube.com/watch?v=yO6vyTKXBoE&t=2988s "jblow-stream-2019-01-29-compiler-bug-fixin-yo6vytkxboe, 0:49:48") [4](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=1162s "jblow-stream-2021-12-08-new-rewind-ui-streaming-as-long, 0:19:22") [5](https://www.youtube.com/watch?v=-uyWEc9l-A0&t=1717s "jblow-stream-2022-07-28-pressing-keys-computer-keyboard-uywec9la0, 0:28:37")</sup>

```jai
draw_hud :: (vp: *Viewpoint, dt: float) {
```

A `$` written before a parameter's type makes that parameter polymorphic. The example below gives the parameter `count` the type `$32`. <sup>[1](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=25802s "jblow-stream-2021-12-08-new-rewind-ui-streaming-as-long, 7:10:02")</sup>

```jai
count: $32
```

A procedure can take an array as an argument, and an array-view parameter accepts a fixed-size array or a dynamic array, so a single procedure covers both. A procedure can be passed as an argument to another procedure. The example below passes `B` to `A`, which calls the procedure it receives with the value 5. <sup>[1](https://www.youtube.com/watch?v=fDEhNknPUmg&t=1070s "nuno-afonso-2020-01-10-joy-programming-jai-part-5-functions, 0:17:50") [2](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=6291s "jblow-2019-10-31-livestream-metaprogramming-use-case-command-line, 1:44:51") [3](https://www.reddit.com/r/Jai/comments/14wmozr/doeswill_jai_have_interfacetrait_types_doeswill/jrjtn90/ "reddit-2023-07-11-doeswill-jai-have-interfacetrait-types-doeswill-jrjtn90")</sup>

```jai
A :: (proc : (int) -> int) -> int {
    return proc(5);
}

B :: (arg : int) -> int {
    return arg + 1;
}

A(B);
```

A procedure declaration contains an arguments block. Baking moves the arguments held there into a constants block. A procedure can have several out parameters, and their number can be verified via `out_params.count`. <sup>[1](https://www.youtube.com/watch?v=uiF5bvDNeYc&t=2131s "jblow-stream-2019-01-29-compiler-debugging-plus-coolio-eye-tracker, 0:35:31") [2](https://www.youtube.com/watch?v=q5k4ZGFBbxw&t=3081s "judah-2024-07-03-random-compile-time-bindings-generator-jai, 0:51:21")</sup>

## Compile-time and type parameters

A procedure parameter whose name is prefixed with `$` is a compile-time parameter. Such an argument makes the procedure non-polymorphic, and each function the compiler produces fixes the parameter to `false` or `true` when the argument is Boolean. The compiler can tell whether an argument is constant. A Boolean compile-time parameter lets the compiler compile out parts of a procedure. The example below declares a `float64` parameter `x` and a compile-time `bool` parameter `IS_SIN`. <sup>[1](https://www.youtube.com/watch?v=LTDHW-yItjo&t=8221s "jblow-stream-2020-12-04-compiler-lets-make-this-cephes-math, 2:17:01") [2](https://www.youtube.com/watch?v=O62-wj9gDkI&t=4757s "jblow-stream-2020-06-22-game-programming-animation-related-stuff-7, 1:19:17") [3](https://www.youtube.com/watch?v=ud6pEI8fkII&t=901s "jblow-stream-2021-11-01-compilers-can-compile-programs, 0:15:01") [4](https://www.youtube.com/watch?v=z-BShQ92aiw&t=3253s "jblow-2018-02-05-super-stream-sunday-more-compiler-debugging, 0:54:13")</sup>

```jai
sin_or_cos :: (x: float64, $IS_SIN: bool) -> float64
```

Types count as first-class values, so a function may receive one as an argument, and a call may supply a type as its argument. A parameter declared with the type `type` receives a type value, which must be fixed during compilation, and the body of the procedure can declare variables of that type. A value created from such a parameter needs its type fixed during compilation. When the compiler knows such a type during compilation, it can fold the parameter into a constant, and the effect on the return type goes with it. <sup>[1](https://www.youtube.com/watch?v=IlpddP5sdBA&t=1122s "valigo-2026-01-27-worst-thing-about-writing-c, 0:18:42") [2](https://www.youtube.com/watch?v=r36pSmvIIfE&t=7566s "jblow-stream-2019-01-29-super-stream-sunday-compiler-debugging-1, 2:06:06") [3](https://www.youtube.com/watch?v=cmvLQWdukh0&t=9780s "jblow-stream-2020-06-22-compiler-lets-documenting, 2:43:00") [4](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=3104s "jblow-stream-2021-07-21-discussion-about-notes, 0:51:44") [5](https://www.youtube.com/watch?v=Xe3Ze0rMwsE&t=8636s "jblow-stream-2019-01-29-new-years-streamve-compiler-programming, 2:23:56")</sup>

## Implicit context

Each procedure receives a runtime context as its implicit first parameter, and that context supplies procedures for allocation and logging. A double comma after a call's arguments sets changes to the global context that apply to that call. A call whose context substitutes a pool allocator makes its allocations through that pool. <sup>[1](https://www.youtube.com/watch?v=LPdMNsL5MgI&t=480s "jblow-2024-09-16-compiler-q-september-2024, 0:08:00") [2](https://www.youtube.com/watch?v=9QE-z0aQheU&t=8378s "jblow-2017-01-25-livestream-compiler-refactoring-cleanup, 2:19:38") [3](https://www.youtube.com/watch?v=JWIregr388Y&t=4936s "tsoding-daily-2026-06-11-stealing-ideas-from-nixos, 1:22:16") [4](https://www.youtube.com/watch?v=JWIregr388Y&t=4950s "tsoding-daily-2026-06-11-stealing-ideas-from-nixos, 1:22:30")</sup>

## Struct parameters

A struct can take parameters, and its parameter list has the same shape as a procedure's parameter list. Parameter-list syntax on a struct declares parameters for that struct and does not make the struct a procedure. Parameter values can be of any kind, and one or more parameters may have default values. <sup>[1](https://www.youtube.com/watch?v=2IBr0XZOPsk&t=170s "jblow-2016-03-17-demo-structs-parameters, 0:02:50") [2](https://www.youtube.com/watch?v=MnctEW1oL-E&t=1774s "jblow-2020-03-30-discussion-making-programming-language-parsers, 0:29:34") [3](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=15616s "jblow-stream-2021-03-21-morning-compiler-programming, 4:20:16") [4](https://www.youtube.com/watch?v=HXC5ufZf5wc&t=980s "jblow-2017-05-27-q-switch-location, 0:16:20") [5](https://www.youtube.com/watch?v=WCo58d1ou78&t=1122s "episode-7-unions-2026-11-24-learning-jai-programming, 0:18:42")</sup>

Values supplied as struct parameters are settled during compilation, so they cannot change at run time and must be constant. A struct's array length may depend on a parameter, and such a parameter has to be known while compiling. A procedure argument may be a pointer to a struct whose size is not yet known for type checking. Overloads of parameterized types are unsupported, and trying one is an error. <sup>[1](https://www.youtube.com/watch?v=2IBr0XZOPsk&t=206s "jblow-2016-03-17-demo-structs-parameters, 0:03:26") [2](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=2281s "jblow-stream-2021-12-10-documenting-continued, 0:38:01") [3](https://www.youtube.com/watch?v=2IBr0XZOPsk&t=199s "jblow-2016-03-17-demo-structs-parameters, 0:03:19") [4](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=4208s "jblow-stream-2020-06-22-programming-discussion-making-programming, 1:10:08") [5](https://www.youtube.com/watch?v=pqJWAuTgd3s&t=1901s "jblow-stream-2019-09-04-working-that-compiler-stuff-2, 0:31:41") [6](https://www.youtube.com/watch?v=4h-0Sc2jK88&t=4085s "jblow-2015-08-05-demo-bounds-check-here-strings-overloading, 1:08:05")</sup>

## Struct arguments

Arguments of a struct are evaluated during compilation in every case, so a `$` is not needed before them. For a struct, the arguments block is identical to the constants block, since its arguments are always constant. A struct argument list may not refer to `this`, because that would form a circular dependency. A default value may be an expression written in the struct's argument block, and that expression stays unbound. <sup>[1](https://www.youtube.com/watch?v=p5AN1_v3FcE&t=12160s "jblow-stream-2019-09-04-learning-design-patterns-webscale-big-data, 3:22:40") [2](https://www.youtube.com/watch?v=d0spnJhes2E&t=1592s "jblow-2018-05-27-compiler-debugging-experimenting-eye-tracker, 0:26:32") [3](https://www.youtube.com/watch?v=UUO7OsIIuBg&t=4374s "jblow-stream-2022-03-15-delivering-value-people, 1:12:54") [4](https://www.youtube.com/watch?v=9atUijlJZ1E&t=6277s "jblow-stream-2022-01-23-chadly-sector, 1:44:37")</sup>

## Passing arguments

A struct argument travels by value unless the caller intends to change it. Internally, a by-value struct can be a pointer, yet the procedure is unable to modify it: a parameter is read-only inside the procedure, and assigning to it is an error. <sup>[1](https://www.youtube.com/watch?v=CsJQfy5llU8&t=7505s "valigo-2025-10-26-native-desktop-programming-immediate-mode-ui, 2:05:05") [2](https://www.youtube.com/watch?v=CsJQfy5llU8&t=7590s "valigo-2025-10-26-native-desktop-programming-immediate-mode-ui, 2:06:30") [3](https://www.youtube.com/watch?v=dKqujbVGvFM&t=11341s "jblow-stream-2019-01-29-super-stream-sunday-compiler-debugging-2, 3:09:01")</sup>

Arguments of up to eight bytes are passed by value. Arguments larger than eight bytes may be handed over by reference, and in the language's semantics those references do not behave as pointers. In C terms, a large struct parameter is comparable to a const reference. Code that modifies a by-reference large struct is expected to draw an error from the compiler. <sup>[1](https://www.youtube.com/watch?v=CsJQfy5llU8&t=7392s "valigo-2025-10-26-native-desktop-programming-immediate-mode-ui, 2:03:12") [2](https://www.youtube.com/watch?v=CsJQfy5llU8&t=7449s "valigo-2025-10-26-native-desktop-programming-immediate-mode-ui, 2:04:09") [3](https://www.youtube.com/watch?v=CsJQfy5llU8&t=7459s "valigo-2025-10-26-native-desktop-programming-immediate-mode-ui, 2:04:19")</sup>

## Argument matching

Struct arguments can be supplied by name, and when a call uses named arguments the compiler sorts them. A call that names an argument with no matching parameter in the called procedure is rejected. No automatic conversion takes place between integer and float arguments of a polymorphic call. Compile-time results may be handed to a procedure that is invoked with `run`. <sup>[1](https://www.youtube.com/watch?v=eG1IBlUtxIo&t=958s "jblow-2017-06-27-polymorphism-cleanup-5, 0:15:58") [2](https://www.youtube.com/watch?v=F98DvzBbZOo&t=5595s "jblow-stream-2020-12-03-compiler-bug-fixin-maybe-string-surgery, 1:33:15") [3](https://www.youtube.com/watch?v=6NlSkpkCct0&t=9219s "valigo-2025-02-03-jai-programming-hunting-bugs-my-gaming, 2:33:39") [4](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=390s "jblow-2015-04-01-polymorphic-procedures-part-1, 0:06:30") [5](https://www.youtube.com/watch?v=ep_vyaogEHw&t=6820s "jblow-stream-2019-01-29-animation-enhancements-variables-turning-change, 1:53:40")</sup>

When a parameter has an enum type, the argument written with a leading dot is inferred as a value of that enum. Struct values given as procedure arguments can be inferred too. The example below defines the enum `Foo` and passes `.A` to a procedure whose parameter has type `Foo`. <sup>[1](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/msn1uew/ "reddit-2025-05-16-why-dont-jai-users-share-their-msn1uew")</sup>

```jai
Foo :: enum
{
A;
B;
}

bar :: (foo : Foo) {}
bar(.A);
```

## Argument errors

The compiler reports an error for a call that leaves out a required argument, including a call that gives one argument to a procedure requiring two. A fixed array given through a pointer to a parameter of variable size is reported as a compiler error, not an internal failure. Relative strings cannot be supplied straight into a procedure call, and the compiler rejects them. Inside the procedure, a fixed-size array received as a parameter is not modifiable. <sup>[1](https://www.youtube.com/watch?v=EmulLcXt9hE&t=8394s "jblow-stream-2021-07-31-harvey-dent-can-we-trust-him, 2:19:54") [2](https://www.youtube.com/watch?v=B8LP7c-EaJw&t=9008s "jblow-stream-cutting-down-trees, 2:30:08") [3](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=1571s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by, 0:26:11") [4](https://www.youtube.com/watch?v=hjvtzriNlMU&t=2369s "jblow-2019-04-07-compiler-programming-rant-polymorphic-intrinsics, 0:39:29") [5](https://www.youtube.com/watch?v=6caP-hXX0tU&t=123s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 0:02:03")</sup>

## Variable arguments

For a type-safe variable-argument procedure, the compiler places each argument into an `any` struct that the procedure can query. A 64-byte static array given to a variable-argument routine is expected to be converted into an unknown-size array, with a count passed rather than all of its bytes. <sup>[1](https://www.youtube.com/watch?v=yXhYU74yVfY&t=230s "jblow-2015-05-06-replacing-printf, 0:03:50") [2](https://www.youtube.com/watch?v=Sbaml-WZhcg&t=38s "jblow-2017-10-05-compiler-debugging-3, 0:00:38")</sup>

## Module parameters

### Declaration

`#module_parameters` declares module parameters, each with a name and optionally a type and a default value. A module parameter may hold a struct, an enum value, an integer, or a type, and may be an enum with named members. A parameter may take a default with `:=`. The example below gives `DEBUG_MODE` a default of `false` and declares `CACHE_LINE_SIZE` as a `$32` parameter with default `64`. <sup>[1](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=6525s "jblow-stream-2019-01-29-libraries-discussion, 1:48:45") [2](https://www.youtube.com/watch?v=x7bFnakoE5A&t=16031s "jblow-stream-2021-03-29-compiler-thread-stuff, 4:27:11") [3](https://www.youtube.com/watch?v=30z_kF-sCP8&t=2041s "jblow-stream-2022-07-18-line-must-be-drawn-here, 0:34:01") [4](https://www.youtube.com/watch?v=2wBWC1FsueQ&t=4610s "jblow-stream-2025-03-19-overtime-contingency-protocol, 1:16:50")</sup>

```jai
#module_parameters (DEBUG_MODE := false, CACHE_LINE_SIZE : $32 = 64);
```

### Scope and evaluation

Module parameter declarations are in their own higher scope, so they never rely on the module's other variables. The module may define its parameter types, and other code can obtain those types before the rest of the module is compiled. <sup>[1](https://www.youtube.com/watch?v=ZujGe5kOjdM&t=5119s "jblow-stream-2023-11-01-nightpiler, 1:25:19") [2](https://www.youtube.com/watch?v=ZujGe5kOjdM&t=5087s "jblow-stream-2023-11-01-nightpiler, 1:24:47")</sup>

Module parameters are evaluated during compilation, which lets the module shape its code from their values. The body of a module with parameters stays uncompiled until values for those parameters are given. Values of module parameters are not inferred before the common code runs. <sup>[1](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=6512s "jblow-stream-2019-01-29-libraries-discussion, 1:48:32") [2](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=5173s "jblow-stream-2019-01-29-libraries-discussion, 1:26:13") [3](https://www.youtube.com/watch?v=L0FnsN9k0-o&t=923s "jblow-stream-2023-10-22-delivering-value-people, 0:15:23")</sup>

### Imports

Two `#import` directives with the same argument list are deduplicated, whereas those whose argument lists differ are kept apart. A module that has parameters can be imported. <sup>[1](https://www.youtube.com/watch?v=1vzyU37VKFc&t=1568s "jblow-stream-2021-07-02-making-thing, 0:26:08") [2](https://www.youtube.com/watch?v=1vzyU37VKFc&t=10041s "jblow-stream-2021-07-02-making-thing, 2:47:21")</sup>

## Program parameters

A `#module_parameters` directive may hold a second parameter list, which is optional. The second list designates program parameters, which the main program sets once. The example below leaves the first list empty and gives defaults to two parameters in the second list. <sup>[1](https://www.youtube.com/watch?v=1vzyU37VKFc&t=1684s "jblow-stream-2021-07-02-making-thing, 0:28:04") [2](https://www.youtube.com/watch?v=1vzyU37VKFc&t=1756s "jblow-stream-2021-07-02-making-thing, 0:29:16")</sup>

```jai
#module_parameters () (MEMORY_DEBUGGER := false, ENABLE_ASSERT := true);
```

A module can make use of a program parameter that the main program sets, and importing modules never have to know about or expose it. Submodules implicitly use the values of program parameters when they import other modules. <sup>[1](https://www.youtube.com/watch?v=0dnr6IbeGZE&t=2871s "jblow-stream-2021-07-30-harvey-dent-can-we-trust-him, 0:47:51") [2](https://www.youtube.com/watch?v=1vzyU37VKFc&t=3626s "jblow-stream-2021-07-02-making-thing, 1:00:26")</sup>

---

Generated from [`docs/language/arguments.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/arguments.md).
