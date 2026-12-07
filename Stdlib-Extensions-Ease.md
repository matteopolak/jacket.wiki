# Extensions/Ease

> **API reference:** [Extensions/Ease on the docs site](https://jacket.matteopolak.com/api/Extensions/Ease) has every declaration with its signature, examples and source link.

Easing curves, tweens, smoothing and springs for animation, UI and game feel.

```jai
#import "Extensions/Ease";

// Slide an object from x = 0 to x = 100 over two seconds, easing out.
slide := make_tween(0.0, 100.0, 2.0, out_cubic);

x := advance(*slide, 1.0); // one second in
assert(x > 85 && x < 90); // out_cubic is fast at the start: 87.5 after half the time
x = advance(*slide, 1.5); // past the end: clamped
assert(x == 100 && finished(slide));
```

#### The idea

Animation is a value that changes over time. The simplest way to change a value from `a` to `b`
is a straight line, `a + (b - a) * t`, where `t` is progress from 0 to 1. Straight lines look
mechanical: things start and stop instantly. Real objects speed up and slow down.

An *easing curve* reshapes progress. It is a procedure `(t: float32) -> float32` that takes the
linear progress `t` (0 at the start, 1 at the end) and returns the eased progress. You then
blend with the eased value instead:

```jai
eased := in_out_cubic(0.25); // slow start: 0.0625
position := interpolate(10.0, 20.0, eased);
assert(eased == 0.0625 && position == 10.625);
```

Every curve here starts at 0 and ends at 1. Some leave the 0..1 range in between on purpose:
`back` overshoots, `elastic` wobbles and `bounce` rebounds off the end.

#### Choosing a curve

Each family comes in three forms: `in_` starts slowly and finishes fast (things that leave),
`out_` starts fast and finishes slowly (things that arrive, the usual choice for UI), and
`in_out_` does both (things that move from rest to rest).

| Family | Character |
| --- | --- |
| `quad`, `cubic`, `quart`, `quint` | Increasingly strong acceleration, powers 2 to 5. `cubic` is a good default. |
| `sine` | The gentlest curve. |
| `expo` | Very sharp: almost nothing happens, then everything. |
| `circ` | Starts or ends at a vertical tangent, like a quarter circle. |
| `back` | Pulls back first or overshoots, like a wind-up. |
| `elastic` | Overshoots and oscillates like a spring. |
| `bounce` | Hits the end and rebounds, like a dropped ball. |
| `linear` | No easing; `smoothstep` and `smootherstep` are smooth S-curves that clamp `t`. |

`cubic_bezier` is the CSS `cubic-bezier(x1, y1, x2, y2)` curve, so a curve designed in a
browser or a design tool can be used as it is. `steps` jumps in stages for sprite sheets and
ticking effects.

#### Driving a tween each frame

A `Tween` holds a start, an end, a duration in seconds, an easing curve and how much time has
passed. Each frame, call `advance` with the frame time; it returns the current value.

```jai
Fade :: struct {
    alpha: Tween(float32);
}

fade := Fade.{ make_tween(cast(float) 0.0, 1.0, 0.5, out_quad) };

frame_time := 1.0 / 60;
shown: float32;

while !finished(fade.alpha) {
    shown = advance(*fade.alpha, frame_time);
    // ... draw with `shown` ...
}
assert(shown == 1);
```

A tween works for floats, the color types of `Extensions/Color` and vector types of your own
(see "Types" below). When the goal moves, call `retarget`: it restarts from wherever the value
is now, so the motion never jumps.

#### Damping and springs

A tween has a fixed duration. For something that keeps following a changing target, such as a
camera or a health bar, use one of the two follow-the-target tools instead.

- `damp` moves a value toward a target by a fraction each frame, written so the result is the
  same at any frame rate. `current = damp(current, target, 8, dt)` is the standard smoothed
  follow. It never overshoots and slows down as it arrives. `smoothing` is a rate: about
  2.3 / smoothing seconds to cover 90% of the remaining distance.
- A `Spring` keeps a velocity as well as a value. It is critically damped: it reaches the
  target as fast as it can without overshooting, and it carries momentum, so changing the target
  mid-motion curves smoothly instead of turning on a sharp corner. `update` steps it.

```jai
follow := make_spring(0.0, 12);
target := 10.0;
for 0..119 update(*follow, target, 1.0 / 60); // two seconds of frames
assert(follow.value > 9.99 && follow.value < 10.0);
```

#### Pitfalls

- Multiply by `dt`, never by a constant per frame: a fixed `current += (target - current) * 0.1`
  runs twice as fast at 120 fps as at 60. `damp` and `update` already account for `dt`.
- Curves are not clamped. `in_back(-0.5)` is meaningful and `in_quad(2)` is 4. `tween` and
  `advance` clamp progress to 0..1; the bare curves do not.
- `elastic`, `back` and `bounce` leave the range 0..1, so an eased color or alpha can go below 0
  or above 1. Clamp before using it.
- Use floats. An `int` value truncates the blend; convert to a float first.
- Curves are plain procedures with no captured state, so a `Tween` can only hold a curve with
  fixed numbers. For a runtime-chosen `cubic_bezier` or `steps`, call it yourself and pass the
  result to `interpolate`; for compile-time numbers, bake them: `#bake_arguments steps(n = 4)`.

#### Types

`interpolate`, `tween`, `damp`, `Tween` and `Spring` take any type `T` that has `+`, `-` and `*`
by a `float32`: `float32`, `float64`, the color types of `Extensions/Color`, and any type whose
operators are declared beside it. A vector type of your own works without this module importing
yours.

```jai
Point :: struct {
    x: float32;
    y: float32;
}

operator + :: (a: Point, b: Point) -> Point {
    return .{ a.x + b.x, a.y + b.y };
}
operator - :: (a: Point, b: Point) -> Point {
    return .{ a.x - b.x, a.y - b.y };
}
operator * :: (a: Point, s: float32) -> Point {
    return .{ a.x * s, a.y * s };
}

slide := make_tween(Point.{ 0, 0 }, Point.{ 10, 20 }, 1.0, out_cubic);
at := advance(*slide, 0.5);
assert(at.x == 8.75 && at.y == 17.5);
```

#### Where next

`remap` and `inverse_lerp` convert between ranges (health to bar width, distance to volume).
`tween` is the one-call version without state. `Extensions/Color` has the types to animate,
and its mix procedures are the right way to blend colors rather than tweening bytes.

Credits: the standard curves (quad to bounce) are Robert Penner's easing equations (MIT License and
3-Clause BSD License, Copyright (c) 2001 Robert Penner), in `LICENSE-penner` in this folder.
`cubic_bezier` and the steps follow CSS Easing Functions (W3C). Tests translated from
web-platform-tests carry their license in `tests/`.

