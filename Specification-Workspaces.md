[Specification](Specification) › [Compile-time execution and metaprogramming](Specification#compile-time-execution-and-metaprogramming) › Workspaces

Creating, configuring and compiling workspaces.

## Workspace model

Compilation takes place inside a workspace, which is an isolated environment for compiling code. Each workspace holds one program, and the compiler does not sandbox the code compiled in it. Each workspace has its own imports, namespaces, types and build options. A value of type `workspace` is an ID, not a structure.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

The compiler sets up a workspace whenever it handles a program file, even if the user never manages workspaces directly. Without an explicit choice, code is placed in one default workspace.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

## Isolation between workspaces

Workspaces are sealed from one another, so that compiling several of them in one compile-time process causes no interference. Code in one workspace cannot see the namespaces or imported modules of another workspace, and it cannot call a procedure defined in another workspace. Global data used by one workspace's code has no effect on the target program built in a different workspace. Each workspace is fully cut off from the others and is a program of its own. One workspace may have authority over another, allowing it to put things into that workspace.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

## Metaprograms and compile-time workspaces

During compilation, an extra workspace handles imports of host-side modules and is kept apart from the environment the target runs in. Compile-time executable code stays apart from runtime code because of workspaces. Setting a workspace to produce no output at all causes the compiler to treat it as a metaprogram.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

Target programs can be compiled in workspaces that a metaprogram creates. A metaprogram can create several workspaces, for example one for debug and another for release. Messages from sub-workspaces can reach the metaprogram through a pipeline.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup>

## Creating workspaces

Creating a workspace is a compile-time operation. Each workspace can stand for a distinct program or for a DLL. A project can be built with several workspaces, one of them named `Fast`. Tests can run from a workspace of their own. While an existing workspace is being compiled, code may create a further workspace.<sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

The result of `compiler_create_workspace` is checked with `!` to detect that creation failed. The example below shows a procedure that gets the build options, creates a workspace and returns after printing a message when creation fails.<sup>[\[29\]](#ref-29)</sup>

```jai
start_a_workspace :: (name: string, proc: (Workspace, *Added_Declarations, *Build_Options) ) {
    my_options := get_build_options();
    w := compiler_create_workspace(name);
    if !w {
        print("Workspace creation failed for %'.\n", name);
        return;
    }
```

## Build options and output type

Compiler procedures such as `set_build_options` take a workspace argument, and they set the build options of that workspace. The build options of the current workspace are returned by `get_build_options(get_current_workspace())`. A program that creates several workspaces can give each of them a separate instance of the build options struct. Options attached to a workspace govern the files compiled in it. The example below passes a workspace to `set_build_options`.<sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

```jai
set_build_options(options, p.workspace);
```

A workspace's output type, stored in its build options, decides what the workspace produces, and the default is an executable. Setting it to `.NO_OUTPUT` compiles the workspace without an executable, while its code still runs at compile time. A workspace can be made without an executable name, and `complete_workspace` returns without processing when the output type is not `EXECUTABLE`. The example below sets a workspace's output type to `.NO_OUTPUT`.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

```jai
options.output_type = .NO_OUTPUT;
```

## Adding source files

A build script may attach further code or libraries to a workspace, and a thread starts after the script returns to compile the added file with the workspace's options. A workspace may be configured in advance with the target, its options and its initial files. A compilation script may make a separate workspace for the application being built, next to the one executing the script. Source files to compile can be added to a workspace, which may be created to collect them.<sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup>

## Compile-time phases

The compiler does its work inside a workspace, and code can decide the timing of that work. A workspace gives a program access to compiler subsystems, which include the parser, the bytecode generator, the bytecode runner and the backend. A user-controlled workspace may halt once parsing is done, or drive the bytecode runner and the backend as separate steps. The parser can be asked to run again over code that compile-time metaprogramming generated.<sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup>

## Completion and messages

A workspace completes when its program has finished compiling. The compiler sends a completion message before the executable is created, and that message marks a defined point where a program-wide audit can run. The compiler starts compiling files as they are added to a workspace and sends messages about them. Compiler messages use a one-to-many listening model, so one listener can receive messages about several workspaces. A program can use these messages to detect the moment a workspace finishes.<sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup>

Build status can be switched to failed by a program, for instance when a compiler error arises. It can be switched back to okay when the program recovers from the error or decides to ignore it.<sup>[\[55\]](#ref-55)</sup>

## Threads and memory

A workspace runs on its own thread, independent of the compiler's worker-job threads. Distinct workspaces may be compiled at the same time. Compiling one workspace has a deterministic execution order when the seed is the same. Accessing a workspace without first acquiring its mutex is not synchronized.<sup>[\[56\]](#ref-56)</sup><sup>[\[57\]](#ref-57)</sup><sup>[\[58\]](#ref-58)</sup><sup>[\[59\]](#ref-59)</sup>

Syntax trees and other memory of a workspace are kept valid by the compiler. Memory given to a metaprogram therefore stays valid.<sup>[\[60\]](#ref-60)</sup>

## See also

- [Compile-time execution](Specification-Compile-time-execution)
- [Compile-time procedures](Specification-Compile-time-procedures)
- [Directives and notes](Specification-Directives-and-notes)
- [#run](Specification-run)
- [#insert and body text](Specification-insert-and-body-text)
- [Static if](Specification-Static-if)
- [The metaprogram](Specification-The-metaprogram)
- [Compilation model and the default metaprogram](Specification-Compilation-model-and-the-default-metaprogram)
- [The Compiler module interface](Specification-The-Compiler-module-interface)
- [Plugins and test runners](Specification-Plugins-and-test-runners)
- [The compiler message loop](Specification-The-compiler-message-loop)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[The power and simplicity of Jai (Valigo, 2026), at 0:02:55](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=175s)
2. <a id="ref-2"></a>[Default\_Metaparty (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:32:40](https://www.youtube.com/watch?v=cZ_c7ynBWKs&t=1960s)
3. <a id="ref-3"></a>[Programming: Slideshow software, from scratch #programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:18:03](https://www.youtube.com/watch?v=0QdFSLUqKv0&t=1083s)
4. <a id="ref-4"></a>[The power and simplicity of Jai (Valigo, 2026), at 0:03:29](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=209s)
5. <a id="ref-5"></a>[Custom Hot Reloading in Jai (Tsoding Daily, 2022), at 0:18:48](https://www.youtube.com/watch?v=tPUXbxH2AFA&t=1128s)
6. <a id="ref-6"></a>[2. Jai Wednesday - Workspaces (UNOFFICIAL Abner Coimbre, 2019), at 0:23:24](https://www.youtube.com/watch?v=etdYSfmzV20&t=1404s)
7. <a id="ref-7"></a>[2. Jai Wednesday - Workspaces (UNOFFICIAL Abner Coimbre, 2019), at 0:26:23](https://www.youtube.com/watch?v=etdYSfmzV20&t=1583s)
8. <a id="ref-8"></a>[1. Jai Wednesday - Language Basics (UNOFFICIAL Abner Coimbre, 2019), at 1:08:28](https://www.youtube.com/watch?v=Q-nI_tn8b3M&t=4108s)
9. <a id="ref-9"></a>[Demo: Self-browsing code, compiler message loop, workspaces. (Jonathan Blow, 2015), at 1:22:31](https://www.youtube.com/watch?v=OHZwYYW9koI&t=4951s)
10. <a id="ref-10"></a>[Livestream: Compiler Refactoring, Cleanup (Jonathan Blow, 2017), at 2:37:17](https://www.youtube.com/watch?v=9QE-z0aQheU&t=9437s)
11. <a id="ref-11"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:55:12](https://www.youtube.com/watch?v=6caP-hXX0tU&t=6912s)
12. <a id="ref-12"></a>[Compiler Restructuration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:35:11](https://www.youtube.com/watch?v=b7L-TGEosZ8&t=2111s)
13. <a id="ref-13"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:57:08](https://www.youtube.com/watch?v=6caP-hXX0tU&t=7028s)
14. <a id="ref-14"></a>[Compiler Modules+Game: Making Profiling Happen Again (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:29:45](https://www.youtube.com/watch?v=obk844gskfM&t=8985s)
15. <a id="ref-15"></a>[Compiler Modules+Game: Making Profiling Happen Again (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:29:50](https://www.youtube.com/watch?v=obk844gskfM&t=8990s)
16. <a id="ref-16"></a>[Compiler Q\&A, September 2024 (UNOFFICIAL Jonathan Blow stream archive, 2024), at 0:34:11](https://www.youtube.com/watch?v=FljsIkD3f3I&t=2051s)
17. <a id="ref-17"></a>[Jonathan Blow on What Jai Needs Before Public Release (Jonathan Blow Clips, 2026), at 0:06:16](https://www.youtube.com/watch?v=vVuW6wzFLU8&t=376s)
18. <a id="ref-18"></a>[Compiler Q\&A for the Beta People (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:12:40](https://www.youtube.com/watch?v=rq_jQ8FwmZE&t=760s)
19. <a id="ref-19"></a>[Programming Language Q\&A, December 2022 (Jonathan Blow, 2022), at 0:04:42](https://www.youtube.com/watch?v=OAIqCpqszVw&t=282s)
20. <a id="ref-20"></a>[Compiler and Game Bug Divestment Program (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:23:44](https://www.youtube.com/watch?v=Xn6EaG69Tj4&t=5024s)
21. <a id="ref-21"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:48:30](https://www.youtube.com/watch?v=m5GhHQ8WLEc&t=6510s)
22. <a id="ref-22"></a>[Productive Programming with the JAI Programming Language (NWCPP - Northwest C++ Users Group, 2024), at 0:33:07](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=1987s)
23. <a id="ref-23"></a>[Programming. (3) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:27:08](https://www.youtube.com/watch?v=un9RUfItj9M&t=5228s)
24. <a id="ref-24"></a>[Implementing a hot-reloading web server in Jai (Kevin Finn, 2021), at 0:11:47](https://www.youtube.com/watch?v=-P3q9v1ijs4&t=707s)
25. <a id="ref-25"></a>[Compiler Restructuration (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:29:29](https://www.youtube.com/watch?v=b7L-TGEosZ8&t=1769s)
26. <a id="ref-26"></a>[Building Flatpaks with cmake ninja for GraalVM in Docker on Kubernetes (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:45:00](https://www.youtube.com/watch?v=1vTvy6X2Q90&t=2700s)
27. <a id="ref-27"></a>[Releasing or\_else and or\_return macros today? (Valigo, 2025), at 0:32:28](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=1948s)
28. <a id="ref-28"></a>[2. Jai Wednesday - Workspaces (UNOFFICIAL Abner Coimbre, 2019), at 0:26:08](https://www.youtube.com/watch?v=etdYSfmzV20&t=1568s)
29. <a id="ref-29"></a>[Fast Travel (UNOFFICIAL Jonathan Blow stream archive, 2025), at 3:36:56](https://www.youtube.com/watch?v=5X9gcwvdcT0&t=13016s)
30. <a id="ref-30"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 4:47:26](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=17246s)
31. <a id="ref-31"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 4:47:17](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=17237s)
32. <a id="ref-32"></a>[0. Jai Wednesday - Intro (UNOFFICIAL Abner Coimbre, 2019), at 0:51:53](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=3113s)
33. <a id="ref-33"></a>[0. Jai Wednesday - Intro (UNOFFICIAL Abner Coimbre, 2019), at 0:45:43](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=2743s)
34. <a id="ref-34"></a>[Metaprogram Stuff (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:04:19](https://www.youtube.com/watch?v=_MbyhVwSvjU&t=7459s)
35. <a id="ref-35"></a>[Delivering Value to The People (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:47:01](https://www.youtube.com/watch?v=2a0LbqdZzd4&t=6421s)
36. <a id="ref-36"></a>[Demo: Code Modification (Jonathan Blow, 2016), at 0:30:53](https://www.youtube.com/watch?v=59lKAlb6cRg&t=1853s)
37. <a id="ref-37"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:11:40](https://www.youtube.com/watch?v=9nx08aBjG5s&t=4300s)
38. <a id="ref-38"></a>[2. Jai Wednesday - Workspaces (UNOFFICIAL Abner Coimbre, 2019), at 0:52:15](https://www.youtube.com/watch?v=etdYSfmzV20&t=3135s)
39. <a id="ref-39"></a>[2. Jai Wednesday - Workspaces (UNOFFICIAL Abner Coimbre, 2019), at 0:54:30](https://www.youtube.com/watch?v=etdYSfmzV20&t=3270s)
40. <a id="ref-40"></a>[0. Jai Wednesday - Intro (UNOFFICIAL Abner Coimbre, 2019), at 0:45:29](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=2729s)
41. <a id="ref-41"></a>[0. Jai Wednesday - Intro (UNOFFICIAL Abner Coimbre, 2019), at 0:45:53](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=2753s)
42. <a id="ref-42"></a>[CTags vs ETags (Tsoding Daily, 2026), at 0:26:36](https://www.youtube.com/watch?v=1p3JUvYGnYw&t=1596s)
43. <a id="ref-43"></a>[CTags vs ETags (Tsoding Daily, 2026), at 0:17:33](https://www.youtube.com/watch?v=1p3JUvYGnYw&t=1053s)
44. <a id="ref-44"></a>[Raylib from Jai (Tsoding Daily, 2026), at 0:16:13](https://www.youtube.com/watch?v=RtXQ5kHOpMo&t=973s)
45. <a id="ref-45"></a>[Raylib from Jai (Tsoding Daily, 2026), at 0:16:28](https://www.youtube.com/watch?v=RtXQ5kHOpMo&t=988s)
46. <a id="ref-46"></a>[0. Jai Wednesday - Intro (UNOFFICIAL Abner Coimbre, 2019), at 0:39:44](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=2384s)
47. <a id="ref-47"></a>[2. Jai Wednesday - Workspaces (UNOFFICIAL Abner Coimbre, 2019), at 0:34:09](https://www.youtube.com/watch?v=etdYSfmzV20&t=2049s)
48. <a id="ref-48"></a>[2. Jai Wednesday - Workspaces (UNOFFICIAL Abner Coimbre, 2019), at 0:34:51](https://www.youtube.com/watch?v=etdYSfmzV20&t=2091s)
49. <a id="ref-49"></a>[2. Jai Wednesday - Workspaces (UNOFFICIAL Abner Coimbre, 2019), at 0:35:03](https://www.youtube.com/watch?v=etdYSfmzV20&t=2103s)
50. <a id="ref-50"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:33:17](https://www.youtube.com/watch?v=6caP-hXX0tU&t=9197s)
51. <a id="ref-51"></a>[Demo: Self-browsing code, compiler message loop, workspaces. (Jonathan Blow, 2015), at 1:07:44](https://www.youtube.com/watch?v=OHZwYYW9koI&t=4064s)
52. <a id="ref-52"></a>[Demo: Self-browsing code, compiler message loop, workspaces. (Jonathan Blow, 2015), at 1:23:35](https://www.youtube.com/watch?v=OHZwYYW9koI&t=5015s)
53. <a id="ref-53"></a>[Compiler, and Game, Bug Divestment Program (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:24:25](https://www.youtube.com/watch?v=-qH0E7YVPSs&t=1465s)
54. <a id="ref-54"></a>[2. Jai Wednesday - Workspaces (UNOFFICIAL Abner Coimbre, 2019), at 0:55:06](https://www.youtube.com/watch?v=etdYSfmzV20&t=3306s)
55. <a id="ref-55"></a>[Implementing a hot-reloading web server in Jai (Kevin Finn, 2021), at 0:37:28](https://www.youtube.com/watch?v=-P3q9v1ijs4&t=2248s)
56. <a id="ref-56"></a>[Compiler Fixins (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:30:10](https://www.youtube.com/watch?v=HiXWDFa8oM8&t=9010s)
57. <a id="ref-57"></a>[Demo: Self-browsing code, compiler message loop, workspaces. (Jonathan Blow, 2015), at 0:03:49](https://www.youtube.com/watch?v=OHZwYYW9koI&t=229s)
58. <a id="ref-58"></a>[Programming: Let's Compiler Fixing Problems (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:48:15](https://www.youtube.com/watch?v=RBBtsXBCAVI&t=6495s)
59. <a id="ref-59"></a>[Compiler and Game Bug Divestment Program (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:31:21](https://www.youtube.com/watch?v=Xn6EaG69Tj4&t=1881s)
60. <a id="ref-60"></a>[Jai bindings generator, episode #69,105 (Raphael Luba, 2026), at 3:06:50](https://www.youtube.com/watch?v=thihT0x7THE&t=11210s)

---

Source: [`docs/spec/compile-time/workspaces.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/compile-time/workspaces.md), published with its references linked.
