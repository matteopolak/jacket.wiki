`#import`, `#load`, module lookup and the file, module and export scopes.

## Scopes

### Scope kinds

The language has three scopes for declarations: export, module and file. Each declaration belongs to whichever of these is active where the declaration appears. A declaration placed after `#scope_export` is visible in the application scope. <sup>[1](https://www.youtube.com/watch?v=6CH82aUc0DA&t=10144s "jblow-stream-2021-04-18-game-gramming-pro-edition, 2:49:04") [2](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1368s "steven-mccauley-2026-11-22-learning-jai-programming-episode-5, 0:22:48")</sup>

### Scope directives

A scope directive governs the code after it until a later scope directive replaces it, and this applies to `#scope_file`, `#scope_module` and `#scope_export` alike. `#scope_module` introduces a module scope, and declarations placed under it are visible throughout the module and only inside that module. `#scope_file` limits the declarations that follow it to the file in which it is written. <sup>[1](https://www.reddit.com/r/Jai/comments/1dthecm/what_do_scope_module_and_scope_file_mean_and_how/lbeg441/ "reddit-2024-07-03-what-do-scope-module-scope-file-lbeg441") [2](https://www.youtube.com/watch?v=KY8v1dtzImA&t=9492s "jblow-stream-2025-07-14-compiler-game-programming, 2:38:12") [3](https://www.youtube.com/watch?v=DXMSnMBW3xA&t=3125s "karl-zylinski-2025-08-12-morning-stream-some-more-jai, 0:52:05") [4](https://www.youtube.com/watch?v=0CU_f43ETD8&t=3117s "jblow-stream-2025-03-19-macrodata-refinement, 0:51:57") [5](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1340s "steven-mccauley-2026-11-22-learning-jai-programming-episode-5, 0:22:20")</sup>

```jai
#scope_file
open_t_target := 0.0;
```

### Visibility across files

A declaration in a file scope is not visible to other files unless `#scope_export` is applied to it. A procedure placed in a file loaded with `#load` becomes unknown to its callers once that load is removed. <sup>[1](https://www.youtube.com/watch?v=z1NMyLmbBW8&t=1616s "jblow-stream-2023-01-21-trying-push-keys-right-order, 0:26:56") [2](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=12197s "jblow-stream-2021-12-08-new-rewind-ui-streaming-as-long, 3:23:17") [3](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=462s "jblow-2015-04-01-polymorphic-procedures-part-1, 0:07:42")</sup>

## Imports

### Import directive

A quoted module name after `#import` imports that module, and the compiler resolves the name by searching the configured module directories. An import produces a value of type `Type`. Assigning that value to a constant name makes the module's members reachable through that name. <sup>[1](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=440s "jblow-stream-2023-07-06-blowing-off-steam-by-working-stupid-yejcsohslr0, 0:07:20") [2](https://www.youtube.com/watch?v=1vzyU37VKFc&t=4522s "jblow-stream-2021-07-02-making-thing, 1:15:22") [3](https://www.youtube.com/watch?v=HkVSTjWZXIU&t=6594s "jblow-stream-modern-c, 1:49:54") [4](https://www.reddit.com/r/Jai/comments/wrtjwi/some_new_questions_about_jai/ikxsnux/ "reddit-2022-08-19-some-new-questions-about-jai-ikxsnux") [5](https://www.youtube.com/watch?v=7xrskLZe0OY&t=314s "valigo-2026-05-19-world-not-ready-jai, 0:05:14")</sup>

```jai
Math :: #import "Math";
```

`#import` and `#load` also accept the string in parentheses: `#import("Math");`, `#load("draw.jai");`. <sup>[1](https://github.com/ksnnacar/enet-jai/blob/437b759bf5031489cf2dadb9e121d045f9d16209/examples/example.jai#L3 "ksnnacar/enet-jai, examples/example.jai:3")</sup>

### Import parameters

A parenthesized list after the module name holds module parameters, and a second parenthesized list holds program parameters. The second list can also hold `MEMORY_DEBUGGER=true`, which enables the memory debugger. An empty first list is written `()`, which imports the module with no module parameters. <sup>[1](https://www.youtube.com/watch?v=1vzyU37VKFc&t=3626s "jblow-stream-2021-07-02-making-thing, 1:00:26") [2](https://www.youtube.com/watch?v=BdpCscUNxo4&t=7653s "jblow-stream-2022-01-01-making-value-people, 2:07:33") [3](https://www.youtube.com/watch?v=BdpCscUNxo4&t=4218s "jblow-stream-2022-01-01-making-value-people, 1:10:18")</sup>

```jai
#import "Basic"()(ENABLE_ASSERT=false);
```

### Named and selective imports

A bare import brings in every name of the module by default, and those names may clash with existing ones. A Jai import may be named `.`, which brings all of the module's names into the current namespace. <sup>[1](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=6658s "jblow-stream-2022-10-21-finishing-documenting-compiler-stuff-starbucks, 1:50:58") [2](https://www.youtube.com/watch?v=goMRxCarlbg&t=7844s "valigo-2025-10-27-native-desktop-programming-immediate-mode-ui, 2:10:44")</sup>

A named import binds the module to a name, and selected names can then be rebound by hand. Combining `using,only` with `#import` imports only the selected declarations from a module. <sup>[1](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=6674s "jblow-stream-2022-10-21-finishing-documenting-compiler-stuff-starbucks, 1:51:14") [2](https://www.youtube.com/watch?v=0CU_f43ETD8&t=3250s "jblow-stream-2025-03-19-macrodata-refinement, 0:54:10")</sup>

```jai
using,only(trim) String :: #import "String";
```

### Import scope

An import introduces its names into the import scope, which lies above the module scope. An import shadows names lower in the scope tree, including file-scope and local variables. Where an import appears relative to other code in a file does not change how it works. An import directive performs a fixed operation and ignores scope directives. The only exception is a name bound to the import, which scope directives can affect. <sup>[1](https://www.youtube.com/watch?v=FljsIkD3f3I&t=7005s "jblow-stream-2024-11-06-compiler-q-september-2024, 1:56:45") [2](https://www.youtube.com/watch?v=FljsIkD3f3I&t=7121s "jblow-stream-2024-11-06-compiler-q-september-2024, 1:58:41") [3](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=1325s "nwcpp-northwest-c-2024-10-22-productive-programming-jai-programming-language, 0:22:05") [4](https://www.youtube.com/watch?v=cOoOuIsVGsk&t=979s "jblow-stream-2023-05-13-highlight-compiler-q-plus-chai-ice, 0:16:19") [5](https://www.youtube.com/watch?v=pg_Wk2GBZDw&t=979s "jblow-2023-03-14-compiler-q-march-4-2023, 0:16:19")</sup>

An import declaration inside a procedure body acts on the module scope, not only on the body's local scope. Import treats file scope and module scope alike. A procedure can define at most one local module. <sup>[1](https://www.youtube.com/watch?v=DXMSnMBW3xA&t=2509s "karl-zylinski-2025-08-12-morning-stream-some-more-jai, 0:41:49") [2](https://www.youtube.com/watch?v=tNTrc-DG9ug&t=4191s "jblow-stream-2023-06-28-programming-language-user-q, 1:09:51") [3](https://www.youtube.com/watch?v=tNTrc-DG9ug&t=4217s "jblow-stream-2023-06-28-programming-language-user-q, 1:10:17") [4](https://www.youtube.com/watch?v=LGvfGuE8maY&t=2868s "tsoding-daily-2022-01-25-why-include-files-only-once, 0:47:48")</sup>

### Deduplication

When a module is imported once, its names are visible across the entire program, whichever file holds the import. Repeated imports with identical parameter lists are deduplicated, except when a module is deliberately instantiated several times. An import with a different parameter list produces a separate module, even when the resulting parameters are equal. <sup>[1](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=5328s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club, 1:28:48") [2](https://www.youtube.com/watch?v=1vzyU37VKFc&t=133s "jblow-stream-2021-07-02-making-thing, 0:02:13") [3](https://www.youtube.com/watch?v=1vzyU37VKFc&t=937s "jblow-stream-2021-07-02-making-thing, 0:15:37") [4](https://www.youtube.com/watch?v=m5GhHQ8WLEc&t=5532s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one-m5ghhq8wlec, 1:32:12")</sup>

### Module lookup

Lookup checks the local `modules` folder first. For a module, that folder is checked for a file named with the module's name followed by `.jai`, or for a directory named with the module's name. A module made of a single source file is imported by its module name. A module made of several files is a directory with the module's name that holds a required `module.jai` file. <sup>[1](https://www.youtube.com/watch?v=LZ0GZU7mcwc&t=613s "andreherman-2026-11-18-pong-from-scratch-jai-1, 0:10:13") [2](https://www.youtube.com/watch?v=BFSemTDX9Go&t=5432s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 1:30:32") [3](https://www.youtube.com/watch?v=BFSemTDX9Go&t=5448s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 1:30:48")</sup>

### Module isolation

A module is walled off from the rest of the program: the application scope is out of its view, and so is the main program's global namespace. Names defined outside a module therefore cannot make it fail to compile. An operator overload defined in one module is not visible to another unless it has been exposed to it. <sup>[1](https://www.youtube.com/watch?v=TWIlpYoRlPo&t=9031s "jblow-stream-2022-09-11-compiler-ez-claps, 2:30:31") [2](https://www.youtube.com/watch?v=pnji65P5vCk&t=527s "jblow-clips-2026-11-18-jonathan-blow-why-jai-rejects-object, 0:08:47") [3](https://www.youtube.com/watch?v=nP0m1KVsYLQ&t=3939s "valigo-2025-02-28-bootstrapping-my-jai-opengl-loader, 1:05:39")</sup>

The files of a module see its `#scope_module` declarations, and a program that imports the module sees only what the module exports. A module is compiled separately, and the program supplies its configuration through a defined interface rather than by inserting interface text. At compile time, a module can be instantiated with differing sets of parameters, and those parameters may be of any type. <sup>[1](https://www.youtube.com/watch?v=T-zZoQMHNQc&t=3484s "jblow-stream-2021-06-24-bugsnax-little-old-place-where, 0:58:04") [2](https://www.youtube.com/watch?v=ccV9aae8DIc&t=331s "jblow-clips-2026-09-10-jonathan-blow-solving-dependency-hell-memory, 0:05:31") [3](https://www.youtube.com/watch?v=0ebreGjhEvo&t=8463s "tsoding-daily-2026-05-05-functional-programming-balls, 2:21:03")</sup>

### Compiler modules

The modules distributed with the compiler are not regarded as a standard library, and programs are not forced to use the copies supplied with it. The `compiler` module can be imported from Jai source. <sup>[1](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=5356s "jblow-stream-2020-07-23-compiler-lets-documenting-2, 1:29:16") [2](https://www.youtube.com/watch?v=Wp9XD5FKZ2c&t=3777s "jblow-2020-12-06-q-programming-language-users, 1:02:57") [3](https://www.youtube.com/watch?v=LPdMNsL5MgI&t=5004s "jblow-2024-09-16-compiler-q-september-2024, 1:23:24") [4](https://www.youtube.com/watch?v=dOOSZt8gU9k&t=2552s "jblow-stream-2023-06-09-compilerrrrrr, 0:42:32")</sup>

### Metaprograms

Import statements can be examined from within a metaprogram. Module source can be examined and changed by a metaprogram, just as the program's own source can. At present, a module cannot declare code that a metaprogram runs. <sup>[1](https://www.youtube.com/watch?v=6ewqmhjFRik&t=162s "jblow-stream-2019-01-29-christmastream-compiler-programming-2, 0:02:42") [2](https://www.youtube.com/watch?v=Ho_Btj4J0rY&t=866s "jblow-stream-2019-01-29-late-night-compiler-work, 0:14:26") [3](https://www.youtube.com/watch?v=LPdMNsL5MgI&t=2815s "jblow-2024-09-16-compiler-q-september-2024, 0:46:55")</sup>

## Loading source files

### Load directive

`#load` brings source files into the program, whereas `#import` brings in modules. The position of the directive in the file does not matter. A file is not loaded a second time. A quoted file path after `#load` brings that source file into the compilation, and a file can also be given by filename. <sup>[1](https://www.youtube.com/watch?v=HkVSTjWZXIU&t=20870s "jblow-stream-modern-c, 5:47:50") [2](https://www.youtube.com/watch?v=hx8laU_uyB4&t=16504s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 4:35:04") [3](https://www.youtube.com/watch?v=HkVSTjWZXIU&t=6594s "jblow-stream-modern-c, 1:49:54") [4](https://www.youtube.com/watch?v=klE9bzWJbHc&t=711s "cakez-2023-11-27-i-tried-jai-can-it-replace, 0:11:51") [5](https://www.youtube.com/watch?v=KetBhTEsRj8&t=3573s "jblow-2015-09-27-livestream-compressed-audio-usage-sample-program, 0:59:33")</sup>

```jai
#load "buffer.jai";
```

### Load targets

Each load directive sits in an enclosing scope and sends its declarations to a target scope, which must be set. A load directive may declare that its block holds data declarations. A regular load places loaded items into file scopes below the application scope, whereas a module load places them below the module scope. A name-mapping expression given to `#load` or `#import` must be a procedure taking a single argument and producing a single return value. <sup>[1](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=1605s "jblow-stream-2019-01-29-compiler-work-using-improvements-fc8hxrfms2i, 0:26:45") [2](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=1956s "jblow-stream-2019-01-29-compiler-work-using-improvements-fc8hxrfms2i, 0:32:36") [3](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=2133s "jblow-stream-2019-01-29-compiler-work-using-improvements-fc8hxrfms2i, 0:35:33") [4](https://www.youtube.com/watch?v=DXMSnMBW3xA&t=2891s "karl-zylinski-2025-08-12-morning-stream-some-more-jai, 0:48:11") [5](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=3253s "jblow-stream-2019-01-29-compiler-work-using-improvements-fc8hxrfms2i, 0:54:13") [6](https://www.youtube.com/watch?v=UN87eFGPODE&t=945s "jblow-2018-05-27-serious-lambda-refactor-part-2, 0:15:45")</sup>

## Namespaces

A namespace is a named scope whose contents have global storage. When a struct instance is bound into a namespace, its variables can be reached through that namespace. Two procedures with identical names and parameters can occupy separate namespaces. Bringing both into a single namespace by import is an error, because calls would be ambiguous. <sup>[1](https://www.youtube.com/watch?v=b7HAxbhsatI&t=8220s "jblow-stream-2019-01-29-compiler-work-using-improvements, 2:17:00") [2](https://www.youtube.com/watch?v=_XH4JW5k3cI&t=2014s "jblow-2018-06-06-game-engine-programming-settable-starting-level, 0:33:34") [3](https://www.youtube.com/watch?v=gTtykZ8IHXQ&t=1860s "jblow-2018-05-29-wrong-turn-part-1, 0:31:00")</sup>

A name that two imports declare as different types, constants or modules is ambiguous where it is used, not where it is imported; two names for the same type, constant or module are not. Write `M :: #import "M";` and `M.name` to say which one is meant.

Namespacing does not yet work for polymorphic declarations, though it works for non-polymorphic ones. Every enum forms its own namespace. Members of two enums can therefore share a name, and an enum member does not clash with other names. <sup>[1](https://www.youtube.com/watch?v=0eYESiqMUmw&t=2371s "jblow-stream-2019-01-29-demo-implicit-polymorphism-stronger-type-info, 0:39:31") [2](https://www.youtube.com/watch?v=GJhvmNgJFdQ&t=2809s "jblow-2014-11-12-namespaces-using-part-1, 0:46:49") [3](https://www.youtube.com/watch?v=3jpHFt65-t4&t=4200s "jblow-stream-2020-12-04-programming-lets-try-make-diagonal-lily, 1:10:00")</sup>

## Errors

### Module and file errors

A module that cannot be found in any module search directory is an error. An import target that is not a folder may fail to be opened for reading. A hook exists that handles a failed import by rewriting the import string. Loading a file that does not exist is an error. A `#load` directive added once the build has started is rejected by the compiler. <sup>[1](https://www.youtube.com/watch?v=BFSemTDX9Go&t=5405s "understanding-types-time-2026-11-20-learning-jai-programming-episode-4, 1:30:05") [2](https://www.youtube.com/watch?v=rtzoDHc3PWw&t=1724s "jblow-stream-2019-01-29-compiler-programming-7, 0:28:44") [3](https://www.youtube.com/watch?v=9VflRBTLzOM&t=4562s "valigo-2025-11-10-opengl-bindings-from-scratch-jai, 1:16:02") [4](https://www.youtube.com/watch?v=6caP-hXX0tU&t=123s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 0:02:03") [5](https://www.youtube.com/watch?v=GOVgPaLyHE0&t=735s "valigo-2025-01-18-jai-game-tools-programming-windows-edition, 0:12:15")</sup>

### Circular and incomplete imports

Certain circular import arrangements, including chains running through several modules, are not handled. In those cases, undeclared identifiers may be reported in place of the cycle. Cycles between imported modules go undetected, because module-level dependency tracking is absent. <sup>[1](https://www.youtube.com/watch?v=4jo6L16j7c4&t=6321s "jblow-stream-2020-12-04-programming-getting-compiler-ready-next, 1:45:21") [2](https://www.youtube.com/watch?v=4jo6L16j7c4&t=6786s "jblow-stream-2020-12-04-programming-getting-compiler-ready-next, 1:53:06") [3](https://x.com/Jonathan_Blow/status/1408159418072453120 "x-2021-06-24-1408159418072453120")</sup>

While an import is still incomplete, identifier resolution cannot choose between procedures that share a name, because more of them may still be imported. Names from a module are undeclared until the module that declares them is imported. <sup>[1](https://www.youtube.com/watch?v=1PhTtrRfnW8&t=916s "jblow-stream-2019-09-04-compiler-big-structural-changes, 0:15:16") [2](https://www.youtube.com/watch?v=iiuWpSXwKt8&t=3658s "jblow-stream-2019-09-04-working-that-compiler-stuff, 1:00:58") [3](https://www.youtube.com/watch?v=nP0m1KVsYLQ&t=12979s "valigo-2025-02-28-bootstrapping-my-jai-opengl-loader, 3:36:19")</sup>

---

Generated from [`docs/language/imports.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/imports.md).
