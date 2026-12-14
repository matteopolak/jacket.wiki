# Sort

> **API reference:** [Sort on the docs site](https://jacket.matteopolak.com/api/Sort) has every declaration with its signature, examples and source link.

In-place sorting of arrays by a comparator or a key, and ready-made comparators.

```jai
words := string.["pear", "fig", "apple"];
quick_sort(words, compare_strings);
assert(words[0] == "apple" && words[2] == "pear");

lengths := int.[3, 1, 2];
quick_sort(lengths, (a: int, b: int) -> int {
    return b - a;
}); // largest first
assert(lengths[0] == 3);
```

## Import

```jai
#import "Sort";
```

## Procedures

| Name | Summary |
| --- | --- |
| `bubble_sort` | Sorts `array` in place with repeated passes that swap neighbours, and returns it. |
| `compare_floats` | A three-way comparator for `quick_sort` and `intro_sort`: `-1`, `0` or `1` for `a < b`, a tie and `a > b`. |
| `compare_strings` | A three-way comparator for strings, `-1`, `0` or `1`, comparing bytes in order, so UTF-8 text sorts by code point and upper case comes before lower case. |
| `insertion_sort` | Sorts an array view in place by insertion with a three-way comparator. |
| `intro_sort` | The introsort that `quick_sort` uses, and the insertion sort it finishes short ranges with; see IntroSort. |
| `quick_sort` | Sorts an array in place and returns the same view, so calls can be chained. |

---

Generated from [`stdlib/Sort/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Sort/module.jai) and its doc comments.
