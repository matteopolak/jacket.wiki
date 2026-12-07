# Machine_X64

> **API reference:** [Machine_X64 on the docs site](https://jacket.matteopolak.com/api/Machine_X64) has every declaration with its signature, examples and source link.

Queries and controls x86-64 CPU features, and wraps the processor's timing, random-number, prefetch and
fence instructions.

- `get_cpu_info` reads the running CPU's vendor and feature bits into a `Cpu_X86`; `check_feature` tests one `x86_Feature_Flag`.
- `get_machine_options_x86` gives the feature words of a build-options struct, which `enable_feature` edits.
- `rdtsc`, `rdtscp`, `rdrand` and `rdseed` read hardware counters and random sources.
- `prefetch`, `pause` and `mfence` are cache and ordering hints.

The instruction wrappers are `#expand` procedures that assemble inline and are only valid when compiling
for x64. `prefetch` and `pause` compile to nothing on other CPUs, and `get_cpu_info` reports no features
there.

## Import

```jai
#import "Machine_X64";
```

## Types

| Name | Summary |
| --- | --- |
| `Cpu_X86` | The vendor and feature bits of a CPU, as filled in by `get_cpu_info`. |
| `Prefetch_Hint` | Selects the cache level for `prefetch`. |
| `x86_Feature_Flag` | Identifies one CPU feature bit. |
| `x86_Feature_Leaf` | Names a `cpuid` leaf whose output register is stored as one 32-bit word of a feature array. |
| `x86_Vendor` | The CPU manufacturer reported by `cpuid`; `UNKNOWN` covers any other vendor string. |

## Procedures

| Name | Summary |
| --- | --- |
| `check_feature` | Returns whether `flag` is set in `leaves`. |
| `enable_feature` | Sets the bit for `flag` in `leaves`. |
| `get_cpu_info` | Queries the running CPU with `cpuid` and returns its vendor and feature words. |
| `get_machine_options_x86` | Returns the x64 machine options stored inside `build_options.machine_options`, so features can be edited in place. |
| `mfence` | Executes `mfence`: all earlier loads and stores become globally visible before any later load or store. |
| `pause` | Tells the CPU this is a spin-wait loop. |
| `prefetch` | Hints the CPU to load the cache line at `pointer` into the cache level `hint` names. |
| `rdrand` | Each wrapper makes exactly one hardware attempt and returns its carry flag. |
| `rdseed` | Executes `rdseed` once and returns the carry flag as `success` with the 64-bit sample as `value`. |
| `rdtsc` | Reads the time-stamp counter with `rdtsc`. |
| `rdtscp` | Reads the time-stamp counter and the `IA32_TSC_AUX` register with `rdtscp`, returning the counter as `timestamp` and the register as `msr`. |

---

Generated from [`stdlib/Machine_X64/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Machine_X64/module.jai) and its doc comments. Fix the source, not this page.
