# Hash_Table

> **API reference:** [Hash_Table on the docs site](https://jacket.matteopolak.com/api/Hash_Table) has every declaration with its signature, examples and source link.

`Table(Key, Value)` maps keys to values.

`Extensions/Hash_Map` is an opt-in alternative that stores each key once. In the repository's
benchmark it is faster at 100,000 and 1,000,000 entries on every workload measured, and for
lookups and iteration at 1,000; `Table` is faster only at inserting into and churning small maps.

| Feature | Table | Extensions/Hash_Map |
| --- | --- | --- |
| Layout | one array of hash, key and value entries, linear probing | control bytes and entries in one allocation, 16 slots compared per step |
| Grows at | 70% full (`LOAD_FACTOR_PERCENT`) | 7/8 full |
| Equal keys | `table_add` keeps several entries for one key | each key is stored once |

```jai
table: Table(string, int);
table_add(*table, "one", 1);
found, value := table_find(*table, "one");
assert(found && value == 1);
```

## Import

```jai
#import "Hash_Table";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `COUNT_COLLISIONS` | `false` | Counts the collisions of each table, in `add_collisions` and `find_collisions`. |

## Constants

| Name | Summary |
| --- | --- |
| `FIRST_VALID_HASH` | The smallest hash an entry holding a value can have. |
| `NEVER_OCCUPIED_HASH` | The hash of an entry that has never held a value. |
| `REMOVED_HASH` | The hash of an entry whose value was removed. |

## Procedures

| Name | Summary |
| --- | --- |
| `deinit` | Frees the table's memory, as `table_reset` does. |
| `expand` | Rehashes every entry into a new array of `new_allocated` slots, and frees the old one. |
| `find_or_add` | Finds the value for `key`, adding a zero-initialized one if there is none. |
| `for_expansion` | Lets a table be used in a `for` loop: `it` is the value and `it_index` the key. |
| `init` | Deprecated and not needed: a zero-initialized `Table` is ready to use. |
| `next_power_of_two` | The smallest power of two that is at least `x`, and `1` for anything below that. |
| `table_add` | Adds an entry, even when `key` is already present, and returns a pointer to the stored value. |
| `table_contains` |  |
| `table_ensure_space` | Makes sure `items` more entries can be added without the table growing again. |
| `table_find` | Looks up `key`; returns whether it was found and a copy of the value (the default value of the type when it was not). |
| `table_find_multiple` | Every value stored under `key`, as a view into temporary storage (`talloc`), or an empty view when there are none. |
| `table_find_pointer` | A pointer to the value stored for `key`, or `null` when there is none, so the value can be changed in place. |
| `table_remove` | Removes one entry with this key; returns whether there was one and its value. |
| `table_reset` | Removes every entry and frees the slot array through the table's allocator. |
| `table_reset_keeping_memory` | Removes every entry but keeps the allocated slots, so refilling the table up to its old size allocates nothing. |
| `table_resize` | Rehashes the table so that `expected_count` entries (or the current count, if larger) fit within the load factor. |
| `table_set` | Sets the value of `key`, replacing the first entry with an equal key, or adding one if there is none. |
| `Walk_Table` | Low-level macro that visits the slots a lookup of `key` would probe, in order, up to the first never-used slot. |

---

Generated from [`stdlib/Hash_Table/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Hash_Table/module.jai) and its doc comments. Fix the source, not this page.
