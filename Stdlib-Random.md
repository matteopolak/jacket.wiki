# Random

> **API reference:** [Random on the docs site](https://jacket.matteopolak.com/api/Random) has every declaration with its signature, examples and source link.

A fast 128-bit multiplicative generator for non-cryptographic random numbers.

Every procedure comes in two forms: one that takes a `*Random_State` of your own and one without a state
that uses `context.mcg_state` (the module adds that field to the context, so each thread and each context
copy has its own stream). The sequence is fully determined by the seed. A context that is never seeded
starts from the same state every run, so seed from the clock when runs should differ. Nothing here is
suitable for cryptography, and a state must not be shared between threads without a lock.

```jai
state: Random_State;
random_seed(*state, cast(u64) 2024);
roll := random_get(*state) % 6 + 1;
assert(roll >= 1 && roll <= 6);

chance := random_get_zero_to_one_open(*state);
assert(chance >= 0 && chance < 1);
```

## Import

```jai
#import "Random";
```

## Types

| Name | Summary |
| --- | --- |
| `Random_State` | The generator's 128-bit state, as two halves. |
| `Some_Big_Time_Value` | What `random_seed` accepts for a seed from the clock: any struct with a `u64` named `low` and an `s64` named `high`, such as an `Apollo_Time`. |

## Procedures

| Name | Summary |
| --- | --- |
| `random_get` | The next 64 random bits, advancing the state. |
| `random_get_within_range` | A `float` between `min` and `max`, both ends possible, computed as `min + (max - min) * r` and clamped back into the range if rounding strays. |
| `random_get_zero_to_one` | A `float` in `[0, 1]`, both ends possible, from 24 random bits divided by `2^24 - 1`. |
| `random_get_zero_to_one_new` | A `float64` in `[0, 1)` from all 64 random bits, rounding down to the largest value below 1 when the division would round up to 1. |
| `random_get_zero_to_one_open` | A `float` in `[0, 1)`: 24 random bits divided by `2^24`, so `1` never occurs. |
| `random_get_zero_to_one_open_new` | A `float64` in `[0, 1)` built from 53 random bits, so every multiple of `2^-53` is equally likely. |
| `random_seed` | Starts the generator from `new_seed`. |

---

Generated from [`stdlib/Random/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Random/module.jai) and its doc comments. Fix the source, not this page.
