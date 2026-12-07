Compiler intrinsics, atomic operations, SIMD and inline `#asm`.

## Intrinsic procedures

### Declaration

A procedure is bound to an LLVM intrinsic by an `#intrinsic` clause that follows its signature and names the intrinsic in a string literal. The following declaration binds a procedure that takes and returns a `u64` to `llvm.bitreverse.i64`. <sup>[1](https://www.youtube.com/watch?v=kXGIcqVy5y0&t=8159s "raphael-luba-2023-11-16-jai-compiler-figuring-out-wasm-situation, 2:15:59")</sup>

```jai
reverse :: (x: u64) -> u64 #intrinsic "llvm.bitreverse.i64";
```

### Calls

A procedure becomes an intrinsic only through an explicit entry in the preload file, and the compiler never replaces an ordinary procedure with an intrinsic on its own. Before it emits code for a call, the compiler tests whether the callee is an intrinsic; such a call follows its own generation path and is routed to a special hook rather than to an ordinary call. The compiler represents such a call with dedicated bytecode instructions rather than a procedure-call instruction. The compiler disallows edits to the code of an intrinsic procedure. <sup>[1](https://www.youtube.com/watch?v=vP-LLj8Q6xA&t=498s "jblow-stream-2019-09-04-compiler-programming-intrinsics-memcpy-memset, 0:08:18") [2](https://www.youtube.com/watch?v=KCWVusIztlY&t=1850s "jblow-2019-04-05-compiler-programming-intrinsics-memcpy-memset, 0:30:50") [3](https://www.youtube.com/watch?v=vP-LLj8Q6xA&t=11077s "jblow-stream-2019-09-04-compiler-programming-intrinsics-memcpy-memset, 3:04:37") [4](https://www.youtube.com/watch?v=KCWVusIztlY&t=2623s "jblow-2019-04-05-compiler-programming-intrinsics-memcpy-memset, 0:43:43") [5](https://www.youtube.com/watch?v=KCWVusIztlY&t=1903s "jblow-2019-04-05-compiler-programming-intrinsics-memcpy-memset, 0:31:43")</sup>

### Argument resolution

An intrinsic call is resolved by the same mechanism that resolves other procedure calls, and it can take named arguments. Operations treated as intrinsics take the form of ordinary procedure calls and may overload with procedures. <sup>[1](https://www.youtube.com/watch?v=vP-LLj8Q6xA&t=11065s "jblow-stream-2019-09-04-compiler-programming-intrinsics-memcpy-memset, 3:04:25") [2](https://www.youtube.com/watch?v=vP-LLj8Q6xA&t=11073s "jblow-stream-2019-09-04-compiler-programming-intrinsics-memcpy-memset, 3:04:33") [3](https://www.youtube.com/watch?v=vP-LLj8Q6xA&t=641s "jblow-stream-2019-09-04-compiler-programming-intrinsics-memcpy-memset, 0:10:41")</sup>

## Bit intrinsics

Each bit intrinsic is polymorphic. The bit scan intrinsics accept only integer and pointer types, and the compiler enforces that restriction internally, because no procedure signature can state it. <sup>[1](https://www.youtube.com/watch?v=ln-mbzqJxm0&t=8822s "jblow-stream-2021-03-22-crank-session-implementing-bit-intrinsics, 2:27:02") [2](https://www.youtube.com/watch?v=6caP-hXX0tU&t=123s "jblow-stream-2021-03-22-finest-worksong-exhuming-mccarthy-strange-one, 0:02:03")</sup>

## Memory intrinsics

The compiler provides basic intrinsics for `memSet` and `memcopy`, along with a built-in `memcomp` intrinsic. It treats `memSet` as an intrinsic and generates that code itself. <sup>[1](https://www.youtube.com/watch?v=vP-LLj8Q6xA&t=11050s "jblow-stream-2019-09-04-compiler-programming-intrinsics-memcpy-memset, 3:04:10") [2](https://www.youtube.com/watch?v=nnEyR5DleQs&t=5948s "jblow-stream-2021-11-13-late-night-compiler-fixprovements, 1:39:08") [3](https://www.youtube.com/watch?v=FljsIkD3f3I&t=9063s "jblow-stream-2024-11-06-compiler-q-september-2024, 2:31:03")</sup>

The code produced for `memSet` varies with the backend in use. Jai code does not call `memSet` as a procedure, and `memSet` is intended to have no libc dependency. <sup>[1](https://www.youtube.com/watch?v=B_qyPi2UygA&t=4386s "jblow-stream-2020-07-23-compiler-pro-gramming-pipeline-cleanup-stuff, 1:13:06") [2](https://www.youtube.com/watch?v=B_qyPi2UygA&t=4393s "jblow-stream-2020-07-23-compiler-pro-gramming-pipeline-cleanup-stuff, 1:13:13") [3](https://www.youtube.com/watch?v=FljsIkD3f3I&t=9074s "jblow-stream-2024-11-06-compiler-q-september-2024, 2:31:14")</sup>

The result of `memcopy` can differ between compile-time execution and execution in a backend. Copies between overlapping ranges are probably incorrect at compile time and in the x64 backend. At compile time these intrinsics rely on compiler-supplied code, which may forward to the C library. <sup>[1](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=1205s "jblow-stream-2023-05-03-compiler-q-plus-chai-ice-cream, 0:20:05") [2](https://www.youtube.com/watch?v=pg_Wk2GBZDw&t=618s "jblow-2023-03-14-compiler-q-march-4-2023, 0:10:18") [3](https://www.youtube.com/watch?v=vP-LLj8Q6xA&t=755s "jblow-stream-2019-09-04-compiler-programming-intrinsics-memcpy-memset, 0:12:35")</sup>

## Hardware intrinsics

Intrinsics exist for instructions specific to a CPU, including atomic operations, and the compiler does not use them as automatic replacements for ordinary code. Intrinsic handling is implemented for Linux and Windows. <sup>[1](https://www.youtube.com/watch?v=1b6dWlmc6pA&t=1682s "jblow-stream-2019-09-04-compiler-progress-report, 0:28:02") [2](https://www.youtube.com/watch?v=ln-mbzqJxm0&t=2332s "jblow-stream-2021-03-22-crank-session-implementing-bit-intrinsics, 0:38:52")</sup>

Random number intrinsics come in 16-bit, 32-bit and 64-bit forms, with no 8-bit form. The RDPMC instruction is not available to user code. <sup>[1](https://www.youtube.com/watch?v=hjvtzriNlMU&t=13001s "jblow-2019-04-07-compiler-programming-rant-polymorphic-intrinsics, 3:36:41") [2](https://www.youtube.com/watch?v=aWHjd-nHDL8&t=8984s "jblow-2019-04-07-compiler-programming-implementing-16-intrinsics, 2:29:44")</sup>

## Atomic operations

`compare_and_swap` is a compiler intrinsic. A call to it writes the new value only if the current value still matches the old value that was passed in. <sup>[1](https://www.youtube.com/watch?v=keZ6yyVMYL4&t=1966s "jblow-stream-2019-09-04-super-jetlagged-compiler-programming-intrinsic, 0:32:46") [2](https://www.youtube.com/watch?v=hjvtzriNlMU&t=2675s "jblow-2019-04-07-compiler-programming-rant-polymorphic-intrinsics, 0:44:35")</sup>

On the generic path, `compare_and_swap` becomes a call into the compiler runtime, not one instruction. The implementation needs a safety check that limits the polymorphic type to types eight bytes or smaller. <sup>[1](https://www.youtube.com/watch?v=kXGIcqVy5y0&t=18497s "raphael-luba-2023-11-16-jai-compiler-figuring-out-wasm-situation, 5:08:17") [2](https://www.youtube.com/watch?v=hjvtzriNlMU&t=2583s "jblow-2019-04-07-compiler-programming-rant-polymorphic-intrinsics, 0:43:03")</sup>

## Inline assembly

### Blocks

Inline assembly is written with `#asm` directives. Each directive marks a region of assembly code. <sup>[1](https://www.youtube.com/watch?v=jXx1k-AXAEs&t=9971s "raphael-luba-2026-06-17-jai-compiler-bug-smashing-party, 2:46:11") [2](https://www.youtube.com/watch?v=g1uk-8QIqrk&t=5174s "the-audio-programmer-2023-06-15-chowdsp-coding-livestream-14-simd-from, 1:26:14")</sup>

A `#asm` block does not create a new scope, so registers declared inside it are visible in the enclosing scope. Registers declared in one block can be spilled to the stack by the code generator before a later block uses them. For a given block, the compiler produces identical output on every compile. <sup>[1](https://www.youtube.com/watch?v=g1uk-8QIqrk&t=5290s "the-audio-programmer-2023-06-15-chowdsp-coding-livestream-14-simd-from, 1:28:10") [2](https://www.youtube.com/watch?v=g1uk-8QIqrk&t=5296s "the-audio-programmer-2023-06-15-chowdsp-coding-livestream-14-simd-from, 1:28:16") [3](https://www.youtube.com/watch?v=g1uk-8QIqrk&t=5157s "the-audio-programmer-2023-06-15-chowdsp-coding-livestream-14-simd-from, 1:25:57")</sup>

### Registers and constants

The compiler selects machine registers, so source code does not have to name them. Naming a particular register is possible for an instruction that needs one. Constants can be used in `#asm` blocks. <sup>[1](https://www.youtube.com/watch?v=FjJDyIxIC5U&t=4595s "jblow-stream-2022-05-07-late-night-apollo-time, 1:16:35") [2](https://www.youtube.com/watch?v=-RgLfd4PuuM&t=9477s "jblow-stream-value, 2:37:57")</sup>

### Operand sizes

Inside `#asm`, the `?` symbol refers to a higher-level identifier, and that identifier sets the size of an operand or operation. The identifier may name a type, or it may be an integer literal. Its value must be known at compile time. <sup>[1](https://www.youtube.com/watch?v=_buMXq9AKfg&t=3454s "jblow-stream-2025-02-25-compiler-work-cool-inline-assembly-feature-bumxq9akfg, 0:57:34") [2](https://www.youtube.com/watch?v=_buMXq9AKfg&t=3458s "jblow-stream-2025-02-25-compiler-work-cool-inline-assembly-feature-bumxq9akfg, 0:57:38") [3](https://www.youtube.com/watch?v=_buMXq9AKfg&t=3449s "jblow-stream-2025-02-25-compiler-work-cool-inline-assembly-feature-bumxq9akfg, 0:57:29")</sup>

A dot followed by an integer gives an operand its size. The older letter-based suffixes are deprecated but still accepted. The following instruction applies the `.16` size to `popcount`. <sup>[1](https://www.youtube.com/watch?v=_buMXq9AKfg&t=10511s "jblow-stream-2025-02-25-compiler-work-cool-inline-assembly-feature-bumxq9akfg, 2:55:11") [2](https://www.youtube.com/watch?v=OEduaaTHFOI&t=15767s "jblow-stream-2025-02-25-compiler-work-cool-inline-assembly-feature, 4:22:47") [3](https://www.youtube.com/watch?v=_buMXq9AKfg&t=10600s "jblow-stream-2025-02-25-compiler-work-cool-inline-assembly-feature-bumxq9akfg, 2:56:40")</sup>

```jai
popcount.16 result, value
```

### Feature sets

An `#asm` block can be given feature flags after the directive, and the compiler sizes its instructions based on that feature set. Within such a block, `.z` denotes AVX512F whenever the AVX512F flag belongs to the block's feature set. The following directive gives a block the AVX and AVX2 feature flags. <sup>[1](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=13637s "jblow-stream-2021-11-21-changing-laws-universe, 3:47:17") [2](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=13642s "jblow-stream-2021-11-21-changing-laws-universe, 3:47:22")</sup>

```jai
#asm AVX, AVX2 ()
```

### Mnemonics and targets

Mnemonics written in Jai have no V prefix, which conventional assemblers attach to instructions encoded with VEX. The compiler includes a built-in assembler, and that assembler currently supports only x86. An `#asm` block does not work when the target is not x64. <sup>[1](https://www.youtube.com/watch?v=g1uk-8QIqrk&t=5373s "the-audio-programmer-2023-06-15-chowdsp-coding-livestream-14-simd-from, 1:29:33") [2](https://x.com/Jonathan_Blow/status/1871638900554317934 "x-2024-12-24-1871638900554317934") [3](https://www.youtube.com/watch?v=kXGIcqVy5y0&t=5662s "raphael-luba-2023-11-16-jai-compiler-figuring-out-wasm-situation, 1:34:22")</sup>

### Shifts

Shift operations can be expressed with `shrd` in an `#asm` block. The following block implements a shift with a `shrd` instruction. <sup>[1](https://www.youtube.com/watch?v=FjJDyIxIC5U&t=9150s "jblow-stream-2022-05-07-late-night-apollo-time, 2:32:30")</sup>

```jai
#asm {
    mov high:, [p + 8];
    shrd [p + 0], high, x;
```

## SIMD

Operators for SIMD can be implemented on data that a struct holds, through assembly instructions. A platform-specific SIMD intrinsic is meant to correspond to one instruction, and for some of them no exact match exists. Other SIMD intrinsics are meant to pick the most efficient realization for the target processor, not one fixed instruction. <sup>[1](https://www.youtube.com/watch?v=g1uk-8QIqrk&t=137s "the-audio-programmer-2023-06-15-chowdsp-coding-livestream-14-simd-from, 0:02:17") [2](https://www.youtube.com/watch?v=_buMXq9AKfg&t=13058s "jblow-stream-2025-02-25-compiler-work-cool-inline-assembly-feature-bumxq9akfg, 3:37:38") [3](https://www.youtube.com/watch?v=_buMXq9AKfg&t=13072s "jblow-stream-2025-02-25-compiler-work-cool-inline-assembly-feature-bumxq9akfg, 3:37:52")</sup>

SIMD intrinsic implementations must reside inside the compiler. A metaprogram cannot supply them by bulk-importing a header. <sup>[1](https://www.youtube.com/watch?v=Wp9XD5FKZ2c&t=10357s "jblow-2020-12-06-q-programming-language-users, 2:52:37")</sup>

---

Generated from [`docs/language/intrinsics.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/intrinsics.md). Fix the source, not this page.
