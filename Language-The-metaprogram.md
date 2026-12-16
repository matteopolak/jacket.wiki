Metaprograms, plugins, the `Compiler` module interface and test runners.

## Definition

A metaprogram is a Jai program that specifies how the rest of a program is built. It runs while Jai builds the program and exists only during compilation, so it never runs when the built program executes. Metaprograms and regular programs use the same language, and every operation available inside a metaprogram can also be performed in an ordinary program. <sup>[1](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=1801s "nwcpp-northwest-c-2024-10-22-productive-programming-jai-programming-language, 0:30:01") [2](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4821s "writing-my-first-2026-11-18-learning-jai-programming-episode-1, 1:20:21") [3](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=2179s "jblow-stream-2021-12-10-documenting-continued, 0:36:19") [4](https://www.youtube.com/watch?v=JTF41bSQmuE&t=2813s "jblow-stream-2021-11-22-if-jackass, 0:46:53") [5](https://www.youtube.com/watch?v=JTF41bSQmuE&t=2798s "jblow-stream-2021-11-22-if-jackass, 0:46:38")</sup>

## Forms and invocation

A metaprogram runs during compilation and controls the compiler. Code can be evaluated at nearly any location in a program during compilation. Metaprogramming in Jai takes two forms: a separate stage for metaprograms and an inline form. <sup>[1](https://www.youtube.com/watch?v=XRxg7sOHOfE&t=829s "jblow-clips-2026-10-11-jais-goal-1-million-lines-per, 0:13:49") [2](https://www.reddit.com/r/Jai/comments/1s5gmes/best_language_to_learn_prior_to_jai/ocvqsf3/ "reddit-2026-03-28-best-language-learn-prior-jai-ocvqsf3") [3](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=1146s "writing-my-first-2026-11-18-learning-jai-programming-episode-1, 0:19:06") [4](https://www.youtube.com/watch?v=belxEcPB27g&t=1819s "valigo-2025-01-01-creating-performance-enhancing-tooling-gamers, 0:30:19")</sup>

Handing the compiler a plain source file in the terminal runs no metaprogram by default. A command-line option can substitute a different metaprogram for the default one. <sup>[1](https://www.youtube.com/watch?v=Wp9XD5FKZ2c&t=1143s "jblow-2020-12-06-q-programming-language-users, 0:19:03") [2](https://www.youtube.com/watch?v=cZ_c7ynBWKs&t=10042s "jblow-stream-2021-04-16-default-metaparty, 2:47:22")</sup>

## Compiler directive

The `#compiler` directive can be placed on a procedure declaration. The example below shows a procedure named `write_string` whose declaration carries `#no_context` and `#compiler`. <sup>[1](https://www.youtube.com/watch?v=rJ_8Kj_VcqE&t=10695s "jblow-stream-2022-07-07-bananas-resurrections, 2:58:15")</sup>

```jai
write_string :: (s: string) #no_context #compiler;
```

## Execution

Metaprograms run in a bytecode engine rather than as native machine code. The compiler currently interprets that bytecode, which makes metaprogram execution substantially slower, and metaprograms run more slowly than the compiler itself. <sup>[1](https://www.youtube.com/watch?v=XRxg7sOHOfE&t=1096s "jblow-clips-2026-10-11-jais-goal-1-million-lines-per, 0:18:16") [2](https://www.youtube.com/watch?v=c0y6oym1U_Y&t=13045s "jblow-stream-2020-01-07-metaprogramming-stuff-2, 3:37:25") [3](https://www.youtube.com/watch?v=9k8m5KSc_yE&t=4905s "valigo-2025-10-22-automatic-error-handling-crazy-jai, 1:21:45")</sup>

A metaprogram runs on a separate thread while the compiler continues compiling the rest of the program. A metaprogram that occupies an entire CPU core can become a compilation bottleneck, and so can one that takes longer to run than the compile-time slack available. The compiler does not cache metaprogramming results. The compile-time system runs only one `#run` at a time. <sup>[1](https://www.youtube.com/watch?v=XmmAYPxT3vo&t=1135s "jblow-stream-2020-07-23-programming-night-time-compiler-programming, 0:18:55") [2](https://www.youtube.com/watch?v=XmmAYPxT3vo&t=1144s "jblow-stream-2020-07-23-programming-night-time-compiler-programming, 0:19:04") [3](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=15031s "jblow-stream-2020-06-22-programming-discussion-making-programming, 4:10:31") [4](https://www.youtube.com/watch?v=D1Ktz8WNE8Q&t=1155s "jblow-stream-2021-03-21-compiler-attacc-bacc-end-3, 0:19:15") [5](https://www.youtube.com/watch?v=trovE-5Z_cI&t=10306s "jblow-stream-2019-01-29-compiler-work, 2:51:46")</sup>

## Compiler messages

Declarations pass from the compiler to the user's program through the messaging pipeline. Each declaration remains at its stage until the user's program is finished with it, and the messaging system runs in parallel. <sup>[1](https://www.youtube.com/watch?v=KHIeP_-Kp00&t=3034s "jblow-2017-07-27-compiler-debugging-message-phase-loop, 0:50:34") [2](https://www.youtube.com/watch?v=tP3T5cJ8Jo4&t=3305s "jblow-stream-2021-09-16-value, 0:55:05")</sup>

The last message a metaprogram receives is a complete message, which carries the newest compiler status officially exposed to it. A metaprogram can observe compiler events, such as a file being loaded or a procedure declaration being type checked. Items reach a metaprogram in dependency order as the compiler resolves their dependencies. Source comments are not passed to metaprograms. <sup>[1](https://www.youtube.com/watch?v=TtHS9sZwvL4&t=1940s "jblow-2023-01-29-programming-language-q-january-2023, 0:32:20") [2](https://www.youtube.com/watch?v=uZgbKrDEzAs&t=2154s "gamelab-conference-2018-07-13-gamelab2018-jon-blows-design-decisions-creating, 0:35:54") [3](https://www.youtube.com/watch?v=b7L-TGEosZ8&t=1785s "jblow-stream-2019-09-04-compiler-restructuration, 0:29:45") [4](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=9629s "jblow-stream-2021-07-21-discussion-about-notes, 2:40:29")</sup>

## Code representation

The code a metaprogram receives is a syntax tree annotated with type information. Values handed to metaprograms carry strong types, unlike Lisp-style macro data. Each item of code arrives as a struct whose members include the kind of declaration, the expression it is bound to, and its syntactic modifiers. The compiler's intermediate representation is not available to a metaprogram at present. <sup>[1](https://www.youtube.com/watch?v=UYymcE32cZc&t=4696s "jblow-stream-2023-01-30-new-gameplay-code-stuff-megaspoilers, 1:18:16") [2](https://www.youtube.com/watch?v=1blhmslxkWg&t=8192s "wookash-podcast-2026-01-24-jonathan-blow-sips-golden-monkey-talks, 2:16:32") [3](https://www.youtube.com/watch?v=n4HzpVrlOwk&t=910s "jblow-clips-2026-09-08-jonathan-blow-who-controls-open-source, 0:15:10") [4](https://www.youtube.com/watch?v=-jUlUKPlIEw&t=1172s "jblow-stream-2021-03-22-making-gains, 0:19:32")</sup>

### Typechecked data

A proposal for the `Typechecked` structure keeps type-checked declarations, procedures and structs in distinct arrays, plus an array of expressions for cross-expression lookup. A proposed `Typechecked.majors` array would hold type-checked major expressions, and the kind of each one must be determined by examining its code node. The example below lists the arrays of the proposed structure. <sup>[1](https://www.youtube.com/watch?v=tP3T5cJ8Jo4&t=1163s "jblow-stream-2021-09-16-value, 0:19:23") [2](https://www.youtube.com/watch?v=tP3T5cJ8Jo4&t=798s "jblow-stream-2021-09-16-value, 0:13:18")</sup>

```jai
declarations: [] Typechecked(Code_Declaration);
procedures: [] Typechecked(Code_Procedure);
structs: [] Typechecked(Code_Struct);
expressions: [] *Code_Node;
```

## Code manipulation

A metaprogram can inspect and modify code before it is compiled, including code that already exists. Manipulation of the abstract syntax tree at compile time is described as type-safe and as carrying compile guarantees. Code must type-check before a metaprogram can change it into a different form. Metaprograms usually observe functions from the outside, after the compiler compiles them, and then operate on them. <sup>[1](https://www.reddit.com/r/Jai/comments/1xtk5vt/sell_me_on_jai/19shdn16etepx/ "reddit-2026-11-11-sell-me-jai-19shdn16etepx") [2](https://www.youtube.com/watch?v=cA0qzsnmiQE&t=7927s "valigo-2024-12-28-epic-metaprogramming-maybe-wrapping-it-up, 2:12:07") [3](https://www.youtube.com/watch?v=cA0qzsnmiQE&t=7943s "valigo-2024-12-28-epic-metaprogramming-maybe-wrapping-it-up, 2:12:23") [4](https://www.youtube.com/watch?v=eQfxHKBs_cs&t=4442s "jblow-stream-2021-03-21-morning-compiler-programming, 1:14:02") [5](https://www.youtube.com/watch?v=FljsIkD3f3I&t=8903s "jblow-stream-2024-11-06-compiler-q-september-2024, 2:28:23")</sup>

## Generated code and output

A metaprogram can declare variables and fill placeholders with values produced during compilation. Generated data can be merged into the program as a supplementary file, and a metaprogram can read details about the code it produces. A metaprogram can place extra code in the output binary and inject code while the executable is being built. A metaprogram can emit a struct that a procedure refers to before the struct has been defined. <sup>[1](https://www.youtube.com/watch?v=R6rH8IGtrTI&t=980s "jblow-clips-2026-09-17-jonathan-blow-running-code-compile-time, 0:16:20") [2](https://www.youtube.com/watch?v=N2UdveBwWY4&t=6135s "jblow-2017-01-31-game-engine-programming-console-commands-cool, 1:42:15") [3](https://www.youtube.com/watch?v=Kxc_5jm5q48&t=8610s "valigo-2024-12-28-metaprogramming-jai-implementing-odins-return-as, 2:23:30") [4](https://www.youtube.com/watch?v=sT-RfeF3Ado&t=19s "wookash-podcast-2025-02-08-raphael-luba-jai-compiler-internals, 0:00:19")</sup>

## Composition and workspaces

One metaprogram may construct a second one. A metaprogram can start new workspaces, each compiling another program or a fragment of one. When a metaprogram compiles the main program, that compilation runs in its own workspace and can use different settings. A metaprogram lets the programmer choose where executables are placed. Setting the workspace's `output_type` to `.NO_OUTPUT` prevents the compiler from producing an executable for that workspace, and a running build can turn output off with `do_output = false` in the options it passes to `set_build_options_dc`. <sup>[1](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=5041s "jblow-stream-2019-01-29-compiler-demo-small-features-improvements, 1:24:01") [2](https://www.youtube.com/watch?v=un9RUfItj9M&t=5197s "jblow-stream-2020-12-03-programming-3, 1:26:37") [3](https://www.youtube.com/watch?v=ZonHa8xvGw8&t=20007s "jblow-stream-2019-09-04-full-stack-parser-combinators-websockets, 5:33:27") [4](https://www.youtube.com/watch?v=0QdFSLUqKv0&t=1392s "jblow-stream-2019-01-29-programming-slideshow-software-from-scratch-0qdfsluqkv0, 0:23:12") [5](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=550s "valigo-2026-06-16-power-simplicity-jai, 0:09:10")</sup>

## Libraries and build output

A metaprogram can build components into a library and link that library afterwards. It can find the structs that rely on a given procedure as their constructor. <sup>[1](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=3382s "jblow-stream-2019-01-29-libraries-discussion, 0:56:22") [2](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=7084s "jblow-stream-2019-01-29-libraries-discussion, 1:58:04") [3](https://www.youtube.com/watch?v=pgiVrhsGkKY&t=5823s "jblow-2019-10-31-livestream-metaprogramming-use-case-command-line, 1:37:03") [4](https://www.youtube.com/watch?v=RkbarAgH0Ek&t=7765s "jblow-stream-2019-01-29-compiler-debugging-maybe-optimization-1, 2:09:25")</sup>

## Scripting

Jai code can serve as a scripting language for the compiler, and such scripts can also be built into native executables. A metaprogram can pass source files through a preprocessor that it selects. <sup>[1](https://www.youtube.com/watch?v=1p3JUvYGnYw&t=1513s "tsoding-daily-2026-06-13-ctags-vs-etags, 0:25:13") [2](https://www.youtube.com/watch?v=ddqIGKRm-tk&t=10618s "jblow-stream-2020-06-22-game-pro-gramming-fixing-movement-problems, 2:56:58") [3](https://www.youtube.com/watch?v=kVC4UmPv6ic&t=9708s "jblow-2017-02-07-compiler-debugging-x64-stuff-implicit-cast, 2:41:48") [4](https://www.youtube.com/watch?v=LPdMNsL5MgI&t=4193s "jblow-2024-09-16-compiler-q-september-2024, 1:09:53")</sup>

## Errors and debugging

### Error checking

A metaprogram can check that a procedure refers to nothing outside itself, and it can detect implicit dereferences. A metaprogram can perform error checking beyond what the compiler ordinarily provides. It can detect a condition in a codebase and emit an error that links to an explanation of why that condition is undesirable. It can also check code again whenever it is recompiled. <sup>[1](https://www.youtube.com/watch?v=wfG2mCPzIA4&t=2211s "jblow-2017-07-10-q-constructors-destructors, 0:36:51") [2](https://www.youtube.com/watch?v=kv3vV9Fc1bU&t=10158s "valigo-2025-02-12-jai-enterprizzze-xml-opengl-edition-part, 2:49:18") [3](https://www.youtube.com/watch?v=u5dhsdEU39k&t=6896s "jblow-stream-2019-01-29-compiler-profilin, 1:54:56") [4](https://www.youtube.com/watch?v=0QdFSLUqKv0&t=1059s "jblow-stream-2019-01-29-programming-slideshow-software-from-scratch-0qdfsluqkv0, 0:17:39") [5](https://www.youtube.com/watch?v=MnctEW1oL-E&t=9330s "jblow-2020-03-30-discussion-making-programming-language-parsers, 2:35:30") [6](https://www.youtube.com/watch?v=9k8m5KSc_yE&t=4885s "valigo-2025-10-22-automatic-error-handling-crazy-jai, 1:21:25")</sup>

### Enforcement

A metaprogram can make selected kinds of declarations non-mutable, which enforces a house style. It can also assert a Boolean's truth whenever a variable from a hand-picked set is referenced. <sup>[1](https://www.youtube.com/watch?v=z-BShQ92aiw&t=1016s "jblow-2018-02-05-super-stream-sunday-more-compiler-debugging, 0:16:56") [2](https://www.youtube.com/watch?v=8M18CU5YA9g&t=2754s "jblow-stream-2019-09-04-game-development-do-list-infinity-war, 0:45:54")</sup>

### Debugging

Debugging a metaprogram is harder than debugging ordinary code. Metaprograms currently cannot be debugged effectively except with printf debugging. Generated code can be inspected, and a breakpoint can be set inside it. Taking metaprogramming too far can make the compiler crash. <sup>[1](https://www.youtube.com/watch?v=_tLk-JNGD60&t=2211s "jblow-2018-06-06-q-after-compiler-demo-small-features, 0:36:51") [2](https://www.youtube.com/watch?v=c0y6oym1U_Y&t=12972s "jblow-stream-2020-01-07-metaprogramming-stuff-2, 3:36:12") [3](https://www.youtube.com/watch?v=mBih2m_jNmE&t=1427s "wookash-podcast-2026-04-22-valigos-cursed-jai-macros, 0:23:47") [4](https://www.youtube.com/watch?v=uuQE4qBPPNw&t=3051s "valigo-2025-11-19-integrating-more-opengl-live-jai-programming, 0:50:51")</sup>

---

Generated from [`docs/language/metaprogram.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/metaprogram.md).
