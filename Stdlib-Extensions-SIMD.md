# Extensions/SIMD

> **API reference:** [Extensions/SIMD on the docs site](https://jacket.matteopolak.com/api/Extensions/SIMD) has every declaration with its signature, examples and source link.

Portable fixed-width vectors.

```jai
SIMD :: #import "Extensions/SIMD";
using SIMD;

text := "hello, wide world!";

// Where is the first space in these 16 bytes?
chunk := load(u8x16, text);
spaces := eq(chunk, #char " ");
assert(any(spaces) && first_true(spaces) == 6);
```

A Vector(T, N) is N lanes of T, at most 64 bytes. Every operation works lane by lane, and its
result is the same on every target: the interpreter, x86-64, arm64 and wasm. Compiled with
optimization, the operations become the target's vector instructions, and the interpreter runs an
operation written as one loop over the lanes as a single step. Integer arithmetic wraps.
Comparisons give a Mask, which selects lanes, reduces to a bool, or becomes a bit per lane.

## Import

```jai
#import "Extensions/SIMD";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `VECTOR_BYTES` | `16` | The vector width code should aim for when it can choose: 16 bytes is SSE2, NEON and wasm simd128, the widest every target of those has. Set 32 when building for AVX2. |

## Types

| Name | Summary |
| --- | --- |
| `Cpu_Features` | Which vector instruction sets the processor has, from `cpu_features`. |
| `f32x4` | A vector of 4 `float32` lanes. |
| `f32x8` | A vector of 8 `float32` lanes. |
| `f64x2` | A vector of 2 `float64` lanes. |
| `f64x4` | A vector of 4 `float64` lanes. |
| `s16x16` | A vector of 16 `s16` lanes. |
| `s16x8` | A vector of 8 `s16` lanes. |
| `s32x4` | A vector of 4 `s32` lanes. |
| `s32x8` | A vector of 8 `s32` lanes. |
| `s64x2` | A vector of 2 `s64` lanes. |
| `s64x4` | A vector of 4 `s64` lanes. |
| `s8x16` | A vector of 16 `s8` lanes. |
| `s8x32` | A vector of 32 `s8` lanes. |
| `u16x16` | A vector of 16 `u16` lanes. |
| `u16x8` | A vector of 8 `u16` lanes. |
| `u32x4` | A vector of 4 `u32` lanes. |
| `u32x8` | A vector of 8 `u32` lanes. |
| `u64x2` | A vector of 2 `u64` lanes. |
| `u64x4` | A vector of 4 `u64` lanes. |
| `u8x16` | A vector of 16 `u8` lanes. |
| `u8x32` | A vector of 32 `u8` lanes. |
| `u8x64` | A vector of 64 `u8` lanes. |
| `Vector_Tier` | The best vector instruction set a processor has, in the order code is picked: each tier has everything below it. |

## Procedures

| Name | Summary |
| --- | --- |
| `abs` | The absolute value of each lane: for floats the lane with its sign bit cleared, so -0 gives +0. |
| `all` | Whether every lane is set. |
| `any` | Whether at least one lane is set. |
| `best_vector_tier` | The best tier the processor offers. |
| `bit_count` | Bits of a u64, for the masks above. |
| `bitcast` | The same bytes seen as another vector type of the same size. |
| `can_call_arm_sha2` | Whether the arm SHA-1 and SHA-256 procedures (`sha1c`, `sha256h`, ...) are safe to call: always where they compute with ordinary operations, and on arm64 where the processor has them. |
| `can_call_arm_sha512` | Whether the arm SHA-512 procedures (`sha512h`, ...) are safe to call: always where they compute with ordinary operations, and on arm64 where the processor has them. |
| `can_call_x86_sha` | Whether the x86 SHA procedures (`sha1rnds4`, `sha256rnds2`, ...) are safe to call: always where they compute with ordinary operations (compile-time execution, arm64 and other architectures), and on... |
| `combine` | `low` then `high`, as one vector of twice the lanes. |
| `convert` | Each lane converted with a cast: floats to integers truncate toward zero, integers to narrower integers keep the low bits. |
| `count_true` | How many lanes are set. |
| `cpu_features` | What the processor has, less whatever limit_vector_tier took away. |
| `eq` | Comparisons, each giving a Mask. |
| `first_true` | The lowest set lane, or -1 if none is. |
| `ge` | Lanes where `a >= b`. |
| `gt` | Lanes where `a > b`. |
| `high_half` | The last N / 2 lanes. |
| `indices` | Lane i holds i. |
| `last_true` | The highest set lane, or -1 if none is. |
| `le` | Lanes where `a <= b`. |
| `leading_zeros` | The number of 0 bits above the highest 1 bit; 64 for 0. |
| `limit_vector_tier` | Pretend the processor has nothing above `tier`: for tests and for comparing versions on one machine. |
| `load` | V.N values starting at `source`, which needs no particular alignment. |
| `load_partial` | The first `count` lanes from `source` (0 <= count <= V.N), the rest `fill`. |
| `lookup` | A byte table lookup: lane i is table[indices[i]] when that index is below 16, else 0. |
| `low_half` | The first N / 2 lanes; `combine` puts the halves back together. |
| `lt` | Lanes where `a < b`. |
| `mask_from_bits` | A mask whose lane i is set where bit i of `bits` is. |
| `max` | The larger of `a` and `b` in each lane. |
| `min` | The smaller of `a` and `b` in each lane. |
| `ne` | Lanes where `a != b`, including every NaN lane. |
| `none` | Whether no lane is set. |
| `operator&` | Bitwise operations, on integer lanes. |
| `operator*` | `a * b` per lane; integer lanes keep the low bits. |
| `operator+` | Arithmetic. |
| `operator-` | `a - b` per lane; integer lanes wrap. |
| `operator/` | Integer division by a zero lane is an error, as for scalars. |
| `operator<<` | Each lane shifted by `count` bits, which must be less than the lane's width. >> keeps the sign of signed lanes. |
| `operator>>` | Each lane shifted right by `count` bits, wrapped at the lane width; signed lanes keep their sign. |
| `operator[]` | Lane `index`. |
| `operator[]=` | Sets lane `index` to `value`. |
| `operator^` | Bitwise exclusive or of each pair of integer lanes. |
| `operator|` | Bitwise or of each pair of integer lanes. |
| `operator~` | Each integer lane with every bit flipped. |
| `pick_target` | The best version the processor can run: the highest tier with a version given, else `baseline`. |
| `reduce_add` | Reductions: all lanes combined into one value. |
| `reduce_and` | Every integer lane combined with `&`. |
| `reduce_max` | The largest lane. |
| `reduce_min` | The smallest lane. |
| `reduce_or` | Every integer lane combined with `\|`. |
| `reduce_xor` | Every integer lane combined with `^`. |
| `reverse` | The lanes in the opposite order. |
| `saturating_add` | a + b per lane, clamped to T's range instead of wrapping. |
| `saturating_sub` | a - b per lane, clamped to T's range instead of wrapping. |
| `select` | Lane i from `a` where the mask is set, from `b` where it isn't. |
| `sha1c` | Four SHA-1 rounds with the choose function (`sha1c`): `abcd` is the state (lane 0 is A), `e` the fifth state word and `wk` four schedule words plus constants. |
| `sha1h` | `sha1h`: `x` rotated left by 30, the E of the next four SHA-1 rounds. |
| `sha1m` | Four SHA-1 rounds with the majority function (`sha1m`); see `sha1c`. |
| `sha1msg1` | `sha1msg1`, the first step of the SHA-1 message schedule. |
| `sha1msg2` | `sha1msg2`, the last step of the SHA-1 message schedule: each word of `x` xor the word of `y` after it (the last one uses the first result), rotated left by one. |
| `sha1nexte` | `sha1nexte`: adds `a` rotated left by 30 (the E of the next four rounds) to the top lane of `words`, and keeps its other lanes. |
| `sha1p` | Four SHA-1 rounds with the parity function (`sha1p`); see `sha1c`. |
| `sha1rnds4` | Four SHA-1 rounds (`sha1rnds4`). |
| `sha1su0` | `sha1su0`, the first step of the SHA-1 message schedule: the four words of `w0_3` xor the words two places on, taken from `w4_7` and `w8_11`. |
| `sha1su1` | `sha1su1`, the last step of the SHA-1 message schedule: the four new words from `tw0_3` (the result of `sha1su0`) and `w12_15`. |
| `sha256h` | Four SHA-256 rounds (`sha256h`): `abcd` and `efgh` are the two halves of the state (lane 0 is A and E) and `wk` four schedule words plus constants. |
| `sha256h2` | Four SHA-256 rounds (`sha256h2`): the new `efgh`; see `sha256h`. |
| `sha256msg1` | `sha256msg1`: adds the small sigma of the next word to each word of `w`; the word above lane 3 comes from lane 0 of `v`. |
| `sha256msg2` | `sha256msg2`, the last step of the SHA-256 message schedule: `x` plus the small sigma of two earlier words taken from `y`, then of the two words that gives. |
| `sha256rnds2` | Two SHA-256 rounds (`sha256rnds2`). |
| `sha256su0` | `sha256su0`, the first step of the SHA-256 message schedule: `w0_3` plus the small sigma of the words one place on, the last one taken from `w4_7`. |
| `sha256su1` | `sha256su1`, the last step of the SHA-256 message schedule: the four new words from `tw0_3` (the result of `sha256su0`), `w8_11` and `w12_15`. |
| `sha512h` | Two SHA-512 rounds (`sha512h`). |
| `sha512h2` | Two SHA-512 rounds (`sha512h2`): from the result `t` of `sha512h`, `x` as `[c, d]` and `y` as `[a, b]`, the new `[a, b]` after the two rounds; see `sha512h`. |
| `sha512su0` | `sha512su0`, the first step of the SHA-512 message schedule: `w0_1` plus the small sigma of the words one place on, the last one taken from `w2_3`. |
| `sha512su1` | `sha512su1`, the last step of the SHA-512 message schedule: `s01_02` (the result of `sha512su0`) plus the small sigma of `w14_15` plus `w9_10`. |
| `shuffle` | Lane i is a[order[i]]. |
| `splat` | Every lane set to `value`. |
| `sqrt` | The square root of each float lane; a negative lane gives NaN. |
| `store` | Writes the N lanes to `dest`, which needs no particular alignment. |
| `to_bits` | Bit i set where lane i is set. |
| `trailing_zeros` | The number of 0 bits below the lowest 1 bit; 64 for 0. |
| `window` | N lanes of a followed by b, starting at lane `start`: window(a, b, 0) is a, window(a, b, N) is b. |

---

Generated from [`stdlib/Extensions/SIMD/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/SIMD/module.jai) and its doc comments.
