[Specification](Specification) › [Basic concepts](Specification#basic-concepts) › using

The `using` keyword on declarations, parameters, struct members and imports.

## Statements

Inside a procedure body, `using` can begin a statement. The operand may be a struct instance, a global variable, or a dotted path such as `gamepad.left_stick`, and after the statement the operand's names can be written without the operand as a prefix. A `using` applied to an enum brings all of its members into scope, so each member can be referred to by its bare name.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

Within a function body, a `using` statement lets a value's members be written without the value's name. In the following procedure, the bare name `bar` is resolved through the parameter `foo`.<sup>[\[7\]](#ref-7)</sup>

```jai
foo_2 :: (foo: Foo) -> int {
    using foo;
    return bar;
}
```

## Declarations

### Forms

A `using` may come before a declaration or an identifier. In shorthand form, the keyword may be placed directly on a declaration, and the names that the declaration introduces become available through that shorthand. A `using` declaration is not evaluated as an expression. It emits no code and stays in effect through type inference.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

A `using` may also bind a name to the result of a cast. The line below binds `binop` to a cast of `root` to `*Code_Binary_Operator`.<sup>[\[13\]](#ref-13)</sup>

```jai
using binop := root.(*Code_Binary_Operator);
```

### Storage

A `using` may reference a struct whose members are all constants, and it works on an undeclared struct as long as that struct has constant members. A `using` may also reference a namespace that has global storage. Constant declarations can be made visible through `using` with no storage needed, whereas a `using` of a struct needs storage declared for each imported declaration that requires it. Names that a `using` on a struct inserts are unknown until that struct's type is available.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

## Struct members

A struct field may be declared with `using`. Inside a struct body, the text that follows `using` is read as a declaration, and a `using` member can include a base struct. The following struct includes `Slide_Item` through `using`.<sup>[\[7\]](#ref-7)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

```jai
Slide_Text :: struct {
    using base: Slide_Item;
}
```

A struct member declared with `using` is anonymous, so the nested value can be reached without writing the member's name. The members of a used struct are then available through the containing struct, and its names are placed at the outermost level of that struct. A member may be written in the shortened form or with its full path. A named field marked [`#as using`](Specification-Directives-and-notes#overlays-and-as-members) becomes visible through the interface of the enclosing type.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup>

A struct body can contain several `using` members, so one struct can use several interface structs. A `using` inside a struct can refer to a substruct or to a function. A struct defines a namespace, and `using` can bring its member variables into another struct's body.<sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

If a function parameter has the type of a struct member marked `using`, the containing struct can be passed as the argument for that parameter. A pointer to the containing struct can be passed for a pointer to the member, and it then points at the member. Two `using` members of the same type make the conversion an error. A `using` expression used by value produces a local copy on the stack.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

## Parameters

A parameter of a procedure may carry the `using` keyword ahead of its name, as in `using config: *Level_Config`, and its type may be a pointer. The fields of such a parameter are accessible inside the procedure without qualification by the parameter name. A `using` parameter can appear alongside ordinary parameters. The following procedure returns a field of its `using` parameter without the parameter name.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[7\]](#ref-7)</sup>

```jai
foo_1 :: (using foo: Foo) -> int {
    return bar;
}
```

## Enum bodies

An enum body may begin a line with `using` and the name of another enum, as in `using Scancode;`. The other enum's names are then reachable through this enum with the values they have there. They do not become members of this enum, so they add nothing to its member list and do not shift the values of the members written after them. The `,only(...)` and `,except(...)` modifiers choose which names come in, and constants declared in the body can refer to the names that came in.<sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup>

```jai
Key :: enum u32 {
    using,except(COUNT) Scancode;
    MOUSE;
    COUNT;
}
```

## Imports

A `using` declaration on a named import can carry the `,only` and `,except` modifiers. `,only` restricts the import to the listed names, and `,except` keeps the listed names from being used automatically while other names remain usable. Each kind of modifier can appear only once on one `using` declaration. The following declaration selects only `getenv` from the `POSIX` module.<sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup>

```jai
using,only(getenv) POSIX :: #import "POSIX";
```

The `,only` and `,except` modifiers may be combined on one declaration. The `using,map(mapper)` modifier passes each imported name to `mapper`, a procedure of type `([] string) -> ()`. The mapper can replace a name with another name, or return an empty string to reject it.<sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup>

## Name lookup and scope

The names that a `using` brings in are placed in the scope that contains that `using`. A `using` on a module struct places its names into the enclosing scope. A lookup performed in that scope can resolve to the imported name rather than to a struct member that would otherwise need an instance.<sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup>

A `using` pulls names through namespaces. A `using` can also bring members from a value that is two levels deep into the current scope. Declarations imported by `using` in separate scopes may shadow each other and do not count as a double declaration.<sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup>

## Errors

Inside an enum body, `using` takes only the name of another enum, so a member declaration such as `using pt: Pt;` is an error. An expression that cannot take a `using` prefix causes the compiler to emit an error when `using` precedes it. A `using` statement that imports a field whose name is already declared is an error. A `using` applied to a context outside an imperative scope is an error.<sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup>

When multiple `using` declarations bring fields sharing one name, or conflicting names, into one scope, the compiler reports an error and rejects the program. At file scope, the compiler expects a declaration to follow `using`, so a bare `using` cannot appear there.<sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup>

## See also

- [Lexical structure](Specification-Lexical-structure)
- [Variable declarations](Specification-Variable-declarations)
- [Constants](Specification-Constants)
- [Initialization](Specification-Initialization)
- [Scopes and identifiers](Specification-Scopes-and-identifiers)
- [Scope export and visibility](Specification-Scope-export-and-visibility)
- [Errors and diagnostics](Specification-Errors-and-diagnostics)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Buying Melania Coin (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:15:35](https://www.youtube.com/watch?v=k8tTHY_LOys&t=4535s)
2. <a id="ref-2"></a>[You are educated stupid and cannot understand the TimeCube. (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:30:21](https://www.youtube.com/watch?v=6vFPXpgMpl8&t=5421s)
3. <a id="ref-3"></a>[I Made Terraria In JAI (Programming Language) (Cakez, 2024), at 0:11:20](https://www.youtube.com/watch?v=YspUkfTY0dY&t=680s)
4. <a id="ref-4"></a>[Coding an Army of Bots (Tsoding Daily, 2024), at 0:51:32](https://www.youtube.com/watch?v=MeaTJSb6KWI&t=3092s)
5. <a id="ref-5"></a>[Super Stream Sunday: Q\&A, Compiler Debugging (Jonathan Blow, 2018), at 0:24:30](https://www.youtube.com/watch?v=0qgpeeMnRJ4&t=1470s)
6. <a id="ref-6"></a>[Morning Movement Debugging (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:19:20](https://www.youtube.com/watch?v=ivB54Rvio1s&t=1160s)
7. <a id="ref-7"></a>[r/Jai threads (s0litar1us, 2024)](https://www.reddit.com/r/Jai/comments/1civvz6/as_i_understand_it_the_keyword_using_in_odin_came/l3tgvw9/)
8. <a id="ref-8"></a>[Night Time Compiler Improvement Stream (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:12:18](https://www.youtube.com/watch?v=YLRZ862KJQM&t=7938s)
9. <a id="ref-9"></a>[Finishing + Documenting Compiler Stuff in a Starbucks, Yay (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:50:45](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=10245s)
10. <a id="ref-10"></a>[Night Time Compiler Improvement Stream (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:12:35](https://www.youtube.com/watch?v=YLRZ862KJQM&t=7955s)
11. <a id="ref-11"></a>[Namespaces, using (Part 1) (Jonathan Blow, 2014), at 1:35:03](https://www.youtube.com/watch?v=GJhvmNgJFdQ&t=5703s)
12. <a id="ref-12"></a>[Namespaces, using (Part 1) (Jonathan Blow, 2014), at 1:21:04](https://www.youtube.com/watch?v=GJhvmNgJFdQ&t=4864s)
13. <a id="ref-13"></a>[Systems programming On Linux with Jai, test runner edition (Valigo, 2025), at 1:01:31](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=3691s)
14. <a id="ref-14"></a>[Super Stream Sunday: Compiler Debugging (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:20:13](https://www.youtube.com/watch?v=r36pSmvIIfE&t=1213s)
15. <a id="ref-15"></a>[Super Stream Sunday: Q\&A, Compiler Debugging (Jonathan Blow, 2018), at 0:52:21](https://www.youtube.com/watch?v=0qgpeeMnRJ4&t=3141s)
16. <a id="ref-16"></a>[Super Stream Sunday: Compiler Debugging (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:19:19](https://www.youtube.com/watch?v=r36pSmvIIfE&t=1159s)
17. <a id="ref-17"></a>[Compiler debugging / simplification, involving namespaces, overloading and 'using'. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:34:00](https://www.youtube.com/watch?v=1dgHOQV7Urc&t=5640s)
18. <a id="ref-18"></a>[Super Stream Sunday: Compiler Debugging (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:37:50](https://www.youtube.com/watch?v=r36pSmvIIfE&t=2270s)
19. <a id="ref-19"></a>[Compiler bug fixin' (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:14:41](https://www.youtube.com/watch?v=5B0q3yi2jzY&t=4481s)
20. <a id="ref-20"></a>[Q\&A after Data-Oriented Demo (Jonathan Blow, 2015), at 0:41:02](https://www.youtube.com/watch?v=HjyyREM0egw&t=2462s)
21. <a id="ref-21"></a>[Slideshow Program, part 2: Input Handling, File Format, Text and Background Colors (Jonathan Blow, 2017), at 0:03:00](https://www.youtube.com/watch?v=H-QUTUyje1k&t=180s)
22. <a id="ref-22"></a>[Working on that compiler stuff. (3) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:00:03](https://www.youtube.com/watch?v=ZNIF_QEgjaQ&t=7203s)
23. <a id="ref-23"></a>[Data-Oriented Demo: SOA, composition (Jonathan Blow, 2015), at 0:33:14](https://www.youtube.com/watch?v=ZHqFrNyLlpA&t=1994s)
24. <a id="ref-24"></a>[Compiler programming: Trying to ask where the Visual Studio libraries are stored. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:31:57](https://www.youtube.com/watch?v=10yQSpqYU6o&t=5517s)
25. <a id="ref-25"></a>[Finishing + Documenting Compiler Stuff in a Starbucks, Yay (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:44:30](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=9870s)
26. <a id="ref-26"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2026), at 1:54:17](https://www.youtube.com/watch?v=US8eya3XYiQ&t=6857s)
27. <a id="ref-27"></a>[r/Jai threads (s0litar1us, 2025)](https://www.reddit.com/r/Jai/comments/1ofnocv/jai_and_mr_blow_style_of_modeling_entities/nlcwjkd/)
28. <a id="ref-28"></a>[Q\&A after Data-Oriented Demo (Jonathan Blow, 2015), at 0:24:27](https://www.youtube.com/watch?v=HjyyREM0egw&t=1467s)
29. <a id="ref-29"></a>[Compiler: Factor Name Link apart from Declaration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:49:50](https://www.youtube.com/watch?v=t9qT7Kp61yo&t=2990s)
30. <a id="ref-30"></a>[Learning Jai Programming – Episode 6 | Structs, Pointers, Linked Lists \& #as (Steven McCauley, 2026), at 1:11:52](https://www.youtube.com/watch?v=PSJO-tM05eU&t=4312s)
31. <a id="ref-31"></a>[Data-Oriented Demo: SOA, composition (Jonathan Blow, 2015), at 0:33:31](https://www.youtube.com/watch?v=ZHqFrNyLlpA&t=2011s)
32. <a id="ref-32"></a>[Animation Control 1 (Jonathan Blow, 2017), at 2:17:10](https://www.youtube.com/watch?v=xfl0jHp1hAM&t=8230s)
33. <a id="ref-33"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:55:38](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=10538s)
34. <a id="ref-34"></a>[r/Jai threads (PurpleBudget5082, 2026)](https://www.reddit.com/r/Jai/comments/1tn68x4/whats_the_deal_with_jai/onsl591/)
35. <a id="ref-35"></a>[Polymorphic Procedures, part 1 (Jonathan Blow, 2015), at 0:35:51](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=2151s)
36. <a id="ref-36"></a>[Editing Text Files (3) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:25:04](https://www.youtube.com/watch?v=uc-P30LS1e8&t=1504s)
37. <a id="ref-37"></a>[fda0/treasure, src/game/game\_key.jai:7](https://github.com/fda0/treasure/blob/e7e62864ced43500690593d22734f61292d49dcf/src/game/game_key.jai#L7)
38. <a id="ref-38"></a>[electro593/just-an-idea, server/src/modules/Sqlite.jai:38](https://github.com/electro593/just-an-idea/blob/16c8ca5af54ae9a752494a9224a40255624d9492/server/src/modules/Sqlite.jai#L38)
39. <a id="ref-39"></a>[Macrodata Refinement (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:54:10](https://www.youtube.com/watch?v=0CU_f43ETD8&t=3250s)
40. <a id="ref-40"></a>[Finishing + Documenting Compiler Stuff in a Starbucks, Yay (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:53:27](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=6807s)
41. <a id="ref-41"></a>[Finishing + Documenting Compiler Stuff in a Starbucks, Yay (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:05:05](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=7505s)
42. <a id="ref-42"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:50:34](https://www.youtube.com/watch?v=3GxLxfmMOc0&t=3034s)
43. <a id="ref-43"></a>[Delivering Value to the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:07:15](https://www.youtube.com/watch?v=3GxLxfmMOc0&t=435s)
44. <a id="ref-44"></a>[Compiler Q\&A, September 2024 (UNOFFICIAL Jonathan Blow stream archive, 2024), at 1:59:20](https://www.youtube.com/watch?v=FljsIkD3f3I&t=7160s)
45. <a id="ref-45"></a>[Serious lambda refactor, part 2 (Jonathan Blow, 2018), at 0:10:08](https://www.youtube.com/watch?v=UN87eFGPODE&t=608s)
46. <a id="ref-46"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:32:02](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=12722s)
47. <a id="ref-47"></a>[Dank Compiler Improvement Memes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:53:02](https://www.youtube.com/watch?v=A3qFlth_Y8I&t=6782s)
48. <a id="ref-48"></a>[The Jai Programming Language and What Can We Learn From It - Luca Sas \[ACCU 2019\] (ACCU Conference, 2019), at 0:06:46](https://www.youtube.com/watch?v=roLD9-TA06Q&t=406s)
49. <a id="ref-49"></a>[Game Engine Programming: Drop-Down Console, part 5 (Jonathan Blow, 2017), at 0:11:14](https://www.youtube.com/watch?v=DTU8jtgUq3Y&t=674s)
50. <a id="ref-50"></a>[Slideshow Program, part 3: Font Properties, Styles (Jonathan Blow, 2017), at 0:28:29](https://www.youtube.com/watch?v=D9zNSfglx8w&t=1709s)
51. <a id="ref-51"></a>[Compiler Cleanups and Restructurings (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:14:02](https://www.youtube.com/watch?v=_YoS6DXR8DU&t=842s)
52. <a id="ref-52"></a>[Harvey Dent, can we trust him? (10) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:43:28](https://www.youtube.com/watch?v=iKFXywDL5og&t=6208s)
53. <a id="ref-53"></a>[Maybe a few chill compiler things, I don't know. (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:48:13](https://www.youtube.com/watch?v=VdCVyB9QESI&t=2893s)
54. <a id="ref-54"></a>[Compiler Cleanups and Restructurings (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:25:22](https://www.youtube.com/watch?v=_YoS6DXR8DU&t=8722s)
55. <a id="ref-55"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:15:05](https://www.youtube.com/watch?v=hx8laU_uyB4&t=905s)
56. <a id="ref-56"></a>[Game Engine Programming: Drop-Down Console, part 5 (Jonathan Blow, 2017), at 0:12:45](https://www.youtube.com/watch?v=DTU8jtgUq3Y&t=765s)

---

Source: [`docs/spec/basics/using.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/basics/using.md), published with its references linked.
