# Extensions/Hash_Map

> **API reference:** [Extensions/Hash_Map on the docs site](https://jacket.matteopolak.com/api/Extensions/Hash_Map) has every declaration with its signature, examples and source link.

An opt-in hash map that probes sixteen slots at a time.

```jai
Map :: #import "Extensions/Hash_Map";

ages: Map.Map(string, int);
defer Map.deinit(*ages);

Map.insert(*ages, "ada", 36);
age := Map.get(*ages, "ada");
for value, name: ages print("% is %\n", name, value);
```

Iteration order is whatever the layout gives, and changes whenever the map grows.

## Import

```jai
#import "Extensions/Hash_Map";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `SCALAR_GROUPS` | `false` | Compare the sixteen control bytes of a group with the vector unit. Set it to true to use plain loops instead (wasm targets always do), which gives the same answers. |

## Constants

| Name | Summary |
| --- | --- |
| `GROUP_SIZE` | How many slots a group holds. |

## Procedures

| Name | Summary |
| --- | --- |
| `clear` | Removes every entry and keeps the memory. |
| `contains` | Whether the key is in the map. |
| `deinit` | Removes every entry and frees the memory. |
| `delete` | Removes the key. |
| `entry` | A pointer to the key's value, adding a zero-initialized one if the key is missing. |
| `find` | A pointer to the key's value, or null if it is missing. |
| `for_expansion` | `for value, key: map {...}` visits every entry: `it` is the value (a pointer to it under `for *`), `it_index` the key. |
| `get` | A copy of the key's value, or `default` if it is missing. |
| `insert` | Stores the value under the key. |
| `reserve` | Room for `expected_count` entries in total, so inserting up to that many never rebuilds the map. |

---

Generated from [`stdlib/Extensions/Hash_Map/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Hash_Map/module.jai) and its doc comments. Fix the source, not this page.
