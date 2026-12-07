# Bit_Array

> **API reference:** [Bit_Array on the docs site](https://jacket.matteopolak.com/api/Bit_Array) has every declaration with its signature, examples and source link.

A fixed-length sequence of bits packed into words.

```jai
seen := make_bit_array(100);
defer deinit(*seen);
seen[42] = true;
assert(seen[42] && !seen[43]);
```

## Import

```jai
#import "Bit_Array";
```

## Types

| Name | Summary |
| --- | --- |
| `Bit_Array` | A fixed-length sequence of bits packed into 64-bit words; `count` is the number of bits. |

## Procedures

| Name | Summary |
| --- | --- |
| `clear_all_bits` | Clears every bit, including the padding bits of the last word. |
| `clear_bit` | Clears bit `i`. |
| `deinit` | Frees the words and leaves the array empty (`count` is zero). |
| `for_expansion` | Lets a `Bit_Array` be used in a `for` loop over all its bits, in order: `it` is the bit and `it_index` its position. |
| `init_bit_array` | Sets up `array` to hold `count` bits, all cleared, replacing whatever it was. |
| `make_bit_array` | A new `Bit_Array` of `count` cleared bits. |
| `operator[]` | Returns bit `i`. |
| `operator[]=` | Sets bit `i` to `value`. |
| `set_all_bits` | Sets every bit, including the padding bits of the last word, so `slots` holds all ones. |
| `set_bit` | Sets bit `i`; `bits[i]` reads it back. |
| `set_bit_to` | Sets bit `i` when `value` is `true` and clears it otherwise; this is what `bits[i] = value` does. |
| `toggle_all_bits` | Flips every bit, including the padding bits of the last word. |
| `toggle_bit` | Flips bit `i`. |

The docs site also lists 2 declarations that have no description.

---

Generated from [`stdlib/Bit_Array/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Bit_Array/module.jai) and its doc comments. Fix the source, not this page.
