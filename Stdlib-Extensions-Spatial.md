# Extensions/Spatial

> **API reference:** [Extensions/Spatial on the docs site](https://jacket.matteopolak.com/api/Extensions/Spatial) has every declaration with its signature, examples and source link.

Finding the things near a point, inside a box or camera view, or along a ray, without testing
every one. Two structures share one idea: each item is a handle you choose (an integer, an
index, a pointer) plus an [Aabb](Stdlib-Extensions-Geometry) from `Extensions/Geometry`, and a query returns the handles
whose boxes meet a shape. You keep the real objects; these structures only narrow the search.
Both work in 2D and 3D, with `float32` or `float64`, and take an allocator you choose. They
keep no global state.

#### Which one

- `Grid`: a uniform grid. Items are inserted, moved and deleted one at a time, in constant time
  each. Best when items are about the same size and move every frame: crowds, bullets, particles.
  Pick a cell about the size of a typical item. It has no bounds, so the world can be any size.
- `Bvh`: a tree of boxes built over a fixed set. It adapts to uneven sizes and clusters, and it
  answers ray casts and frustum queries fast. Best for level geometry and anything mostly
  still. Items can be inserted, deleted and moved one at a time, and `rebuild` restores the best
  shape after many changes.

#### Queries

- `query(*s, shape, *results)` adds the handle of every item whose box overlaps `shape` (a box,
  sphere, oriented box, capsule, segment or triangle), and `query_radius` is the sphere case.
- `query_frustum` on a `Bvh` adds the items whose boxes may be in a camera's view.
- `raycast` on a `Bvh` gives the nearest item along a ray, using your exact test; `raycast_boxes`
  uses the boxes alone.
- `visit_boxes` on a `Bvh` walks the boxes of the tree itself, to draw it.

`results` is an array you own: queries only append to it, so clear it with `results.count = 0`
between calls to reuse its memory. Results come in no particular order, each once.

#### A worked example: picking

Build a tree over the boxes of everything in the scene, cast the camera's ray through it, and
let the tree call your exact test only for the few boxes the ray meets, nearest first.

```jai
#import "Extensions/Geometry";
#import "Extensions/Linear";
Scene :: struct {
    triangles: [3] Triangle3;
}

// The exact test for one handle: the ray against that item's triangle.
exact :: (handle: int, ray: Ray3, limit: float32, data: *void) -> float32, bool {
    scene := cast(*Scene) data;
    hit, ok := raycast(ray, scene.triangles[handle], limit);
    return hit.distance, ok;
}

scene := Scene.{ triangles = .[
    .{ Vec3.{ -1, -1, 0 }, Vec3.{ 1, -1, 0 }, Vec3.{ 0, 1, 0 } },
    .{ Vec3.{ -1, -1, -4 }, Vec3.{ 1, -1, -4 }, Vec3.{ 0, 1, -4 } },
    .{ Vec3.{ 8, 8, 0 }, Vec3.{ 9, 8, 0 }, Vec3.{ 8, 9, 0 } },
] };

items: [3] Bvh_Item(3, float32, int);
for scene.triangles items[it_index] = .{ it_index, bounds(it) };
bvh: Bvh(3, float32, int);
build(*bvh, items);
defer free(*bvh);

// A ray from the camera down the -Z axis meets the first two triangles.
ray := Ray3.{ origin = Vec3.{ 0, 0, 10 }, direction = Vec3.NEG_Z };
handle, distance, found := raycast(*bvh, ray, exact, *scene);
assert(found && handle == 0 && distance == 10);

// The same tree answers area queries: what is near (8, 8, 0)?
near: [..] int;
defer array_free(near);
query_radius(*bvh, Vec3.{ 8, 8, 0 }, 2, *near);
assert(near.count == 1 && near[0] == 2);
```

To cull by the camera, build `frustum_zo(Frustum, projection * view)` and call `query_frustum`.

#### Pitfalls

- Boxes touching count as overlapping, so an item that merely shares a face with the query is
  returned. Test the real shapes yourself when it matters.
- A `Bvh` built once and edited a little stays fast. After editing most of its items, `rebuild`
  it: `cost` against a fresh tree's shows how far it has drifted.
- Handles must be unique within one structure. An existing handle is refused by `insert` and
  fails `build`.
- A `Grid` with cells much smaller than its items stores each item many times, and with cells
  far larger than its items it degrades toward a scan. A query bigger than the number of items
  falls back to a scan.
- A ray's `distance` is in lengths of its `direction`. A callback gets the nearest hit so far
  as its `limit`, and should return only hits within it.
- An empty query box finds nothing.

#### Where to look next

`Extensions/Geometry` has the shapes, [overlaps](Stdlib-Extensions-Geometry) and `raycast` for the exact tests, and
[frustum_zo](Stdlib-Extensions-Geometry) for views. `Extensions/Hash_Map` holds the handle table both structures use.

## Import

```jai
#import "Extensions/Spatial";
```

## Types

| Name | Summary |
| --- | --- |
| `Bvh_Gpu_Node` | A node of the flat tree `export_gpu` writes, 32 bytes, laid out the same for std430 and on the CPU: the box (`min`, `max`; the z of a 2D tree is 0), then one of... |
| `Bvh_Options` | How `build` splits the items. |

## Procedures

| Name | Summary |
| --- | --- |
| `box_of` | The box stored for `handle`, and whether the grid holds it. |
| `build` | Builds the tree over `items`, copying them, with `allocator` as the allocator for everything it holds from now on (`context.allocator` by default). |
| `clear` | Takes every item out and keeps the memory for reuse: filling the grid again with no more items, in no more cells, than it held before allocates nothing. |
| `contains` | Whether the grid holds `handle`. |
| `cost` | How costly the tree is to search: the total surface area (perimeter in 2D) of its inner boxes. |
| `delete` | Takes the item out. |
| `export_gpu` | Writes the tree as two flat arrays for a GPU buffer, replacing what they hold and keeping their memory. |
| `free` | Frees everything the grid holds. |
| `init` | Makes the grid empty, with square cells of side `cell_size`, which allocates through `allocator` from now on (`context.allocator` by default). |
| `insert` | Adds the item `handle` with the box `box`. |
| `move` | Gives the item a new box. |
| `query` | Adds to `results` the handle of every item whose box overlaps `shape`, each once, in no particular order. |
| `query_frustum` | Adds to `results` the handle of every item whose box is at least partly inside the 3D view volume. |
| `query_radius` | Adds to `results` the handle of every item whose box touches the ball of the given center and radius. |
| `raycast` | The nearest item along the ray, as `(handle, distance, found)`, decided by your exact test. |
| `raycast_boxes` | The nearest item along the ray, by its box alone: the same search as `raycast` with the item boxes as their exact shape. |
| `rebuild` | Builds the tree again over the items it holds, with their current boxes. |
| `visit_boxes` | Calls `callback` with the box of every node of the tree, to draw it or measure it: each item's own box as a leaf (`leaf` true), and the box around each group of nodes below it. |

---

Generated from [`stdlib/Extensions/Spatial/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Spatial/module.jai) and its doc comments.
