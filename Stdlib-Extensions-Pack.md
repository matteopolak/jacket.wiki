# Extensions/Pack

> **API reference:** [Extensions/Pack on the docs site](https://jacket.matteopolak.com/api/Extensions/Pack) has every declaration with its signature, examples and source link.

Compact encodings for vertex data, textures and network messages: half floats, normalized
integers, packed color formats, unit vectors in 16 to 32 bits, rotations in 32 bits, and a bit
packer for fields of any width. Every conversion is exact where the format allows it and rounds
to nearest otherwise, and gives the same result in the interpreter and in compiled code.

#### Why pack

Memory bandwidth, not arithmetic, limits most graphics and networking code. A vertex of three
`float32` positions, a `float32` normal and a four-float color is 40 bytes; with half positions,
an octahedral normal and an 8-bit color it is 14. A snapshot of a hundred entities every tick
is cheaper to send when a position is 3 x 14 bits than 3 x 32. The packed form is also what the
GPU reads: the layouts here are the bits of Vulkan, OpenGL and Direct3D formats of the same
name, so a packed word uploads as it is.

#### The encodings

- Half floats: `Half` and `to_half` / `to_float`, one value or a [Vec2](Stdlib-Extensions-Linear), [Vec3](Stdlib-Extensions-Linear) or [Vec4](Stdlib-Extensions-Linear)
  (`Half2`, `Half3`, `Half4`). 11 significant bits, range up to 65504. Exact IEEE binary16,
  with subnormals, infinities and NaN.
- Normalized integers: `pack_unorm8` (0 to 1 as 0 to 255), `pack_snorm8` (-1 to 1 as -127 to
  127), and the 16-bit forms, for scalars and vectors, plus the `pack_unorm4x8` style words that
  put four or two values in a `u32`.
- Color words: `pack_rgb10a2` (10 bits per color channel, 2 for alpha), `pack_r11g11b10f` (small
  floats for HDR color) and `pack_rgb9e5` (three mantissas sharing one exponent).
- Unit vectors: `pack_octahedral16`, `pack_octahedral24` and `pack_octahedral32` store a
  direction (a normal or tangent) as two coordinates on an unfolded octahedron.
- Rotations: `pack_quat32` and `pack_quat64` store a unit quaternion as its three smallest
  components and the index of the largest.
- Bits: `Bit_Writer` and `Bit_Reader` write and read values of 1 to 64 bits, and
  `write_quantized` stores a float over a known range in a chosen number of bits.

For the byte order of whole integers use `byte_swap` from `Bit_Operations`; the encodings here
are values, and where they go in memory is up to you.

#### A worked example

```jai
#import "Extensions/Linear";
// A vertex: half positions, an octahedral normal and an 8-bit color.
Vertex :: struct {
    position: Half3; // 6 bytes
    normal: u32; // 4 bytes, 24 bits used
    color: Vec(4, u8); // 4 bytes
}

make_vertex :: (position: Vec3, normal: Vec3, color: Vec4) -> Vertex {
    return .{ to_half(position), pack_octahedral24(normal), pack_unorm8(color) };
}

v := make_vertex(Vec3.{ 1.5, -2, 100 }, Vec3.{ 0, 0, 1 }, Vec4.{ 1, 0.5, 0, 1 });
assert(to_float(v.position) == Vec3.{ 1.5, -2, 100 });
assert(unpack_octahedral24(v.normal) == Vec3.{ 0, 0, 1 });
assert(unpack_unorm8(v.color) == Vec4.{ 1, 128.0 / 255, 0, 1 });

// A network snapshot: an entity id (10 bits), a position over -500 to 500 in 14 bits
// per axis, a step of 0.06, and a heading as a 32-bit quaternion.
w: Bit_Writer;
write_bits(*w, 731, 10);
write_quantized(*w, 123.4, -500, 500, 14);
write_quantized(*w, -87.6, -500, 500, 14);
write_bits(*w, pack_quat32(from_axis_angle(Quat, Vec3.Y, 0.7)), 32);

r := Bit_Reader.{ bytes = bit_writer_bytes(*w) };
assert(read_bits(*r, 10) == 731);
assert(Math.abs(read_quantized(*r, -500, 500, 14) - 123.4) < 0.04);
assert(Math.abs(read_quantized(*r, -500, 500, 14) - -87.6) < 0.04);
assert(Math.abs(angle_between(unpack_quat32(cast(u32) read_bits(*r, 32)), from_axis_angle(Quat, Vec3.Y, 0.7))) < 0.005);
assert(w.bytes.count == 9); // 70 bits
free_bit_writer(*w);
```

#### Common pitfalls

- Half floats have 11 significant bits: integers above 2048 are not all exact, and a position
  such as 5000.3 is only good to about 4. Use them for values that are small or relative to a
  local origin, not for world coordinates.
- Normalized integers clamp: `pack_unorm8` of 1.2 is 255. A value that must keep its range, such
  as an HDR color, belongs in `pack_r11g11b10f`, `pack_rgb9e5` or halves.
- `snorm` formats have no -128: `pack_snorm8` gives -127 to 127 so that 0 is exact and the range is
  symmetric, and `unpack_snorm8` reads -128 as -1.
- R11G11B10F and RGB9E5 have no sign: negative values become 0. RGB9E5 shares an exponent, so a
  small channel next to a large one loses precision, and R11G11B10F has no alpha.
- Octahedral and quaternion encodings are lossy: a direction comes back with its length set to 1,
  within a stated angle (0.7, 0.05 and 0.003 degrees for 16, 24 and 32 bits). Normals that are
  not unit length lose their length.
- Quaternions: `q` and `-q` are the same rotation and pack alike. A zero quaternion packs as the
  identity.
- The bit packer fills each byte from its lowest bit and a value's low bit goes first. Read
  fields in the order and widths you wrote them, and check `overrun` after reading untrusted data.

## Import

```jai
#import "Extensions/Pack";
```

## Types

| Name | Summary |
| --- | --- |
| `Bit_Reader` | Reads bits back in the order `Bit_Writer` wrote them. |
| `Bit_Writer` | Collects bits into bytes. |
| `Half` | A half-precision float, stored as its 16 bits. |
| `Half2` | A vector of 2 half-precision floats. |
| `Half3` | A vector of 3 half-precision floats. |
| `Half4` | A vector of 4 half-precision floats. |

## Constants

| Name | Summary |
| --- | --- |
| `B10_MAX` | The largest finite value of the 10-bit (blue) channel of `pack_r11g11b10f`, 64512. |
| `HALF_MAX` | The largest finite half, 65504. |
| `HALF_SMALLEST_NORMAL` | The smallest positive half that has full precision, 2^-14. |
| `HALF_SMALLEST_SUBNORMAL` | The smallest positive half, 2^-24. |
| `R11_MAX` | The largest finite value of the 11-bit (red and green) channels of `pack_r11g11b10f`, 65024. |
| `RGB9E5_MAX` | The largest value `pack_rgb9e5` stores, 65408. |

## Procedures

| Name | Summary |
| --- | --- |
| `align_to_byte` | Pads the last byte with zero bits so the next write starts on a byte boundary. |
| `bit_writer_bytes` | The bytes written so far, the last one padded with zero bits. |
| `dequantize` | The value at level `level` of `2^bits` evenly spaced levels from `low` to `high`. |
| `free_bit_writer` | Frees the bytes and resets the writer. |
| `octahedral_decode` | The unit direction for a point of the octahedral square. |
| `octahedral_encode` | Maps a direction to a point of the square from (-1, -1) to (1, 1) by folding the sphere onto an octahedron and flattening it: the upper hemisphere (z >= 0) fills the diamond `\|x\| + \|y\| <= 1` and the... |
| `pack_octahedral16` | A direction in 16 bits: `octahedral_encode` with each coordinate as an 8-bit signed normalized integer, `x` in the low byte. |
| `pack_octahedral24` | A direction in 24 bits, in the low bits of a `u32`: each coordinate a 12-bit signed normalized integer. |
| `pack_octahedral32` | A direction in 32 bits: each coordinate a 16-bit signed normalized integer. |
| `pack_quat32` | A unit quaternion in 32 bits. |
| `pack_quat64` | A unit quaternion in 64 bits: the same layout as `pack_quat32` with 20-bit components in the low 60 bits and the index of the largest in bits 60 and 61. |
| `pack_r11g11b10f` | A `Vec3` of non-negative floats as one word of three small floats with no sign bit: red and green are 11 bits (5 exponent, 6 mantissa) and blue is 10 bits (5 exponent, 5 mantissa), red in bits 0 to... |
| `pack_rgb10a2` | A `Vec4` of red, green, blue and alpha, each 0 to 1, as one word: red in bits 0 to 9, green in 10 to 19, blue in 20 to 29 (10 bits each, 0 to 1023) and alpha in bits 30 and 31 (2 bits, 0 to 3). |
| `pack_rgb9e5` | A `Vec3` of non-negative floats as one word with a shared exponent: three 9-bit mantissas and one 5-bit exponent, red in bits 0 to 8, green in 9 to 17, blue in 18 to 26 and the exponent in 27 to 31. |
| `pack_snorm16` | A float from -1 to 1 as a signed 16-bit integer, -32767 to 32767. |
| `pack_snorm2x16` | A `Vec2` of -1 to 1 as two signed 16-bit integers in a `u32`, `x` in the low half. |
| `pack_snorm4x8` | A `Vec4` of -1 to 1 as four signed bytes in a `u32`, `x` in the lowest byte. |
| `pack_snorm8` | A float from -1 to 1 as a signed byte, -127 to 127. |
| `pack_unorm16` | A float from 0 to 1 as a 16-bit integer, 0 to 65535. |
| `pack_unorm2x16` | A `Vec2` as two 16-bit integers in a `u32`, `x` in the low half: GLSL's `packUnorm2x16`. |
| `pack_unorm4x8` | A `Vec4` as four bytes in a `u32`, `x` in the lowest byte: the memory order of an RGBA8 pixel on a little-endian machine, and GLSL's `packUnorm4x8`. |
| `pack_unorm8` | A float from 0 to 1 as a byte, 0 to 255. |
| `quantize` | The level number of `x` among `2^bits` evenly spaced levels from `low` to `high`: 0 for `low`, `2^bits - 1` for `high`. |
| `read_bits` | Reads `count` bits (0 to 64) as an unsigned value. |
| `read_bool` | Reads one bit. |
| `read_quantized` | Reads a value written by `write_quantized` with the same `low`, `high` and `bits`. |
| `skip_to_byte` | Skips to the next byte boundary. |
| `to_float` | Converts to `float32`. |
| `to_half` | Converts to the nearest half, rounding ties to even. |
| `unpack_octahedral16` | The direction a `pack_octahedral16` value stands for, with length 1. |
| `unpack_octahedral24` | The direction a `pack_octahedral24` value stands for, with length 1. |
| `unpack_octahedral32` | The direction a `pack_octahedral32` value stands for, with length 1. |
| `unpack_quat32` | The rotation a `pack_quat32` value stands for, as a unit quaternion. |
| `unpack_quat64` | The rotation a `pack_quat64` value stands for, as a unit quaternion. |
| `unpack_r11g11b10f` | The three floats of a word made by `pack_r11g11b10f`. |
| `unpack_rgb10a2` | The four channels of a word made by `pack_rgb10a2`, each from 0 to 1. |
| `unpack_rgb9e5` | The three floats of a word made by `pack_rgb9e5`: each mantissa times `2^(exponent - 24)`. |
| `unpack_snorm16` | A signed 16-bit integer as a float from -1 to 1. -32768 gives -1. |
| `unpack_snorm2x16` | The two halves of a `u32` as a `Vec2` from -1 to 1, the low half in `x`. |
| `unpack_snorm4x8` | The four signed bytes of a `u32` as a `Vec4` from -1 to 1, the lowest byte in `x`. |
| `unpack_snorm8` | A signed byte as a float from -1 to 1. -128 gives -1. |
| `unpack_unorm16` | A 16-bit integer as a float from 0 to 1. |
| `unpack_unorm2x16` | The two halves of a `u32` as a `Vec2` from 0 to 1, the low half in `x`. |
| `unpack_unorm4x8` | The four bytes of a `u32` as a `Vec4` from 0 to 1, the lowest byte in `x`. |
| `unpack_unorm8` | A byte as a float from 0 to 1. |
| `write_bits` | Appends the low `count` bits of `value` (0 to 64). |
| `write_bool` | Appends one bit. |
| `write_quantized` | Appends `x`, clamped to `low` to `high`, as one of `2^bits` evenly spaced levels (`bits` 1 to 32). |

---

Generated from [`stdlib/Extensions/Pack/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Pack/module.jai) and its doc comments. Fix the source, not this page.
