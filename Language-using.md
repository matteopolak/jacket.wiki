The `using` keyword on declarations, parameters, struct members and imports.

## Statements

Inside a procedure body, `using` can begin a statement. The operand may be a struct instance, a global variable, or a dotted path such as `gamepad.left_stick`, and after the statement the operand's names can be written without the operand as a prefix. A `using` applied to an enum brings all of its members into scope, so each member can be referred to by its bare name. <sup>[1](https://www.youtube.com/watch?v=k8tTHY_LOys&t=4535s "jblow-stream-2025-03-29-buying-melania-coin, 1:15:35") [2](https://www.youtube.com/watch?v=6vFPXpgMpl8&t=5421s "jblow-stream-2025-03-26-you-are-educated-stupid-cannot-understand, 1:30:21") [3](https://www.youtube.com/watch?v=YspUkfTY0dY&t=680s "cakez-2024-01-05-i-made-terraria-jai-programming-language, 0:11:20") [4](https://www.youtube.com/watch?v=MeaTJSb6KWI&t=3092s "tsoding-daily-2024-07-16-coding-army-bots, 0:51:32") [5](https://www.youtube.com/watch?v=0qgpeeMnRJ4&t=1470s "jblow-2018-02-05-super-stream-sunday-q-compiler-debugging, 0:24:30") [6](https://www.youtube.com/watch?v=ivB54Rvio1s&t=1160s "jblow-stream-2020-01-08-morning-movement-debugging, 0:19:20")</sup>

