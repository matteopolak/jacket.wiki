# Extensions/Color

> **API reference:** [Extensions/Color on the docs site](https://jacket.matteopolak.com/api/Extensions/Color) has every declaration with its signature, examples and source link.

Colors for games and graphics: typed color spaces, exact sRGB conversion, perceptual mixing and
alpha compositing.

```jai
#import "Extensions/Color";

// Hex codes are sRGB bytes. Mix them the way light mixes: convert, blend, convert back.
sky, ok := from_hex("#87ceeb");
assert(ok);
sunset := from_hex(0xff8800ff);
halfway := mix_oklab(sky, sunset, 0.5);
assert(halfway.a == 255);
```

#### Why there are many color types

A color is three numbers, but the numbers mean different things in different spaces, and a
program that mixes them up draws the wrong color without any error. Every space here is its own
struct, so passing the wrong one is a compile error:

| Type | Channels | What it is for |
| --- | --- | --- |
| `Srgb8`, `Srgba8` | `u8` each | What image files, hex codes and color pickers hold. Storage and input. |
| `Linear_Rgb`, `Linear_Rgba` = `Color` | `float32`, 0..1 | Light intensity. All blending and lighting math. `Color` is the default. |
| `Premultiplied_Rgba` | `float32`, linear | Linear color already multiplied by its alpha. Compositing and GPU blending. |
| `Oklab`, `Oklch` | `float32` | Perceptual space: equal steps look equal. Gradients, palettes, lighten and darken. |
| `Hsv`, `Hsl` | `float32`, hue in degrees | Color pickers and hand-tuned variations. |

#### Linear versus sRGB

The bytes in a PNG are not light intensities. They are encoded with the sRGB curve, which spends
more codes on dark values because the eye is more sensitive there. The byte 128 is about 21%
as bright as 255, not 50%.

Averaging, scaling, blurring and blending are only correct on light intensities. Averaging
black and white bytes gives 128, a gray that is too dark; averaging in linear light gives the
byte 188. So the working rule is:

1. Decode with `to_linear` when a color comes in from a file, a hex code or a picker.
2. Do all math on `Linear_Rgb` or `Linear_Rgba`.
3. Encode with `to_srgb8` when it goes out to an image or a hex code.

If you hand floats to a GPU and your swapchain or texture format is `*_SRGB`, the hardware
does step 3 for you; hand it linear values (`to_linear_floats`). If the format is not sRGB, as
for a clear color on most desktop surfaces and for `Simp`, it expects the encoded values:
`to_encoded_floats` gives the bytes over 255 and does not decode them.

```jai
// A constant checked while compiling, then the floats a clear color wants.
SKY :: hex(0xb3e6ffff);
clear := to_encoded_floats(SKY); // 0.70, 0.90, 1, 1: not light intensity
assert(clear.w == 1 && to_linear_floats(SKY).x < 0.5);
```

```jai
black := to_linear(BLACK);
white := to_linear(WHITE);

naive := (BLACK.r + WHITE.r) / 2; // 127: wrong, too dark
right := to_srgba8(mix(black, white, 0.5)).r; // 188: half the light
assert(naive == 127 && right == 188);
```

#### When to use Oklab

Mixing in linear RGB is right for light, but it is not what people expect from a gradient: the
middle of blue to yellow turns gray, and equal steps of "brightness" are uneven. Oklab is a
space designed so that distance matches perceived difference. Use `mix_oklab` for gradients and
color ramps. Use `Oklch` (lightness, chroma, hue angle) when you want to change one quality
while keeping the others: `lighten` and `darken` move the lightness only, so a lightened red
still looks like the same red.

#### Alpha

A `Linear_Rgba` has "straight" alpha: the color is the color of the surface, and alpha is how
much of it covers what is behind. That is what files store and what artists edit. Blending
steps are simpler and filtering is correct with premultiplied alpha, where the color has been
multiplied by alpha already. Convert with `premultiply` and `unpremultiply`. `over` composites
with either form. Rule of thumb: store straight, filter and blend premultiplied.

#### Worked example

```jai
// A health bar that fades from green to red, with a translucent background.
health_color :: (fraction: float32) -> Srgba8 {
    good := to_linear(GREEN);
    bad := to_linear(RED);
    return to_srgba8(mix_oklab(bad, good, fraction));
}

bar := health_color(0.25);
panel := Srgba8.{ 0, 0, 0, 128 };
shown := over(bar, panel); // the bar on top of the panel
assert(shown.a == 255);
```

#### Pitfalls

- Do not add, scale or mix `Srgb8` bytes by hand. Use the mix procedures, which convert for you.
- `Hsv` and `Hsl` are defined on encoded sRGB, so lightening in them shifts the hue you see. Use `Oklch`.
- Colors outside the sRGB gamut, such as a very chromatic `Oklch`, have channels below 0 or above 1.
  `to_srgb8` clips them; `gamut_map` keeps the lightness and hue and reduces the chroma instead.
- Decoding is exact for all 256 bytes and encoding rounds to the nearest byte, so
  `to_srgb8(to_linear(c)) == c` for every byte value.
- Hue is measured in degrees, 0 to 360, in every type that has one.
- A color with no chroma has no hue: converting to `Oklch` gives hue 0 for it.

#### Where next

`mix`, `mix_oklab` and `lighten` for blending, `over` for layers, `luminance` and
`contrast_ratio` for readable text, `from_hex` and `to_hex` for files and config, `hex` for color
constants, and `to_encoded_floats` for a clear color or a drawing library. The same
arithmetic operators exist on the float types, so `Extensions/Ease` can animate them.

Credits: Oklab and Oklch are by Bjorn Ottosson (https://bottosson.github.io/posts/oklab/); his
published code is under the MIT License, in `LICENSE-oklab` in this folder. The color spaces and
conversions follow CSS Color Module Level 4 (W3C). Tests translated from it and from
web-platform-tests carry their licenses in `tests/`.

## Import

```jai
#import "Extensions/Color";
```

## Types

| Name | Summary |
| --- | --- |
| `Color` | The default color type: straight alpha, linear float, ready for maths and GPUs. |
| `Hsl` | Hue, saturation and lightness on encoded sRGB: hue in degrees (0 to 360), saturation and lightness 0 to 1. |
| `Hsv` | Hue, saturation and value on encoded sRGB: hue in degrees (0 to 360), saturation and value 0 to 1. |
| `Linear_Rgb` | Light intensity per channel, 0 to 1, with the sRGB primaries. |
| `Linear_Rgba` | `Linear_Rgb` with straight alpha: `a` is how much of the surface covers what is behind it, 1 being opaque. |
| `Oklab` | A color in Oklab: `l` is perceived lightness (0 black, 1 white), `a` runs green to red and `b` blue to yellow, about -0.4 to 0.4 for colors on screen. |
| `Oklch` | Oklab in polar form: lightness `l`, chroma `c` (distance from gray, up to about 0.4) and hue `h` in degrees. |
| `Premultiplied_Rgba` | `Linear_Rgba` whose `r`, `g` and `b` are already multiplied by `a`. |
| `Srgb8` | An sRGB color with 8 bits per channel: what image files, hex codes and color pickers hold. |
| `Srgba8` | An sRGB color with 8 bits per channel and straight (not premultiplied) alpha, 255 being opaque. |

## Constants

| Name | Summary |
| --- | --- |
| `BLACK` | Opaque black. |
| `BLUE` | Opaque sRGB blue, `#0000ff`. |
| `CYAN` | Opaque cyan, `#00ffff`. |
| `GRAY` | Opaque mid gray, the byte 128. |
| `GREEN` | Opaque sRGB green, `#00ff00`. |
| `LINEAR_BLACK` | Opaque black in linear light. |
| `LINEAR_TRANSPARENT` | No color and no coverage in linear light. |
| `LINEAR_WHITE` | Opaque white in linear light. |
| `MAGENTA` | Opaque magenta, `#ff00ff`. |
| `RED` | Opaque sRGB red, `#ff0000`. |
| `TRANSPARENT` | Black with no coverage. |
| `WHITE` | Opaque white. |
| `YELLOW` | Opaque yellow, `#ffff00`. |

## Procedures

| Name | Summary |
| --- | --- |
| `clamp_rgb` | Clips each channel to 0..1. |
| `contrast_ratio` | The WCAG 2 contrast ratio of two colors, from 1 (identical) to 21 (black on white). |
| `darken` | Moves the Oklch lightness a fraction `amount` (0 to 1) of the way to black, keeping hue and as much chroma as fits the screen. |
| `from_encoded_floats` | The bytes for sRGB-encoded floats in 0 to 1, the inverse of `to_encoded_floats`. |
| `from_hex` | Reads `#rgb`, `#rgba`, `#rrggbb` or `#rrggbbaa` (the `#` is optional, either case of digit). |
| `from_hex_rgb` | Unpacks `0xRRGGBB` as an opaque color. |
| `gamut_map` | Converts an Oklch color to linear sRGB that fits the screen, keeping its lightness and hue and reducing the chroma as far as needed. |
| `hex` | A color constant written as hex and checked while compiling. |
| `in_gamut` | True when every channel is within 0..1 (plus a small tolerance), so the color is displayable in sRGB. |
| `lighten` | Moves the Oklch lightness a fraction `amount` (0 to 1) of the way to white, keeping hue and as much chroma as fits the screen. |
| `luminance` | WCAG relative luminance: the brightness of a color as a number, 0 for black and 1 for white. |
| `mix` | Blends two colors in linear light, `t` 0 giving `a` and 1 giving `b`; `t` is not clamped. |
| `mix_oklab` | Blends two colors in Oklab, so the middle of a gradient looks halfway between its ends. |
| `operator*` | Scales a linear color's channels, like dimming a light. |
| `operator+` | Channel-wise sum of linear colors, for accumulating light. |
| `operator-` | Channel-wise difference of linear colors. |
| `operator==` | Compares all three bytes. |
| `over` | Puts `source` over `backdrop` (the Porter-Duff "over" operator), in linear light with straight alpha. |
| `premultiply` | Multiplies the color channels by alpha. |
| `srgb_decode` | Turns an encoded sRGB channel (0 to 1) into light intensity, with the exact piecewise sRGB curve. |
| `srgb_decode_u8` | Decodes one sRGB byte to light intensity with a 256-entry table, much cheaper than `srgb_decode`. |
| `srgb_encode` | Turns light intensity (0 to 1) into an encoded sRGB channel, the inverse of `srgb_decode`. |
| `srgb_encode_u8` | Encodes light intensity to the nearest sRGB byte. |
| `to_encoded_floats` | The channels of `c` as floats in 0 to 1, still sRGB-encoded: each byte divided by 255. |
| `to_hex` | Returns owned lowercase text `#rrggbb`, allocated with `allocator`. |
| `to_hex_value` | Packs to `0xRRGGBBAA`, the inverse of the integer `from_hex`. |
| `to_hsl` | Converts linear sRGB to HSL on encoded sRGB. |
| `to_hsv` | Converts linear sRGB to HSV on encoded sRGB. |
| `to_linear` | Decodes sRGB bytes to `Linear_Rgb`. |
| `to_linear_floats` | The light intensity of `c` as floats: the color channels decoded from sRGB, alpha divided by 255. |
| `to_oklab` | Converts linear sRGB to Oklab. |
| `to_oklch` | Converts Oklab to polar form. |
| `to_srgb8` | Encodes linear light to sRGB bytes, rounding to the nearest and clipping to 0..255. |
| `to_srgba8` | Encodes `Linear_Rgba` to `Srgba8`; alpha is multiplied by 255 and not encoded. |
| `unpremultiply` | Divides the color channels by alpha. |
| `with_alpha` | Adds an alpha channel; 255 (opaque) unless given. |
| `without_alpha` | Drops the alpha channel. |

---

Generated from [`stdlib/Extensions/Color/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Color/module.jai) and its doc comments.
