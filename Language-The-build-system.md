Build options, targets, cross-compilation, linking, output files and compiler command-line options.

## Build files

A build file is ordinary Jai source that the compiler executes during compilation, and it configures and builds the program. The build file is written in Jai and may import `compiler` and `basic`. The build language is strongly typed and imperative, and it provides data structures alongside polymorphism and namespacing. <sup>[1](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=10050s "valigo-2025-10-19-test-runner-from-scratch-advanced, 2:47:30") [2](https://www.youtube.com/watch?v=0JNYCWXvl3Y&t=7482s "jblow-stream-2023-07-06-blowing-off-steam-by-working-stupid, 2:04:42") [3](https://www.youtube.com/watch?v=6caP-hXX0tU&t=5421s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 1:30:21") [4](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/msn1uew/ "reddit-2025-05-16-why-dont-jai-users-share-their-msn1uew")</sup>

The build file and the main program are written in the same language, and code can be shared between them. Misspelled identifiers in the build language are reported at compile time. Code from a build file is compiled once that file has been added and returned, while the compiler does further work. <sup>[1](https://www.youtube.com/watch?v=6caP-hXX0tU&t=5072s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 1:24:32") [2](https://www.youtube.com/watch?v=6caP-hXX0tU&t=5549s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 1:32:29") [3](https://www.youtube.com/watch?v=LPWXSXKnmqg&t=1463s "jblow-2015-02-12-q-after-run-time-type-info, 0:24:23")</sup>

## Building a program

The build function is conventionally named `build`, and another name can be used when the compile-time invocation is given that name. A program is built by passing its build file to the compiler. <sup>[1](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=2005s "nwcpp-northwest-c-2024-10-22-productive-programming-jai-programming-language, 0:33:25") [2](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=4509s "jblow-stream-2023-07-12-treemap-viewer-part-3, 1:15:09")</sup>

```jai
jai build.jai
```

No separate build tool is needed, because the compiler performs the build itself. Every piece of information the build requires lives in the program's source, so a build has no dependencies on external tools and works on another operating system wherever the compiler is available. Builds can be directed from inside the language. <sup>[1](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=2152s "unofficial-abner-coimbre-2019-01-11-0-jai-wednesday-intro, 0:35:52") [2](https://news.ycombinator.com/item?id=33724172 "hn-2022-11-23-porting-58k-lines-d-c-jai-33724172") [3](https://www.youtube.com/watch?v=6caP-hXX0tU&t=1899s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 0:31:39") [4](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=1129s "writing-my-first-2026-11-18-learning-jai-programming-episode-1, 0:18:49")</sup>

A build file may use relative paths with `add_build_file`, provided the working directory is the directory it expects. The working directory is the one the compiler was started in. <sup>[1](https://www.youtube.com/watch?v=52Tp3wuAuOw&t=3170s "jblow-stream-2018-08-28-compiler-programming-jon-blow-plays-dead, 0:52:50") [2](https://www.youtube.com/watch?v=52Tp3wuAuOw&t=3188s "jblow-stream-2018-08-28-compiler-programming-jon-blow-plays-dead, 0:53:08")</sup>

## Build procedure

Within the build procedure, the build options can be set so that no executable is produced, and a further workspace can be created. Compile-time code may change the build options so that the compiler produces no output. A file given to the compiler can be marked so that its regular code runs during compilation and no executable is produced. <sup>[1](https://www.youtube.com/watch?v=OHZwYYW9koI&t=1382s "jblow-2015-10-15-demo-self-browsing-code-compiler-message, 0:23:02") [2](https://www.youtube.com/watch?v=etdYSfmzV20&t=1177s "unofficial-abner-coimbre-2019-01-11-2-jai-wednesday-workspaces, 0:19:37") [3](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=2718s "unofficial-abner-coimbre-2019-01-11-0-jai-wednesday-intro, 0:45:18")</sup>

The build system is an API that a function running at compile time calls to set compiler settings and choose the files to compile. A build script can take part in compilation and extend the compiler while it runs. The build system can inspect the program while it is being compiled. <sup>[1](https://www.youtube.com/watch?v=roLD9-TA06Q&t=203s "accu-conference-2019-04-18-jai-programming-language-what-can-we, 0:03:23") [2](https://www.youtube.com/watch?v=jda3wgZxlgA&t=4023s "tsoding-daily-2025-01-18-jai-situation-insane, 1:07:03") [3](https://www.youtube.com/watch?v=anQjoOGCETo&t=37s "absolute-bajoding-2026-11-03-meta-programming-actually-useful, 0:00:37")</sup>

## Build options

Build configuration is represented by `Build_Options`, which is defined in `modules/Compiler/Compiler.jai`. Each compilation option is a field of that structure, and a workspace is used to adjust those fields. The current build options of a workspace can be read back and then assigned to that same workspace. <sup>[1](https://www.youtube.com/watch?v=f-FDBiFG5B0&t=10503s "jblow-stream-2022-07-06-bananas-resurrections, 2:55:03") [2](https://www.youtube.com/watch?v=Gfx7e8WQKCk&t=2084s "tsoding-daily-2024-12-10-jai-ready-production, 0:34:44") [3](https://www.youtube.com/watch?v=RtXQ5kHOpMo&t=930s "tsoding-daily-2026-04-04-raylib-from-jai, 0:15:30")</sup>

The backend is chosen through build options, and both the x64 backend and the LLVM backend can be selected. Backend-specific optimization options are among the build options, and for the LLVM backend they determine which optimizations are allowed. Build options also determine whether arithmetic overflow checks are performed. `get_build_options()` returns build options, which include a `backend` field that can be compared with `.X64`. <sup>[1](https://www.youtube.com/watch?v=HLk4eiGUic8&t=367s "jblow-2016-09-29-demo-llvm-back-end-speed-overview, 0:06:07") [2](https://www.youtube.com/watch?v=S5rzg72ppnc&t=3947s "jblow-2018-05-29-compiler-livestream-fixing-bugs-bug-list, 1:05:47") [3](https://www.youtube.com/watch?v=S5rzg72ppnc&t=3942s "jblow-2018-05-29-compiler-livestream-fixing-bugs-bug-list, 1:05:42") [4](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=3631s "jblow-stream-2019-01-29-libraries-discussion, 1:00:31") [5](https://www.youtube.com/watch?v=1J29gpd8lP4&t=11714s "jblow-stream-2023-09-02-i-hate-x86-instruction-encoding, 3:15:14") [6](https://www.youtube.com/watch?v=jH8kYe96sYo&t=0s "jblow-stream-2022-07-25-lemonade-short-stream, 0:00:00")</sup>

```jai
defaults := get_build_options();
if defaults.backend == .X64 use_x64_backend = true;
```

Build options are set in ordinary code. Output settings may be chosen with build options while compilation runs, and no distinct metaprogram is needed merely to configure them. A metaprogram sets build options in the same way as ordinary code does. <sup>[1](https://www.youtube.com/watch?v=0QdFSLUqKv0&t=1114s "jblow-stream-2019-01-29-programming-slideshow-software-from-scratch-0qdfsluqkv0, 0:18:34") [2](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=1312s "jblow-stream-2019-01-29-compiler-demo-small-features-improvements, 0:21:52") [3](https://www.youtube.com/watch?v=4MBXWFfGYpo&t=777s "jblow-stream-2022-07-31-value-go-brrrrrrr, 0:12:57") [4](https://www.youtube.com/watch?v=tpcsCnpOY0s&t=609s "jblow-clips-2026-11-25-jonathan-blow-why-c-javascript-get, 0:10:09")</sup>

The `Compiler` module supplies settings that would otherwise be given as command-line arguments. Detailed settings can be placed in the program itself using the `Commonly_Propagated` structure. A program's build should not depend on a metaprogram. <sup>[1](https://gist.github.com/7bfa11a28753c95f729f7c41e31e43b5 "gist-jai-compile-run-md-7bfa11a287") [2](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ybhgn/ "reddit-2023-02-10-transcript-december-2022-qa-j7ybhgn") [3](https://www.youtube.com/watch?v=rq_jQ8FwmZE&t=4458s "jblow-stream-2023-02-18-compiler-q-people, 1:14:18")</sup>

## Setting build options

`set_build_options` applies a `Build_Options` value to a workspace, and that value controls how compilation in the workspace proceeds. Options must be settled before any source is added to a workspace, and before any call to `compiler_begin_intercept`. Adding source starts compilation asynchronously, so changing options afterward would leave the compilation inconsistent. <sup>[1](https://www.youtube.com/watch?v=6caP-hXX0tU&t=7373s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 2:02:53") [2](https://www.youtube.com/watch?v=6caP-hXX0tU&t=7583s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 2:06:23") [3](https://www.youtube.com/watch?v=6caP-hXX0tU&t=2509s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 0:41:49") [4](https://www.youtube.com/watch?v=yA3vSWWUdh8&t=7940s "jblow-stream-2020-12-04-fix-game-improve-compiler-libraries, 2:12:20")</sup>

A build metaprogram adds the main build file first, and then calls `compiler_begin_intercept` before it waits for messages from the compiler. The compiler rejects attempts to set build options once a build string has been added. <sup>[1](https://www.youtube.com/watch?v=4MBXWFfGYpo&t=821s "jblow-stream-2022-07-31-value-go-brrrrrrr, 0:13:41") [2](https://www.youtube.com/watch?v=cZ_c7ynBWKs&t=5301s "jblow-stream-2021-04-16-default-metaparty, 1:28:21")</sup>

The overload that accepts a `Build_Options` value is the form to use for setting options during compilation. Using the older call to set options at compile time is deprecated. <sup>[1](https://www.youtube.com/watch?v=Qi2leGzE2NI&t=13537s "jblow-stream-2021-11-15-high-bitrate-pro-compiler-streamer, 3:45:37")</sup>

## Workspaces

When a single file is passed on the command line, the compiler creates one workspace by itself. A build may start several workspaces at the same time. Once `run host` has been selected, a later `set_build_options` call affects the host workspace and leaves the target workspace alone. Build options of a workspace have to be configured properly before a metaprogram can look at procedures. <sup>[1](https://www.youtube.com/watch?v=gXICcOB2sSY&t=978s "jblow-stream-2020-03-17-super-stream-sunday-compiler-stuff, 0:16:18") [2](https://www.youtube.com/watch?v=59lKAlb6cRg&t=4150s "jblow-2016-03-04-demo-code-modification, 1:09:10") [3](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=14734s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 4:05:34") [4](https://www.youtube.com/watch?v=3h7QAPkJbag&t=508s "jblow-stream-2026-06-15-game-graphics, 0:08:28")</sup>

## Output

The `output_type` build option selects the kind of output. Selecting `Build_Options.output_type.STATIC_LIBRARY` makes the compiler produce a static library. Selecting `Build_Options.output_type.OBJECT_FILE` makes the compiler build object files and stop before creating a library or executable, and it sends those object files to the metaprogram as messages. The compiler does not produce C output directly. C output can be created through a metaprogram. <sup>[1](https://www.youtube.com/watch?v=0dnr6IbeGZE&t=7525s "jblow-stream-2021-07-30-harvey-dent-can-we-trust-him, 2:05:25") [2](https://www.youtube.com/watch?v=XJpDfu7zjYY&t=6021s "jblow-stream-2021-07-28-harvey-dent-can-we-trust-him-xjpdfu7zjyy, 1:40:21") [3](https://www.youtube.com/watch?v=cZURS_OuS4I&t=1749s "jblow-stream-2021-07-11-someday-we-will-have-created-enough, 0:29:09")</sup>

The `output_executable_name` build option gives the name of the executable. A value for `output_executable_name` that includes directory separators is refused by the compiler, and the directory is given through `output_path` instead. The output path is usually written with a trailing slash, and when no name is given the compiler writes its output under the filename `output`. Assigning the string `run` to `dc.output_path` puts the executable into the subfolder named `run`. <sup>[1](https://www.youtube.com/watch?v=rJ_8Kj_VcqE&t=3145s "jblow-stream-2022-07-07-bananas-resurrections, 0:52:25") [2](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=14502s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 4:01:42") [3](https://www.youtube.com/watch?v=vOEbLg51Veg&t=788s "tsoding-daily-2021-12-18-we-need-faster-assembler, 0:13:08") [4](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=2784s "unofficial-abner-coimbre-2019-01-11-0-jai-wednesday-intro, 0:46:24") [5](https://www.youtube.com/watch?v=rJ_8Kj_VcqE&t=4808s "jblow-stream-2022-07-07-bananas-resurrections, 1:20:08")</sup>

```jai
dc.output_path = "run";
```

Build options that are settable during compilation cannot be changed once the workspace has started writing its executable. Of the options, `output_type` may be altered after compilation has started, whereas most others may not, because that would make the compilation inconsistent. Setting `output_type` to `.NO_OUTPUT` means the primary workspace produces no executable. Executable output is configured by setting `output_type`, `output_executable_name` and `output_path` on the build options, and then applying the options to a workspace named `Main`. <sup>[1](https://www.youtube.com/watch?v=Qi2leGzE2NI&t=6382s "jblow-stream-2021-11-15-high-bitrate-pro-compiler-streamer, 1:46:22") [2](https://www.youtube.com/watch?v=6caP-hXX0tU&t=2739s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 0:45:39") [3](https://www.youtube.com/watch?v=m5GhHQ8WLEc&t=3052s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one-m5ghhq8wlec, 0:50:52") [4](https://gist.github.com/7bfa11a28753c95f729f7c41e31e43b5 "gist-jai-compile-run-md-7bfa11a287")</sup>

```jai
build_options.output_type = .EXECUTABLE;
build_options.output_executable_name = executable;
build_options.output_path = output_path;
set_options(*build_options);
workspace := compiler_create_workspace("Main");
set_build_options(build_options, workspace);
```

## Linking

Workspace build options expose the linker options and permit a callback that performs the link step. The `use_custom_link_command` field defaults to `false`. `Compiler.set_build_options_dc` accepts `append_linker_arguments`, which appends linker arguments. <sup>[1](https://www.youtube.com/watch?v=6caP-hXX0tU&t=9364s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 2:36:04") [2](https://www.youtube.com/watch?v=8C7zHWchkxo&t=4581s "jblow-stream-2019-01-29-short-pre-workday-livestream-custom-link, 1:16:21") [3](https://www.youtube.com/watch?v=BdpCscUNxo4&t=266s "jblow-stream-2022-01-01-making-value-people, 0:04:26")</sup>

Fields a `set_build_options_dc` call leaves out keep the defaults of the workspace's own options: output is written and the executable gets its platform extension.

```jai
Compiler.set_build_options_dc(. (append_linker_arguments=.["/SUBSYSTEM:windows", "/ENTRY:mainCRTStartup"]));
```

## Diagnostics

`Build_Options.use_natvis_compatible_types` changes formatted debug output so that natvis can process it. The Visual Studio message format includes column information. The compiler reports statistics for each workspace build, including the number of lexer lines processed, the front-end time and the compiler time. A `Build_Options` value has a `shorten_filenames_in_error_messages` field that can be set to `true`. <sup>[1](https://www.youtube.com/watch?v=LnWkZB7_Vbk&t=12114s "jblow-stream-2022-07-28-pressing-keys-computer-keyboard, 3:21:54") [2](https://www.youtube.com/watch?v=oEpziD4shUM&t=739s "jblow-stream-2025-04-19-ball-passing-oepzid4shum, 0:12:19") [3](https://gist.github.com/7bfa11a28753c95f729f7c41e31e43b5 "gist-jai-compile-run-md-7bfa11a287")</sup>

```jai
options.shorten_filenames_in_error_messages = true;
```

## Module search paths

`get_build_options().import_path` lists the folders `#import` searches, in order: the `modules` folder next to the main file, the project's `import-path` folders, the `-import_dir` folders, then the standard library. Through `Build_Options.import_path`, a build controls the modules that can be imported, and local module paths placed at the front take precedence over built-in modules. A build script can also register module directories for the compiler to use. The `-import_dir` option takes a directory name, and that directory is added to the folders searched by `#import`. <sup>[1](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=642s "valigo-2026-06-16-power-simplicity-jai, 0:10:42") [2](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=21008s "jblow-stream-2021-11-01-delivering-value-people-also-tea, 5:50:08") [3](https://www.youtube.com/watch?v=_D1YlyKDC4o&t=6010s "jblow-stream-2021-04-17-do-things-document-ship, 1:40:10") [4](https://www.reddit.com/r/Jai/comments/16acz2e/is_jai_really_not_going_to_have_a_package_manager/jz70ynq/ "reddit-2023-09-05-jai-really-not-going-have-package-jz70ynq")</sup>

```jai
jai.exe server/sokoban.jai-llvm-release -import_dir Local_Modules
```

## Debug and release builds

The kind of output (executable or library) and the build mode (debug or release) are both chosen through build options. Two kinds of debug build exist; one of them is built with LLVM and the other with the x64 backend. A debug build performs no optimizations. <sup>[1](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=3614s "jblow-stream-2019-01-29-libraries-discussion, 1:00:14") [2](https://www.youtube.com/watch?v=8PknIuByV2k&t=2292s "jblow-stream-2023-03-30-highlight-programming-language-q, 0:38:12") [3](https://www.youtube.com/watch?v=mIqxnuVbZ9I&t=11691s "jblow-stream-2019-01-29-game-engine-programming-miqxnuvbz9i, 3:14:51")</sup>

Debug and release builds may behave differently, because release mode leaves out checks such as the ones that test array bounds. Release mode turns on the complete set of Clang optimizations. Arguments written after a lone `-` on the command line go to the build file, which reads them from `compile_time_command_line` in the build options, so a build file can choose a release build from an argument such as `release`. In jaic the options `-o` and `-od` select optimized builds directly. <sup>[1](https://www.youtube.com/watch?v=-jUlUKPlIEw&t=6591s "jblow-stream-2021-03-22-making-gains, 1:49:51") [2](https://www.youtube.com/watch?v=rzE6bz2Uf7g&t=7375s "jblow-2020-11-30-making-big-change-without-breaking-program, 2:02:55") [3](https://www.reddit.com/r/Jai/comments/1w993n3/me_trying_to_explain_jai_to_my_friends/pb9mdge/ "reddit-2026-09-21-me-trying-explain-jai-my-friends-pb9mdge") [4](https://www.youtube.com/watch?v=B8LP7c-EaJw&t=7546s "jblow-stream-cutting-down-trees, 2:05:46")</sup>

```jai
jaic first.jai - release
```

Passing `official_build` on the command line changes `force_crash_emails`. Using a release build also changes that value. jaic has neither the `official_build` argument nor a `force_crash_emails` field. <sup>[1](https://www.youtube.com/watch?v=5X9gcwvdcT0&t=13016s "jblow-stream-2025-11-28-fast-travel, 3:36:56")</sup>

## Command-line options

The options below follow the original compiler. jaic accepts `-verbose`, `-add`, `-output_path` and `-import_dir`, but rejects `-debug`, `-debug4`, `-perf`, `-plug`, `-seed` and `-llvm` as unknown options; `jaic -help` lists what it takes.

A Jai command can contain zero or more options, and options can also come after the source file. The compiler provides a small set of command-line options. The `verbose` option gives extra detail on metaprogramming. <sup>[1](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4085s "writing-my-first-2026-11-18-learning-jai-programming-episode-1, 1:08:05") [2](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4118s "writing-my-first-2026-11-18-learning-jai-programming-episode-1, 1:08:38") [3](https://www.youtube.com/watch?v=tpcsCnpOY0s&t=814s "jblow-clips-2026-11-25-jonathan-blow-why-c-javascript-get, 0:13:34") [4](https://www.youtube.com/watch?v=uM3MVgmin-s&t=3620s "compiler-options-memory-2026-11-19-learning-jai-programming-episode-2, 1:00:20")</sup>

The `-debug` option opens an interactive debugger when compile-time execution crashes. With `-debug4`, the user can step through the macro implementation behind certain `for` loops. <sup>[1](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4375s "writing-my-first-2026-11-18-learning-jai-programming-episode-1, 1:12:55") [2](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4449s "writing-my-first-2026-11-18-learning-jai-programming-episode-1, 1:14:09")</sup>

The `-add` option takes a string and compiles it into the target program as code. The `-perf` option produces a report on the compiler's operations, covering compile-time execution and polymorphism. The `-plug` argument cannot be used inside a plugin, since the first pass sets it aside to find plugins. The `-seed` option is accepted in a compile command, as is `-llvm`, and both can come after the source file. `-output_path` takes a directory path as its argument and uses it as the output directory. <sup>[1](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4240s "writing-my-first-2026-11-18-learning-jai-programming-episode-1, 1:10:40") [2](https://www.youtube.com/watch?v=A2U_GMWl9l4&t=60s "jblow-clips-2026-10-03-jonathan-blow-cost-language-features, 0:01:00") [3](https://www.youtube.com/watch?v=KY8v1dtzImA&t=158s "jblow-stream-2025-07-14-compiler-game-programming, 0:02:38") [4](https://www.youtube.com/watch?v=4ETyCHgU9qA&t=21178s "jblow-stream-2021-11-01-delivering-value-people-also-tea, 5:52:58") [5](https://gist.github.com/7cb1413b21799a2f081115dc5642671e "gist-tasks-json-7cb1413b21")</sup>

```jai
jai main.jai -output_path out
```

---

Generated from [`docs/language/build-system.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/build-system.md).
