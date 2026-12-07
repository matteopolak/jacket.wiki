# Treemap

> **API reference:** [Treemap on the docs site](https://jacket.matteopolak.com/api/Treemap) has every declaration with its signature, examples and source link.

Treemaps: lays out a tree of weighted nodes as nested rectangles whose areas follow the weights,
as disk-usage views do. Build a `Treemap` with `add_node`, call `recompute_if_dirty` on it, then
lay it out with a `Treemap_Display`.

## Import

```jai
#import "Treemap";
```

## Types

| Name | Summary |
| --- | --- |
| `Border_Direction` | Indexes into a node's four `border` widths. |
| `Display_Node` | Where one node landed: its top-left `corner`, its `size`, and the `border` taken from its edges. |
| `Treemap` | A tree of sized nodes to be drawn as nested rectangles. |
| `Treemap_Display` | The rectangles a `Treemap` lays out to in a given area, one `Display_Node` per node, indexed with `get_index`. |
| `Treemap_Node` | One rectangle's worth of data: a name and a size, with children inside it. |

## Procedures

| Name | Summary |
| --- | --- |
| `add_node` | Adds a node under `parent` and returns it. |
| `flush_nodes` | Places one row of `children` along the short side of the free area, and returns their total weight. |
| `get_index` | The position of `node` in a `Treemap_Display`'s `nodes`. |
| `init_treemap_display` | Makes a display for laying out `treemap`. |
| `recompute_if_dirty` | Adds up the sizes of every parent and orders children from largest to smallest. |
| `size_children` | Lays out the descendants of `root` inside its rectangle, less its border. |

---

Generated from [`stdlib/Treemap/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Treemap/module.jai) and its doc comments. Fix the source, not this page.
