# Project_Generator

> **API reference:** [Project_Generator on the docs site](https://jacket.matteopolak.com/api/Project_Generator) has every declaration with its signature, examples and source link.

Writes a Visual Studio solution for a program, so its sources can be browsed and its build started from the
IDE.

Feed the compiler's messages to `process_message`, or call `build` with a source file to run the whole
build. When the build completes it writes a solution, a C++ project, its filters and the per-user debugger
settings into the current directory, leaving files whose contents are unchanged alone.

The project builds by running `build_cmd` with `build_args`; the debugger settings use `debug_command`,
`working_directory` and `run_arguments`.

## Import

```jai
#import "Project_Generator";
```

---

Generated from [`stdlib/Project_Generator/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Project_Generator/module.jai) and its doc comments. Fix the source, not this page.
