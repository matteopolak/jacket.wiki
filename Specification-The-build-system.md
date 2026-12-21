[Specification](Specification) › [Modules and building](Specification#modules-and-building) › The build system

Build options, targets, cross-compilation, linking, output files and compiler command-line options.

## Build files

A build file is ordinary Jai source that the compiler executes during compilation, and it configures and builds the program. The build file is written in Jai and may import `compiler` and `basic`. The build language is strongly typed and imperative, and it provides data structures alongside polymorphism and namespacing.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

The build file and the main program are written in the same language, and code can be shared between them. Misspelled identifiers in the build language are reported at compile time. Code from a build file is compiled once that file has been added and returned, while the compiler does further work.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

## Building a program

The build function is conventionally named `build`, and another name can be used when the compile-time invocation is given that name. A program is built by passing its build file to the compiler.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

```jai
jai build.jai
```

No separate build tool is needed, because the compiler performs the build itself. Every piece of information the build requires lives in the program's source, so a build has no dependencies on external tools and works on another operating system wherever the compiler is available. Builds can be directed from inside the language.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

A build file may use relative paths with `add_build_file`, provided the working directory is the directory it expects. The working directory is the one the compiler was started in.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

## Build procedure

Within the build procedure, the build options can be set so that no executable is produced, and a further workspace can be created. Compile-time code may change the build options so that the compiler produces no output. A file given to the compiler can be marked so that its regular code runs during compilation and no executable is produced.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

The build system is an API that a function running at compile time calls to set compiler settings and choose the files to compile. A build script can take part in compilation and extend the compiler while it runs. The build system can inspect the program while it is being compiled.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## Build options

Build configuration is represented by `Build_Options`, which is defined in `modules/Compiler/Compiler.jai`. Each compilation option is a field of that structure, and a workspace is used to adjust those fields. The current build options of a workspace can be read back and then assigned to that same workspace.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

The backend is chosen through build options, and both the x64 backend and the LLVM backend can be selected. Backend-specific optimization options are among the build options, and for the LLVM backend they determine which optimizations are allowed. Build options also determine whether arithmetic overflow checks are performed. `get_build_options()` returns build options, which include a `backend` field that can be compared with `.X64`.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

```jai
defaults := get_build_options();
if defaults.backend == .X64 use_x64_backend = true;
```

Build options are set in ordinary code. Output settings may be chosen with build options while compilation runs, and no distinct metaprogram is needed merely to configure them. A metaprogram sets build options in the same way as ordinary code does.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

The `Compiler` module supplies settings that would otherwise be given as command-line arguments. Detailed settings can be placed in the program itself using the `Commonly_Propagated` structure. A program's build should not depend on a metaprogram.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

## Setting build options

`set_build_options` applies a `Build_Options` value to a workspace, and that value controls how compilation in the workspace proceeds. Options must be settled before any source is added to a workspace, and before any call to `compiler_begin_intercept`. Adding source starts compilation asynchronously, so changing options afterward would leave the compilation inconsistent.<sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup>

A build metaprogram adds the main build file first, and then calls `compiler_begin_intercept` before it waits for messages from the compiler. The compiler rejects attempts to set build options once a build string has been added.<sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup>

The overload that accepts a `Build_Options` value is the form to use for setting options during compilation. Using the older call to set options at compile time is deprecated.<sup>[\[44\]](#ref-44)</sup>

## Workspaces

When a single file is passed on the command line, the compiler creates one workspace by itself. A build may start several workspaces at the same time. Once `run host` has been selected, a later `set_build_options` call affects the host workspace and leaves the target workspace alone. Build options of a workspace have to be configured properly before a metaprogram can look at procedures.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup>

## Output

The `output_type` build option selects the kind of output. Selecting `Build_Options.output_type.STATIC_LIBRARY` makes the compiler produce a static library. Selecting `Build_Options.output_type.OBJECT_FILE` makes the compiler build object files and stop before creating a library or executable, and it sends those object files to the metaprogram as messages. The compiler does not produce C output directly. C output can be created through a metaprogram.<sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup>

The `output_executable_name` build option gives the name of the executable. A value for `output_executable_name` that includes directory separators is refused by the compiler, and the directory is given through `output_path` instead. The output path is usually written with a trailing slash, and when no name is given the compiler writes its output under the filename `output`. Assigning the string `run` to `dc.output_path` puts the executable into the subfolder named `run`.<sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup><sup>[\[54\]](#ref-54)</sup><sup>[\[55\]](#ref-55)</sup><sup>[\[56\]](#ref-56)</sup>

```jai
dc.output_path = "run";
```

Build options that are settable during compilation cannot be changed once the workspace has started writing its executable. Of the options, `output_type` may be altered after compilation has started, whereas most others may not, because that would make the compilation inconsistent. Setting `output_type` to `.NO_OUTPUT` means the primary workspace produces no executable. Executable output is configured by setting `output_type`, `output_executable_name` and `output_path` on the build options, and then applying the options to a workspace named `Main`.<sup>[\[57\]](#ref-57)</sup><sup>[\[58\]](#ref-58)</sup><sup>[\[59\]](#ref-59)</sup><sup>[\[35\]](#ref-35)</sup>

```jai
build_options.output_type = .EXECUTABLE;
build_options.output_executable_name = executable;
build_options.output_path = output_path;
set_options(*build_options);
workspace := compiler_create_workspace("Main");
set_build_options(build_options, workspace);
```

## Linking

Workspace build options expose the linker options and permit a callback that performs the link step. The `use_custom_link_command` field defaults to [`false`](Specification-Types#booleans). `Compiler.set_build_options_dc` accepts `append_linker_arguments`, which appends linker arguments.<sup>[\[60\]](#ref-60)</sup><sup>[\[61\]](#ref-61)</sup><sup>[\[62\]](#ref-62)</sup>

Fields a `set_build_options_dc` call leaves out keep the defaults of the workspace's own options: output is written and the executable gets its platform extension.

```jai
Compiler.set_build_options_dc(. (append_linker_arguments=.["/SUBSYSTEM:windows", "/ENTRY:mainCRTStartup"]));
```

## Diagnostics

`Build_Options.use_natvis_compatible_types` changes formatted debug output so that natvis can process it. The Visual Studio message format includes column information. The compiler reports statistics for each workspace build, including the number of lexer lines processed, the front-end time and the compiler time. A `Build_Options` value has a `shorten_filenames_in_error_messages` field that can be set to [`true`](Specification-Types#booleans).<sup>[\[63\]](#ref-63)</sup><sup>[\[64\]](#ref-64)</sup><sup>[\[35\]](#ref-35)</sup>

```jai
options.shorten_filenames_in_error_messages = true;
```

## Module search paths

`get_build_options().import_path` lists the folders [`#import`](Specification-Imports-loads-and-file-scopes#import-directive) searches, in order: the `modules` folder next to the main file, the project's `import-path` folders, the `-import_dir` folders, then the standard library. Through `Build_Options.import_path`, a build controls the modules that can be imported, and local module paths placed at the front take precedence over built-in modules. A build script can also register module directories for the compiler to use. The `-import_dir` option takes a directory name, and that directory is added to the folders searched by `#import`.<sup>[\[65\]](#ref-65)</sup><sup>[\[66\]](#ref-66)</sup><sup>[\[67\]](#ref-67)</sup><sup>[\[68\]](#ref-68)</sup>

```jai
jaic server/sokoban.jai -import_dir Local_Modules
```

## Debug and release builds

The kind of output (executable or library) and the build mode (debug or release) are both chosen through build options. Two kinds of debug build exist; one of them is built with LLVM and the other with the x64 backend. A debug build performs no optimizations.<sup>[\[69\]](#ref-69)</sup><sup>[\[70\]](#ref-70)</sup><sup>[\[71\]](#ref-71)</sup>

Debug and release builds may behave differently, because release mode leaves out checks such as the ones that test array bounds. Release mode turns on the complete set of Clang optimizations. Arguments written after a lone `-` on the command line go to the build file, which reads them from `compile_time_command_line` in the build options, so a build file can choose a release build from an argument such as `release`. In jaic the options `-o` and `-od` select optimized builds directly.<sup>[\[72\]](#ref-72)</sup><sup>[\[73\]](#ref-73)</sup><sup>[\[74\]](#ref-74)</sup><sup>[\[75\]](#ref-75)</sup>

```jai
jaic first.jai - release
```

Passing `official_build` on the command line changes `force_crash_emails`. Using a release build also changes that value. jaic has neither the `official_build` argument nor a `force_crash_emails` field.<sup>[\[76\]](#ref-76)</sup>

## Command-line options

jaic accepts `-verbose`, `-add`, `-output_path` and `-import_dir`, but rejects `-debug`, `-debug4`, `-perf`, `-plug`, `-seed` and `-llvm` as unknown options; `jaic -help` lists what it takes.

A Jai command can contain zero or more options, and options can also come after the source file. The compiler provides a small set of command-line options. The `verbose` option gives extra detail on metaprogramming.<sup>[\[77\]](#ref-77)</sup><sup>[\[78\]](#ref-78)</sup><sup>[\[79\]](#ref-79)</sup><sup>[\[80\]](#ref-80)</sup>

The `-debug` option opens an interactive debugger when compile-time execution crashes. With `-debug4`, the user can step through the macro implementation behind certain [`for`](Specification-for-loops-and-for_expansion#loop-form) loops.<sup>[\[81\]](#ref-81)</sup><sup>[\[82\]](#ref-82)</sup>

The `-add` option takes a string and compiles it into the target program as code. The `-perf` option produces a report on the compiler's operations, covering compile-time execution and polymorphism. The `-plug` argument cannot be used inside a plugin, since the first pass sets it aside to find plugins. The `-seed` option is accepted in a compile command, as is `-llvm`, and both can come after the source file. `-output_path` takes a directory path as its argument and uses it as the output directory.<sup>[\[83\]](#ref-83)</sup><sup>[\[84\]](#ref-84)</sup><sup>[\[85\]](#ref-85)</sup><sup>[\[86\]](#ref-86)</sup><sup>[\[87\]](#ref-87)</sup>

```jai
jai main.jai -output_path out
```

## See also

- [Imports, loads and file scopes](Specification-Imports-loads-and-file-scopes)
- [Targets and platforms](Specification-Targets-and-platforms)
- [Linking and libraries](Specification-Linking-and-libraries)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Test runner from scratch with advanced metaprogramming in Jai (Valigo, 2025), at 2:47:30](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=10050s)
2. <a id="ref-2"></a>[Blowing Off Steam By Working On Stupid Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2023), at 2:04:42](https://www.youtube.com/watch?v=0JNYCWXvl3Y&t=7482s)
3. <a id="ref-3"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:30:21](https://www.youtube.com/watch?v=6caP-hXX0tU&t=5421s)
4. <a id="ref-4"></a>[r/Jai threads (iamfacts, 2025)](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/msn1uew/)
5. <a id="ref-5"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:24:32](https://www.youtube.com/watch?v=6caP-hXX0tU&t=5072s)
6. <a id="ref-6"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:32:29](https://www.youtube.com/watch?v=6caP-hXX0tU&t=5549s)
7. <a id="ref-7"></a>[Q\&A after Run-Time Type Info (Jonathan Blow, 2015), at 0:24:23](https://www.youtube.com/watch?v=LPWXSXKnmqg&t=1463s)
8. <a id="ref-8"></a>[Productive Programming with the JAI Programming Language (NWCPP - Northwest C++ Users Group, 2024), at 0:33:25](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=2005s)
9. <a id="ref-9"></a>[Treemap Viewer, part 3 (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:15:09](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=4509s)
10. <a id="ref-10"></a>[0. Jai Wednesday - Intro (UNOFFICIAL Abner Coimbre, 2019), at 0:35:52](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=2152s)
11. <a id="ref-11"></a>[Porting 58k lines of D and C++ to Jai (haolez, 2022)](https://news.ycombinator.com/item?id=33724172)
12. <a id="ref-12"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:31:39](https://www.youtube.com/watch?v=6caP-hXX0tU&t=1899s)
13. <a id="ref-13"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 0:18:49](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=1129s)
14. <a id="ref-14"></a>[Compiler Programming \& Jon Blow plays Dead Cells (UNOFFICIAL Jonathan Blow stream archive, 2018), at 0:52:50](https://www.youtube.com/watch?v=52Tp3wuAuOw&t=3170s)
15. <a id="ref-15"></a>[Compiler Programming \& Jon Blow plays Dead Cells (UNOFFICIAL Jonathan Blow stream archive, 2018), at 0:53:08](https://www.youtube.com/watch?v=52Tp3wuAuOw&t=3188s)
16. <a id="ref-16"></a>[Demo: Self-browsing code, compiler message loop, workspaces. (Jonathan Blow, 2015), at 0:23:02](https://www.youtube.com/watch?v=OHZwYYW9koI&t=1382s)
17. <a id="ref-17"></a>[2. Jai Wednesday - Workspaces (UNOFFICIAL Abner Coimbre, 2019), at 0:19:37](https://www.youtube.com/watch?v=etdYSfmzV20&t=1177s)
18. <a id="ref-18"></a>[0. Jai Wednesday - Intro (UNOFFICIAL Abner Coimbre, 2019), at 0:45:18](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=2718s)
19. <a id="ref-19"></a>[The Jai Programming Language and What Can We Learn From It - Luca Sas \[ACCU 2019\] (ACCU Conference, 2019), at 0:03:23](https://www.youtube.com/watch?v=roLD9-TA06Q&t=203s)
20. <a id="ref-20"></a>[The Jai situation is insane! (Tsoding Daily, 2025), at 1:07:03](https://www.youtube.com/watch?v=jda3wgZxlgA&t=4023s)
21. <a id="ref-21"></a>[Is Meta Programming actually useful? (absolute\_bajoding, 2026), at 0:00:37](https://www.youtube.com/watch?v=anQjoOGCETo&t=37s)
22. <a id="ref-22"></a>[Bananas: Resurrections (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:55:03](https://www.youtube.com/watch?v=f-FDBiFG5B0&t=10503s)
23. <a id="ref-23"></a>[Is Jai Ready for Production? (Tsoding Daily, 2024), at 0:34:44](https://www.youtube.com/watch?v=Gfx7e8WQKCk&t=2084s)
24. <a id="ref-24"></a>[Raylib from Jai (Tsoding Daily, 2026), at 0:15:30](https://www.youtube.com/watch?v=RtXQ5kHOpMo&t=930s)
25. <a id="ref-25"></a>[Demo: LLVM Back-End, Speed Overview (part 1) (Jonathan Blow, 2016), at 0:06:07](https://www.youtube.com/watch?v=HLk4eiGUic8&t=367s)
26. <a id="ref-26"></a>[Compiler Livestream: Fixing Bugs on the Bug List (Jonathan Blow, 2018), at 1:05:47](https://www.youtube.com/watch?v=S5rzg72ppnc&t=3947s)
27. <a id="ref-27"></a>[Compiler Livestream: Fixing Bugs on the Bug List (Jonathan Blow, 2018), at 1:05:42](https://www.youtube.com/watch?v=S5rzg72ppnc&t=3942s)
28. <a id="ref-28"></a>[Libraries Discussion (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:00:31](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=3631s)
29. <a id="ref-29"></a>[I \*hate\* the x86 instruction encoding... (UNOFFICIAL Jonathan Blow stream archive, 2023), at 3:15:14](https://www.youtube.com/watch?v=1J29gpd8lP4&t=11714s)
30. <a id="ref-30"></a>[Lemonade (short stream) (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:00:00](https://www.youtube.com/watch?v=jH8kYe96sYo&t=0s)
31. <a id="ref-31"></a>[Programming: Slideshow software, from scratch #programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:18:34](https://www.youtube.com/watch?v=0QdFSLUqKv0&t=1114s)
32. <a id="ref-32"></a>[Compiler Demo Small Features + Improvements (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:21:52](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=1312s)
33. <a id="ref-33"></a>[Value go brrrrrrr (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:12:57](https://www.youtube.com/watch?v=4MBXWFfGYpo&t=777s)
34. <a id="ref-34"></a>[Jonathan Blow on Why C++ and JavaScript Get Dependencies Wrong (Jonathan Blow Clips, 2026), at 0:10:09](https://www.youtube.com/watch?v=tpcsCnpOY0s&t=609s)
35. <a id="ref-35"></a>[Gist 7bfa11a28753c95f729f7c41e31e43b5 (unkn)](https://gist.github.com/7bfa11a28753c95f729f7c41e31e43b5)
36. <a id="ref-36"></a>[r/Jai threads (DustinGadal, 2023)](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ybhgn/)
37. <a id="ref-37"></a>[Compiler Q\&A for the Beta People (UNOFFICIAL Jonathan Blow stream archive, 2023), at 1:14:18](https://www.youtube.com/watch?v=rq_jQ8FwmZE&t=4458s)
38. <a id="ref-38"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:02:53](https://www.youtube.com/watch?v=6caP-hXX0tU&t=7373s)
39. <a id="ref-39"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:06:23](https://www.youtube.com/watch?v=6caP-hXX0tU&t=7583s)
40. <a id="ref-40"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:41:49](https://www.youtube.com/watch?v=6caP-hXX0tU&t=2509s)
41. <a id="ref-41"></a>[Fix Game + Improve Compiler Libraries (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:12:20](https://www.youtube.com/watch?v=yA3vSWWUdh8&t=7940s)
42. <a id="ref-42"></a>[Value go brrrrrrr (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:13:41](https://www.youtube.com/watch?v=4MBXWFfGYpo&t=821s)
43. <a id="ref-43"></a>[Default\_Metaparty (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:28:21](https://www.youtube.com/watch?v=cZ_c7ynBWKs&t=5301s)
44. <a id="ref-44"></a>[High Bitrate Pro Compiler Streamer (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:45:37](https://www.youtube.com/watch?v=Qi2leGzE2NI&t=13537s)
45. <a id="ref-45"></a>[Super Stream Sunday: Compiler Stuff. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:16:18](https://www.youtube.com/watch?v=gXICcOB2sSY&t=978s)
46. <a id="ref-46"></a>[Demo: Code Modification (Jonathan Blow, 2016), at 1:09:10](https://www.youtube.com/watch?v=59lKAlb6cRg&t=4150s)
47. <a id="ref-47"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 4:05:34](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=14734s)
48. <a id="ref-48"></a>[Game Graphics (UNOFFICIAL Jonathan Blow stream archive, 2026), at 0:08:28](https://www.youtube.com/watch?v=3h7QAPkJbag&t=508s)
49. <a id="ref-49"></a>[Harvey Dent, can we trust him? (8) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:05:25](https://www.youtube.com/watch?v=0dnr6IbeGZE&t=7525s)
50. <a id="ref-50"></a>[Harvey Dent, can we trust him? (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:40:21](https://www.youtube.com/watch?v=XJpDfu7zjYY&t=6021s)
51. <a id="ref-51"></a>[Someday we will have created enough value for the people, but that day is not yet today. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:29:09](https://www.youtube.com/watch?v=cZURS_OuS4I&t=1749s)
52. <a id="ref-52"></a>[Bananas: Resurrections (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:52:25](https://www.youtube.com/watch?v=rJ_8Kj_VcqE&t=3145s)
53. <a id="ref-53"></a>[Jai compiler: figuring out the WASM situation #3. (Raphael Luba, 2023), at 4:01:42](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=14502s)
54. <a id="ref-54"></a>[We need Faster Assembler (Tsoding Daily, 2021), at 0:13:08](https://www.youtube.com/watch?v=vOEbLg51Veg&t=788s)
55. <a id="ref-55"></a>[0. Jai Wednesday - Intro (UNOFFICIAL Abner Coimbre, 2019), at 0:46:24](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=2784s)
56. <a id="ref-56"></a>[Bananas: Resurrections (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:20:08](https://www.youtube.com/watch?v=rJ_8Kj_VcqE&t=4808s)
57. <a id="ref-57"></a>[High Bitrate Pro Compiler Streamer (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:46:22](https://www.youtube.com/watch?v=Qi2leGzE2NI&t=6382s)
58. <a id="ref-58"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:45:39](https://www.youtube.com/watch?v=6caP-hXX0tU&t=2739s)
59. <a id="ref-59"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:50:52](https://www.youtube.com/watch?v=m5GhHQ8WLEc&t=3052s)
60. <a id="ref-60"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:36:04](https://www.youtube.com/watch?v=6caP-hXX0tU&t=9364s)
61. <a id="ref-61"></a>[Short pre workday livestream custom link command message (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:16:21](https://www.youtube.com/watch?v=8C7zHWchkxo&t=4581s)
62. <a id="ref-62"></a>[Making Value for the People (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:04:26](https://www.youtube.com/watch?v=BdpCscUNxo4&t=266s)
63. <a id="ref-63"></a>[Pressing keys on computer keyboard. (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:21:54](https://www.youtube.com/watch?v=LnWkZB7_Vbk&t=12114s)
64. <a id="ref-64"></a>[Ball Passing (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:12:19](https://www.youtube.com/watch?v=oEpziD4shUM&t=739s)
65. <a id="ref-65"></a>[The power and simplicity of Jai (Valigo, 2026), at 0:10:42](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=642s)
66. <a id="ref-66"></a>[Delivering Value to the People (also tea) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 5:50:08](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=21008s)
67. <a id="ref-67"></a>[Do Things, Document, Ship Beta (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:40:10](https://www.youtube.com/watch?v=_D1YlyKDC4o&t=6010s)
68. <a id="ref-68"></a>[r/Jai threads (s0litar1us, 2023)](https://www.reddit.com/r/Jai/comments/16acz2e/is_jai_really_not_going_to_have_a_package_manager/jz70ynq/)
69. <a id="ref-69"></a>[Libraries Discussion (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:00:14](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=3614s)
70. <a id="ref-70"></a>[Highlight: Programming Language Beta Q\&A (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:38:12](https://www.youtube.com/watch?v=8PknIuByV2k&t=2292s)
71. <a id="ref-71"></a>[Game Engine Programming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:14:51](https://www.youtube.com/watch?v=mIqxnuVbZ9I&t=11691s)
72. <a id="ref-72"></a>[Making Gains. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:49:51](https://www.youtube.com/watch?v=-jUlUKPlIEw&t=6591s)
73. <a id="ref-73"></a>[Making a big change without breaking the program. (Jonathan Blow, 2020), at 2:02:55](https://www.youtube.com/watch?v=rzE6bz2Uf7g&t=7375s)
74. <a id="ref-74"></a>[r/Jai threads (dandymcgee1, 2026)](https://www.reddit.com/r/Jai/comments/1w993n3/me_trying_to_explain_jai_to_my_friends/pb9mdge/)
75. <a id="ref-75"></a>[Cutting down trees. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:05:46](https://www.youtube.com/watch?v=B8LP7c-EaJw&t=7546s)
76. <a id="ref-76"></a>[Fast Travel (UNOFFICIAL Jonathan Blow stream archive, 2025), at 3:36:56](https://www.youtube.com/watch?v=5X9gcwvdcT0&t=13016s)
77. <a id="ref-77"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:08:05](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4085s)
78. <a id="ref-78"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:08:38](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4118s)
79. <a id="ref-79"></a>[Jonathan Blow on Why C++ and JavaScript Get Dependencies Wrong (Jonathan Blow Clips, 2026), at 0:13:34](https://www.youtube.com/watch?v=tpcsCnpOY0s&t=814s)
80. <a id="ref-80"></a>[Learning Jai Programming – Episode 2 (Compiler Options \& Memory Basics, 2026), at 1:00:20](https://www.youtube.com/watch?v=uM3MVgmin-s&t=3620s)
81. <a id="ref-81"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:12:55](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4375s)
82. <a id="ref-82"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:14:09](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4449s)
83. <a id="ref-83"></a>[Learning Jai Programming – Episode 1 (Writing My First Program, MacOS, Visual Studio Code, 2026), at 1:10:40](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4240s)
84. <a id="ref-84"></a>[Jonathan Blow on the Cost of Language Features (Jonathan Blow Clips, 2026), at 0:01:00](https://www.youtube.com/watch?v=A2U_GMWl9l4&t=60s)
85. <a id="ref-85"></a>[Compiler + Game Programming (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:02:38](https://www.youtube.com/watch?v=KY8v1dtzImA&t=158s)
86. <a id="ref-86"></a>[Delivering Value to the People (also tea) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 5:52:58](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=21178s)
87. <a id="ref-87"></a>[Gist 7cb1413b21799a2f081115dc5642671e (unkn)](https://gist.github.com/7cb1413b21799a2f081115dc5642671e)

---

Source: [`docs/spec/modules/build-system.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/modules/build-system.md), published with its references linked.
