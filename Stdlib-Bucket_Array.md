# Bucket_Array

> **API reference:** [Bucket_Array on the docs site](https://jacket.matteopolak.com/api/Bucket_Array) has every declaration with its signature, examples and source link.

A collection with stable element addresses, grown a fixed-size bucket at a time.

```jai
nodes: Bucket_Array(int, 64);
locator, node := bucket_array_add(*nodes, 1);
for 2..1000 bucket_array_add(*nodes, it);
assert(node.* == 1); // the address did not change while the array grew
assert(bucket_array_find(*nodes, locator) == 1);
bucket_array_reset(*nodes);
```

## Import

```jai
#import "Bucket_Array";
```

## Types

| Name | Summary |
| --- | --- |
| `Bucket_Locator` | Where an element lives: the number of its bucket and its slot in that bucket. |

## Procedures

| Name | Summary |
| --- | --- |
| `bucket_array_add` | Stores `item` in the first free slot and returns its `Bucket_Locator` and a pointer to the stored copy. |
| `bucket_array_find` | The element at `locator`, by value. |
| `bucket_array_find_pointer` | A pointer to the element at `locator`, to change it in place. |
| `bucket_array_remove` | Removes the element at `locator`, freeing its slot for a later add. |
| `bucket_array_reset` | Frees every bucket through the array's allocator and empties the array, ready for reuse. |
| `find_and_occupy_empty_slot` | Claims a free slot and returns a pointer to it and its locator; the lower-level half of `bucket_array_add`. |
| `for_expansion` | Lets a `Bucket_Array` be used in a `for` loop over its live elements, in bucket and slot order; `it_index` numbers the elements visited, `0`, `1`, `2`, ... with free slots skipped. |
| `operator*[]` | Returns a pointer to element `index`, counting across all buckets as `bucket * items_per_bucket + slot`. |

---

Generated from [`stdlib/Bucket_Array/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Bucket_Array/module.jai) and its doc comments. Fix the source, not this page.
