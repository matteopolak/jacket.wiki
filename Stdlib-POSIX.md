# POSIX

> **API reference:** [POSIX on the docs site](https://jacket.matteopolak.com/api/POSIX) has every declaration with its signature, examples and source link.

Bindings to the POSIX C library: file and directory operations, processes, threads, signals and dynamic
loading, using each platform's own declarations.

On Linux, [stat](Stdlib-Extensions-File), [lstat] and [fstat] fill the same `stat_t` record on every architecture.

## Import

```jai
#import "POSIX";
```

---

Generated from [`stdlib/POSIX/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/POSIX/module.jai) and its doc comments.
