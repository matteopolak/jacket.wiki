# Extensions/Linear

> **API reference:** [Extensions/Linear on the docs site](https://jacket.matteopolak.com/api/Extensions/Linear) has every declaration with its signature, examples and source link.

Vectors, matrices, quaternions and affine transforms for games and graphics: positions,
directions, colors, cameras and object placement. Every type is a plain value with no owned
memory, and every operation gives the same result in the interpreter and in compiled code.

#### The types

- `Vec` `(N, T)`: 2 to 4 elements. `Vec2 Vec3 Vec4` hold `float32`, `DVec*` `float64`, `IVec*`
  `s32`, `UVec*` `u32`, and `BVec*` are `bool` masks from comparisons. Fields are `x y z w`;
  `v[i]` and `v.e` index them.
- `Vec3A`: a `Vec3` padded to 16 bytes and 16-aligned, for SIMD and GPU uniform buffers.
- `Mat` `(N, T)`: square matrices `Mat2 Mat3 Mat4` (and `DMat*`), stored as columns.
- `Quat` and `DQuat`: unit quaternions for rotations.
- `Affine2` and `Affine3`: a linear part plus a translation, a compact stand-in for a transform
  matrix.
- `Mat3A` and `Affine3A`: the 16-aligned forms of `Mat3` and `Affine3`, built on `Vec3A`.

The API follows Rust's glam (MIT OR Apache-2.0); tests translated from glam's are marked in
`tests/` with its license.

Literals build values: `Vec3.{1, 2, 3}`. Each type has constants such as `Vec3.ZERO`, `Vec3.ONE`,
`Vec3.X`, `Vec3.NEG_Z`, `Mat4.IDENTITY` and `Quat.IDENTITY`. A new `Mat4`, `Quat` or `Affine3`
is the identity. An untyped literal beside a value takes its type: `v == .{0, 0, 1}`, and beside a
matrix or quaternion it is a vector of the right size: `m * .{1, 2, 3}`. Procedures that
build a value take its type first, which is also how a `float64` version is asked for:
`rotation_z(Mat3, a)`, `rotation_z(DQuat, a)`.

#### Conventions

- Right-handed coordinates by default, Y up. Camera and projection procedures name their
  handedness and depth range: `perspective_rh_zo` (depth 0..1, for WebGPU, Vulkan, Metal and
  Direct3D), `perspective_rh_no` (depth -1..1, for OpenGL), and `_lh_` forms.
- Column vectors: `m * v` transforms `v`, and `a * b` applies `b` first. A camera's matrix is
  `projection * view * model`.
- Column-major storage: `m.cols[3]` is a transform's translation and `m.e` is the 16 floats in
  the order a GPU buffer expects.
- Angles are radians. `radians` converts from degrees. Positive angles turn counterclockwise
  when you look down the axis toward the origin.
- Element types never mix: `Vec3 + IVec3` does not compile, and the error names the fix,
  `convert`: `convert(Vec3, iv)`. The same goes for Vec3 and Vec3A, and Quat and DQuat.

#### Scalar math

`#import "Extensions/Linear"` is enough for game math, with no `Math` beside it:

- Constants: `PI`, `TAU`, `HALF_PI`, `EPSILON` and `FLOAT_MAX` are `float32`; `DPI`, `DTAU`,
  `DHALF_PI`, `DEPSILON` and `DFLOAT_MAX` are `float64`.
- Functions of a `float32` or `float64`: `sin` `cos` `tan` `asin` `acos` `atan` `atan2` `sqrt` `exp`
  `log` `pow` `floor` `ceil` `round` `trunc` `fract` `abs`.
- Of any number, integers too, giving the argument's own type: `abs` (signed types only; an
  unsigned argument is a compile error), `sign`, `min`, `max` and `clamp`. A bare integer
  literal given to `abs` is a `float32`; type it (`abs(cast(s32) -3)`).
- Of floats: `mix` (`mix(a, b, t)`) and `recip`.

The same names also work on vectors (`abs(v)`, `floor(v)`, `min(a, b)`). A program that imports
`Math` or `Basic` too can call them unqualified: the names they share are the same declarations,
so a call finds one candidate whichever module is imported first.

```jai
// A point on a circle of radius 2, a quarter of the way round.
angle := TAU / 4;
point := Vec2.{ 2 * cos(angle), 2 * sin(angle) };
assert(approx_equal(point, Vec2.{ 0, 2 }, 1.0e-6) && clamp(point.y, 0, 1) == 1);
```

