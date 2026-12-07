# IntroSort

> **API reference:** [IntroSort on the docs site](https://jacket.matteopolak.com/api/IntroSort) has every declaration with its signature, examples and source link.

The comparator sorts that Sort is built from, for callers that want a specific algorithm:
`intro_sort` for general use, `insertion_sort` for short or nearly sorted arrays.

```jai
values := int.[5, 2, 9, 1];
intro_sort(values, (a: int, b: int) -> int {
    return a - b;
});
assert(values[0] == 1 && values[3] == 9);
```

## Import

```jai
#import "IntroSort";
```

## Procedures

| Name | Summary |
| --- | --- |
| `insertion_sort` | Sorts an array view in place by insertion with a three-way comparator. |
| `intro_sort` | Sorts an array view in place with a three-way comparator: negative, zero or positive. |

---

Generated from [`stdlib/IntroSort/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/IntroSort/module.jai) and its doc comments. Fix the source, not this page.
