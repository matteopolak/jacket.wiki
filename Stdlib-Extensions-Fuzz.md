# Extensions/Fuzz

> **API reference:** [Extensions/Fuzz on the docs site](https://jacket.matteopolak.com/api/Extensions/Fuzz) has every declaration with its signature, examples and source link.

Builds random arguments from a type's layout and runs fuzz cases over them. `gen` makes a value
from a seeded `Rng`, favouring the edge cases that tend to break code (zero, minimum and
maximum integers, NaN, empty and malformed strings). `run_cases` drives a table of `Case`s from
the command line, and `run_engine` hands them to libFuzzer.

```jai
r: Rng;
rng_seed(*r, 7);
first := copy_string(gen(*r, string));
case_end(*r);

rng_seed(*r, 7);
again := gen(*r, string);
assert(first == again);
case_end(*r);
```

## Import

```jai
#import "Extensions/Fuzz";
```

## Types

| Name | Summary |
| --- | --- |
| `Case` | One fuzzed procedure: its name for `--only` and the output, and the call to make with a seeded `Rng`. |
| `Rng` | A deterministic random source, plus the allocations made while filling values. |

## Procedures

| Name | Summary |
| --- | --- |
| `alphabet_byte` | A random byte from a mix of letters, digits and number-ish characters. |
| `below` | Uniform in [0, n); 0 when n <= 0. |
| `can_fill` | Whether `fill` can produce this type. |
| `case_alloc` | Memory that lives until `case_end`; zeroed, so strings are NUL terminated. |
| `case_end` | Frees what the case allocated and resets temporary storage. |
| `chance` | True about one time in `one_in`. |
| `fill` | Writes a random value of the type `info` describes at `dst`; `gen` is the typed wrapper. |
| `fill_array` | A fixed array's elements, or a view over generated elements. |
| `fill_enum` | An enum value: usually a member, sometimes one no member names. |
| `fill_pointer` | Null, or a pointer to a freshly generated pointee when the `Rng` allows pointers. |
| `float_bits` | The bit pattern of a random float, favouring zero, NaN, infinities and the extremes. |
| `gen` | A random `T`: integers, floats, bools, strings, enums, fixed and slice arrays, structs of those, and pointers when `r.pointers` is set. |
| `gen_length` | Mostly short, sometimes empty, sometimes as long as allowed. |
| `gen_string` | Strings mix well-formed text with the malformed byte runs decoders must reject. |
| `has_pointer` | Whether a value of this type contains a pointer, which targets must opt into. |
| `integer_bits` | Boundary values come up often because bugs cluster at them. |
| `next` | The next 64 random bits. |
| `put_code_point` | Writes `code` at `dst` as UTF-8 and returns the byte count. |
| `put_malformed` | Writes one malformed sequence of at most four bytes and returns its length. |
| `random_code_point` | A random Unicode scalar value. |
| `rng_seed` | Starts the sequence for `seed`. |
| `run_cases` | Arguments (after `--`): --seed N, --count N (seeds per case), --only NAME, --max-len N, --list. |
| `run_engine` | Coverage-guided mode. |
| `special_byte` | A byte that tends to matter to parsers: whitespace, quotes, separators and punctuation. |
| `store_bits` | Writes the low `size` bytes of `bits` at `dst`, little endian. |
| `take` | The next `bytes` (1 to 8) bytes of the input, or the low bytes of the next seeded value. |

---

Generated from [`stdlib/Extensions/Fuzz/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Fuzz/module.jai) and its doc comments. Fix the source, not this page.
