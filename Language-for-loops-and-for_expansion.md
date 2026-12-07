The `for` statement over ranges, arrays and custom iterators, and the `for_expansion` macros that define how a type is iterated.

## Loop form

A `for` loop header may be written without parentheses. The body may be written with or without braces, and it has a scope of its own either way. <sup>[1](https://www.youtube.com/watch?v=QIaVIYaxTbA&t=13152s "jblow-stream-2021-08-26-juicing-2, 3:39:12") [2](https://www.youtube.com/watch?v=D_3GiEebkaU&t=2229s "jblow-stream-2019-09-04-compiler-cleanups-restructurings-d3gieebkau, 0:37:09")</sup>

## Ranges

### Range form

A range is written as `start..end` with integer bounds, and the loop iterates over the indices the range spans. The bounds may be expressions and may be named constants. A counted loop takes the form `for i: 0..7`. A loop running from an enum's lowest value to its highest value assumes that the enum's whole value space is filled. <sup>[1](https://www.youtube.com/watch?v=As5XL0C4rR4&t=9297s "jblow-2023-05-09-improving-invaders, 2:34:57") [2](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=9026s "jblow-stream-2021-12-08-new-rewind-ui-streaming-as-long, 2:30:26") [3](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=3070s "jblow-stream-2023-07-12-treemap-viewer-part-3, 0:51:10") [4](https://www.youtube.com/watch?v=1glMjUtXd78&t=4544s "jblow-stream-2025-10-30-late-night-small-amount-programming, 1:15:44") [5](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=6008s "jblow-stream-rescuing-sidney-coleman-from-purgatory-3, 1:40:08") [6](https://www.youtube.com/watch?v=zv-5ws7uZjA&t=19206s "jblow-stream-2021-07-29-harvey-dent-can-we-trust-him-zv5ws7uzja, 5:20:06")</sup>

### Evaluation

The right-hand side of a numeric range is evaluated a single time, ahead of the first pass. Numeric range loops do not loop endlessly when an endpoint sits at the largest or smallest value the loop variable's type can hold. For signed ranges, the loop tests the endpoint at its start. <sup>[1](https://www.youtube.com/watch?v=uxOpCSx9t6A&t=629s "jblow-stream-2021-03-22-sidney-coleman-tuesdays, 0:10:29") [2](https://www.youtube.com/watch?v=2jKN7SZDR6U&t=15281s "jblow-stream-rescuing-sidney-coleman-from-purgatory-3, 4:14:41") [3](https://www.youtube.com/watch?v=xAadhTR8P7g&t=3253s "jblow-stream-2021-03-24-making-gains, 0:54:13")</sup>

## Loop variables

The loop variable is constant, so its value cannot change inside the loop body. An inner loop's variable hides a same-named variable of an enclosing loop, as ordinary inner declarations do. An enclosing loop's iterator remains accessible inside a nested loop unless a name shadows it. <sup>[1](https://www.youtube.com/watch?v=o2CilboGtXs&t=11915s "jblow-stream-2019-09-04-compiler-pro-gramming-o2cilbogtxs, 3:18:35") [2](https://www.youtube.com/watch?v=o2CilboGtXs&t=6880s "jblow-stream-2019-09-04-compiler-pro-gramming-o2cilbogtxs, 1:54:40") [3](https://www.youtube.com/watch?v=K45J_9jns7w&t=1601s "jblow-2014-12-11-q-iteration-arrays-uninitialized-values-enums, 0:26:41")</sup>

## Collections

A `for` loop over an array or collection takes the form `for item: collection`, and `item` is bound to each element in turn. The form `for value, key: collection` binds a second name in the same way. Members of a `struct` can also be visited by a loop. <sup>[1](https://www.youtube.com/watch?v=DN6kY5iH8ys&t=5549s "jblow-2023-05-15-treemap-viewer-part-3, 1:32:29") [2](https://www.youtube.com/watch?v=gn9cj9LxasU&t=4254s "jblow-stream-2025-04-19-ball-passing, 1:10:54") [3](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=1520s "jblow-stream-2023-07-12-treemap-viewer-part-3, 0:25:20") [4](https://www.youtube.com/watch?v=1glMjUtXd78&t=2117s "jblow-stream-2025-10-30-late-night-small-amount-programming, 0:35:17") [5](https://www.reddit.com/r/Jai/comments/1ko14r6/why_dont_jai_users_share_their_experiences/msn1uew/ "reddit-2025-05-16-why-dont-jai-users-share-their-msn1uew")</sup>

### Iterating by value

Iterating by value binds a copy of each element, so changing that name does not alter the array, and without optimization the element is copied out of the array. The example squares each element of `my_list` by writing through `my_list[i]`. <sup>[1](https://www.reddit.com/r/Jai/comments/1dna3bz/how_to_square_every_item_in_an_array/ "reddit-2024-06-24-how-square-every-item-array-1dna3bz") [2](https://www.youtube.com/watch?v=K45J_9jns7w&t=290s "jblow-2014-12-11-q-iteration-arrays-uninitialized-values-enums, 0:04:50")</sup>

```jai
for val, i : my_list {
    my_list[i] = val * val;
}
```

### Iterating by pointer

Writing `*` before the element name binds a pointer to each element, and the element is changed by dereferencing that pointer. The `*` marker selects this form for arrays. Removing an element while iterating by pointer can leave the pointer referring to the wrong element. The example reads each element through the pointer and stores its square back. <sup>[1](https://www.reddit.com/r/Jai/comments/1dna3bz/how_to_square_every_item_in_an_array/ "reddit-2024-06-24-how-square-every-item-array-1dna3bz") [2](https://www.youtube.com/watch?v=9VflRBTLzOM&t=12278s "valigo-2025-11-10-opengl-bindings-from-scratch-jai, 3:24:38") [3](https://www.youtube.com/watch?v=K45J_9jns7w&t=308s "jblow-2014-12-11-q-iteration-arrays-uninitialized-values-enums, 0:05:08")</sup>

```jai
for *element : my_list {
    val := <<element;
    <<element = val * val;
}
```

### Filtering

An `if` condition may follow the iterated collection in the loop header, and only elements for which the condition holds are visited. The example visits the names in `current_set.level_names` that equal `level`. <sup>[1](https://www.youtube.com/watch?v=7EewJ3jrsbE&t=4519s "jblow-stream-2023-09-07-late-night-tired-sokoban-error-log, 1:15:19")</sup>

```jai
for name: current_set.level_names if name == level {
```

## Custom iterators

### Expansion

Iterating a non-primitive type with `for` uses a default iterator, and a custom iterator can be substituted for it. When a `for` loop iterates over a custom type, it invokes one macro in place of the `make iterator`, `get value` and `next` protocol. The expansion of a `for` loop places the loop body with `insert body`. <sup>[1](https://www.youtube.com/watch?v=0lzLYyagy20&t=935s "jblow-stream-2020-07-23-programming-ocean-antics, 0:15:35") [2](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=3833s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 1:03:53") [3](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=6840s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 1:54:00") [4](https://www.youtube.com/watch?v=Y1RQHM9G4AM&t=603s "judah-2023-04-14-jai-w-judah-001-insert-run, 0:10:03")</sup>

### Names and direction

The name `it` denotes the current iterator object within a loop. The iterator names of a `for` statement can be provided by the iterator in use. Descending iteration over a custom iterator is governed by that iterator's own definition, and a `for` loop that uses `<` iterates backward. <sup>[1](https://news.ycombinator.com/item?id=37368950 "hn-2023-09-03-focus-simple-fast-text-editor-written-37368950") [2](https://www.youtube.com/watch?v=16F0PAWNVxo&t=9606s "jblow-stream-2019-09-04-compiler-pro-gramming, 2:40:06") [3](https://www.youtube.com/watch?v=o2CilboGtXs&t=9439s "jblow-stream-2019-09-04-compiler-pro-gramming-o2cilbogtxs, 2:37:19") [4](https://www.youtube.com/watch?v=o2CilboGtXs&t=9432s "jblow-stream-2019-09-04-compiler-pro-gramming-o2cilbogtxs, 2:37:12")</sup>

### Control flow

A `break` or `continue` used with an iterator can operate on parent scopes. When `break` and `continue` lack a specified behaviour, an insert inside an iterator can cause a compile-time error. <sup>[1](https://www.youtube.com/watch?v=Qx2-2IZVIN4&t=11535s "karl-zylinski-2025-08-04-watch-odin-programmer-try-jai-live, 3:12:15") [2](https://www.youtube.com/watch?v=IUIGvN_XeKg&t=27361s "jblow-stream-2019-10-01-compiler-programming-better-error-messages, 7:36:01")</sup>

## Limits and errors

The header takes no arbitrary clauses of the kind a C `for` header has, and it has no step clause. No iterator in the language distributes its work across threads automatically. The compiler rejects assignments to a large value iterator with an error. <sup>[1](https://www.youtube.com/watch?v=UDSnfNC0ITQ&t=9643s "jblow-stream-2019-10-01-compiler-demo-macros-iteration, 2:40:43") [2](https://www.youtube.com/watch?v=hx8laU_uyB4&t=10405s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 2:53:25") [3](https://www.youtube.com/watch?v=Ihu2Lav4QIA&t=2648s "jblow-stream-2022-11-22-rewriting-group-handling-editor, 0:44:08") [4](https://www.youtube.com/watch?v=nP0m1KVsYLQ&t=6171s "valigo-2025-02-28-bootstrapping-my-jai-opengl-loader, 1:42:51")</sup>

---

Generated from [`docs/language/for-loops.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/for-loops.md). Fix the source, not this page.
