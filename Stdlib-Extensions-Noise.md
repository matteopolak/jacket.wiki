# Extensions/Noise

> **API reference:** [Extensions/Noise on the docs site](https://jacket.matteopolak.com/api/Extensions/Noise) has every declaration with its signature, examples and source link.

Seeded, deterministic noise for procedural content: terrain, clouds, marble, stone cells, random
offsets. Every function is a pure function of its inputs and the seed, so the same program gives
the same result on every machine, in the interpreter and in compiled code, and you can sample
any point without sampling the others. Points are [Vec2](Stdlib-Extensions-Linear), [Vec3](Stdlib-Extensions-Linear) or [Vec4](Stdlib-Extensions-Linear) from `Extensions/Linear`.

#### What each noise looks like

- `gradient_noise` (Perlin improved noise), 1D to 4D: smooth, soft hills and valleys, 0 at every
  whole-number lattice point. Cheap. Slight grain along the axes. Seed 0 matches Ken Perlin's
  improved noise as his 2002 paper describes it.
- `simplex_noise` (OpenSimplex2-style), 1D to 4D: smooth like gradient noise with no axis grain,
  better for terrain seen from above and for clouds. 4D is cheaper than 4D gradient noise. A
  `Simplex_Orientation` turns its lattice so the axes you sample across look the same in every direction.
- `value_noise`, 1D to 4D: random values blended between lattice points. Blobby and visibly
  gridded, but the cheapest, and fine for fast randomness at low resolution.
- `cellular` (Worley noise), 2D to 4D: distances to scattered feature points. `f1` looks like
  bubbles or pits, `f2 - f1` like cracks, scales or stone walls, and `id` gives each cell a
  stable random number.

The first three return a number in [-1, 1]. `Cellular` results are distances in cell units.

#### Layers and warping

One noise has one scale of detail. `fbm` adds octaves of it, each finer by `lacunarity` and weaker
by `gain`, for natural-looking terrain. `ridged` folds the layers into sharp mountain ridges and
`turbulence` into billowing clouds or fire. `warp` pushes a point around with noise before you
sample, which twists the result into flowing, folded shapes. Describe the layers with `Fractal`.

#### Seeds

A `Noise` holds the tables of one seed: `make_noise(seed)`. Pass a pointer to it to every call.
Different seeds give unrelated worlds; the same seed gives the same world. The integer `hash`,
`unit_float` and `random_unit_vector` give per-cell randomness (which tree is on this tile)
with no tables at all.

#### Tiling

The `_tiled` forms repeat every `period` whole lattice cells (for simplex noise, every `period` units),
so a texture made from them has no seam when it wraps. Scale your coordinates so that the texture's width is a whole number of cells.

#### A worked example

```jai
#import "Extensions/Linear";
// A 64 by 64 terrain height map in [0, 1]: five octaves of simplex noise, with the sample
// points warped first so the hills fold and curve.
n := make_noise(2024);
layers := Fractal.{ octaves = 5, lacunarity = 2, gain = 0.5 };
heights: [64 * 64] float32;

for y: 0..63 {
    for x: 0..63 {
        p := Vec2.{ cast(float32) x, cast(float32) y } * 0.03;
        bent := warp(*n, p, 0.4, .{ octaves = 2 }, .SIMPLEX);
        heights[y * 64 + x] = fbm(*n, bent, layers, .SIMPLEX) * 0.5 + 0.5;
    }
}

// Every value is in range, and the same seed rebuilds the same map.
for heights assert(it >= 0 && it <= 1);
again := make_noise(2024);
assert(fbm(*again, warp(*again, Vec2.{ 0.9, 0.9 }, 0.4, .{ octaves = 2 }, .SIMPLEX), layers, .SIMPLEX) * 0.5 + 0.5 == heights[30 * 64 + 30]);

// Stone cells: the distance to the nearest of many random points, and a random grey per cell.
c := cellular(*n, Vec2.{ 3.3, 8.1 });
grey := unit_float(c.id);
assert(c.f1 <= c.f2 && grey >= 0 && grey < 1);

// A texture that tiles every 8 cells: sample it at coordinates that run from 0 to 8.
edge_a := gradient_noise_tiled(*n, Vec2.{ 0.5, 0.5 }, IVec2.{ 8, 8 });
edge_b := gradient_noise_tiled(*n, Vec2.{ 8.5, 0.5 }, IVec2.{ 8, 8 });
assert(edge_a == edge_b);
```

#### Common pitfalls

- Whole-number coordinates: gradient noise is exactly 0 at every integer lattice point, so
  sampling it at `x, y` straight from pixel indices gives a flat zero image. Scale the
  coordinates, for example `* 0.05`, so a cell spans many samples.
- Frequency and octaves are different knobs. Scaling the coordinates changes how large the
  features are. More octaves adds finer detail on top without moving the large shapes. A final
  octave finer than a pixel only adds aliasing.
- Layers are normalized: `fbm`, `ridged` and `turbulence` divide by the total weight, so adding
  octaves does not make the result larger. `fbm` is in [-1, 1], `ridged` and `turbulence` in
  [0, 1].
- Precision: points are `float32`. Far from the origin (beyond a few thousand cells) the spacing
  between samples gets coarse, and coordinates past 1e9 are clamped. Sample around a nearby
  origin for large worlds.
- Tiled forms need whole-number periods, except `simplex_noise_tiled`, whose periods are in the units
  of the point. Tiled simplex noise in 3D and 4D is low in contrast (typical values 0.1 and 0.05), see
  its notes. A `Noise` is about 4 KB: pass it by pointer, do not copy it per call.
- Hashes are for generation, not secrets.

Credits: `simplex_noise` is after OpenSimplex2F by KdotJPG (CC0, https://github.com/KdotJPG/OpenSimplex2);
`LICENSE-opensimplex2` is its text, from commit 4cd120d35bfc27096698de90d1bcbf4f9d359a3b.
`gradient_noise` follows Ken Perlin's improved noise (SIGGRAPH 2002), and seed 0 uses his reference
permutation. `cellular` is Worley noise (Steven Worley, 1996).

## Import

```jai
#import "Extensions/Noise";
```

## Types

| Name | Summary |
| --- | --- |
| `Cell_Distance` | How distance is measured. |
| `Cellular` | What `cellular` finds at a sample point: the distance to the nearest feature point, the distance to the second nearest, and a number that identifies the nearest... |
| `Fractal` | How layers (octaves) of noise are stacked. |
| `Noise` | A seeded noise source: the lookup tables of one seed. |
| `Noise_Kind` | Which basic noise `fbm`, `ridged`, `turbulence` and `warp` layer. |
| `Simplex_Orientation` | How the lattices of `simplex_noise` are turned relative to the axes. |

## Procedures

| Name | Summary |
| --- | --- |
| `cellular` | The nearest and second nearest feature points around a 2D, 3D or 4D `p`. |
| `cellular_tiled` | Cellular noise that repeats: the cells of `period` along each axis are the same as the ones at the start, so a texture of `period` cells tiles. |
| `fbm` | Fractal Brownian motion: the sum of `fractal.octaves` layers of noise, each sampled at `lacunarity` times the frequency of the one before and weighted `gain` times as much. |
| `fbm_tiled` | A repeating `fbm`: the result at `p` equals the result at `p + period` along each axis. |
| `gradient_noise` | Smooth noise in [-1, 1] at `x`, with value 0 at every whole number. |
| `gradient_noise_tiled` | Gradient noise that repeats: the value at `x` equals the value at `x + period`. |
| `hash` | A well-mixed 32-bit number for `value` under `seed`. |
| `make_noise` | The noise source for `seed`. |
| `random_in_unit_ball` | A point picked by `value`, uniformly spread inside the disc (`Vec2`) or ball (`Vec3`) of radius 1. |
| `random_unit_vector` | A direction picked by `value`, uniformly spread over the circle (`Vec2`) or the sphere (`Vec3`), with length 1. |
| `ridged` | Ridged noise: sharp crests where the basic noise crosses zero, like mountain ridges or lightning. |
| `ridged_tiled` | A repeating `ridged`; the same rules as `fbm_tiled`. |
| `sample_noise` | One evaluation of the chosen basic noise at a 2D, 3D or 4D point: the same as calling `gradient_noise`, `simplex_noise`... |
| `signed_float` | Turns a hash into a number from -1 up to, but not including, 1; a multiple of 2^-23. |
| `simplex_noise` | Smooth noise in [-1, 1] at `x`. |
| `simplex_noise_tiled` | Simplex noise that repeats: the value at `x` equals the value at `x + period`. |
| `turbulence` | Turbulence: the sum of the absolute values of the octaves, which turns every zero crossing into a crease. |
| `turbulence_tiled` | A repeating `turbulence`; the same rules as `fbm_tiled`. |
| `unit_float` | Turns a hash into a number from 0 up to, but not including, 1. |
| `value_noise` | Smooth noise in [-1, 1) at `x`. |
| `value_noise_tiled` | Value noise that repeats: the value at `x` equals the value at `x + period`, where `period` is a whole number of cells (at least 1). |
| `warp` | Moves `p` by an amount that is itself noise: each coordinate is shifted by `strength` times an `fbm` sample taken at its own unrelated place in the noise. |

---

Generated from [`stdlib/Extensions/Noise/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Noise/module.jai) and its doc comments. Fix the source, not this page.
