[Specification](Specification) › [Foreign code and low-level](Specification#foreign-code-and-low-level) › Intrinsics, atomics and assembly

Compiler intrinsics, atomic operations, SIMD and inline `#asm`.

## Intrinsic procedures

### Declaration

A procedure is bound to an LLVM intrinsic by an `#intrinsic` clause that follows its signature and names the intrinsic in a string literal. The following declaration binds a procedure that takes and returns a `u64` to `llvm.bitreverse.i64`.<sup>[\[1\]](#ref-1)</sup>

```jai
reverse :: (x: u64) -> u64 #intrinsic "llvm.bitreverse.i64";
```

### Calls

A procedure becomes an intrinsic only through an explicit entry in the preload file, and the compiler never replaces an ordinary procedure with an intrinsic on its own. Before it emits code for a call, the compiler tests whether the callee is an intrinsic; such a call follows its own generation path and is routed to a special hook rather than to an ordinary call. The compiler represents such a call with dedicated bytecode instructions rather than a procedure-call instruction. The compiler disallows edits to the code of an intrinsic procedure.<sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

### Argument resolution

An intrinsic call is resolved by the same mechanism that resolves other procedure calls, and it can take named arguments. Operations treated as intrinsics take the form of ordinary procedure calls and may overload with procedures.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

## Bit intrinsics

Each bit intrinsic is polymorphic. The bit scan intrinsics accept only integer and pointer types, and the compiler enforces that restriction internally, because no procedure signature can state it.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Memory intrinsics

The compiler provides basic intrinsics for `memSet` and `memcopy`, along with a built-in `memcomp` intrinsic. It treats `memSet` as an intrinsic and generates that code itself.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

The code produced for `memSet` varies with the backend in use. Jai code does not call `memSet` as a procedure, and `memSet` is intended to have no libc dependency.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

The result of `memcopy` can differ between compile-time execution and execution in a backend. Copies between overlapping ranges are probably incorrect at compile time and in the x64 backend. At compile time these intrinsics rely on compiler-supplied code, which may forward to the C library.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup>

## Hardware intrinsics

Intrinsics exist for instructions specific to a CPU, including atomic operations, and the compiler does not use them as automatic replacements for ordinary code. Intrinsic handling is implemented for Linux and Windows.<sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup>

Random number intrinsics come in 16-bit, 32-bit and 64-bit forms, with no 8-bit form. The RDPMC instruction is not available to user code.<sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

## Atomic operations

`compare_and_swap` is a compiler intrinsic. A call to it writes the new value only if the current value still matches the old value that was passed in.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

On the generic path, `compare_and_swap` becomes a call into the compiler runtime, not one instruction. The implementation needs a safety check that limits the polymorphic type to types eight bytes or smaller.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

## Inline assembly

### Blocks

Inline assembly is written with `#asm` directives. Each directive marks a region of assembly code.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

A `#asm` block does not create a new scope, so registers declared inside it are visible in the enclosing scope. Registers declared in one block can be spilled to the stack by the code generator before a later block uses them. For a given block, the compiler produces identical output on every compile.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

### Registers and constants

The compiler selects machine registers, so source code does not have to name them. Naming a particular register is possible for an instruction that needs one. Constants can be used in `#asm` blocks.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup>

### Operand sizes

Inside `#asm`, the `?` symbol refers to a higher-level identifier, and that identifier sets the size of an operand or operation. The identifier may name a type, or it may be an integer literal. Its value must be known at compile time.<sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup>

A dot followed by an integer gives an operand its size. The older letter-based suffixes are deprecated but still accepted. The following instruction applies the `.16` size to `popcnt`.<sup>[\[39\]](#ref-39)</sup><sup>[\[40\]](#ref-40)</sup><sup>[\[41\]](#ref-41)</sup>

```jai
popcnt.16 result, value
```

### Feature sets

An `#asm` block can be given feature flags after the directive, and the compiler sizes its instructions based on that feature set. Within such a block, `.z` denotes AVX512F whenever the AVX512F flag belongs to the block's feature set. The following directive gives a block the AVX and AVX2 feature flags.<sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup>

```jai
#asm AVX, AVX2 ()
```

### Mnemonics and targets

Mnemonics written in Jai have no V prefix, which conventional assemblers attach to instructions encoded with VEX. The compiler includes a built-in assembler, and that assembler currently supports only x86. An `#asm` block does not work when the target is not x64.<sup>[\[44\]](#ref-44)</sup><sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup>

### Shifts

Shift operations can be expressed with `shrd` in an `#asm` block. The following block implements a shift with a `shrd` instruction.<sup>[\[47\]](#ref-47)</sup>

```jai
#asm {
    mov high:, [p + 8];
    shrd [p + 0], high, x;
```

## SIMD

Operators for SIMD can be implemented on data that a struct holds, through assembly instructions. A platform-specific SIMD intrinsic is meant to correspond to one instruction, and for some of them no exact match exists. Other SIMD intrinsics are meant to pick the most efficient realization for the target processor, not one fixed instruction.<sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup><sup>[\[50\]](#ref-50)</sup>

SIMD intrinsic implementations must reside inside the compiler. A metaprogram cannot supply them by bulk-importing a header.<sup>[\[51\]](#ref-51)</sup>

## See also

- [Foreign procedures and C calls](Specification-Foreign-procedures-and-C-calls)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Jai compiler: figuring out the WASM situation. (Raphael Luba, 2023), at 2:15:59](https://www.youtube.com/watch?v=kXGIcqVy5y0&t=8159s)
2. <a id="ref-2"></a>[Compiler Programming: Intrinsics for memcpy, memset, memcmp (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:08:18](https://www.youtube.com/watch?v=vP-LLj8Q6xA&t=498s)
3. <a id="ref-3"></a>[Compiler Programming: Intrinsics for memcpy, memset, memcmp (Jonathan Blow, 2019), at 0:30:50](https://www.youtube.com/watch?v=KCWVusIztlY&t=1850s)
4. <a id="ref-4"></a>[Compiler Programming: Intrinsics for memcpy, memset, memcmp (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:04:37](https://www.youtube.com/watch?v=vP-LLj8Q6xA&t=11077s)
5. <a id="ref-5"></a>[Compiler Programming: Intrinsics for memcpy, memset, memcmp (Jonathan Blow, 2019), at 0:43:43](https://www.youtube.com/watch?v=KCWVusIztlY&t=2623s)
6. <a id="ref-6"></a>[Compiler Programming: Intrinsics for memcpy, memset, memcmp (Jonathan Blow, 2019), at 0:31:43](https://www.youtube.com/watch?v=KCWVusIztlY&t=1903s)
7. <a id="ref-7"></a>[Compiler Programming: Intrinsics for memcpy, memset, memcmp (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:04:25](https://www.youtube.com/watch?v=vP-LLj8Q6xA&t=11065s)
8. <a id="ref-8"></a>[Compiler Programming: Intrinsics for memcpy, memset, memcmp (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:04:33](https://www.youtube.com/watch?v=vP-LLj8Q6xA&t=11073s)
9. <a id="ref-9"></a>[Compiler Programming: Intrinsics for memcpy, memset, memcmp (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:10:41](https://www.youtube.com/watch?v=vP-LLj8Q6xA&t=641s)
10. <a id="ref-10"></a>[Crank Session: Implementing Bit Intrinsics (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:27:02](https://www.youtube.com/watch?v=ln-mbzqJxm0&t=8822s)
11. <a id="ref-11"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:02:03](https://www.youtube.com/watch?v=6caP-hXX0tU&t=123s)
12. <a id="ref-12"></a>[Compiler Programming: Intrinsics for memcpy, memset, memcmp (UNOFFICIAL Jonathan Blow stream archive, 2019), at 3:04:10](https://www.youtube.com/watch?v=vP-LLj8Q6xA&t=11050s)
13. <a id="ref-13"></a>[Late Night Compiler Fixprovements (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:39:08](https://www.youtube.com/watch?v=nnEyR5DleQs&t=5948s)
14. <a id="ref-14"></a>[Compiler Q\&A, September 2024 (UNOFFICIAL Jonathan Blow stream archive, 2024), at 2:31:03](https://www.youtube.com/watch?v=FljsIkD3f3I&t=9063s)
15. <a id="ref-15"></a>[Compiler Pro Gramming: Pipeline Cleanup Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:13:06](https://www.youtube.com/watch?v=B_qyPi2UygA&t=4386s)
16. <a id="ref-16"></a>[Compiler Pro Gramming: Pipeline Cleanup Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:13:13](https://www.youtube.com/watch?v=B_qyPi2UygA&t=4393s)
17. <a id="ref-17"></a>[Compiler Q\&A, September 2024 (UNOFFICIAL Jonathan Blow stream archive, 2024), at 2:31:14](https://www.youtube.com/watch?v=FljsIkD3f3I&t=9074s)
18. <a id="ref-18"></a>[Compiler Beta Q\&A plus chai ice cream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:20:05](https://www.youtube.com/watch?v=Z8Ay9gse6AA&t=1205s)
19. <a id="ref-19"></a>[Compiler Beta Q\&A, March 4, 2023 (Jonathan Blow, 2023), at 0:10:18](https://www.youtube.com/watch?v=pg_Wk2GBZDw&t=618s)
20. <a id="ref-20"></a>[Compiler Programming: Intrinsics for memcpy, memset, memcmp (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:12:35](https://www.youtube.com/watch?v=vP-LLj8Q6xA&t=755s)
21. <a id="ref-21"></a>[Compiler Progress Report (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:28:02](https://www.youtube.com/watch?v=1b6dWlmc6pA&t=1682s)
22. <a id="ref-22"></a>[Crank Session: Implementing Bit Intrinsics (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:38:52](https://www.youtube.com/watch?v=ln-mbzqJxm0&t=2332s)
23. <a id="ref-23"></a>[Compiler Programming: Rant, Polymorphic Intrinsics, Implementing 16 Intrinsics (part 1) (Jonathan Blow, 2019), at 3:36:41](https://www.youtube.com/watch?v=hjvtzriNlMU&t=13001s)
24. <a id="ref-24"></a>[Compiler Programming: Implementing 16 Intrinsics (part 2) (Jonathan Blow, 2019), at 2:29:44](https://www.youtube.com/watch?v=aWHjd-nHDL8&t=8984s)
25. <a id="ref-25"></a>[Super Jetlagged Compiler Programming: Intrinsic for compare and swap. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:32:46](https://www.youtube.com/watch?v=keZ6yyVMYL4&t=1966s)
26. <a id="ref-26"></a>[Compiler Programming: Rant, Polymorphic Intrinsics, Implementing 16 Intrinsics (part 1) (Jonathan Blow, 2019), at 0:44:35](https://www.youtube.com/watch?v=hjvtzriNlMU&t=2675s)
27. <a id="ref-27"></a>[Jai compiler: figuring out the WASM situation. (Raphael Luba, 2023), at 5:08:17](https://www.youtube.com/watch?v=kXGIcqVy5y0&t=18497s)
28. <a id="ref-28"></a>[Compiler Programming: Rant, Polymorphic Intrinsics, Implementing 16 Intrinsics (part 1) (Jonathan Blow, 2019), at 0:43:03](https://www.youtube.com/watch?v=hjvtzriNlMU&t=2583s)
29. <a id="ref-29"></a>[Jai compiler bug smashing party! 🐞🔨 (Raphael Luba, 2026), at 2:46:11](https://www.youtube.com/watch?v=jXx1k-AXAEs&t=9971s)
30. <a id="ref-30"></a>[ChowDSP Coding Livestream #14 (SIMD from Scratch in Jai) (The Audio Programmer, 2023), at 1:26:14](https://www.youtube.com/watch?v=g1uk-8QIqrk&t=5174s)
31. <a id="ref-31"></a>[ChowDSP Coding Livestream #14 (SIMD from Scratch in Jai) (The Audio Programmer, 2023), at 1:28:10](https://www.youtube.com/watch?v=g1uk-8QIqrk&t=5290s)
32. <a id="ref-32"></a>[ChowDSP Coding Livestream #14 (SIMD from Scratch in Jai) (The Audio Programmer, 2023), at 1:28:16](https://www.youtube.com/watch?v=g1uk-8QIqrk&t=5296s)
33. <a id="ref-33"></a>[ChowDSP Coding Livestream #14 (SIMD from Scratch in Jai) (The Audio Programmer, 2023), at 1:25:57](https://www.youtube.com/watch?v=g1uk-8QIqrk&t=5157s)
34. <a id="ref-34"></a>[Late Night Apollo Time (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:16:35](https://www.youtube.com/watch?v=FjJDyIxIC5U&t=4595s)
35. <a id="ref-35"></a>[Value. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:37:57](https://www.youtube.com/watch?v=-RgLfd4PuuM&t=9477s)
36. <a id="ref-36"></a>[Compiler Work: Cool inline assembly feature... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:57:34](https://www.youtube.com/watch?v=_buMXq9AKfg&t=3454s)
37. <a id="ref-37"></a>[Compiler Work: Cool inline assembly feature... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:57:38](https://www.youtube.com/watch?v=_buMXq9AKfg&t=3458s)
38. <a id="ref-38"></a>[Compiler Work: Cool inline assembly feature... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 0:57:29](https://www.youtube.com/watch?v=_buMXq9AKfg&t=3449s)
39. <a id="ref-39"></a>[Compiler Work: Cool inline assembly feature... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:55:11](https://www.youtube.com/watch?v=_buMXq9AKfg&t=10511s)
40. <a id="ref-40"></a>[Compiler Work: Cool inline assembly feature... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 4:22:47](https://www.youtube.com/watch?v=OEduaaTHFOI&t=15767s)
41. <a id="ref-41"></a>[Compiler Work: Cool inline assembly feature... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 2:56:40](https://www.youtube.com/watch?v=_buMXq9AKfg&t=10600s)
42. <a id="ref-42"></a>[Changing the laws of the universe. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:47:17](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=13637s)
43. <a id="ref-43"></a>[Changing the laws of the universe. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 3:47:22](https://www.youtube.com/watch?v=6n5OiGuBm2U&t=13642s)
44. <a id="ref-44"></a>[ChowDSP Coding Livestream #14 (SIMD from Scratch in Jai) (The Audio Programmer, 2023), at 1:29:33](https://www.youtube.com/watch?v=g1uk-8QIqrk&t=5373s)
45. <a id="ref-45"></a>[Jonathan Blow posts 187163 (Jonathan\_Blow, 2024)](https://x.com/Jonathan_Blow/status/1871638900554317934)
46. <a id="ref-46"></a>[Jai compiler: figuring out the WASM situation. (Raphael Luba, 2023), at 1:34:22](https://www.youtube.com/watch?v=kXGIcqVy5y0&t=5662s)
47. <a id="ref-47"></a>[Late Night Apollo Time (UNOFFICIAL Jonathan Blow stream archive, 2022), at 2:32:30](https://www.youtube.com/watch?v=FjJDyIxIC5U&t=9150s)
48. <a id="ref-48"></a>[ChowDSP Coding Livestream #14 (SIMD from Scratch in Jai) (The Audio Programmer, 2023), at 0:02:17](https://www.youtube.com/watch?v=g1uk-8QIqrk&t=137s)
49. <a id="ref-49"></a>[Compiler Work: Cool inline assembly feature... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 3:37:38](https://www.youtube.com/watch?v=_buMXq9AKfg&t=13058s)
50. <a id="ref-50"></a>[Compiler Work: Cool inline assembly feature... (UNOFFICIAL Jonathan Blow stream archive, 2025), at 3:37:52](https://www.youtube.com/watch?v=_buMXq9AKfg&t=13072s)
51. <a id="ref-51"></a>[Q\&A with Programming Language Beta Users (Jonathan Blow, 2020), at 2:52:37](https://www.youtube.com/watch?v=Wp9XD5FKZ2c&t=10357s)

---

Source: [`docs/spec/foreign/intrinsics.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/foreign/intrinsics.md), published with its references linked.