#### A worked example

```jai
// A camera at (0, 0, 5) looking at the origin, with a 60-degree vertical field of view.
view := look_at_rh(Mat4, Vec3.{ 0, 0, 5 }, Vec3.ZERO, Vec3.Y);
proj := perspective_rh_zo(Mat4, radians(cast(float) 60.0), 16.0 / 9.0, 0.1, 100);
view_proj := proj * view; // view first, then the projection

// The origin is straight ahead, so it lands in the middle of the screen.
ndc := project_point(view_proj, Vec3.ZERO);
assert(approx_equal(swizzle(ndc, "xy"), Vec2.ZERO, 1.0e-6) && ndc.z > 0 && ndc.z < 1);

// Place a model: scale by 2, turn 90 degrees about +Y, then move up by 1.
turn := from_axis_angle(Quat, Vec3.Y, radians(cast(float) 90.0));
model := from_scale_rotation_translation(Mat4, Vec3.{ 2, 2, 2 }, turn, Vec3.{ 0, 1, 0 });

// A point gets all three; a direction ignores the move.
assert(approx_equal(transform_point(model, Vec3.X), Vec3.{ 0, 1, -2 }, 1.0e-5));
assert(approx_equal(transform_vector(model, Vec3.X), Vec3.{ 0, 0, -2 }, 1.0e-5));

// Quaternions rotate vectors directly and blend smoothly.
assert(approx_equal(turn * Vec3.X, Vec3.NEG_Z, 1.0e-6));
halfway := slerp(Quat.IDENTITY, turn, 0.5);
assert(approx_equal(angle_between(Quat.IDENTITY, halfway), radians(cast(float) 45.0), 1.0e-5));

// Vectors interpolate with mix; directions are normalized before use.
position := mix(Vec3.ZERO, Vec3.{ 10, 0, 0 }, 0.25);
heading := normalize(Vec3.{ 3, 0, 4 });
assert(position == Vec3.{ 2.5, 0, 0 } && approx_equal(length(heading), 1, 1.0e-6));
```

#### Common pitfalls

- Vec3 or Vec3A: use `Vec3` (12 bytes) for vertex data and arrays you upload as they are, and
  `Vec3A` where a GPU buffer lays out a `vec3` in 16 bytes. They do not mix without `convert`.
- Point or vector: `transform_point` applies translation, `transform_vector` does not. Normals
  under non-uniform scale need `transpose(inverse(m))`.
- Projections: `transform_point` skips the divide by `w`; use `project_point` for a
  projection matrix.
- Zero-length vectors: `normalize` of a zero vector gives NaN. Use `normalize_or_zero` or
  `normalize_or` when a vector can be zero, such as input direction or velocity.
- Order: `a * b` applies `b` first, for matrices, quaternions and affine transforms alike.
- Rounding: `normalize` multiplies by a `float32` reciprocal of the length, as glam does, where
  `Math` divides each element in `float64`. The two can differ in the last bit, so compare with
  `approx_equal` and not `==` when a result came from both.
- Inverses: `inverse` of a matrix returns `(result, ok)`; a singular matrix gives `ok = false`.

#### More

Swizzles are `swizzle` (`swizzle(v, "zyx")`, checked at compile time). Componentwise
comparisons such as `less` give a `BVec`, reduced by `all` and `any` or used by `select`. The
guide in `docs/extensions/linear.md` lists every procedure by topic.

