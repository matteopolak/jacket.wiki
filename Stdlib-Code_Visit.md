# Code_Visit

> **API reference:** [Code_Visit on the docs site](https://jacket.matteopolak.com/api/Code_Visit) has every declaration with its signature, examples and source link.

Walks the nodes of a `Compiler.Code_Node` tree.

- `get_subexpressions` lists a node's direct children.
- `get_recursive_nodes_breadth_first` and `get_recursive_nodes_depth_first` list a node and everything below it.
- `get_values` gives enter and leave events, for tracking nesting.

```jai
Compiler :: #import "Compiler";
left := Compiler.make_integer_literal(13);
right := Compiler.make_integer_literal(29);
sum: Compiler.Code_Binary_Operator;
sum.kind = .BINARY_OPERATOR;
sum.left = left;
sum.right = right;

all: [..] *Compiler.Code_Node;
get_recursive_nodes_depth_first(*sum, *all);
assert(all.count == 3);
```

## Import

```jai
#import "Code_Visit";
```

## Types

| Name | Summary |
| --- | --- |
| `Dumb_Value` | One step of a `get_values` walk: the node, and whether the walk is entering it (`preorder`) or leaving it. |

## Procedures

| Name | Summary |
| --- | --- |
| `get_recursive_nodes_breadth_first` | Appends `node` and everything below it to `pointers`, one level at a time. |
| `get_recursive_nodes_depth_first` | Like `get_recursive_nodes_breadth_first`, but follows each child's subtree to the end before moving to the next child. |
| `get_subexpressions` | Appends the direct children of `node` to `pointers`, in source order. |
| `get_values` | Walks `node` depth first and appends a `Dumb_Value` when it enters each node (`preorder` true) and again when it leaves (`preorder` false). |
| `maybe_array_add` | Adds `item` to `array` unless it is zero. |

---

Generated from [`stdlib/Code_Visit/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Code_Visit/module.jai) and its doc comments. Fix the source, not this page.
