# Math

> **API reference:** [Math on the docs site](https://jacket.matteopolak.com/api/Math) has every declaration with its signature, examples and source link.

Vectors, quaternions, matrices, planes and the scalar math functions they build on.

Conventions, used throughout:
- Vectors, quaternions and matrices hold `float` (32-bit) components. A quaternion stores `x, y, z` (the vector part) and `w` (the scalar part); `Quaternion.{}` is the identity rotation.
- Coordinate systems are right-handed and angles are in radians, counter-clockwise looking down the axis towards the origin.
- Matrices are stored row-major: `_rc` is row `r`, column `c`, `v[r]` is row `r` as a vector and `coef[r][c]` and `floats[r * columns + c]` index the same storage. Vectors are columns, so `m * v` transforms `v`, and `a * b` applies `b` first. A transform's translation sits in the last column (`_14`, `_24`, `_34`).
- Vector operators `+ - * /` and `==` work component by component, `vector * float` scales, and `float / vector` divides the scalar by each component. Quaternion `*` is the Hamilton product; matrix `*` is the matrix product, and `+`, `-` and `* float` are element-wise.
- Float edge cases follow IEEE 754: NaN compares unequal to everything, so `==` on a vector holding a NaN is false.

```jai
a := xyz(1, 2, 3);
b := xyz(4, 5, 6);
assert(a + b == xyz(5, 7, 9));
assert(dot(a, b) == 32);
assert(cross(xyz(1, 0, 0), xyz(0, 1, 0)) == xyz(0, 0, 1));
assert(length(xyz(3, 4, 0)) == 5);

m := make_translation_matrix4(xyz(10, 0, 0));
assert(transform_point(m, xyz(1, 2, 3)) == xyz(11, 2, 3));
```

## Import

```jai
#import "Math";
```

## Types

| Name | Summary |
| --- | --- |
| `AnyMatrix` | A marker struct that matches every matrix type of this module (`Matrix2`, `Matrix3`, `Matrix4x3`, `Matrix4`); use it as `$T/interface AnyMatrix` to write one procedure for all of them, which can then... |
| `AnyMatrix2` | A plain struct of the four fields `_11` to `_22`, used as an interface type for procedures that accept any 2x2 matrix. |
| `AnyMatrix3` | A plain struct of the nine fields `_11` to `_33`, used as an interface type: `transform_vector`, `scale`, `set_rotation` and others accept any struct with those fields, which includes `Matrix4`. |
| `AnyMatrix4x3` | A plain struct of the twelve fields `_11` to `_34`, used as an interface type: `transform_point` accepts any struct with those fields, which includes `Matrix4`. |
| `AnyVector2` | A plain two-float struct with `x` and `y`, used as an interface type: a procedure taking `$T/interface AnyVector2` accepts any struct with those fields, not just `Vector2`. |
| `Matrix2` | A 2x2 matrix, row-major: `_11, _12, _21, _22`, also `v[row]` as `Vector2` rows, `coef[row][col]` and `floats[4]`. |
| `Matrix3` | A 3x3 matrix, row-major: `_11` to `_33`, also `v[row]` as `Vector3` rows, `coef[row][col]` and `floats[9]`. |
| `Matrix4` | A 4x4 matrix, row-major: `_11` to `_44`, also `v[row]` as `Vector4` rows, `coef[row][col]`, `floats[16]` and `mat4x3` for the top three rows. |
| `Matrix4x3` | A 3x4 affine transform, row-major: three rows of four (`_11` to `_34`), so there is no bottom row and the transform is a rotation or scale part in the left 3x3 and a translation in `_14`, `_24`... |
| `Plane3` | A plane `a*x + b*y + c*z + d = 0` stored as `a, b, c, d`; `normal` is the `(a, b, c)` part and `vector4` the four coefficients. |
| `Quaternion` | A rotation as `x, y, z, w`, with the vector part in `xyz` and the scalar part last. |
| `Vector2` | A 2D vector with fields `x` and `y`, also reachable as the array `component`. |
| `Vector3` | A 3D vector with fields `x`, `y`, `z`, also reachable as the array `component`; `xy` and `yz` view two of the fields as a `Vector2`. |
| `Vector4` | A 4D vector with fields `x`, `y`, `z`, `w`, also reachable as the array `component`; `xy`, `yz`, `zw` view pairs as a `Vector2` and `xyz`, `yzw` triples as a `Vector3`. |

## Constants

| Name | Summary |
| --- | --- |
| `DP1` | The first of three pieces `DP1 + DP2 + DP3` that together hold pi/4 to more precision than a `float64`, so that a multiple of pi/4 can be subtracted from a large angle without losing its low bits... |
| `DP2` | The second piece of pi/4 for argument reduction; see `DP1`. |
| `DP3` | The third piece of pi/4 for argument reduction; see `DP1`. |
| `FLOAT16_MAX` | The largest finite half-precision value, 65504, as a `float`. |
| `FLOAT32_INFINITY` | Positive infinity as a `float`. |
| `FLOAT32_MAX` | The largest finite `float`, about 3.4028235e38. |
| `FLOAT32_MIN` | The smallest positive normal `float`, about 1.1755e-38. |
| `FLOAT32_NAN` | A quiet-or-signalling NaN (bit pattern `0x7FBFFFFF`) as a `float`. |
| `FLOAT64_INFINITY` | Positive infinity as a `float64`. |
| `FLOAT64_MAX` | The largest finite `float64`, about 1.7976931348623157e308. |
| `FLOAT64_MIN` | The smallest positive normal `float64`, about 2.2250738585072014e-308. |
| `FLOAT64_NAN` | A NaN (bit pattern `0x7FF7FFFFFFFFFFFF`) as a `float64`; test for it with `isnan`. |
| `LOSSTH` | An angle magnitude of about 1.07e9 (2^30) beyond which a trigonometric function written with `DP1` to `DP3` reduction has lost every significant digit. |
| `Matrix2_Identity` | The 2x2 identity: ones on the diagonal, zeros elsewhere. |
| `Matrix3_Identity` | The 3x3 identity: ones on the diagonal, zeros elsewhere. |
| `Matrix4_Identity` | The 4x4 identity: ones on the diagonal, zeros elsewhere. |
| `PI` | Pi as a `float` (3.1415927). |
| `PI64` | Pi as a `float64` (3.141592653589793). |
| `S16_MAX` | The largest `s16`, 32767. |
| `S16_MIN` | The smallest `s16`, -32768. |
| `S32_MAX` | The largest `s32`, 2147483647. |
| `S32_MIN` | The smallest `s32`, -2147483648. |
| `S64_MAX` | The largest `s64`, 9223372036854775807. |
| `S64_MIN` | The smallest `s64`, -9223372036854775808. |
| `S8_MAX` | The largest `s8`, 127. |
| `S8_MIN` | The smallest `s8`, -128. |
| `SQRT2` | The square root of 2 as an untyped floating constant (about 1.41421356). |
| `SQRTH` | One over the square root of 2 (about 0.70710678), the square root of one half. |
| `TAU` | The circle constant 2*PI as a `float`: the `float` nearest 2*PI, which is twice `PI` (6.2831855). |
| `TAU64` | The circle constant 2*PI at `float64` precision. |
| `U16_MAX` | The largest `u16`, 65535. |
| `U32_MAX` | The largest `u32`, 4294967295. |
| `U64_MAX` | The largest `u64`, 18446744073709551615. |
| `U8_MAX` | The largest `u8`, 255. |

## Procedures

| Name | Summary |
| --- | --- |
| `abs` | The absolute value. |
| `acos` | The arc cosine in radians, in [0, pi]. |
| `adjoint_transpose` | The matrix of cofactors of a `Matrix3`: its rows are the cross products of the other two rows. |
| `asin` | The arc sine in radians, in [-pi/2, pi/2]. |
| `atan` | The arc tangent of `x` in radians, in (-pi/2, pi/2). |
| `atan2` | The angle of the point (`x`, `y`) from the positive x axis in radians, in [-pi, pi], using the signs of both to pick the quadrant. |
| `ceil` | The smallest whole number not below `x`, as a `float` or `float64`. |
| `Clamp` | Limits the value `pointer` points to into [`low`, `high`], in place. |
| `column` | Column `i` (0-based) of a `Matrix4` as a `Vector4`. |
| `conjugate` | The conjugate `(-x, -y, -z, w)`. |
| `cos` | The cosine of `x` in radians, as a `float` or `float64`. |
| `cot` | The cotangent `cos(x) / sin(x)` for `float64`. |
| `cross` | The same procedure as `cross_product`. |
| `cross_product` | The cross product of two `Vector3`: perpendicular to both, with length `\|a\|\|b\|sin(angle)`, and zero when they are parallel. |
| `determinant` | The determinant of a `Matrix4`, by cofactor expansion along the first row, as a `float`. |
| `distance` | The distance between two points, `length(a - b)`. |
| `distance_squared` | The squared distance between two points, `length_squared(a - b)`. |
| `dot` | The same procedure as `dot_product`. |
| `dot_product` | The dot product of two vectors (or two quaternions), the sum of the products of matching components. |
| `exp` | `e` raised to `x`. |
| `floor` | The largest whole number not above `x`, as a `float` or `float64`. |
| `fmod_cycling` | `x` wrapped into [0, `divisor`) as `x - floor(x / divisor) * divisor`: the result has the sign of `divisor`, so a negative `x` cycles around instead of going negative (unlike the C `fmod`). |
| `frac` | The fractional part `x - floor(x)`, always in [0, 1) for finite `x`. |
| `frexp` | Splits a `float64` into a fraction and a power of two, `x = fraction * 2^exponent` with `abs(fraction)` in [0.5, 1). |
| `get_axis_and_angle` | Returns the rotation of a quaternion as `x, y, z, theta`: a unit axis and the angle in radians, in `float64`. |
| `get_normal` | The `(a, b, c)` normal of a plane (the same as its `normal` field). |
| `get_rotation` | Extracts a unit quaternion from the 3x3 part of a rotation matrix. |
| `identity` | Sets the matrix `m` points to the identity, for any of the matrix types. |
| `identity_of` | A new identity matrix of the matrix type `T`. |
| `inverse` | The inverse of a matrix, returned as `(success, result)`. |
| `inverse_lengyel` | Inverts a `Matrix4` through its adjugate and determinant, returning `(success, result)`. |
| `is_finite` | True when `x` is neither NaN nor infinite. |
| `is_nan_is_inf` | Returns two booleans for a `float` or `float64`: whether it is NaN, and whether it is an infinity of either sign. |
| `isinf` | True when `x` is positive or negative infinity. |
| `isnan` | True when `x` is NaN. |
| `ldexp` | `x * 2^pw2`, computed exactly by exponent arithmetic (the inverse of `frexp`). |
| `length` | The Euclidean length of a vector or quaternion. |
| `length_squared` | The squared length of a vector, `dot(a, a)`. |
| `lerp` | The linear interpolation `a + (b - a) * t`: `a` at `t = 0`, `b` at `t = 1`. |
| `log` | The natural logarithm. |
| `make_an_orthonormal_basis` | Returns two unit vectors `(y_axis, z_axis)` that together with `x_axis` (which need not be unit length) form a right-handed orthonormal basis, `y = z cross x`. |
| `make_frustum_matrix` | A perspective projection from the frustum with its near plane at distance `n` spanning `l..r` by `b..t`, and its far plane at `f`. |
| `make_look_at_matrix` | A view matrix for a camera at `viewpoint` looking at `look_at`, with `reference_up_vector` fixing the roll. |
| `make_matrix3` | The upper-left 3x3 of any matrix with those fields, as a `Matrix3`. |
| `make_matrix4` | Extends a 3x3 matrix to a `Matrix4`: the 3x3 in the corner, zero translation, and 1 at `_44`. |
| `make_matrix_from_columns` | A matrix whose first three columns are `xprime`, `yprime`, `zprime`: it sends the x, y and z axes to those vectors. |
| `make_matrix_from_rows` | A matrix whose first three rows are the vectors `xprime`, `yprime`, `zprime` (the rest as in the identity). |
| `make_plane` | Builds a `Plane3` from four coefficients `a, b, c, d`, a `Vector4`, a normal and a `d`, or a normal and a point on the plane (then `d = -dot(normal, point)`). |
| `make_projection_matrix` | A symmetric perspective projection from a vertical field of view in radians, the aspect ratio (width over height), and the near and far distances. |
| `make_scale_matrix4` | A `Matrix4` that scales x, y and z by the components of `v` and leaves the translation at zero. |
| `make_translation_matrix4` | A `Matrix4` that moves points by `v`: the identity with `v` in the last column. |
| `make_vector2` | A `Vector2` with both components set to `x`. |
| `make_vector3` | A `Vector3` with all components set to `x`, or one built from an array of three floats, or from a `Vector2` and a `z`. |
| `make_vector4` | A `Vector4` with all components set to `x`, or one built from a `Vector3` and a `w`, or a `Vector2` and a `z` and `w`. |
| `math_struct_printer` | A struct printer for the types of this module: a vector or quaternion prints as `(x, y, z)`, a plane as its four coefficients and a matrix one row per line (via `print_matrix`), every number with six... |
| `max` | The component-wise maximum of two vectors. |
| `min` | The component-wise minimum of two vectors. |
| `multiply` | Multiplies a vector by a scalar (`v * f`), or applies a matrix to a column vector (`m * v`) or to another matrix (`a * b`). |
| `nlerp` | Interpolates between two quaternions by blending their components and normalizing the result: cheap, with a non-constant angular speed. |
| `normalize` | Scales a vector or quaternion to length 1. |
| `normalize_or_identity` | Normalizes a quaternion in place and returns the length it had. |
| `normalized_plane_from_points` | The plane through three points, with a unit normal `cross(p1 - p0, p2 - p0)`: the normal points towards the side from which `p0, p1, p2` appear counter-clockwise. |
| `operator*` | Multiplies every component of `a` by `k`. |
| `operator+` | Adds `a` and `b` component by component. |
| `operator-` | Subtracts `b` from `a` component by component. |
| `operator/` | Divides every component of `a` by `k`. |
| `operator==` | Returns whether every component of `a` equals the matching component of `b`. |
| `orthographic_projection_matrix` | An orthographic projection of the box `left..right`, `bottom..top`, `near..far` (distances in front of the camera, which looks along -z) into clip space. |
| `plane_dot` | `dot(plane.normal, v) + plane.d`: the signed distance from point `v` to the plane if the normal has unit length (positive on the side of the normal, zero on the plane), otherwise that distance times... |
| `plane_from_point_and_normal` | A plane through `point` with the given `normal`: `make_plane(normal, point)`. |
| `polar_decomp` | Splits a `Matrix3` into `Q * S` (the polar decomposition), returned as `(Q, S, det)`: `Q` is an orthogonal matrix (a rotation, or a rotation with a flip when the determinant is negative), `S` is... |
| `pow` | `x` raised to `y`, for `float` and `float64` (the `float` form computes in `float64` and rounds). |
| `print_matrix` | A struct printer that prints a `Matrix2`, `Matrix3`, `Matrix4` or `Matrix4x3` as one row per line, each row as `(a, b, c)` with six decimal places and followed by a newline. |
| `reflect_cols` | Multiplies the matrix pointed to by the reflection `I - u u^T` from the right, in place: every row vector `v[i]` becomes `v[i] - u * dot(v[i], u)`. |
| `reflect_rows` | Multiplies the matrix pointed to by the reflection `I - u u^T` from the left, in place: the same reflection as `reflect_cols` applied to the columns instead of the rows (it transposes, reflects and... |
| `rgb` | The same procedure as `xyz`, named for colors: red, green and blue as a `Vector3`. |
| `rgba` | The same procedure as `xyzw`, named for colors: red, green, blue and alpha as a `Vector4`. |
| `rotate` | Rotates a vector or a matrix. |
| `rotation_matrix` | The rotation matrix of a unit quaternion as a new matrix of type `T` (`Matrix3` or `Matrix4`, which has an identity translation). |
| `row` | Row `i` (0-based) of a `Matrix4` as a `Vector4`. |
| `saturate` | Clamps to [0, 1]: `float`, `float64`, and each component of a vector. |
| `scale` | Multiplies the columns of a matrix by `s` (all three) or by `v.x`, `v.y`, `v.z` respectively, which is `m * scale_matrix`: the scale is applied to points first, then `m`'s own transform. |
| `set_from_axis_and_angle` | Sets a quaternion to the rotation by `theta` radians about `v` (or `x, y, z`), counter-clockwise looking down the axis. |
| `set_rotation` | Writes the 3x3 rotation matrix of a unit quaternion into a `Matrix3` or any matrix with the 3x3 fields (a `Matrix4` keeps the rest of it unchanged). |
| `signbit` | 1 when the sign bit of `x` is set and 0 otherwise, as a `u64`. |
| `sin` | The sine of `x` in radians, as a `float` or `float64`. |
| `sin_or_cos` | `sin(x)` when the compile-time flag `IS_SIN` is true, otherwise `cos(x)`, for `float64`. |
| `slerp` | Spherical interpolation between two unit quaternions: constant angular speed from `start` at `t = 0` to `end` at `t = 1`. |
| `sqrt` | The square root of `x` as a `float` or `float64`, correctly rounded. |
| `square` | `a * a`, for any type with `*`. |
| `tan` | The tangent of `x` in radians, computed as `sin(x) / cos(x)`, so it is huge but finite near odd multiples of pi/2 and gives NaN for an infinite argument. |
| `transform_point` | Transforms a position by the 3x3 part of a `Matrix4` or `Matrix4x3` and then adds its translation column, treating the point as having `w = 1`. |
| `transform_vector` | Transforms a direction by the 3x3 part of a matrix (`Matrix3`, `Matrix4`, `Matrix4x3`): rotation and scale apply, translation does not. |
| `translate` | Adds `t` to the translation column of a `Matrix4` and returns the result; given a pointer it changes the matrix. |
| `transpose` | The transpose of a `Matrix3` or `Matrix4` (rows become columns), as a new matrix; given a pointer, it transposes in place. |
| `unit_vector` | `v` scaled to length 1, or `v` unchanged when it is zero (a zero vector has no direction, so it is returned as it is, signs of zero kept). |
| `xy` | Builds a `Vector2` from two components, or from one number for both. |
| `xyz` | Builds a `Vector3` from three components, from one number for all three, from an array of three floats, or from a `Vector2` and a `z`. |
| `xyzw` | Builds a `Vector4` from four components, from one number for all four, from a `Vector3` and a `w`, or from a `Vector2` plus `z` and `w`. |

---

Generated from [`stdlib/Math/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Math/module.jai) and its doc comments. Fix the source, not this page.