Credits: the types, names and conventions follow the glam crate (MIT OR Apache-2.0,
https://github.com/bitshifter/glam-rs). Its license texts, from commit
26f184cbb7e6e71c35c624aad1eeb5e33d6ac88d, are `LICENSE-glam-MIT` and `LICENSE-glam-APACHE` in
this folder. The tests `vectors.jai`, `matrices.jai`, `quaternions.jai`, `affine.jai`, `cameras.jai`
and `euler.jai` are translated from glam's tests.

## Import

```jai
#import "Extensions/Linear";
```

## Types

| Name | Summary |
| --- | --- |
| `Affine2` | An `Affine` transform in 2D with `float32` elements. |
| `Affine3` | An `Affine` transform in 3D with `float32` elements. |
| `Affine3A` | An `Affine3` with a `Mat3A` basis and a `Vec3A` origin: 64 bytes and 16-aligned, so a transform is four SIMD registers. |
| `BVec2` | Masks, one `bool` per element, from the comparisons such as `less`; reduce them with `all` and `any` or pick... |
| `BVec3` | A mask of 3 `bool` elements. |
| `BVec4` | A mask of 4 `bool` elements. |
| `DAffine2` | An `Affine` transform in 2D with `float64` elements. |
| `DAffine3` | An `Affine` transform in 3D with `float64` elements. |
| `DMat2` | A 2 by 2 `Mat` of `float64` elements. |
| `DMat3` | A 3 by 3 `Mat` of `float64` elements. |
| `DMat4` | A 4 by 4 `Mat` of `float64` elements. |
| `DQuat` | A `Quat_Of` `float64` elements. |
| `DVec2` | `float64` vectors, for large worlds and precise accumulation. |
| `DVec3` | A `Vec` of 3 `float64` elements. |
| `DVec4` | A `Vec` of 4 `float64` elements. |
| `Euler_Order` | The order of the three rotations in `from_euler` and `to_euler`, read left to right: `.YXZ` turns about Y by the first angle... |
| `IVec2` | `s32` vectors: grid cells, pixel coordinates. |
| `IVec3` | A `Vec` of 3 `s32` elements. |
| `IVec4` | A `Vec` of 4 `s32` elements. |
| `Mat2` | A 2 by 2 `Mat` of `float32` elements. |
| `Mat3` | A 3 by 3 `Mat` of `float32` elements. |
| `Mat3A` | A `Mat3` whose columns are `Vec3A`: 48 bytes and 16-aligned, matching a GPU `mat3x3` in a uniform or storage buffer and holding a column per SIMD register. |
| `Mat4` | A 4 by 4 `Mat` of `float32` elements. |
| `Quat` | A `Quat_Of` `float32` elements. |
| `UVec2` | `u32` vectors: sizes, indices. |
| `UVec3` | A `Vec` of 3 `u32` elements. |
| `UVec4` | A `Vec` of 4 `u32` elements. |
| `Vec2` | `float32` vectors: positions, directions, colors, texture coordinates. |
| `Vec3` | A `Vec` of 3 `float32` elements. |
| `Vec3A` | A `Vec3` stored in 16 bytes with 16-byte alignment, the fourth lane unused. |
| `Vec4` | A `Vec` of 4 `float32` elements. |

## Constants

| Name | Summary |
| --- | --- |
| `DFLOAT_MAX` | The largest finite `float64`: `FLOAT_MAX` for the double precision bounds of a search or an empty box. |
| `EPSILON` | The gap between 1 and the next larger float: a tolerance for `float32` values near 1, as in `approx_equal(a, b, EPSILON * 8)`. |
| `FLOAT_MAX` | The largest finite `float32`, the starting value of a search for a minimum and the bound of an empty box. |
| `HALF_PI` | A quarter turn in radians: `PI / 2`. |
| `PI` | Half a turn in radians, as a `float32`: the nearest `float32` to pi. |
| `TAU` | A full turn in radians: `2 * PI`. |

## Procedures

| Name | Summary |
| --- | --- |
| `abs` | The distance of `x` from zero, as the same type: a float, or a signed integer. |
| `acos` | The angle in `[0, PI]` whose cosine is `x`. |
| `all` | Whether every element of the mask is true. |
| `angle_between` | The angle between two vectors in radians, from 0 to pi. |
| `any` | Whether any element of the mask is true. |
| `any_orthonormal_pair` | Two unit vectors that are perpendicular to each other and to the unit 3-element vector `v`: with `v` they make a basis, such as for a tangent frame around a normal. |
| `any_perpendicular` | A unit vector perpendicular to the 3-element vector `v`, which must be nonzero. |
| `approx_equal` | Whether every element of `a` is within `epsilon` of `b`'s. |
| `asin` | The angle in `[-HALF_PI, HALF_PI]` whose sine is `x`. |
| `atan` | The angle in `(-HALF_PI, HALF_PI)` whose tangent is `x`. |
| `atan2` | The angle of the point `(x, y)` from the positive X axis, in `[-PI, PI]`; note that `y` comes first. |
| `ceil` | The smallest whole number not below `x`: `ceil(-1.5)` is -1. |
| `clamp` | `x` limited to `low..high`. |
| `clamp_length` | `v` with its length limited to [`low`, `high`]; the zero vector stays zero. |
| `conjugate` | `(-x, -y, -z, w)`: the inverse rotation of a unit quaternion. |
| `convert` | `v` as the vector type `To` of the same length: each element cast to `To`'s element type (floats to integers truncate toward zero), `true` and `false` to 1 and 0, and numbers to `true` when not zero. |
| `cos` | The cosine of `x` radians. |
| `cross` | The cross product of two 3-element vectors: perpendicular to both, right-handed, with length `\|a\| \|b\| sin(angle)`. |
| `degrees` | Angles: radians to degrees. |
| `determinant` | The determinant: how much the matrix scales area or volume, negative when it mirrors. |
| `diagonal` | A matrix with `v` on the diagonal and zero elsewhere. |
| `distance` | The distance between two points. |
| `distance_squared` | The squared distance between two points. |
| `div_euclid` | The quotient of `a` divided by `b` rounded so that `a == b * div_euclid(a, b) + rem_euclid(a, b)`: `div_euclid(-1, 4)` is -1, where `-1 / 4` is 0. |
| `dot` | The dot product: the sum of the componentwise products. |
| `element_product` | The product of the elements, such as the volume of a box's size. |
| `element_sum` | The sum of the elements. |
| `equal` | A mask of where `a == b`. |
| `exp` | `e` raised to `x`. |
| `extend` | `v` with one more element, `last`, at the end. |
| `floor` | The largest whole number not above `x`: `floor(-1.5)` is -2. |
| `fract` | The part of `x` above its floor, `x - floor(x)`: `fract(-0.25)` is 0.75, which is not the digits after the decimal point. |
| `from_angle` | The unit vector at `angle` radians counterclockwise from +X: `(cos, sin)`. |
| `from_axis_angle` | A rotation by `angle` radians about the unit vector `axis`, counterclockwise looking from the tip of `axis` toward the origin. |
| `from_cols` | A 2x2 matrix from its columns. |
| `from_euler` | The rotation of three angles in radians, applied in `order` (see `Euler_Order`), as a `Mat3`, `Mat4`, `Quat`, `DQuat` or `Affine3`. |
| `from_mat` | The rotation of the rotation part of `m` (a `Mat3`, `Mat4` or `Affine3` without scale), as a quaternion of type `Q`. |
| `from_quat` | The rotation of the unit quaternion `q` as a `Mat3`, `Mat4` or `Affine3`. |
| `from_rotation_arc` | The shortest rotation that turns the unit vector `from` onto the unit vector `to`. |
| `from_rotation_arc_2d` | The rotation about Z that turns the 2D unit vector `from` onto the 2D unit vector `to`. |
| `from_rotation_translation` | The matrix that rotates by `rotation`, then translates by `translation`: a placement without scale. |
| `from_rows` | A 2x2 matrix from its rows, so the code reads like the matrix on paper. |
| `from_scale_angle` | A 2x2 matrix that scales by `scale`, then rotates by `angle` radians counterclockwise. |
| `from_scale_angle_translation` | The 2D transform that scales by `scale`, then rotates by `angle` radians counterclockwise, then translates by `translation`: the placement of a sprite. |
| `from_scale_rotation_translation` | The matrix that scales by `scale`, then rotates by `rotation`, then translates by `translation`: the usual way to place an object. |
| `from_scaled_axis` | The rotation of a rotation vector: its direction is the axis and its length the angle in radians, so a physics step can add `angular_velocity * dt`. |
| `frustum_lh_no` | A left-handed perspective projection with depth -1..1 from the edges of the near plane. |
| `frustum_lh_zo` | A left-handed perspective projection with depth 0..1 from the edges of the near plane. |
| `frustum_rh_no` | A right-handed perspective projection with depth -1..1 (OpenGL) from the edges of the near plane. |
| `frustum_rh_zo` | A right-handed perspective projection with depth 0..1 from the edges of the near plane, which may be off-center: `left`, `right`, `bottom` and `top` are measured at distance `near` in front of the... |
| `greater` | A mask of where `a > b`. |
| `greater_eq` | A mask of where `a >= b`. |
| `inverse` | The inverse, so `inverse(m) * m` is the identity, and whether there is one. |
| `is_finite` | Whether every element is finite: not infinite and not NaN. |
| `is_nan` | Whether a float is NaN, the one value that is not equal to itself. |
| `is_near_identity` | Whether `q` is within about a sixth of a degree (0.0028 radians) of no rotation, which `q` and `-q` both count as. |
| `is_normalized` | Whether `v` has length 1, within `2.0e-4` on the squared length (float32 rounding). |
| `length` | The Euclidean length. |
| `length_squared` | The squared length, `dot(v, v)`: cheaper than `length` and enough to compare lengths. |
| `less` | A mask of where `a < b`, element by element. |
| `less_eq` | A mask of where `a <= b`. |
| `log` | The natural logarithm of `x`. |
| `look_at_lh` | The view matrix of a left-handed camera at `eye` looking at `target`: the camera looks down +Z. |
| `look_at_rh` | The view matrix of a right-handed camera at `eye` looking at `target`, with `up` roughly up: it moves the world so the camera sits at the origin looking down -Z. |
| `look_to_lh` | The view matrix of a left-handed camera at `eye` facing `direction`. |
| `look_to_rh` | The view matrix of a right-handed camera at `eye` facing `direction` (any length), with `up` roughly up. |
| `max` | The larger of `a` and `b`; `b` when they are equal or either is NaN. |
| `max_element` | The largest element. |
| `max_position` | The index of the largest element; the first one when several are equal. |
| `midpoint` | The point halfway between `a` and `b`: `(a + b) * 0.5`. |
| `min` | The smaller of `a` and `b`; `b` when they are equal or either is NaN. |
| `min_element` | The smallest element. |
| `min_position` | The index of the smallest element; the first one when several are equal. |
| `mix` | The value `t` of the way from `a` to `b`: `a + (b - a) * t`. |
| `move_towards` | `current` moved toward `target` by at most `max_distance`, stopping at `target` rather than passing it. |
| `nlerp` | Normalized linear interpolation from `a` to `b` (both unit) at `t`, the shorter way round: cheaper than `slerp`, with the same path but uneven speed. |
| `normalize` | `v` scaled to length 1. |
| `normalize_or` | `v` scaled to length 1, or `fallback` when `v` is zero or not finite. |
| `normalize_or_zero` | `v` scaled to length 1, or the zero vector when `v` is zero or not finite. |
| `not_equal` | A mask of where `a != b`. |
| `operator%` | Componentwise remainder, for integer elements: each takes the sign of its dividend, as `%` does on integers. |
| `operator*` | Componentwise product (not a dot or cross product; see `dot` and `cross`). |
| `operator*[]` | Element `i` (0 is `x`), checked against N like an array index. |
| `operator+` | Componentwise sum. |
| `operator-` | Componentwise difference. |
| `operator/` | Componentwise quotient. |
| `operator==` | True when every element is equal, as `==` compares the element type (so a NaN element is never equal). |
| `orthographic_lh_no` | A left-handed orthographic projection with depth -1..1. |
| `orthographic_lh_zo` | A left-handed orthographic projection with depth 0..1: depth runs from +`near` to +`far`. |
| `orthographic_rh_no` | A right-handed orthographic projection with depth -1..1 (OpenGL). |
| `orthographic_rh_zo` | A right-handed orthographic projection with depth 0..1: the box from (`left`, `bottom`, -`near`) to (`right`, `top`, -`far`) becomes x and y in -1..1 and depth 0..1. |
| `perp` | `v` turned 90 degrees counterclockwise: `(-y, x)`. |
| `perp_dot` | The 2D cross product `a.x * b.y - a.y * b.x`: positive when `b` is counterclockwise from `a`, and the signed area of the parallelogram they span. |
| `perspective_infinite_lh_zo` | The left-handed form of `perspective_infinite_rh_zo`: a point at +near lands at depth 0. |
| `perspective_infinite_reverse_lh_zo` | The left-handed form of `perspective_infinite_reverse_rh_zo`: a point at +near lands at depth 1. |
| `perspective_infinite_reverse_rh_zo` | A right-handed perspective projection with reversed depth and no far plane: a point at -near lands at depth 1 and depth falls toward 0 with distance. |
| `perspective_infinite_rh_zo` | A right-handed perspective projection with depth 0..1 and no far plane: a point at -near lands at depth 0 and depth rises toward 1 with distance. |
| `perspective_lh_no` | A left-handed perspective projection with depth -1..1: a point at +near lands at -1 and one at +far at 1. |
| `perspective_lh_zo` | A left-handed perspective projection with depth 0..1: a point at +near lands at depth 0 and one at +far at 1. |
| `perspective_rh_no` | A right-handed perspective projection with depth -1..1 (OpenGL): a point at -near lands at -1 and one at -far at 1. |
| `perspective_rh_zo` | A right-handed perspective projection with depth 0..1 (WebGPU, Vulkan, Metal, Direct3D): the vertical field of view `fov_y` in radians, `aspect` = width / height, and the distances to the near and... |
| `pow` | `x` raised to `power`. |
| `project` | The part of `a` along `onto`: `onto * dot(a, onto) / dot(onto, onto)`. |
| `project_normalized` | The part of `a` along the unit vector `onto`: `onto * dot(a, onto)`. |
| `project_point` | `m` applied to the point `p` followed by the divide by `w`: a world position through a view-projection matrix lands in normalized device coordinates. |
| `radians` | Angles: degrees to radians. |
| `recip` | `1 / x`. |
| `reflect` | `v` mirrored about the plane with unit normal `normal`: how a ball bounces off a wall. |
| `refract` | The direction of a ray `v` (unit length) bent through a surface with unit normal `normal`, where `eta` is the ratio of refractive indices (outside over inside). |
| `reject` | The part of `a` perpendicular to `from`: `a - project(a, from)`. |
| `reject_normalized` | The part of `a` perpendicular to the unit vector `from`: `a - from * dot(a, from)`. |
| `rem_euclid` | The remainder of `a` divided by `b`, from 0 up to but not including `abs(b)`, whatever the signs: `rem_euclid(-1, 4)` is 3, where `-1 % 4` is -1. |
| `rotate` | `v` turned `angle` radians counterclockwise. |
| `rotate_towards` | `a` turned toward `b` by at most `max_angle` radians about their common perpendicular, keeping its length; it stops at `b`'s direction. |
| `rotation` | A 2D rotation by `angle` radians counterclockwise, for `Mat2`, `Mat3` (the same as `rotation_z`) and `Affine2`. |
| `rotation_x` | A rotation by `angle` radians about the X axis, counterclockwise looking from +X toward the origin. |
| `rotation_y` | A rotation by `angle` radians about the Y axis, counterclockwise looking from +Y. |
| `rotation_z` | A rotation by `angle` radians about the Z axis, counterclockwise looking from +Z: in a 2D transform (`Mat3` with `Vec2` points) it is the 2D rotation. |
| `round` | The whole number nearest `x`, halves away from zero: `round(2.5)` is 3 and `round(-2.5)` is -3. |
| `row` | Row `i`. |
| `scale` | A scale by `factors` along the axes. |
| `select` | Each element from `if_true` where the mask is true, from `if_false` where it is false. |
| `sign` | -1, 0 or 1 by the sign of `x`. |
| `signed_angle` | The angle from `a` to `b` in radians, from -pi to pi, positive counterclockwise. |
| `sin` | The sine of `x` radians. |
| `slerp` | Spherical interpolation from the 3-element vector `a` to `b` at `t`: the direction turns at a constant rate along the arc, and the length moves linearly from one length to the other. |
| `splat` | A vector with every element set to `value`. |
| `sqrt` | The square root of `x`, correctly rounded. |
| `swizzle` | The elements named by `pattern`, checked at compile time: 2 to 4 of `x`, `y`, `z`, `w` (or `r`, `g`, `b`, `a`), each one the vector has. |
| `tan` | The tangent of `x` radians. |
| `to_angle` | The angle of a 2D vector from +X in radians, from -pi to pi, positive counterclockwise: the inverse of `from_angle`, times the length. |
| `to_axis_angle` | The axis (unit length) and angle in radians, from 0 to 2 pi, of the unit quaternion `q`. |
| `to_euler` | The three angles in radians that `from_euler` with `order` turns back into this rotation. |
| `to_scale_angle_translation` | The scale, angle and translation that `from_scale_angle_translation` combines, from a `Mat3` or `Affine2` without shear. |
| `to_scale_rotation_translation` | The scale, rotation and translation that `from_scale_rotation_translation` combines, from a `Mat4` (with a `0 0 0 1` bottom row) or `Affine3`... |
| `to_scaled_axis` | The rotation vector of `q`: its direction is the axis and its length the angle in radians, from -pi to pi, so it is the shortest vector `from_scaled_axis`... |
| `transform_point` | `m` applied to the point `p`: rotated, scaled and translated. |
| `transform_vector` | `m` applied to the direction `v`: rotated and scaled but not translated. |
| `translation` | A translation by `offset`: a `Mat4` or `Affine3` from a 3-element offset, or a `Mat3` or `Affine2` (2D transforms) from a 2-element one. |
| `transpose` | Rows and columns swapped. |
| `trunc` | `x` without its fraction, rounding toward zero: `trunc(-1.8)` is -1. |
| `truncate` | `v` without its last element. |

The docs site also lists 4 declarations that have no description.

---

Generated from [`stdlib/Extensions/Linear/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Linear/module.jai) and its doc comments.
