Compilation order, units, phases and the default metaprogram.

## Compilation order

A program does not need a particular compilation order, and its declarations may appear in any sequence. Functions are compiled out of order, and each one advances through the pipeline at a rate of its own. <sup>[1](https://www.youtube.com/watch?v=xLdkdWRwUYM&t=1027s "jblow-stream-2019-01-29-big-compiler-refactor-xldkdwrwuym, 0:17:07") [2](https://www.youtube.com/watch?v=sT-RfeF3Ado&t=3834s "wookash-podcast-2025-02-08-raphael-luba-jai-compiler-internals, 1:03:54")</sup>

## Compilation units and stages

The compiler divides its work among compilation units, each sized to balance small units against the cost of managing a large number of them. Ahead of compiling a module, the compiler performs a lookup for that module. <sup>[1](https://www.youtube.com/watch?v=MnctEW1oL-E&t=6328s "jblow-2020-03-30-discussion-making-programming-language-parsers, 1:45:28") [2](https://www.youtube.com/watch?v=LGvfGuE8maY&t=1842s "tsoding-daily-2022-01-25-why-include-files-only-once, 0:30:42")</sup>

The compiler runs lexical analysis and parsing first, then type checking and sizing, then a message pipe, bytecode generation, execution at compile time, and the machine code layer. Each unit passes through these stages in sequence without backtracking, and it ends by producing a `.o` object file. <sup>[1](https://www.youtube.com/watch?v=_buMXq9AKfg&t=2910s "jblow-stream-2025-02-25-compiler-work-cool-inline-assembly-feature-bumxq9akfg, 0:48:30") [2](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=8701s "jblow-stream-2020-06-22-programming-discussion-making-programming, 2:25:01")</sup>

## The default metaprogram

When the compiler binary starts, it loads the default metaprogram, a user-space program that can be swapped for another one. At startup, the default metaprogram compiles the first workspace, and it runs underneath all compilation at all times. A program that does not supply its own metaprogram is compiled with the default metaprogram. <sup>[1](https://www.youtube.com/watch?v=pBoZaO-fEmo&t=109s "jblow-clips-2026-10-02-how-jai-runs-code-compile-time, 0:01:49") [2](https://www.youtube.com/watch?v=_D1YlyKDC4o&t=4561s "jblow-stream-2021-04-17-do-things-document-ship, 1:16:01") [3](https://www.youtube.com/watch?v=_D1YlyKDC4o&t=4379s "jblow-stream-2021-04-17-do-things-document-ship, 1:12:59") [4](https://www.youtube.com/watch?v=cZ_c7ynBWKs&t=1896s "jblow-stream-2021-04-16-default-metaparty, 0:31:36")</sup>

The default metaprogram may be superseded during a compile. The default metaprogram performs the initial `set_working_directory()` call. It assigns the executable's name and path, and any metaprogram layered over it receives those values. If the default metaprogram sits outside the modules folder, its folder must be given on the command line. <sup>[1](https://www.youtube.com/watch?v=cZ_c7ynBWKs&t=1913s "jblow-stream-2021-04-16-default-metaparty, 0:31:53") [2](https://www.youtube.com/watch?v=_D1YlyKDC4o&t=6042s "jblow-stream-2021-04-17-do-things-document-ship, 1:40:42") [3](https://www.youtube.com/watch?v=cZ_c7ynBWKs&t=9452s "jblow-stream-2021-04-16-default-metaparty, 2:37:32") [4](https://www.youtube.com/watch?v=_D1YlyKDC4o&t=5102s "jblow-stream-2021-04-17-do-things-document-ship, 1:25:02")</sup>

## Metaprogram messages

The stages send messages to a metaprogram, whether or not a metaprogram has been supplied. Messages reach the default metaprogram through a distinct message mechanism. Because compilation is pipelined where possible, a metaprogram may not have received the type-checked message for a piece of code before that code's run directive has been compiled or executed. <sup>[1](https://www.youtube.com/watch?v=wh8jVdadAKM&t=677s "jblow-stream-2020-12-03-las-vegas-hotel-room-compiler-programming, 0:11:17") [2](https://www.youtube.com/watch?v=juXdhS_erNQ&t=15344s "jblow-stream-2021-11-25-compiler-work-sorry-fake-news-marathon, 4:15:44") [3](https://www.youtube.com/watch?v=y1iH90Q6AS0&t=15452s "jblow-stream-2021-03-21-compiler-programming, 4:17:32")</sup>

## Default metaprogram options

The default metaprogram takes charge of command-line options and acts as the compiler's control program. It holds the help text for the compiler command and turns the command-line options into the build settings the compiler uses. The compiler executable recognizes a smaller set of options than the default metaprogram does, and the default metaprogram accepts the additional options. Setting the `release` option enables optimizations, and the default metaprogram is what reads that option. <sup>[1](https://www.youtube.com/watch?v=IdpD5QIVOKQ&t=690s "lambdaconf-2025-07-09-jonathan-blow-jai-demo-design-explanation, 0:11:30") [2](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4222s "writing-my-first-2026-11-18-learning-jai-programming-episode-1, 1:10:22") [3](https://www.youtube.com/watch?v=OAIqCpqszVw&t=4300s "jblow-2022-12-21-programming-language-q-december-2022, 1:11:40") [4](https://www.youtube.com/watch?v=IAf5csr5Oj0&t=4842s "writing-my-first-2026-11-18-learning-jai-programming-episode-1, 1:20:42")</sup>

## Compilation modes

Separate compilation is not what the compiler does by default. A user may set it up through a metaprogram. Compiling one file per unit can stop procedures from being made polymorphic when only their object files exist. <sup>[1](https://www.youtube.com/watch?v=KUeMXJ1HB-4&t=3613s "jblow-stream-2020-07-23-compiler-lets-fixing-bugs-found-by-kuemxj1hb4, 1:00:13") [2](https://www.youtube.com/watch?v=rFaBs-CUX5w&t=853s "jblow-2018-01-06-status-update-january-2018, 0:14:13")</sup>

When lazy compilation is switched on, code that seems to compile can later break once something uses it. A failure of this kind appears at the point of use, not at compilation. <sup>[1](https://www.youtube.com/watch?v=EmulLcXt9hE&t=6163s "jblow-stream-2021-07-31-harvey-dent-can-we-trust-him, 1:42:43")</sup>

Pressing the build key starts a compile of all of a program's code at once, and every build recompiles everything from scratch. The standard library is recompiled on each compile too. <sup>[1](https://www.youtube.com/watch?v=vAdu2aUT4U0&t=2438s "jblow-stream-2019-01-29-libraries-discussion, 0:40:38") [2](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=10364s "valigo-2025-11-23-opengl-work-will-continue-until-morale, 2:52:44")</sup>

## Errors and warnings

Reporting an undeclared identifier is not reliable until every file has been compiled. The reason is that a name can be introduced at global scope. <sup>[1](https://www.youtube.com/watch?v=hx8laU_uyB4&t=3156s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 0:52:36")</sup>

The default metaprogram checks for a call to `format` that passes too few arguments. It can additionally issue a warning for print calls that omit a default argument. <sup>[1](https://www.youtube.com/watch?v=Hc54pB7IXak&t=4416s "jblow-stream-2021-05-15-bugsnax-from-mailbag, 1:13:36") [2](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=12665s "jblow-stream-rescuing-sidney-coleman-from-purgatory-3, 3:31:05")</sup>

---

Generated from [`docs/language/compilation-model.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/compilation-model.md). Fix the source, not this page.