## Import

```jai
#import "Extensions/Ease";
```

## Types

| Name | Summary |
| --- | --- |
| `Easing` | An easing curve: maps linear progress `t` (0 to 1) to eased progress. |
| `Step_Jump` | Where `steps` jumps. |

## Procedures

| Name | Summary |
| --- | --- |
| `advance` | Adds `dt` seconds (a negative `dt` rewinds, down to the start) and returns the new value. |
| `css_ease` | The CSS `ease` curve, `cubic-bezier(0.25, 0.1, 0.25, 1)`: the default for transitions. |
| `css_ease_in` | The CSS `ease-in` curve, `cubic-bezier(0.42, 0, 1, 1)`. |
| `css_ease_in_out` | The CSS `ease-in-out` curve, `cubic-bezier(0.42, 0, 0.58, 1)`. |
| `css_ease_out` | The CSS `ease-out` curve, `cubic-bezier(0, 0, 0.58, 1)`. |
| `cubic_bezier` | The CSS `cubic-bezier(x1, y1, x2, y2)` timing function: a bezier curve from (0, 0) to (1, 1) with control points (x1, y1) and (x2, y2), solved for `y` at horizontal position `t`. |
| `damp` | Moves `current` toward `target` by exponential decay, the same at any frame rate: calling it twice with `dt / 2` gives the same result as once with `dt`. |
| `finished` | True once the full duration has elapsed. |
| `in_back` | Pulls back below 0 before moving forward, like a wind-up. |
| `in_bounce` | Starts with a series of small bounces, growing, like a ball picking up energy in reverse. |
| `in_circ` | Starts slowly, ends at a vertical tangent: the lower-left quarter of a circle. |
| `in_cubic` | Starts slowly, speeds up: `t^3`. |
| `in_elastic` | Oscillates with growing amplitude and snaps to the end, like a released rubber band. |
| `in_expo` | Exponential start: almost nothing happens, then everything. |
| `in_out_back` | Winds up, then overshoots. |
| `in_out_bounce` | Bounces at both ends. |
| `in_out_circ` | Circular start and stop. |
| `in_out_cubic` | Slow at both ends, fastest in the middle. |
| `in_out_elastic` | Rings in, then rings out. |
| `in_out_expo` | Exponential start and stop. |
| `in_out_quad` | Slow at both ends, fastest in the middle. |
| `in_out_quart` | Slow at both ends, fastest in the middle. |
| `in_out_quint` | Slow at both ends, fastest in the middle. |
| `in_out_sine` | A gentle start and stop following half a cosine wave. |
| `in_quad` | Starts slowly, speeds up: `t^2`. |
| `in_quart` | Starts slowly, speeds up: `t^4`. |
| `in_quint` | Starts slowly, speeds up: `t^5`. |
| `in_sine` | A gentle start following a quarter of a cosine wave. |
| `interpolate` | `start + (end - start) * t`: linear blend, with no clamping of `t`. |
| `inverse_lerp` | Where `value` lies between `a` and `b`: 0 at `a`, 1 at `b`, not clamped. |
| `linear` | Progress with no easing: returns `t`. |
| `make_spring` | A spring at rest at `value`. |
| `make_tween` | Starts a tween with no time elapsed. |
| `out_back` | Overshoots above 1 and settles back. |
| `out_bounce` | Hits the end and rebounds with decreasing height, like a dropped ball. |
| `out_circ` | Starts at a vertical tangent, ends slowly: the upper-right quarter of a circle. |
| `out_cubic` | Starts fast, slows to a stop: the mirror image of `in_cubic`. |
| `out_elastic` | Reaches the end at once and rings around it with decaying amplitude. |
| `out_expo` | Exponential stop: most of the motion happens at once. |
| `out_quad` | Starts fast, slows to a stop: the mirror image of `in_quad`. |
| `out_quart` | Starts fast, slows to a stop: the mirror image of `in_quart`. |
| `out_quint` | Starts fast, slows to a stop: the mirror image of `in_quint`. |
| `out_sine` | A gentle stop following a quarter of a sine wave. |
| `progress` | How far the tween has run, 0 to 1. |
| `remap` | Maps `value` from the range `from_lo..from_hi` to `to_lo..to_hi`, not clamped. |
| `remap_clamped` | `remap` with the result held inside `to_lo..to_hi`, whichever way round they are. |
| `reset` | Goes back to the start, keeping the end, duration and curve. |
| `retarget` | Aims at a new `end` from where the value is now, taking `duration` seconds (unchanged if not given), so the value does not jump. |
| `smootherstep` | A smoother S-curve `6t^5 - 15t^4 + 10t^3` with zero slope and curvature at both ends. |
| `smoothstep` | A smooth S-curve `3t^2 - 2t^3` with zero slope at both ends. |
| `steps` | A staircase: `t` in 0..1 maps to `n` equal jumps, as CSS `steps(n, jump)`. |
| `tween` | Blends `start` to `end` with an easing curve applied to `t`, which is clamped to 0..1 first. |
| `update` | Advances the spring `dt` seconds toward `target` and returns the new value. |
| `value` | The tween's value for the time elapsed so far, without advancing it. |

---

Generated from [`stdlib/Extensions/Ease/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Ease/module.jai) and its doc comments. Fix the source, not this page.
