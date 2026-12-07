# Atomics

> **API reference:** [Atomics on the docs site](https://jacket.matteopolak.com/api/Atomics) has every declaration with its signature, examples and source link.

Lock-free reads and updates of a shared integer, pointer or bool.

- `atomic_add`, `atomic_increment` and `atomic_decrement` for counters.
- `atomic_and`, `atomic_or`, `atomic_xor` and `atomic_bit_test_and_set` for flag words.
- `atomic_read`, `atomic_write` and `atomic_swap` for plain loads, stores and exchanges.

Targets must be 1, 2, 4 or 8 bytes and naturally aligned. `compare_and_swap` is built into the language.

```jai
counter: s64;
before := atomic_add(*counter, 5);
assert(before == 0 && counter == 5);
```

## Import

```jai
#import "Atomics";
```

## Procedures

| Name | Summary |
| --- | --- |
| `atomic_add` | Adds `to_add` to `*dest` and returns the value `*dest` held before. |
| `atomic_and` | Sets `*dest` to `*dest & value`. |
| `atomic_bit_test_and_set` | Sets bit `i` of `*dest` and returns whether it was already set. |
| `atomic_decrement` | Subtracts one from `*dest`. |
| `atomic_increment` | Adds one to `*dest`. |
| `atomic_or` | Sets `*dest` to `*dest \| value`. |
| `atomic_read` | Returns the value at `pointer`. |
| `atomic_swap` | Stores `value` in `dest` and returns what was there before. |
| `atomic_write` | Stores `value` at `pointer`. |
| `atomic_xor` | Sets `*dest` to `*dest ^ value`. |
| `IsAtomicScalar` | True when `T` is a 1, 2, 4 or 8 byte integer, bool, float, pointer, enum or procedure, the types the atomic procedures accept. |

---

Generated from [`stdlib/Atomics/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Atomics/module.jai) and its doc comments. Fix the source, not this page.
