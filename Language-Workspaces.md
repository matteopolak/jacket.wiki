Creating, configuring and compiling workspaces.

## Workspace model

Compilation takes place inside a workspace, which is an isolated environment for compiling code. Each workspace holds one program, and the compiler does not sandbox the code compiled in it. Each workspace has its own imports, namespaces, types and build options. A value of type `workspace` is an ID, not a structure. <sup>[1](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=175s "valigo-2026-06-16-power-simplicity-jai, 0:02:55") [2](https://www.youtube.com/watch?v=cZ_c7ynBWKs&t=1960s "jblow-stream-2021-04-16-default-metaparty, 0:32:40") [3](https://www.youtube.com/watch?v=0QdFSLUqKv0&t=1083s "jblow-stream-2019-01-29-programming-slideshow-software-from-scratch-0qdfsluqkv0, 0:18:03") [4](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=209s "valigo-2026-06-16-power-simplicity-jai, 0:03:29") [5](https://www.youtube.com/watch?v=tPUXbxH2AFA&t=1128s "tsoding-daily-2022-06-27-custom-hot-reloading-jai, 0:18:48")</sup>

The compiler sets up a workspace whenever it handles a program file, even if the user never manages workspaces directly. Without an explicit choice, code is placed in one default workspace. <sup>[1](https://www.youtube.com/watch?v=etdYSfmzV20&t=1404s "unofficial-abner-coimbre-2019-01-11-2-jai-wednesday-workspaces, 0:23:24") [2](https://www.youtube.com/watch?v=etdYSfmzV20&t=1583s "unofficial-abner-coimbre-2019-01-11-2-jai-wednesday-workspaces, 0:26:23") [3](https://www.youtube.com/watch?v=Q-nI_tn8b3M&t=4108s "unofficial-abner-coimbre-2019-01-11-1-jai-wednesday-language-basics, 1:08:28") [4](https://www.youtube.com/watch?v=OHZwYYW9koI&t=4951s "jblow-2015-10-15-demo-self-browsing-code-compiler-message, 1:22:31")</sup>

## Isolation between workspaces

Workspaces are sealed from one another, so that compiling several of them in one compile-time process causes no interference. Code in one workspace cannot see the namespaces or imported modules of another workspace, and it cannot call a procedure defined in another workspace. Global data used by one workspace's code has no effect on the target program built in a different workspace. Each workspace is fully cut off from the others and is a program of its own. One workspace may have authority over another, allowing it to put things into that workspace. <sup>[1](https://www.youtube.com/watch?v=9QE-z0aQheU&t=9437s "jblow-2017-01-25-livestream-compiler-refactoring-cleanup, 2:37:17") [2](https://www.youtube.com/watch?v=6caP-hXX0tU&t=6912s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 1:55:12") [3](https://www.youtube.com/watch?v=b7L-TGEosZ8&t=2111s "jblow-stream-2019-09-04-compiler-restructuration, 0:35:11") [4](https://www.youtube.com/watch?v=6caP-hXX0tU&t=7028s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 1:57:08") [5](https://www.youtube.com/watch?v=obk844gskfM&t=8985s "jblow-stream-2020-12-04-compiler-modules-game-making-profiling-happen, 2:29:45") [6](https://www.youtube.com/watch?v=obk844gskfM&t=8990s "jblow-stream-2020-12-04-compiler-modules-game-making-profiling-happen, 2:29:50")</sup>

## Metaprograms and compile-time workspaces

During compilation, an extra workspace handles imports of host-side modules and is kept apart from the environment the target runs in. Compile-time executable code stays apart from runtime code because of workspaces. Setting a workspace to produce no output at all causes the compiler to treat it as a metaprogram. <sup>[1](https://www.youtube.com/watch?v=FljsIkD3f3I&t=2051s "jblow-stream-2024-11-06-compiler-q-september-2024, 0:34:11") [2](https://www.youtube.com/watch?v=vVuW6wzFLU8&t=376s "jblow-clips-2026-10-23-jonathan-blow-what-jai-needs-before, 0:06:16") [3](https://www.youtube.com/watch?v=rq_jQ8FwmZE&t=760s "jblow-stream-2023-02-18-compiler-q-people, 0:12:40") [4](https://www.youtube.com/watch?v=OAIqCpqszVw&t=282s "jblow-2022-12-21-programming-language-q-december-2022, 0:04:42") [5](https://www.youtube.com/watch?v=Xn6EaG69Tj4&t=5024s "jblow-stream-2019-09-04-compiler-game-bug-divestment-program, 1:23:44")</sup>

Target programs can be compiled in workspaces that a metaprogram creates. A metaprogram can create several workspaces, for example one for debug and another for release. Messages from sub-workspaces can reach the metaprogram through a pipeline. <sup>[1](https://www.youtube.com/watch?v=m5GhHQ8WLEc&t=6510s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one-m5ghhq8wlec, 1:48:30") [2](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=1987s "nwcpp-northwest-c-2024-10-22-productive-programming-jai-programming-language, 0:33:07") [3](https://www.youtube.com/watch?v=un9RUfItj9M&t=5228s "jblow-stream-2020-12-03-programming-3, 1:27:08")</sup>

## Creating workspaces

Creating a workspace is a compile-time operation. Each workspace can stand for a distinct program or for a DLL. A project can be built with several workspaces, one of them named `Fast`. Tests can run from a workspace of their own. While an existing workspace is being compiled, code may create a further workspace. <sup>[1](https://www.youtube.com/watch?v=-P3q9v1ijs4&t=707s "kevin-finn-2021-08-04-implementing-hot-reloading-web-server-jai, 0:11:47") [2](https://www.youtube.com/watch?v=b7L-TGEosZ8&t=1769s "jblow-stream-2019-09-04-compiler-restructuration, 0:29:29") [3](https://www.youtube.com/watch?v=1vTvy6X2Q90&t=2700s "jblow-stream-2019-09-04-building-flatpaks-cmake-ninja-graalvm-docker, 0:45:00") [4](https://www.youtube.com/watch?v=9f_BjCwY-WY&t=1948s "valigo-2025-01-17-releasing-else-return-macros-today, 0:32:28") [5](https://www.youtube.com/watch?v=etdYSfmzV20&t=1568s "unofficial-abner-coimbre-2019-01-11-2-jai-wednesday-workspaces, 0:26:08")</sup>

The result of `compiler_create_workspace` is checked with `!` to detect that creation failed. The example below shows a procedure that gets the build options, creates a workspace and returns after printing a message when creation fails. <sup>[1](https://www.youtube.com/watch?v=5X9gcwvdcT0&t=13016s "jblow-stream-2025-11-28-fast-travel, 3:36:56")</sup>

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

Compiler procedures such as `set_build_options` take a workspace argument, and they set the build options of that workspace. The build options of the current workspace are returned by `get_build_options(get_current_workspace())`. A program that creates several workspaces can give each of them a separate instance of the build options struct. Options attached to a workspace govern the files compiled in it. The example below passes a workspace to `set_build_options`. <sup>[1](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=17246s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 4:47:26") [2](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=17237s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 4:47:17") [3](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=3113s "unofficial-abner-coimbre-2019-01-11-0-jai-wednesday-intro, 0:51:53") [4](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=2743s "unofficial-abner-coimbre-2019-01-11-0-jai-wednesday-intro, 0:45:43")</sup>

```jai
set_build_options(options, p.workspace);
```

A workspace's output type, stored in its build options, decides what the workspace produces, and the default is an executable. Setting it to `.NO_OUTPUT` compiles the workspace without an executable, while its code still runs at compile time. A workspace can be made without an executable name, and `complete_workspace` returns without processing when the output type is not `EXECUTABLE`. The example below sets a workspace's output type to `.NO_OUTPUT`. <sup>[1](https://www.youtube.com/watch?v=_MbyhVwSvjU&t=7459s "jblow-stream-2021-03-22-metaprogram-stuff, 2:04:19") [2](https://www.youtube.com/watch?v=2a0LbqdZzd4&t=6421s "jblow-stream-delivering-value-people, 1:47:01") [3](https://www.youtube.com/watch?v=59lKAlb6cRg&t=1853s "jblow-2016-03-04-demo-code-modification, 0:30:53") [4](https://www.youtube.com/watch?v=9nx08aBjG5s&t=4300s "jblow-stream-2019-01-29-saturday-night-compiler-improvement-stream-party, 1:11:40") [5](https://www.youtube.com/watch?v=etdYSfmzV20&t=3135s "unofficial-abner-coimbre-2019-01-11-2-jai-wednesday-workspaces, 0:52:15") [6](https://www.youtube.com/watch?v=etdYSfmzV20&t=3270s "unofficial-abner-coimbre-2019-01-11-2-jai-wednesday-workspaces, 0:54:30")</sup>

```jai
options.output_type = .NO_OUTPUT;
```

## Adding source files

A build script may attach further code or libraries to a workspace, and a thread starts after the script returns to compile the added file with the workspace's options. A workspace may be configured in advance with the target, its options and its initial files. A compilation script may make a separate workspace for the application being built, next to the one executing the script. Source files to compile can be added to a workspace, which may be created to collect them. <sup>[1](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=2729s "unofficial-abner-coimbre-2019-01-11-0-jai-wednesday-intro, 0:45:29") [2](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=2753s "unofficial-abner-coimbre-2019-01-11-0-jai-wednesday-intro, 0:45:53") [3](https://www.youtube.com/watch?v=1p3JUvYGnYw&t=1596s "tsoding-daily-2026-06-13-ctags-vs-etags, 0:26:36") [4](https://www.youtube.com/watch?v=1p3JUvYGnYw&t=1053s "tsoding-daily-2026-06-13-ctags-vs-etags, 0:17:33") [5](https://www.youtube.com/watch?v=RtXQ5kHOpMo&t=973s "tsoding-daily-2026-04-04-raylib-from-jai, 0:16:13") [6](https://www.youtube.com/watch?v=RtXQ5kHOpMo&t=988s "tsoding-daily-2026-04-04-raylib-from-jai, 0:16:28")</sup>

## Compile-time phases

The compiler does its work inside a workspace, and code can decide the timing of that work. A workspace gives a program access to compiler subsystems, which include the parser, the bytecode generator, the bytecode runner and the backend. A user-controlled workspace may halt once parsing is done, or drive the bytecode runner and the backend as separate steps. The parser can be asked to run again over code that compile-time metaprogramming generated. <sup>[1](https://www.youtube.com/watch?v=2kxSxt4WNAE&t=2384s "unofficial-abner-coimbre-2019-01-11-0-jai-wednesday-intro, 0:39:44") [2](https://www.youtube.com/watch?v=etdYSfmzV20&t=2049s "unofficial-abner-coimbre-2019-01-11-2-jai-wednesday-workspaces, 0:34:09") [3](https://www.youtube.com/watch?v=etdYSfmzV20&t=2091s "unofficial-abner-coimbre-2019-01-11-2-jai-wednesday-workspaces, 0:34:51") [4](https://www.youtube.com/watch?v=etdYSfmzV20&t=2103s "unofficial-abner-coimbre-2019-01-11-2-jai-wednesday-workspaces, 0:35:03")</sup>

## Completion and messages

A workspace completes when its program has finished compiling. The compiler sends a completion message before the executable is created, and that message marks a defined point where a program-wide audit can run. The compiler starts compiling files as they are added to a workspace and sends messages about them. Compiler messages use a one-to-many listening model, so one listener can receive messages about several workspaces. A program can use these messages to detect the moment a workspace finishes. <sup>[1](https://www.youtube.com/watch?v=6caP-hXX0tU&t=9197s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 2:33:17") [2](https://www.youtube.com/watch?v=OHZwYYW9koI&t=4064s "jblow-2015-10-15-demo-self-browsing-code-compiler-message, 1:07:44") [3](https://www.youtube.com/watch?v=OHZwYYW9koI&t=5015s "jblow-2015-10-15-demo-self-browsing-code-compiler-message, 1:23:35") [4](https://www.youtube.com/watch?v=-qH0E7YVPSs&t=1465s "jblow-stream-2019-09-04-compiler-game-bug-divestment-program-qh0e7yvpss, 0:24:25") [5](https://www.youtube.com/watch?v=etdYSfmzV20&t=3306s "unofficial-abner-coimbre-2019-01-11-2-jai-wednesday-workspaces, 0:55:06")</sup>

Build status can be switched to failed by a program, for instance when a compiler error arises. It can be switched back to okay when the program recovers from the error or decides to ignore it. <sup>[1](https://www.youtube.com/watch?v=-P3q9v1ijs4&t=2248s "kevin-finn-2021-08-04-implementing-hot-reloading-web-server-jai, 0:37:28")</sup>

## Threads and memory

A workspace runs on its own thread, independent of the compiler's worker-job threads. Distinct workspaces may be compiled at the same time. Compiling one workspace has a deterministic execution order when the seed is the same. Accessing a workspace without first acquiring its mutex is not synchronized. <sup>[1](https://www.youtube.com/watch?v=HiXWDFa8oM8&t=9010s "jblow-stream-2021-03-22-compiler-fixins, 2:30:10") [2](https://www.youtube.com/watch?v=OHZwYYW9koI&t=229s "jblow-2015-10-15-demo-self-browsing-code-compiler-message, 0:03:49") [3](https://www.youtube.com/watch?v=RBBtsXBCAVI&t=6495s "jblow-stream-2020-07-23-programming-lets-compiler-fixing-problems, 1:48:15") [4](https://www.youtube.com/watch?v=Xn6EaG69Tj4&t=1881s "jblow-stream-2019-09-04-compiler-game-bug-divestment-program, 0:31:21")</sup>

Syntax trees and other memory of a workspace are kept valid by the compiler. Memory given to a metaprogram therefore stays valid. <sup>[1](https://www.youtube.com/watch?v=thihT0x7THE&t=11210s "raphael-luba-2026-05-14-jai-bindings-generator-episode-69-105, 3:06:50")</sup>

---

Generated from [`docs/language/workspaces.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/workspaces.md). Fix the source, not this page.
