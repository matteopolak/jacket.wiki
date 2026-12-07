Compile-time `#if`.

## Syntax

A static if is written with `#if` and is a statement. It is a compile-time conditional that can include or exclude code based on a value known when compiling. Its effect is structural, so it is not a textual substitution in the way the C preprocessor performs one. <sup>[1](https://www.youtube.com/watch?v=X6JC3JC8dyQ&t=4176s "jblow-stream-2019-01-29-compiler-programming-6, 1:09:36") [2](https://www.youtube.com/watch?v=y1iH90Q6AS0&t=5927s "jblow-stream-2021-03-21-compiler-programming, 1:38:47") [3](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=4970s "jblow-2017-01-22-demo-renamers-static-if, 1:22:50") [4](https://www.youtube.com/watch?v=4_ODvZ01CjU&t=533s "jblow-2019-07-27-compiler-progress-report-july-2019, 0:08:53")</sup>

### Conditions

Two comparisons may be joined with `||`, and the condition holds when either one holds. Further branches are attached with `else #if`, and each one tests `OS` against its own enum value. A condition may also be a bare compile-time parameter, and the parameter name then forms the entire condition. A condition may test `OS` for equality with an operating-system enum value such as `.WINDOWS`, and the block that follows is included only when that comparison holds. <sup>[1](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=18029s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 5:00:29") [2](https://www.youtube.com/watch?v=rJ_8Kj_VcqE&t=12073s "jblow-stream-2022-07-07-bananas-resurrections, 3:21:13") [3](https://www.youtube.com/watch?v=LTDHW-yItjo&t=8221s "jblow-stream-2020-12-04-compiler-lets-make-this-cephes-math, 2:17:01") [4](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=4560s "valigo-2025-11-23-opengl-work-will-continue-until-morale, 1:16:00") [5](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=18001s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 5:00:01")</sup>

```jai
#if OS == .WINDOWS {
```

## Scope

A static if has no scope of its own. Its block is delimited by braces, but those braces do not open a lexical region, and by default its declarations are moved into the enclosing scope, where they are visible. A symbol referenced inside a static if may be looked up outward as far as module scope. <sup>[1](https://www.youtube.com/watch?v=EXxtCP6WM8M&t=15521s "jblow-stream-2025-02-23-christmas-compiler-cleanup-club, 4:18:41") [2](https://www.youtube.com/watch?v=obk844gskfM&t=8428s "jblow-stream-2020-12-04-compiler-modules-game-making-profiling-happen, 2:20:28") [3](https://www.youtube.com/watch?v=jXx1k-AXAEs&t=1269s "raphael-luba-2026-06-17-jai-compiler-bug-smashing-party, 0:21:09") [4](https://www.youtube.com/watch?v=2wBWC1FsueQ&t=4644s "jblow-stream-2025-03-19-overtime-contingency-protocol, 1:17:24")</sup>

## Declarations

A declaration introduced by a static if is marked as inserted by it, and a declaration written in its block may also be marked as exported. A static if may appear between the members of a struct, and the declarations it includes are placed at the lexical position where it is written. A static if may also insert declarations into data scopes, and an overload inserted this way is placed at the same spot in the struct as the declaration it overloads. A static if inside a struct can add a field. <sup>[1](https://www.youtube.com/watch?v=HG0pzy_PMiQ&t=469s "jblow-2018-06-01-livestream-early-morning-bug-fixes-30, 0:07:49") [2](https://www.youtube.com/watch?v=_YEGX9ywu9g&t=616s "jblow-stream-2019-01-29-morning-bug-fix, 0:10:16") [3](https://www.youtube.com/watch?v=xoeZnrlzGAg&t=3891s "jblow-stream-2019-01-29-compiler-refactor-optimization-scope-xoeznrlzgag, 1:04:51") [4](https://www.youtube.com/watch?v=Jc1X3sdv9-k&t=2873s "jblow-2018-05-29-scope-speedup-part-2, 0:47:53") [5](https://www.youtube.com/watch?v=xoeZnrlzGAg&t=7017s "jblow-stream-2019-01-29-compiler-refactor-optimization-scope-xoeznrlzgag, 1:56:57") [6](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=10549s "valigo-2025-11-23-opengl-work-will-continue-until-morale, 2:55:49")</sup>

```jai
#if OS == .WINDOWS {
    wgl_window: WglWindow;
}
```

## Evaluation

A static if adds no runtime cost. Its condition is evaluated when the macro that contains it is inserted, so an excluded branch contributes no runtime work. A polymorphic procedure has its static if evaluated as the compiler generates each procedure for a given type instantiation. A polymorphic struct has its static if evaluated when the compiler produces the struct. A static if whose condition depends on a Boolean compile-time parameter, such as `$IS_SIN`, is not guaranteed to have its branch eliminated by optimization when the compiler does not know the parameter's value. <sup>[1](https://www.youtube.com/watch?v=LTDHW-yItjo&t=3377s "jblow-stream-2020-12-04-compiler-lets-make-this-cephes-math, 0:56:17") [2](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=5700s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 1:35:00") [3](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=5412s "jblow-2017-01-22-demo-renamers-static-if, 1:30:12") [4](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=5404s "jblow-2017-01-22-demo-renamers-static-if, 1:30:04") [5](https://www.youtube.com/watch?v=LTDHW-yItjo&t=2509s "jblow-stream-2020-12-04-compiler-lets-make-this-cephes-math, 0:41:49")</sup>

## Errors and restrictions

Code inside a static if must parse, but it need not type-check, and a procedure it references need not exist when the code is excluded. A static if cannot wrap only one line inside a `while` loop. When the condition is false, the compiler discards everything in the block. A compile-time if can therefore remove a block that would otherwise cause a compilation error. A static if is expected to let the compiler remove assembly blocks in code paths that do not apply. <sup>[1](https://www.youtube.com/watch?v=b7HAxbhsatI&t=6048s "jblow-stream-2019-01-29-compiler-work-using-improvements, 1:40:48") [2](https://www.youtube.com/watch?v=LnWkZB7_Vbk&t=11568s "jblow-stream-2022-07-28-pressing-keys-computer-keyboard, 3:12:48") [3](https://www.youtube.com/watch?v=hQ8G6Kt2HBs&t=471s "jblow-2017-10-04-compiler-debugging, 0:07:51") [4](https://www.youtube.com/watch?v=alHdjXnaECw&t=669s "jblow-stream-2019-01-29-compiler-programming-3, 0:11:09") [5](https://www.youtube.com/watch?v=cvx55uRMcLs&t=3098s "tsoding-daily-2022-12-14-this-language-created-gamedev-it-shows, 0:51:38") [6](https://www.youtube.com/watch?v=vN7Y_kReLcc&t=6700s "raphael-luba-2023-11-17-jai-compiler-figuring-out-wasm-situation, 1:51:40")</sup>

---

Generated from [`docs/language/static-if.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/static-if.md). Fix the source, not this page.
