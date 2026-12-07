# Extensions/Geometry

> **API reference:** [Extensions/Geometry on the docs site](https://jacket.matteopolak.com/api/Extensions/Geometry) has every declaration with its signature, examples and source link.

Shapes and the questions games ask about them: does this ray hit that box, do these two things
touch, what is the nearest point, is it inside the camera's view. It builds on `Extensions/Linear`
and shares its conventions. Every shape is a plain value in 2 or 3 dimensions with `float32` or
`float64` elements, and every query gives the same result in the interpreter and in compiled code.
To search many shapes quickly, see `Extensions/Spatial`.

#### The shapes

- `Aabb`: an axis-aligned box, its lowest and highest corner. A new one is the empty box.
- `Sphere` (a `Circle` in 2D) and `Capsule`: a segment swollen by a radius.
- `Obb`: a box with any orientation, as a center, half sizes and a rotation.
- `Segment`, `Triangle`, and `Ray` (an origin and a unit direction).
- `Plane` (a `Line2` in 2D): the points where `dot(normal, p) - offset` is zero.
- `Frustum`: the six planes of a view volume, from `frustum_zo` or `frustum_no`.

Names come in the same forms as Linear's: `Aabb3`, `DAabb3` for `float64`, `Aabb2`, and so on.
Literals build values (`Sphere3.{ center = Vec3.ZERO, radius = 1 }`), and `==` compares them.

#### What you can ask

- `overlaps` for any sensible pair, `contains` for a point, `classify` for a shape against a
  frustum.
- `raycast` for a ray against one shape, giving a `Hit` with the distance, the point and the
  surface normal, or nothing.
- `closest_point`, `distance_to`, `closest_points` and `distance_between`.
- Boxes: `merge`, `intersection`, `inflate`, `transform`, and `bounds` and `bounding_aabb` to
  wrap a shape or a set of points.
- `barycentric` and `from_barycentric` for points on triangles.
- Frustums: `frustum_corners` and `bounds` for the volume, and `fit_frustum` with
  `fit_orthographic_zo` and `fit_orthographic_no` to fit a light to a box.

| Shape | `raycast` | `overlaps` | `contains` | `closest_point` | `classify` |
| --- | --- | --- | --- | --- | --- |
| Sphere, Capsule, Aabb, Obb | 2D, 3D | 2D, 3D | 2D, 3D | 2D, 3D | 3D |
| Triangle | 2D, 3D | 2D, 3D | 2D | 2D, 3D | 3D |
| Segment | 2D | 2D, 3D | | 2D, 3D | 3D |
| Plane | 2D, 3D | 2D, 3D | | 2D, 3D | |
| Frustum | 3D | 3D | 3D | | |

#### Conventions

- Right-handed, column vectors and radians, as in Linear. A plane's normal points to its front,
  and `signed_distance` is positive there. A frustum's planes face inward.
- Shapes are solid. A ray that starts inside a solid hits it at distance 0 with a zero normal.
  Planes and triangles are flat: they have a front and a back, and a ray hits either side.
- Touching counts. Boxes that share a face overlap, and a ray that grazes a box edge hits it.
- `direction` of a `Ray` must be a unit vector for `distance` to be in world units. `ray_through`
  and `ray_from_ndc` normalize for you. With a longer direction, distances count in lengths of it.
- The empty `Aabb` contains nothing and overlaps nothing. Merging into it is how a set of
  points is wrapped.

#### A worked example: picking

A click picks the nearest thing under the mouse by casting a ray from the camera, first against
cheap boxes and then against the exact shape. The same camera matrix culls what is out of view.

```jai
#import "Extensions/Linear";
view := look_at_rh(Mat4, Vec3.{ 0, 2, 8 }, Vec3.ZERO, Vec3.Y);
proj := perspective_rh_zo(Mat4, radians(cast(float) 60.0), 1, 0.1, 100);
inverse_view_proj, ok := inverse(proj * view);
assert(ok);

// The middle of the screen is (0, 0) in normalized device coordinates, y up.
ray := ray_from_ndc_zo(inverse_view_proj, Vec2.ZERO);

// Cheap test first: the model's bounding box.
model := Triangle3.{ Vec3.{ -2, -2, 0.5 }, Vec3.{ 2, -2, 0.5 }, Vec3.{ 0, 3, 0.5 } };
box_hit, box_ok := raycast(ray, bounds(model));
assert(box_ok);

// Then the exact test, and the point and normal for a decal or a selection outline.
hit, hit_ok := raycast(ray, model);
assert(hit_ok && hit.distance >= box_hit.distance);
assert(approx_equal(hit.point.z, 0.5, 1.0e-5) && approx_equal(hit.normal, Vec3.Z, 1.0e-5));

// Culling: only draw what the camera sees.
frustum := frustum_zo(Frustum, proj * view);
assert(classify(frustum, bounds(model)) == .INSIDE);
assert(classify(frustum, Sphere3.{ center = Vec3.{ 0, 0, 50 }, radius = 1 }) == .OUTSIDE);
```

#### Pitfalls

- `overlaps` on two 3D segments, or a segment and a box, triangle or plane, is true only when
  they meet exactly, which rounding rarely allows. Use `overlaps(a, b, tolerance)`, or give the
  segments a radius as `Capsule`s.
- `classify` is conservative: `INTERSECTING` can be a shape near a frustum corner that is not
  visible. It never reports a visible shape as `OUTSIDE`.
- NDC y points up here. Vulkan's clip space points y down: flip the picked `ndc.y`, or flip the
  projection, and do it once.
- A `Hit` normal always faces against the ray, so it is not a triangle's winding normal; use
  `normal` for that. A ray that starts inside a solid gives a zero normal.
- A ray parallel to a plane or triangle misses, even when it lies in it.
- An `Aabb` default-constructed is empty, not a box at the origin. Write `Aabb3.{ min = Vec3.ZERO,
  max = Vec3.ZERO }` for a point.
- `transform` gives the box around a transformed box, which is larger than the object when it
  rotates. Use an `Obb` to keep it tight.

#### Where to look next

`Extensions/Spatial` holds a grid and a bounding volume tree for finding the shapes near a point
or along a ray among thousands. `Extensions/Linear` builds the cameras and transforms used above.

## Import

```jai
#import "Extensions/Geometry";
```

## Types

| Name | Summary |
| --- | --- |
| `Aabb2` | `float32` and `float64` boxes in 2 and 3 dimensions. |
| `Aabb3` | An `Aabb` in 3D with `float32` elements. |
| `Capsule2` | A `Capsule` in 2D with `float32` elements. |
| `Capsule3` | A `Capsule` in 3D with `float32` elements. |
| `Circle` | A disc is a `Sphere` in 2D. |
| `Containment` | How a shape lies against a view volume, from `classify`: wholly outside, crossing a boundary, or wholly inside. |
| `DAabb2` | An `Aabb` in 2D with `float64` elements. |
| `DAabb3` | An `Aabb` in 3D with `float64` elements. |
| `DCapsule2` | A `Capsule` in 2D with `float64` elements. |
| `DCapsule3` | A `Capsule` in 3D with `float64` elements. |
| `DCircle` | A disc of `float64` elements. |
| `DFrustum` | A `Frustum_Of` `float64` elements. |
| `DHit2` | A `Hit` in 2D with `float64` elements. |
| `DHit3` | A `Hit` in 3D with `float64` elements. |
| `DLine2` | A line of `float64` elements. |
| `DObb2` | An `Obb` in 2D with `float64` elements. |
| `DObb3` | An `Obb` in 3D with `float64` elements. |
| `DPlane2` | A line: a `Plane` in 2D with `float64` elements. |
| `DPlane3` | A `Plane` in 3D with `float64` elements. |
| `DRay2` | A `Ray` in 2D with `float64` elements. |
| `DRay3` | A `Ray` in 3D with `float64` elements. |
| `DSegment2` | A `Segment` in 2D with `float64` elements. |
| `DSegment3` | A `Segment` in 3D with `float64` elements. |
| `DSphere2` | A `Sphere` in 2D with `float64` elements. |
| `DSphere3` | A `Sphere` in 3D with `float64` elements. |
| `DTriangle2` | A `Triangle` in 2D with `float64` elements. |
| `DTriangle3` | A `Triangle` in 3D with `float64` elements. |
| `Frustum` | A `Frustum_Of` `float32` elements. |
| `Hit2` | A `Hit` in 2D with `float32` elements. |
| `Hit3` | A `Hit` in 3D with `float32` elements. |
| `Line2` | A plane in 2D is a line. |
| `Obb2` | An `Obb` in 2D with `float32` elements. |
| `Obb3` | An `Obb` in 3D with `float32` elements. |
| `Plane2` | A line: a `Plane` in 2D with `float32` elements. |
| `Plane3` | A `Plane` in 3D with `float32` elements. |
| `Ray2` | A `Ray` in 2D with `float32` elements. |
| `Ray3` | A `Ray` in 3D with `float32` elements. |
| `Segment2` | A `Segment` in 2D with `float32` elements. |
| `Segment3` | A `Segment` in 3D with `float32` elements. |
| `Sphere2` | A disc: a `Sphere` in 2D with `float32` elements. |
| `Sphere3` | A `Sphere` in 3D with `float32` elements. |
| `Triangle2` | A `Triangle` in 2D with `float32` elements. |
| `Triangle3` | A `Triangle` in 3D with `float32` elements. |

## Procedures

| Name | Summary |
| --- | --- |
| `area` | The area of the triangle. |
| `barycentric` | The weights `(u, v, w)` with `p = a*u + b*v + c*w` and `u + v + w = 1`, for the point of the triangle nearest to `p` in its plane: the corners get weights 1 and 0 at the corners, and all weights are... |
| `bounding_aabb` | The smallest axis-aligned box around the points. |
| `bounding_sphere` | A sphere around the points, by Ritter's method: start from the two farthest of a few probe points, then grow to take in every point left outside. |
| `bounds` | The smallest axis-aligned box around a shape. |
| `center` | The middle of the box. |
| `classify` | How a shape lies against a view volume: `Containment.OUTSIDE` when it is wholly outside some plane... |
| `closest_point` | The point of the shape nearest to `p`. |
| `closest_points` | The pair of points, one on each segment, that are nearest to each other, as `(point_a, point_b)`. |
| `contains` | Whether the box `inner` lies wholly inside `outer`, touching allowed. |
| `corner` | The corner whose bit `i` of `index` is set for the high side on axis `i`: corner 0 is `min`, the last corner (7 in 3D, 3 in 2D) is `max`. |
| `distance_between` | The distance between the nearest points of two segments. |
| `distance_squared_to` | The square of `distance_to`, without the square root. |
| `distance_to` | The distance from `p` to the shape, which is 0 for a point inside a solid shape: the length of the vector from `p` to `closest_point`. |
| `fit_frustum` | The frustum of an orthographic camera looking along `direction` that just holds `box`: the six planes of `fit_orthographic_zo`, which are the same in... |
| `fit_orthographic_no` | `fit_orthographic_zo` for depth -1 to 1, as for `frustum_no`. |
| `fit_orthographic_zo` | The view-projection matrix of an orthographic camera looking along `direction` that just holds `box`, with depth 0 to 1 as for `frustum_zo`. |
| `flip` | The plane facing the other way. |
| `from_barycentric` | The point with the barycentric weights `w`: `a*w.x + b*w.y + c*w.z`. |
| `from_center_half_extents` | The box around `center` that reaches `half` along each axis. |
| `from_point_normal` | The plane through `point` facing along `normal`, which is normalized for you (a zero normal gives a zero plane, which holds every point at distance 0). |
| `frustum_corners` | The eight corners of the frustum, found as the meeting points of its planes, and whether they exist. |
| `frustum_no` | `frustum_zo` for a clip space whose depth runs from -1 to 1 (`perspective_rh_no` and the other `_no` projections of Linear: OpenGL). |
| `frustum_zo` | The frustum a view-projection matrix sees, for a clip space whose depth runs from 0 to 1 (`perspective_rh_zo` and the other `_zo` projections of Linear: WebGPU, Vulkan, Metal, Direct3D). |
| `half_extents` | Half of `size`: how far the box reaches from its `center` along each axis. |
| `inflate` | The box that grows by `margin` on every side (it shrinks when `margin` is negative, and is empty once it shrinks past nothing). |
| `intersection` | The box both boxes share. |
| `is_empty` | Whether the box contains no point: some axis has `min > max`. |
| `line_through` | The line through two points, as a 2D plane. |
| `longest_axis` | The index (0 for x, 1 for y, 2 for z) of the axis along which the box is longest; the lowest index on a tie. |
| `merge` | The smallest box that holds both boxes. |
| `normal` | The unit normal of a 3D triangle by the right-hand rule on `a, b, c`. |
| `operator==` | Whether two boxes have the same corners. |
| `overlaps` | Whether two shapes share a point. |
| `plane_through` | The plane through three points. |
| `point_at` | The point `origin + direction * t` of the ray. |
| `ray_from_ndc` | The ray a screen point picks: the line through the camera that lands on `ndc`, a point in normalized device coordinates (`x` and `y` in -1 to 1, y up) after `view_proj`. |
| `ray_from_ndc_no` | `ray_from_ndc` for a projection with depth -1 to 1 (`perspective_rh_no` and the other `_no` forms), which OpenGL uses. |
| `ray_from_ndc_zo` | `ray_from_ndc` for a projection with depth 0 to 1 (`perspective_rh_zo` and the other `_zo` forms), which WebGPU, Vulkan, Metal and Direct3D use. |
| `ray_interval` | The range of ray parameters `t` where the ray is inside the shape, as `(enter, exit, ok)`: the ray is inside for `t` from `enter` to `exit` (in lengths of `ray.direction`). |
| `ray_through` | The ray from `origin` toward `target`, with a unit direction. |
| `raycast` | The first point where the ray meets the shape, as `(hit, ok)`; `ok` is false when it does not (and the hit is zero). |
| `signed_distance` | How far `p` is from the plane, positive on the side the normal points to and negative behind it. |
| `size` | The width, height and depth of the box. |
| `surface_area` | The area of the six faces of a 3D box and the perimeter of a 2D one: the quantity the surface area heuristic of an `Extensions/Spatial` `Bvh` build minimizes. |
| `to_obb` | An oriented box with the same shape as the axis-aligned box, so it can be transformed. |
| `transform` | The smallest axis-aligned box around the box after `m` moves, turns and scales it. |
| `volume` | The volume of a 3D box and the area of a 2D one. |

---

Generated from [`stdlib/Extensions/Geometry/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Geometry/module.jai) and its doc comments. Fix the source, not this page.
