[Specification](Specification) › [Modules and building](Specification#modules-and-building) › Imports, loads and file scopes

`#import`, `#load`, module lookup and the file, module and export scopes.

## Scopes

### Scope kinds

The language has three scopes for declarations: export, module and file. Each declaration belongs to whichever of these is active where the declaration appears. A declaration placed after `#scope_export` is visible in the application scope.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

### Scope directives

A scope directive governs the code after it until a later scope directive replaces it, and this applies to `#scope_file`, `#scope_module` and `#scope_export` alike. `#scope_module` introduces a module scope, and declarations placed under it are visible throughout the module and only inside that module. `#scope_file` limits the declarations that follow it to the file in which it is written.<sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

```jai
#scope_file
open_t_target := 0.0;
```

### Visibility across files

A declaration in a file scope is not visible to other files unless `#scope_export` is applied to it. A procedure placed in a file loaded with `#load` becomes unknown to its callers once that load is removed.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup>

## Imports

### Import directive

A quoted module name after `#import` imports that module, and the compiler resolves the name by searching the configured module directories. An import produces a value of type `Type`. Assigning that value to a constant name makes the module's members reachable through that name.<sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

```jai
Math :: #import "Math";
```

`#import` and `#load` also accept the string in parentheses: `#import("Math");`, `#load("draw.jai");`.<sup>[\[16\]](#ref-16)</sup>

### Import parameters

A parenthesized list after the module name holds module parameters, and a second parenthesized list holds program parameters. The second list can also hold `MEMORY_DEBUGGER=true`, which enables the memory debugger. An empty first list is written `()`, which imports the module with no module parameters.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

```jai
#import "Basic"()(ENABLE_ASSERT=false);
```

### Named and selective imports

A bare import brings in every name of the module by default, and those names may clash with existing ones. A Jai import may be named `.`, which brings all of the module's names into the current namespace.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

A named import binds the module to a name, and selected names can then be rebound by hand. Combining `using,only` with `#import` imports only the selected declarations from a module.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

```jai
using,only(trim) String :: #import "String";
```

### Import scope

An import introduces its names into the import scope, which lies above the module scope. An import shadows names lower in the scope tree, including file-scope and local variables. Where an import appears relative to other code in a file does not change how it works. An import directive performs a fixed operation and ignores scope directives. The only exception is a name bound to the import, which scope directives can affect.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

An import declaration inside a procedure body acts on the module scope, not only on the body's local scope. Import treats file scope and module scope alike. A procedure can define at most one local module.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup>

### Deduplication

When a module is imported once, its names are visible across the entire program, whichever file holds the import. Repeated imports with identical parameter lists are deduplicated, except when a module is deliberately instantiated several times. An import with a different parameter list produces a separate module, even when the resulting parameters are equal.<sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup>

### Module lookup

Lookup checks the local `modules` folder first. For a module, that folder is checked for a file named with the module's name followed by `.jai`, or for a directory named with the module's name. A module made of a single source file is imported by its module name. A module made of several files is a directory with the module's name that holds a required `module.jai` file.<sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

### Module isolation

A module is walled off from the rest of the program: the application scope is out of its view, and so is the main program's global namespace. Names defined outside a module therefore cannot make it fail to compile. An operator overload defined in one module is not visible to another unless it has been exposed to it.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup>

The files of a module see its `#scope_module` declarations, and a program that imports the module sees only what the module exports. A module is compiled separately, and the program supplies its configuration through a defined interface rather than by inserting interface text. At compile time, a module can be instantiated with differing sets of parameters, and those parameters may be of any type.<sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup>

### Compiler modules

The modules distributed with the compiler are not regarded as a standard library, and programs are not forced to use the copies supplied with it. The `compiler` module can be imported from Jai source.<sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup>

### Metaprograms

Import statements can be examined from within a metaprogram. Module source can be examined and changed by a metaprogram, just as the program's own source can. At present, a module cannot declare code that a metaprogram runs.<sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup>

## Loading source files

### Load directive

`#load` brings source files into the program, whereas `#import` brings in modules. The position of the directive in the file does not matter. A file is not loaded a second time. A quoted file path after `#load` brings that source file into the compilation, and a file can also be given by filename.<sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup>

```jai
#load "buffer.jai";
```

### Load targets

Each load directive sits in an enclosing scope and sends its declarations to a target scope, which must be set. A load directive may declare that its block holds data declarations. A regular load places loaded items into file scopes below the application scope, whereas a module load places them below the module scope. A name-mapping expression given to `#load` or `#import` must be a procedure taking a single argument and producing a single return value.<sup>[\[57\]](#ref-57)</sup><sup>[\[58\]](#ref-58)</sup><sup>[\[59\]](#ref-59)</sup><sup>[\[60\]](#ref-60)</sup><sup>[\[61\]](#ref-61)</sup><sup>[\[62\]](#ref-62)</sup>

## Namespaces

A namespace is a named scope whose contents have global storage. When a struct instance is bound into a namespace, its variables can be reached through that namespace. Two procedures with identical names and parameters can occupy separate namespaces. Bringing both into a single namespace by import is an error, because calls would be ambiguous.<sup>[\[63\]](#ref-63)</sup><sup>[\[64\]](#ref-64)</sup><sup>[\[65\]](#ref-65)</sup>

A name that two imports declare as different types, constants or modules is ambiguous where it is used, not where it is imported; two names for the same type, constant or module are not. Write `M :: #import "M";` and `M.name` to say which one is meant.

Namespacing does not yet work for polymorphic declarations, though it works for non-polymorphic ones. Every enum forms its own namespace. Members of two enums can therefore share a name, and an enum member does not clash with other names.<sup>[\[66\]](#ref-66)</sup><sup>[\[67\]](#ref-67)</sup><sup>[\[68\]](#ref-68)</sup>

## Errors

### Module and file errors

A module that cannot be found in any module search directory is an error. An import target that is not a folder may fail to be opened for reading. A hook exists that handles a failed import by rewriting the import string. Loading a file that does not exist is an error. A `#load` directive added once the build has started is rejected by the compiler.<sup>[\[69\]](#ref-69)</sup><sup>[\[70\]](#ref-70)</sup><sup>[\[71\]](#ref-71)</sup><sup>[\[72\]](#ref-72)</sup><sup>[\[73\]](#ref-73)</sup>

### Circular and incomplete imports

Certain circular import arrangements, including chains running through several modules, are not handled. In those cases, undeclared identifiers may be reported in place of the cycle. Cycles between imported modules go undetected, because module-level dependency tracking is absent.<sup>[\[74\]](#ref-74)</sup><sup>[\[75\]](#ref-75)</sup><sup>[\[76\]](#ref-76)</sup>

While an import is still incomplete, identifier resolution cannot choose between procedures that share a name, because more of them may still be imported. Names from a module are undeclared until the module that declares them is imported.<sup>[\[77\]](#ref-77)</sup><sup>[\[78\]](#ref-78)</sup><sup>[\[79\]](#ref-79)</sup>

## See also

- [The build system](Specification-The-build-system)
- [Targets and platforms](Specification-Targets-and-platforms)
- [Linking and libraries](Specification-Linking-and-libraries)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Game Gramming, Pro Edition (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:49:04](https://www.youtube.com/watch?v=6CH82aUc0DA&t=10144s)
2. <a id="ref-2"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 0:22:48](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1368s)
3. <a id="ref-3"></a>[r/Jai threads (s0litar1us, 2024)](https://www.reddit.com/r/Jai/comments/1dthecm/what_do_scope_module_and_scope_file_mean_and_how/lbeg441/)
4. <a id="ref-4"></a>[Compiler + Game Programming (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:38:12](https://www.youtube.com/watch?v=KY8v1dtzImA&t=9492s)
5. <a id="ref-5"></a>[The Morning Stream: Some more Jai (Karl Zylinski, 2025), at 0:52:05](https://www.youtube.com/watch?v=DXMSnMBW3xA&t=3125s)
6. <a id="ref-6"></a>[Macrodata Refinement (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:51:57](https://www.youtube.com/watch?v=0CU_f43ETD8&t=3117s)
7. <a id="ref-7"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 0:22:20](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1340s)
8. <a id="ref-8"></a>[Trying to push the keys in the right order. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:26:56](https://www.youtube.com/watch?v=z1NMyLmbBW8&t=1616s)
9. <a id="ref-9"></a>[New Rewind UI (streaming as long as it takes to get it done) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:23:17](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=12197s)
10. <a id="ref-10"></a>[Polymorphic Procedures, part 1 (Jonathan Blow, 2015), at 0:07:42](https://www.youtube.com/watch?v=BwqeFrlSpuI&t=462s)
11. <a id="ref-11"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:07:20](https://www.youtube.com/watch?v=yEJCsOHsLr0&t=440s)
12. <a id="ref-12"></a>[Making The Thing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:15:22](https://www.youtube.com/watch?v=1vzyU37VKFc&t=4522s)
13. <a id="ref-13"></a>[Modern C++ (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:49:54](https://www.youtube.com/watch?v=HkVSTjWZXIU&t=6594s)
14. <a id="ref-14"></a>[r/Jai threads (o\_stef, 2022)](https://www.reddit.com/r/Jai/comments/wrtjwi/some_new_questions_about_jai/ikxsnux/)
15. <a id="ref-15"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:05:14](https://www.youtube.com/watch?v=7xrskLZe0OY&t=314s)
16. <a id="ref-16"></a>[ksnnacar/enet-jai, examples/example.jai:3](https://github.com/ksnnacar/enet-jai/blob/437b759bf5031489cf2dadb9e121d045f9d16209/examples/example.jai#L3)
17. <a id="ref-17"></a>[Making The Thing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:00:26](https://www.youtube.com/watch?v=1vzyU37VKFc&t=3626s)
18. <a id="ref-18"></a>[Making Value for the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:07:33](https://www.youtube.com/watch?v=BdpCscUNxo4&t=7653s)
19. <a id="ref-19"></a>[Making Value for the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:10:18](https://www.youtube.com/watch?v=BdpCscUNxo4&t=4218s)
20. <a id="ref-20"></a>[Finishing + Documenting Compiler Stuff in a Starbucks, Yay (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:50:58](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=6658s)
21. <a id="ref-21"></a>[Native desktop programming with immediate mode UI with Jai on Linux LIVE (Valigo, 2025), at 2:10:44](https://www.youtube.com/watch?v=goMRxCarlbg&t=7844s)
22. <a id="ref-22"></a>[Finishing + Documenting Compiler Stuff in a Starbucks, Yay (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:51:14](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=6674s)
23. <a id="ref-23"></a>[Macrodata Refinement (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:54:10](https://www.youtube.com/watch?v=0CU_f43ETD8&t=3250s)
24. <a id="ref-24"></a>[Compiler Q\&A, September 2024 (UNOFFICIAL Jonathan Blow stream archive, 2024), at 1:56:45](https://www.youtube.com/watch?v=FljsIkD3f3I&t=7005s)
25. <a id="ref-25"></a>[Compiler Q\&A, September 2024 (UNOFFICIAL Jonathan Blow stream archive, 2024), at 1:58:41](https://www.youtube.com/watch?v=FljsIkD3f3I&t=7121s)
26. <a id="ref-26"></a>[Productive Programming with the JAI Programming Language (NWCPP - Northwest C++ Users Group, 2024), at 0:22:05](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=1325s)
27. <a id="ref-27"></a>[Highlight: Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:16:19](https://www.youtube.com/watch?v=cOoOuIsVGsk&t=979s)
28. <a id="ref-28"></a>[Compiler Beta Q\&A, March 4, 2023 (Jonathan Blow, 2023), at 0:16:19](https://www.youtube.com/watch?v=pg_Wk2GBZDw&t=979s)
29. <a id="ref-29"></a>[The Morning Stream: Some more Jai (Karl Zylinski, 2025), at 0:41:49](https://www.youtube.com/watch?v=DXMSnMBW3xA&t=2509s)
30. <a id="ref-30"></a>[Programming Language Beta User Q\&A (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:09:51](https://www.youtube.com/watch?v=tNTrc-DG9ug&t=4191s)
31. <a id="ref-31"></a>[Programming Language Beta User Q\&A (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:10:17](https://www.youtube.com/watch?v=tNTrc-DG9ug&t=4217s)
32. <a id="ref-32"></a>[Why Include Files Only Once? (Tsoding Daily, 2022), at 0:47:48](https://www.youtube.com/watch?v=LGvfGuE8maY&t=2868s)
33. <a id="ref-33"></a>[Christmas Compiler Cleanup Club \[song erased\] (UNOFFICIAL Jonathan Blow stream archive, 2025), at 1:28:48](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=5328s)
34. <a id="ref-34"></a>[Making The Thing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:02:13](https://www.youtube.com/watch?v=1vzyU37VKFc&t=133s)
35. <a id="ref-35"></a>[Making The Thing (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:15:37](https://www.youtube.com/watch?v=1vzyU37VKFc&t=937s)
36. <a id="ref-36"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:32:12](https://www.youtube.com/watch?v=m5GhHQ8WLEc&t=5532s)
37. <a id="ref-37"></a>[PONG from scratch in JAI #1 (AndreHerman, 2026), at 0:10:13](https://www.youtube.com/watch?v=LZ0GZU7mcwc&t=613s)
38. <a id="ref-38"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 1:30:32](https://www.youtube.com/watch?v=BFSemTDX9Go&t=5432s)
39. <a id="ref-39"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 1:30:48](https://www.youtube.com/watch?v=BFSemTDX9Go&t=5448s)
40. <a id="ref-40"></a>[Compiler EZ Claps (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:30:31](https://www.youtube.com/watch?v=TWIlpYoRlPo&t=9031s)
41. <a id="ref-41"></a>[Jonathan Blow on Why Jai Rejects Object-Oriented Programming (Jonathan Blow Clips, 2026), at 0:08:47](https://www.youtube.com/watch?v=pnji65P5vCk&t=527s)
42. <a id="ref-42"></a>[Bootstrapping my Jai OpenGL loader \[live 2025-02-27\] (Valigo, 2025), at 1:05:39](https://www.youtube.com/watch?v=nP0m1KVsYLQ&t=3939s)
43. <a id="ref-43"></a>[The Bugsnax is a little old place where (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:58:04](https://www.youtube.com/watch?v=T-zZoQMHNQc&t=3484s)
44. <a id="ref-44"></a>[Jonathan Blow on Solving Dependency Hell and Memory Management in Jai (Jonathan Blow Clips, 2026), at 0:05:31](https://www.youtube.com/watch?v=ccV9aae8DIc&t=331s)
45. <a id="ref-45"></a>[Functional Programming of Balls (Tsoding Daily, 2026), at 2:21:03](https://www.youtube.com/watch?v=0ebreGjhEvo&t=8463s)
46. <a id="ref-46"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:29:16](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=5356s)
47. <a id="ref-47"></a>[Q\&A with Programming Language Beta Users (Jonathan Blow, 2020), at 1:02:57](https://www.youtube.com/watch?v=Wp9XD5FKZ2c&t=3777s)
48. <a id="ref-48"></a>[Compiler Q\&A, September 2024 (Jonathan Blow, 2024), at 1:23:24](https://www.youtube.com/watch?v=LPdMNsL5MgI&t=5004s)
49. <a id="ref-49"></a>[Compilerrrrrr (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:42:32](https://www.youtube.com/watch?v=dOOSZt8gU9k&t=2552s)
50. <a id="ref-50"></a>[Christmastream: Compiler Programming (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:02:42](https://www.youtube.com/watch?v=6ewqmhjFRik&t=162s)
51. <a id="ref-51"></a>[Late Night Compiler Work (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:14:26](https://www.youtube.com/watch?v=Ho_Btj4J0rY&t=866s)
52. <a id="ref-52"></a>[Compiler Q\&A, September 2024 (Jonathan Blow, 2024), at 0:46:55](https://www.youtube.com/watch?v=LPdMNsL5MgI&t=2815s)
53. <a id="ref-53"></a>[Modern C++ (UNOFFICIAL Jonathan Blow stream archive, 2019), at 5:47:50](https://www.youtube.com/watch?v=HkVSTjWZXIU&t=20870s)
54. <a id="ref-54"></a>[Sidney Coleman Tuesdays (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:35:04](https://www.youtube.com/watch?v=hx8laU_uyB4&t=16504s)
55. <a id="ref-55"></a>[I Tried JAI, Can It Replace C++?! (Programming Language) (Cakez, 2023), at 0:11:51](https://www.youtube.com/watch?v=klE9bzWJbHc&t=711s)
56. <a id="ref-56"></a>[Livestream: Compressed audio usage for sample program, part 1 (Jonathan Blow, 2015), at 0:59:33](https://www.youtube.com/watch?v=KetBhTEsRj8&t=3573s)
57. <a id="ref-57"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:26:45](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=1605s)
58. <a id="ref-58"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:32:36](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=1956s)
59. <a id="ref-59"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:35:33](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=2133s)
60. <a id="ref-60"></a>[The Morning Stream: Some more Jai (Karl Zylinski, 2025), at 0:48:11](https://www.youtube.com/watch?v=DXMSnMBW3xA&t=2891s)
61. <a id="ref-61"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:54:13](https://www.youtube.com/watch?v=fC8HXRFmS2I&t=3253s)
62. <a id="ref-62"></a>[Serious lambda refactor, part 2 (Jonathan Blow, 2018), at 0:15:45](https://www.youtube.com/watch?v=UN87eFGPODE&t=945s)
63. <a id="ref-63"></a>[Compiler Work -- 'using' improvements. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:17:00](https://www.youtube.com/watch?v=b7HAxbhsatI&t=8220s)
64. <a id="ref-64"></a>[Game Engine Programming: Settable starting level, exporting .obj files from in-game editor. (Jonathan Blow, 2018), at 0:33:34](https://www.youtube.com/watch?v=_XH4JW5k3cI&t=2014s)
65. <a id="ref-65"></a>[A Wrong Turn, part 1 (Jonathan Blow, 2018), at 0:31:00](https://www.youtube.com/watch?v=gTtykZ8IHXQ&t=1860s)
66. <a id="ref-66"></a>[Demo: Implicit Polymorphism, Stronger Type\_Info, Identifier Backslashes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:39:31](https://www.youtube.com/watch?v=0eYESiqMUmw&t=2371s)
67. <a id="ref-67"></a>[Namespaces, using (Part 1) (Jonathan Blow, 2014), at 0:46:49](https://www.youtube.com/watch?v=GJhvmNgJFdQ&t=2809s)
68. <a id="ref-68"></a>[Programming: Let's try to make Diagonal Lily work. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:10:00](https://www.youtube.com/watch?v=3jpHFt65-t4&t=4200s)
69. <a id="ref-69"></a>[Learning Jai Programming – Episode 4 (Understanding Types \& Time in Jai, 2026), at 1:30:05](https://www.youtube.com/watch?v=BFSemTDX9Go&t=5405s)
70. <a id="ref-70"></a>[Compiler Programming (7) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:28:44](https://www.youtube.com/watch?v=rtzoDHc3PWw&t=1724s)
71. <a id="ref-71"></a>[OpenGL bindings from scratch in Jai (Valigo, 2025), at 1:16:02](https://www.youtube.com/watch?v=9VflRBTLzOM&t=4562s)
72. <a id="ref-72"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:02:03](https://www.youtube.com/watch?v=6caP-hXX0tU&t=123s)
73. <a id="ref-73"></a>[Jai game tools programming, Windows edition \[took a massive W\] (Valigo, 2025), at 0:12:15](https://www.youtube.com/watch?v=GOVgPaLyHE0&t=735s)
74. <a id="ref-74"></a>[Programming, getting the compiler ready for the next beta. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:45:21](https://www.youtube.com/watch?v=4jo6L16j7c4&t=6321s)
75. <a id="ref-75"></a>[Programming, getting the compiler ready for the next beta. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:53:06](https://www.youtube.com/watch?v=4jo6L16j7c4&t=6786s)
76. <a id="ref-76"></a>[Jonathan Blow posts 140815 (Jonathan\_Blow, 2021)](https://x.com/Jonathan_Blow/status/1408159418072453120)
77. <a id="ref-77"></a>[Compiler: Big Structural Changes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:15:16](https://www.youtube.com/watch?v=1PhTtrRfnW8&t=916s)
78. <a id="ref-78"></a>[Working on that compiler stuff. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:00:58](https://www.youtube.com/watch?v=iiuWpSXwKt8&t=3658s)
79. <a id="ref-79"></a>[Bootstrapping my Jai OpenGL loader \[live 2025-02-27\] (Valigo, 2025), at 3:36:19](https://www.youtube.com/watch?v=nP0m1KVsYLQ&t=12979s)

---

Source: [`docs/spec/modules/imports.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/modules/imports.md), published with its references linked.