Within a function body, a `using` statement lets a value's members be written without the value's name. In the following procedure, the bare name `bar` is resolved through the parameter `foo`. <sup>[1](https://www.reddit.com/r/Jai/comments/1civvz6/as_i_understand_it_the_keyword_using_in_odin_came/l3tgvw9/ "reddit-2024-05-13-as-i-understand-it-keyword-using-l3tgvw9")</sup>

```jai
foo_2 :: (foo: Foo) -> int {
    using foo;
    return bar;
}
```

## Declarations

### Forms

A `using` may come before a declaration or an identifier. In shorthand form, the keyword may be placed directly on a declaration, and the names that the declaration introduces become available through that shorthand. A `using` declaration is not evaluated as an expression. It emits no code and stays in effect through type inference. <sup>[1](https://www.youtube.com/watch?v=YLRZ862KJQM&t=7938s "jblow-stream-2019-01-29-night-time-compiler-improvement-stream, 2:12:18") [2](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=10245s "jblow-stream-2022-10-21-finishing-documenting-compiler-stuff-starbucks, 2:50:45") [3](https://www.youtube.com/watch?v=YLRZ862KJQM&t=7955s "jblow-stream-2019-01-29-night-time-compiler-improvement-stream, 2:12:35") [4](https://www.youtube.com/watch?v=GJhvmNgJFdQ&t=5703s "jblow-2014-11-12-namespaces-using-part-1, 1:35:03") [5](https://www.youtube.com/watch?v=GJhvmNgJFdQ&t=4864s "jblow-2014-11-12-namespaces-using-part-1, 1:21:04")</sup>

A `using` may also bind a name to the result of a cast. The line below binds `binop` to a cast of `root` to `*Code_Binary_Operator`. <sup>[1](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=3691s "valigo-2025-11-05-systems-programming-linux-jai-test-runner, 1:01:31")</sup>

```jai
using binop := root.(*Code_Binary_Operator);
```

### Storage

A `using` may reference a struct whose members are all constants, and it works on an undeclared struct as long as that struct has constant members. A `using` may also reference a namespace that has global storage. Constant declarations can be made visible through `using` with no storage needed, whereas a `using` of a struct needs storage declared for each imported declaration that requires it. Names that a `using` on a struct inserts are unknown until that struct's type is available. <sup>[1](https://www.youtube.com/watch?v=r36pSmvIIfE&t=1213s "jblow-stream-2019-01-29-super-stream-sunday-compiler-debugging-1, 0:20:13") [2](https://www.youtube.com/watch?v=0qgpeeMnRJ4&t=3141s "jblow-2018-02-05-super-stream-sunday-q-compiler-debugging, 0:52:21") [3](https://www.youtube.com/watch?v=r36pSmvIIfE&t=1159s "jblow-stream-2019-01-29-super-stream-sunday-compiler-debugging-1, 0:19:19") [4](https://www.youtube.com/watch?v=1dgHOQV7Urc&t=5640s "jblow-stream-2019-01-29-compiler-debugging-simplification-involving, 1:34:00") [5](https://www.youtube.com/watch?v=r36pSmvIIfE&t=2270s "jblow-stream-2019-01-29-super-stream-sunday-compiler-debugging-1, 0:37:50") [6](https://www.youtube.com/watch?v=5B0q3yi2jzY&t=4481s "jblow-stream-2019-01-29-compiler-bug-fixin-5b0q3yi2jzy, 1:14:41")</sup>

## Struct members

A struct field may be declared with `using`. Inside a struct body, the text that follows `using` is read as a declaration, and a `using` member can include a base struct. The following struct includes `Slide_Item` through `using`. <sup>[1](https://www.reddit.com/r/Jai/comments/1civvz6/as_i_understand_it_the_keyword_using_in_odin_came/l3tgvw9/ "reddit-2024-05-13-as-i-understand-it-keyword-using-l3tgvw9") [2](https://www.youtube.com/watch?v=HjyyREM0egw&t=2462s "jblow-2015-01-21-q-after-data-oriented-demo, 0:41:02") [3](https://www.youtube.com/watch?v=H-QUTUyje1k&t=180s "jblow-2017-08-04-slideshow-program-part-2-input-handling, 0:03:00")</sup>

```jai
Slide_Text :: struct {
    using base: Slide_Item;
}
```

A struct member declared with `using` is anonymous, so the nested value can be reached without writing the member's name. The members of a used struct are then available through the containing struct, and its names are placed at the outermost level of that struct. A member may be written in the shortened form or with its full path. A named field marked `#as using` becomes visible through the interface of the enclosing type. <sup>[1](https://www.youtube.com/watch?v=ZNIF_QEgjaQ&t=7203s "jblow-stream-2019-09-04-working-that-compiler-stuff-3, 2:00:03") [2](https://www.youtube.com/watch?v=ZHqFrNyLlpA&t=1994s "jblow-2015-01-21-data-oriented-demo-soa-composition, 0:33:14") [3](https://www.youtube.com/watch?v=10yQSpqYU6o&t=5517s "jblow-stream-2019-01-29-compiler-programming-trying-ask-where-visual, 1:31:57") [4](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=9870s "jblow-stream-2022-10-21-finishing-documenting-compiler-stuff-starbucks, 2:44:30") [5](https://www.youtube.com/watch?v=US8eya3XYiQ&t=6857s "jblow-stream-2026-06-25-delivering-value-people, 1:54:17") [6](https://www.reddit.com/r/Jai/comments/1ofnocv/jai_and_mr_blow_style_of_modeling_entities/nlcwjkd/ "reddit-2025-10-25-jai-mr-blow-style-modeling-entities-nlcwjkd")</sup>

A struct body can contain several `using` members, so one struct can use several interface structs. A `using` inside a struct can refer to a substruct or to a function. A struct defines a namespace, and `using` can bring its member variables into another struct's body. <sup>[1](https://www.youtube.com/watch?v=HjyyREM0egw&t=1467s "jblow-2015-01-21-q-after-data-oriented-demo, 0:24:27") [2](https://www.youtube.com/watch?v=t9qT7Kp61yo&t=2990s "jblow-stream-2019-09-04-compiler-factor-name-link-apart-from, 0:49:50") [3](https://www.youtube.com/watch?v=PSJO-tM05eU&t=4312s "steven-mccauley-2026-11-23-learning-jai-programming-episode-6, 1:11:52")</sup>

If a function parameter has the type of a struct member marked `using`, the containing struct can be passed as the argument for that parameter. A pointer to the containing struct can be passed for a pointer to the member, and it then points at the member. Two `using` members of the same type make the conversion an error. A `using` expression used by value produces a local copy on the stack. <sup>[1](https://www.youtube.com/watch?v=ZHqFrNyLlpA&t=2011s "jblow-2015-01-21-data-oriented-demo-soa-composition, 0:33:31") [2](https://www.youtube.com/watch?v=xfl0jHp1hAM&t=8230s "jblow-2017-07-20-animation-control-1, 2:17:10")</sup>

## Parameters

A parameter of a procedure may carry the `using` keyword ahead of its name, as in `using config: *Level_Config`, and its type may be a pointer. The fields of such a parameter are accessible inside the procedure without qualification by the parameter name. A `using` parameter can appear alongside ordinary parameters. The following procedure returns a field of its `using` parameter without the parameter name. <sup>[1](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=10538s "jblow-stream-2023-07-06-blowing-off-steam-by-working-stupid-yejcsohslr0, 2:55:38") [2](https://www.reddit.com/r/Jai/comments/1tn68x4/whats_the_deal_with_jai/onsl591/ "reddit-2026-05-25-whats-deal-jai-onsl591") [3](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=2151s "jblow-2015-04-01-polymorphic-procedures-part-1, 0:35:51") [4](https://www.youtube.com/watch?v=uc-P30LS1e8&t=1504s "jblow-stream-2021-05-04-editing-text-files-3, 0:25:04") [5](https://www.reddit.com/r/Jai/comments/1civvz6/as_i_understand_it_the_keyword_using_in_odin_came/l3tgvw9/ "reddit-2024-05-13-as-i-understand-it-keyword-using-l3tgvw9")</sup>

```jai
foo_1 :: (using foo: Foo) -> int {
    return bar;
}
```

## Enum bodies

An enum body may begin a line with `using` and the name of another enum, as in `using Scancode;`. The other enum's names are then reachable through this enum with the values they have there. They do not become members of this enum, so they add nothing to its member list and do not shift the values of the members written after them. The `,only(...)` and `,except(...)` modifiers choose which names come in, and constants declared in the body can refer to the names that came in. <sup>[1](https://github.com/fda0/treasure/blob/e7e62864ced43500690593d22734f61292d49dcf/src/game/game_key.jai#L7 "fda0/treasure, src/game/game_key.jai:7") [2](https://github.com/electro593/just-an-idea/blob/16c8ca5af54ae9a752494a9224a40255624d9492/server/src/modules/Sqlite.jai#L38 "electro593/just-an-idea, server/src/modules/Sqlite.jai:38")</sup>

```jai
Key :: enum u32 {
    using,except(COUNT) Scancode;
    MOUSE;
    COUNT;
}
```

## Imports

A `using` declaration on a named import can carry the `,only` and `,except` modifiers. `,only` restricts the import to the listed names, and `,except` keeps the listed names from being used automatically while other names remain usable. Each kind of modifier can appear only once on one `using` declaration. The following declaration selects only `getenv` from the `POSIX` module. <sup>[1](https://www.youtube.com/watch?v=0CU_f43ETD8&t=3250s "jblow-stream-2025-03-19-macrodata-refinement, 0:54:10") [2](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=6807s "jblow-stream-2022-10-21-finishing-documenting-compiler-stuff-starbucks, 1:53:27") [3](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=7505s "jblow-stream-2022-10-21-finishing-documenting-compiler-stuff-starbucks, 2:05:05")</sup>

```jai
using,only(getenv) POSIX :: #import "POSIX";
```

The `,only` and `,except` modifiers may be combined on one declaration. The `using,map(mapper)` modifier passes each imported name to `mapper`, a procedure of type `([] string) -> ()`. The mapper can replace a name with another name, or return an empty string to reject it. <sup>[1](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=7505s "jblow-stream-2022-10-21-finishing-documenting-compiler-stuff-starbucks, 2:05:05") [2](https://www.youtube.com/watch?v=3GxLxfmMOc0&t=3034s "jblow-stream-2022-11-01-delivering-value-people, 0:50:34") [3](https://www.youtube.com/watch?v=3GxLxfmMOc0&t=435s "jblow-stream-2022-11-01-delivering-value-people, 0:07:15")</sup>

## Name lookup and scope

The names that a `using` brings in are placed in the scope that contains that `using`. A `using` on a module struct places its names into the enclosing scope. A lookup performed in that scope can resolve to the imported name rather than to a struct member that would otherwise need an instance. <sup>[1](https://www.youtube.com/watch?v=FljsIkD3f3I&t=7160s "jblow-stream-2024-11-06-compiler-q-september-2024, 1:59:20") [2](https://www.youtube.com/watch?v=UN87eFGPODE&t=608s "jblow-2018-05-27-serious-lambda-refactor-part-2, 0:10:08") [3](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=12722s "jblow-stream-2019-01-29-compiler-work-using-improvements-fc8hxrfms2i, 3:32:02")</sup>

A `using` pulls names through namespaces. A `using` can also bring members from a value that is two levels deep into the current scope. Declarations imported by `using` in separate scopes may shadow each other and do not count as a double declaration. <sup>[1](https://www.youtube.com/watch?v=A3qFlth_Y8I&t=6782s "jblow-stream-2019-10-01-dank-compiler-improvement-memes, 1:53:02") [2](https://www.youtube.com/watch?v=roLD9-TA06Q&t=406s "accu-conference-2019-04-18-jai-programming-language-what-can-we, 0:06:46") [3](https://www.youtube.com/watch?v=DTU8jtgUq3Y&t=674s "jblow-2017-02-06-game-engine-programming-drop-down-console, 0:11:14") [4](https://www.youtube.com/watch?v=D9zNSfglx8w&t=1709s "jblow-2017-08-05-slideshow-program-part-3-font-properties, 0:28:29")</sup>

## Errors

Inside an enum body, `using` takes only the name of another enum, so a member declaration such as `using pt: Pt;` is an error. An expression that cannot take a `using` prefix causes the compiler to emit an error when `using` precedes it. A `using` statement that imports a field whose name is already declared is an error. A `using` applied to a context outside an imperative scope is an error. <sup>[1](https://www.youtube.com/watch?v=_YoS6DXR8DU&t=842s "jblow-stream-2019-09-04-compiler-cleanups-restructurings, 0:14:02") [2](https://www.youtube.com/watch?v=iKFXywDL5og&t=6208s "jblow-stream-2021-07-31-harvey-dent-can-we-trust-him-ikfxywdl5og, 1:43:28") [3](https://www.youtube.com/watch?v=VdCVyB9QESI&t=2893s "jblow-stream-2025-07-24-maybe-few-chill-compiler-things-i, 0:48:13")</sup>

When multiple `using` declarations bring fields sharing one name, or conflicting names, into one scope, the compiler reports an error and rejects the program. At file scope, the compiler expects a declaration to follow `using`, so a bare `using` cannot appear there. <sup>[1](https://www.youtube.com/watch?v=_YoS6DXR8DU&t=8722s "jblow-stream-2019-09-04-compiler-cleanups-restructurings, 2:25:22") [2](https://www.youtube.com/watch?v=hx8laU_uyB4&t=905s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 0:15:05") [3](https://www.youtube.com/watch?v=DTU8jtgUq3Y&t=765s "jblow-2017-02-06-game-engine-programming-drop-down-console, 0:12:45")</sup>

---

Generated from [`docs/language/using.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/using.md).
