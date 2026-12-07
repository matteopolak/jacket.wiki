# PCG

> **API reference:** [PCG on the docs site](https://jacket.matteopolak.com/api/PCG) has every declaration with its signature, examples and source link.

A small 32-bit-output permuted congruential generator (XSH-RR) over a 64-bit state.

Each procedure comes in two forms: one that takes the state as a `*u64` you own, and one without a state
that uses a single module-global `u64`. The global is shared by every thread and is not locked, so use
your own state when more than one thread draws. The global starts at a fixed value, so an unseeded program
sees the same numbers every run. The generator is not suitable for cryptography.

```jai
state: u64;
random_seed(*state, 1);
roll := random_get_within_bound(*state, 6) + 1;
assert(roll >= 1 && roll <= 6);
```

## Import

```jai
#import "PCG";
```

## Procedures

| Name | Summary |
| --- | --- |
| `random_get` | The next 32 random bits, advancing the state. |
| `random_get_within_bound` | A value in `[0, bound)` without modulo bias, drawn by rejecting the few low outputs that would make some results likelier. |
| `random_get_within_range` | A `float` between `min` and `max`, interpolated from a random draw. |
| `random_seed` | Starts the generator from `new_seed`: the state becomes `seed * 6364136223846793005 + 1442695040888963407` (wrapping), so the first draw comes from that value. |

---

Generated from [`stdlib/PCG/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/PCG/module.jai) and its doc comments. Fix the source, not this page.
