# Extensions/Wasi_Runtime

> **API reference:** [Extensions/Wasi_Runtime on the docs site](https://jacket.matteopolak.com/api/Extensions/Wasi_Runtime) has every declaration with its signature, examples and source link.

What a wasm program needs to run as a WASI command (node, wasmtime and the
like). jaic adds it to `jaic -os wasm` programs and to workspaces whose LLVM triple
names WASI; a program that brings its own host bindings leaves it out.

It supplies, in Jai, the C library entry points the stdlib reaches for under `OS == .WASM`
(the same ones the interpreter's sandbox host implements): a heap, `memmove`/`memcmp`,
`read`/`write`, `clock_gettime`, `exit`, files and directories (files.jai), process calls that
fail the way a sandbox without processes would, green threads for the pthread calls
(threads.jai), a libm (math.jai, elementary.jai), the compiler-rt binary128 helpers
C code calls for `long double` (quad.jai), plus Runtime_Support's
`wasm_write_string` and `wasm_debug_break`, and `_start`, which collects the WASI arguments and
calls `main`. Every definition is a `#program_export` under its C name; jaic's LLVM backend
binds the program's `#foreign` references to them without exporting them from the module, so
the linker drops the ones a program never calls and the module imports nothing but the
`wasi_snapshot_preview1` calls it uses.

Under the interpreter (compile-time code, `jaic -interp -os wasm`) none of this runs: the
sandbox host answers those `#foreign` calls itself.

## Import

```jai
#import "Extensions/Wasi_Runtime";
```

---

Generated from [`stdlib/Extensions/Wasi_Runtime/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Wasi_Runtime/module.jai) and its doc comments. Fix the source, not this page.
