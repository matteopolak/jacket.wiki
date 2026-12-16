Metaprogram plugins and test runners.

## Metaprogram plugins

Compiler plugins can execute arbitrary computation at compile time. <sup>[1](https://www.youtube.com/watch?v=lR1g2Q98zrU&t=4871s "jblow-stream-2020-12-04-more-kompilerkleanup, 1:21:11")</sup>

### Setup

A metaprogram that imports `Metaprogram_Plugins` calls `init_plugins()`, even with an empty list of plugins. The call fills in the placeholder that holds the code importing and creating the requested plugins, so skipping it leaves the plugins uninitialized. <sup>[1](https://www.youtube.com/watch?v=KY8v1dtzImA&t=3520s "jblow-stream-2025-07-14-compiler-game-programming, 0:58:40")</sup>

### Usage

A plugin may store long-term state in a custom struct, and on entry to its functions the `*Metaprogram_Plugin` pointer is cast to that struct to access the state. A program can invoke several metaprogram plugins programmatically from its custom metaprogram. Inside a macro, the body of a procedure handed over as code cannot be reached. <sup>[1](https://www.youtube.com/watch?v=KY8v1dtzImA&t=6142s "jblow-stream-2025-07-14-compiler-game-programming, 1:42:22") [2](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=2212s "valigo-2026-06-16-power-simplicity-jai, 0:36:52") [3](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=8178s "valigo-2025-11-05-systems-programming-linux-jai-test-runner, 2:16:18")</sup>

## Test framework

When a regular Jai program is compiled, the testing framework is appended to it as a metaprogram plugin. The metaprogram plugin gives the test runner a new workspace of its own. Tests are discovered by metaprogramming: the suite scans every workspace and selects procedures whose names begin with `test`. <sup>[1](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=7753s "valigo-2025-11-05-systems-programming-linux-jai-test-runner, 2:09:13") [2](https://www.youtube.com/watch?v=v5QXBSBLGW0&t=1347s "valigo-2025-10-15-test-runner-from-scratch-advanced, 0:22:27") [3](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=1854s "jblow-stream-2019-01-29-compiler-debugging-simplification-programming, 0:30:54")</sup>

## Test runner

The test runner produces a master executable that invokes the test executables, which are compiled separately. Each thread runs one test at a time. The test runner reads a test's result from the context once that test has finished. <sup>[1](https://www.youtube.com/watch?v=v5QXBSBLGW0&t=11804s "valigo-2025-10-15-test-runner-from-scratch-advanced, 3:16:44") [2](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=7788s "valigo-2025-10-19-test-runner-from-scratch-advanced, 2:09:48") [3](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=7857s "valigo-2025-10-19-test-runner-from-scratch-advanced, 2:10:57")</sup>

---

Generated from [`docs/language/plugins.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/plugins.md).
