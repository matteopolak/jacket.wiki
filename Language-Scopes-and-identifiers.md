Scopes, file and global scope, identifier lookup, shadowing and export.

## Scopes

A block and a scope are treated as roughly synonymous. Names declared inside an explicit scope stay confined to it and do not appear in the enclosing scope. A scope opened with curly braces inside a procedure has no name. The following example shows an unnamed scope made of nothing but a pair of braces. <sup>[1](https://www.youtube.com/watch?v=9QE-z0aQheU&t=2715s "jblow-2017-01-25-livestream-compiler-refactoring-cleanup, 0:45:15") [2](https://www.youtube.com/watch?v=t-e8PBRPL6w&t=12413s "tsoding-daily-2021-05-14-particle-simulation-opengl-offline-stream-04, 3:26:53") [3](https://www.youtube.com/watch?v=b7HAxbhsatI&t=8237s "jblow-stream-2019-01-29-compiler-work-using-improvements, 2:17:17")</sup>

```jai
{ }
```

## Global scope

Declarations at global scope are not stack variables. Global scopes spanning several files have no fixed order, and references between them are resolved over multiple passes when needed. Sub-blocks are illegal at global scope. <sup>[1](https://www.youtube.com/watch?v=wEo0pjW9858&t=12038s "jblow-stream-2019-09-04-lets-try-make-lockfree-data-structures, 3:20:38") [2](https://www.youtube.com/watch?v=UTqZNujQOlA&t=1112s "jblow-2014-10-31-demo-base-language-compile-time-execution, 0:18:32") [3](https://www.youtube.com/watch?v=2DoZXOuuTXw&t=2439s "jblow-stream-2019-01-29-night-time-compiler-crash-fixes, 0:40:39")</sup>

Assignments placed directly at global scope are not currently supported. The example below shows a declaration followed by such an assignment. <sup>[1](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=4960s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 1:22:40")</sup>

```jai
a_thing: u8;
a_thing = 5;
```

## File scope

Every source file supplies exactly one file scope. A file that is imported or loaded has its own file scope, and it may place declarations into the global scope. Identifiers not explicitly exported live in file scope and are not visible to code in other files. Code that follows `Scope file` stays private to its file and is not exposed through `import` or `load`. <sup>[1](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=5396s "jblow-stream-2022-10-21-finishing-documenting-compiler-stuff-starbucks, 1:29:56") [2](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=5065s "jblow-stream-2019-01-29-compiler-demo-small-features-improvements, 1:24:25") [3](https://www.youtube.com/watch?v=6CH82aUc0DA&t=10151s "jblow-stream-2021-04-18-game-gramming-pro-edition, 2:49:11") [4](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1809s "steven-mccauley-2026-11-22-learning-jai-programming-episode-5, 0:30:09")</sup>

A declaration in file scope is visible in other files only when `#scope export` is applied to it, and an exported declaration also receives an import declaration in the global or enclosing scope. The `#file_scope` directive limits visibility. A folder has no scope comparable to a file scope, and names in file scope cannot be shadowed. <sup>[1](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=17418s "jblow-stream-2021-12-08-new-rewind-ui-streaming-as-long, 4:50:18") [2](https://www.youtube.com/watch?v=AH9eIPCy-AE&t=4105s "jblow-stream-2019-01-29-compiler-bug-fixin-ah9eipcyae, 1:08:25") [3](https://www.youtube.com/watch?v=Qx2-2IZVIN4&t=9980s "karl-zylinski-2025-08-04-watch-odin-programmer-try-jai-live, 2:46:20") [4](https://www.youtube.com/watch?v=b7HAxbhsatI&t=6098s "jblow-stream-2019-01-29-compiler-work-using-improvements, 1:41:38") [5](https://www.youtube.com/watch?v=Z6TKjSK0Ixk&t=1713s "jblow-stream-2019-01-29-compiler-work-using-improvements-z6tkjsk0ixk, 0:28:33")</sup>

## Module scope

Every module owns a scope sealed off from the application's scope and from other modules, and a declaration in module scope cannot be seen from code outside that module. Code imported from a module receives its own module scope and has no view of the global scope of the importing program. <sup>[1](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1394s "steven-mccauley-2026-11-22-learning-jai-programming-episode-5, 0:23:14") [2](https://www.youtube.com/watch?v=TWIlpYoRlPo&t=8472s "jblow-stream-2022-09-11-compiler-ez-claps, 2:21:12") [3](https://www.youtube.com/watch?v=6CH82aUc0DA&t=10153s "jblow-stream-2021-04-18-game-gramming-pro-edition, 2:49:13") [4](https://www.youtube.com/watch?v=Ho_Btj4J0rY&t=1207s "jblow-stream-2019-01-29-late-night-compiler-work, 0:20:07")</sup>

## Identifier lookup

A name is resolved by starting in the scope where it is used. If the current scope does not contain the name, lookup moves to the parent scope in lexical order. <sup>[1](https://www.youtube.com/watch?v=juXdhS_erNQ&t=10471s "jblow-stream-2021-11-25-compiler-work-sorry-fake-news-marathon, 2:54:31") [2](https://www.youtube.com/watch?v=UoqC8HdPPPk&t=1945s "jblow-stream-2019-01-29-compiler-refactor-optimization-scope, 0:32:25")</sup>

A name may refer to another identifier declared later in the same scope. A failed lookup is not reported as an undeclared identifier at once, since further code can still be introduced, and a name undefined at its first use may become defined afterward. <sup>[1](https://www.youtube.com/watch?v=wxiAeXGRw5g&t=107s "jblow-2018-01-07-compiler-debugging, 0:01:47") [2](https://www.youtube.com/watch?v=f1Ljrpee6IU&t=590s "jblow-2015-04-20-hammering-font-code-1-2, 0:09:50") [3](https://www.youtube.com/watch?v=Z6TKjSK0Ixk&t=4302s "jblow-stream-2019-01-29-compiler-work-using-improvements-z6tkjsk0ixk, 1:11:42") [4](https://www.youtube.com/watch?v=bZrVZ98mZQE&t=4661s "jblow-stream-2022-02-18-i-took-today-off-do-something, 1:17:41")</sup>

At parse time, identifiers cannot all be known, since metaprograms can introduce declarations and generated members come from body text directives. Another constant context may use a constant identifier. A unary `.` identifier refers to an enum value whenever context fixes the enum type. <sup>[1](https://www.youtube.com/watch?v=UoqC8HdPPPk&t=3412s "jblow-stream-2019-01-29-compiler-refactor-optimization-scope, 0:56:52") [2](https://www.youtube.com/watch?v=juXdhS_erNQ&t=7850s "jblow-stream-2021-11-25-compiler-work-sorry-fake-news-marathon, 2:10:50") [3](https://www.youtube.com/watch?v=-SWtkNCsm4A&t=1571s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by, 0:26:11")</sup>

## Shadowing and redeclaration

Redeclaring a name in the same scope is an error. Before a declaration is added, the scope is searched for a matching identifier. A declaration in a nested scope shadows the outer variable instead, and a name present in both an outer scope and a nearer scope resolves to the nearer one. <sup>[1](https://www.youtube.com/watch?v=hx8laU_uyB4&t=5400s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 1:30:00") [2](https://www.youtube.com/watch?v=UoqC8HdPPPk&t=2183s "jblow-stream-2019-01-29-compiler-refactor-optimization-scope, 0:36:23") [3](https://www.youtube.com/watch?v=Z6TKjSK0Ixk&t=1624s "jblow-stream-2019-01-29-compiler-work-using-improvements-z6tkjsk0ixk, 0:27:04")</sup>

A shadowed name produces a compiler warning. An identifier that resolves to a non-procedure item hides same-named entries that might be imported afterwards. <sup>[1](https://news.ycombinator.com/item?id=37369003 "hn-2023-09-03-focus-simple-fast-text-editor-written-37369003") [2](https://www.youtube.com/watch?v=iiuWpSXwKt8&t=3668s "jblow-stream-2019-09-04-working-that-compiler-stuff, 1:01:08")</sup>

A name that a program declares at its own scope wins over the same name a module it imports exports, whether it is a constant, a variable, a type or a procedure: uses in the program find the program's own, and the import stays reachable through a namespace (`M :: #import "Math";`, then `M.PI`). Inside the module, the module's own declaration is used.

## Overloads

A scope keeps its names in a collection, and every name keeps the overloads attached to it. Adding a name that the scope already holds merges compatible declarations into one overload, and incompatible declarations are not combined. A procedure body may refer to a procedure whose overloads come later in the scope, but calling a procedure with overloads declared later is an error. <sup>[1](https://www.youtube.com/watch?v=1dgHOQV7Urc&t=741s "jblow-stream-2019-01-29-compiler-debugging-simplification-involving, 0:12:21") [2](https://www.youtube.com/watch?v=IZu2p8d2Tbg&t=1542s "jblow-stream-2019-09-04-compiler-programming-over-hotel-wifi-well, 0:25:42") [3](https://www.youtube.com/watch?v=sC9xK0gl668&t=3782s "jblow-2017-10-06-compiler-debugging-4, 1:03:02")</sup>

## Imperative scopes

Statement order is significant in an imperative scope: statements are read from top to bottom and take effect in that order. Processing an imperative scope in sequence is required, because a `#run` placed later or an `if` condition can depend on constants declared before it. <sup>[1](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=4715s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 1:18:35") [2](https://www.youtube.com/watch?v=YLRZ862KJQM&t=10278s "jblow-stream-2019-01-29-night-time-compiler-improvement-stream, 2:51:18") [3](https://www.youtube.com/watch?v=bwmV4sOX3RE&t=15095s "jblow-stream-2019-09-04-compiler-pro-gramming-bwmv4sox3re, 4:11:35")</sup>

In an imperative scope, a procedure must be defined before the statement that uses it. Types and procedures cannot all be defined inside one imperative scope, since types cannot be forward declared. <sup>[1](https://www.youtube.com/watch?v=Ize2MhbF7r0&t=1052s "jblow-stream-2019-01-29-compiler-improvement-stream, 0:17:32") [2](https://www.youtube.com/watch?v=Ize2MhbF7r0&t=4792s "jblow-stream-2019-01-29-compiler-improvement-stream, 1:19:52")</sup>

## Declarative scopes

Statements in a declarative scope, such as a top-level scope or a struct scope, carry no order relative to each other. A procedure placed in a declarative scope need not be defined before the statements that call it. <sup>[1](https://www.youtube.com/watch?v=Ize2MhbF7r0&t=5289s "jblow-stream-2019-01-29-compiler-improvement-stream, 1:28:09") [2](https://www.youtube.com/watch?v=Ize2MhbF7r0&t=1105s "jblow-stream-2019-01-29-compiler-improvement-stream, 0:18:25")</sup>

## Data scopes

A data scope holds declarations and does not execute code at runtime. Declarations in a data scope do not follow any order relative to one another. Most data scopes that appear inside procedures are introduced by enum or struct declarations. <sup>[1](https://www.youtube.com/watch?v=BFSemTDX9Go&t=4957s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 1:22:37") [2](https://www.youtube.com/watch?v=BFSemTDX9Go&t=4971s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 1:22:51") [3](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=5672s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 1:34:32")</sup>

Runtime-code statements are illegal inside data scopes, since nothing defines when they would execute, and type inference rejects any imperative statement found inside one. A bare call to a procedure is not permitted as a statement within a data scope. A procedure that appears later in a data scope may still be called from earlier in it. <sup>[1](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=4872s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 1:21:12") [2](https://www.youtube.com/watch?v=RqpNMayi86A&t=5971s "jblow-stream-2020-12-04-programming-compiler-improvementing, 1:39:31") [3](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=6074s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 1:41:14") [4](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=6310s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 1:45:10")</sup>

A `#run` directive inside a data scope is queued and runs separately from other declarations. An identifier that is undeclared within a data scope receives a second lookup at a later point. <sup>[1](https://www.youtube.com/watch?v=FjsLxRyfUsw&t=2224s "jblow-stream-2019-11-06-chillaxed-compiler-working-stream, 0:37:04") [2](https://www.youtube.com/watch?v=Z6TKjSK0Ixk&t=4285s "jblow-stream-2019-01-29-compiler-work-using-improvements-z6tkjsk0ixk, 1:11:25")</sup>

---

Generated from [`docs/language/scopes.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/scopes.md). Fix the source, not this page.
