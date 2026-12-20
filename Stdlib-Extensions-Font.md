# Extensions/Font

> **API reference:** [Extensions/Font on the docs site](https://jacket.matteopolak.com/api/Extensions/Font) has every declaration with its signature, examples and source link.

Fonts and text: loading font files, rasterizing glyphs (FreeType) into an atlas, measuring and laying out
strings, signed distance glyphs that scale, and what a font file says about itself, including whether its
license lets a program ship it.

A `Text_System` owns the fonts, the glyph caches and the atlases; a renderer uploads an atlas when its
`version` changes. Sizes are points, and `set_scale` sets how many device pixels a point is. A text system
with no font file loaded gets synthetic fixed metrics, so layout and tests work with no font at all.

```jai
#import "Extensions/Font";

text: Text_System;
defer free(*text);
add_synthetic_font(*text);
assert(text_width(*text, "abcde", .{ size = 10 }) == 30); // every character is 0.6 of the size wide
```

Text in a font file is shaped with HarfBuzz, in the order the bidirectional algorithm shows it, so
ligatures, marks and right-to-left scripts come out right; see `shaped_run`, and
`shaped_sdf_run` for SDF glyphs.

## Import

```jai
#import "Extensions/Font";
```

## Types

| Name | Summary |
| --- | --- |
| `Atlas` | The glyph atlas: a one-channel texture filled row by row, uploaded by the renderer when `version` changes. |
| `Embedding_Level` | How far the font's license lets it be embedded in another program, from the `fsType` field of its OS/2 table. |
| `Font_Catalog` | The fonts found by a scan, by family name. |
| `Font_Embedding` | The embedding permission of one font. |
| `Font_Face` | One face of a font file. |
| `Font_Family` | The installed faces of one family, lightest first, upright before italic. |
| `Font_Id` | Names a font in a `Text_System`. |
| `Font_Metrics` | Vertical metrics in points. |
| `Font_Span` | The font of a string shaped by `shaped_sdf_run` from byte `start` on, up to the next span's start. |
| `Font_Weight` | How heavy a font draws. |
| `Glyph` | Where a glyph is in the atlas and how to place it. |
| `Sdf_Glyph` | A glyph as a signed distance field in the SDF atlas. |
| `Sdf_Placed_Glyph` | One visible glyph of an `Sdf_Run`. |
| `Sdf_Run` | A string laid out once for SDF glyphs, every length in ems. |
| `Shaped_Glyph` | One visible glyph of a `Shaped_Run`. |
| `Shaped_Run` | A string laid out once: where each visible glyph goes and how wide the whole is. |
| `Text_Cluster` | Where the text from byte `start` to byte `end` of a `Shaped_Run` shows: from `x` to `x + width`, in points (in ems in an `Sdf_Run`). |
| `Text_Extent` | One visible stretch of a line, from `x` to `x + width` in points. |
| `Text_Style` | How text is drawn. |
| `Text_System` | Everything text needs: fonts, the glyph cache and the atlas. |

## Constants

| Name | Summary |
| --- | --- |
| `SDF_ATLAS_SIZE` | The SDF atlas's width and height in texels, so a renderer can make its texture before any glyph. |
| `SDF_PIXELS` | The size in pixels at which SDF glyphs are made. |
| `SDF_SPREAD_PIXELS` | The distance in pixels a SDF glyph stores around its outline. |
| `SUBPIXEL_PHASES` | How many positions across a pixel a glyph is drawn at. |

## Procedures

| Name | Summary |
| --- | --- |
| `add_fallback` | Search `font` for glyphs that the requested font lacks, after the default font (`.SANS`) and the fallbacks added before it. |
| `add_synthetic_font` | Use a fixed-metrics font (no glyphs are drawn) for SANS and MONO. |
| `caret_step` | Where the caret goes from byte `offset` of a shaped line when it moves one place left (`direction` -1) or right (1) on the screen. |
| `embedding_from_flags` | The embedding permission an OS/2 `fsType` value grants. |
| `font_info` | What a font file says about its face `face_index`, read without adding the font to a text system. |
| `font_info_data` | `font_info` for a font file already in memory. |
| `font_metrics` | Ascent, descent and line height of a font at `size` points. |
| `free` | Release every font and the glyph cache. |
| `get_sdf_glyph` | The signed distance field of the glyph for `code`, rasterized into the SDF atlas on first use. |
| `get_sdf_glyph_by_index` | The SDF glyph a shaper names: glyph `glyph_index` of `font` (not a code point), rasterized into the SDF atlas on first use. |
| `glyph_advance` | Horizontal advance of one code point in points (a tab is four spaces). |
| `glyph_at_phase` | `glyph` drawn `phase / SUBPIXEL_PHASES` of a pixel to the right of the pixel it is placed on, rasterized on first use. |
| `index_at_x` | The byte offset in `string_to_measure` whose caret is nearest to horizontal position `x`: a cluster boundary (a grapheme, or the characters a ligature joins), with the caret where `text_offset_x`... |
| `load_font` | Open the font file at `path` and return its id. |
| `load_font_data` | Open a font from bytes (which the text system keeps and frees). |
| `load_system_fonts` | Load the platform's usual fonts: a sans font for `.SANS`, a monospace font for `.MONO`, then a few fallbacks for symbols and CJK. |
| `may_package` | Whether a game may ship the font file, and when it may not, why. |
| `pair_kerning` | Pair adjustment in points: how much closer the shaper puts `right` after `left`, so that the width of the pair is the two advances plus this. |
| `pick_face` | The face of `family` closest to `weight` and `italic`. |
| `range_extents` | Where bytes `start` to `end` of a shaped line show, appended to `extents` left to right: one stretch in text of one direction, more where the range crosses a change of direction. |
| `reset_atlas_if_full` | Forget the cached glyphs and clear the atlases that ran out of room (the coverage atlas and the SDF atlas). |
| `scan_font_folders` | The font families in `folders` and every folder below them: the faces of the `.ttf`, `.otf`, `.ttc` and `.otc` files that name a family, read from their tables without loading them. |
| `scan_system_fonts` | The installed font families, from `system_font_folders`. |
| `sdf_atlas_image` | The SDF atlas: one byte per texel, `width` by `height`, row by row. |
| `set_default_font` | Make `.SANS` or `.MONO` mean `font`: the text already styled with it changes with the next frame. |
| `set_scale` | Set the device scale; glyphs rasterized at another scale stay in the cache under their own size. |
| `shaped_run` | The run for `string` in `style`: from the cache, or shaped now. |
| `shaped_sdf_run` | The SDF run for `string_to_shape`: from the cache, or shaped now. |
| `shaped_width` | Width of `string_to_measure` in points, from the cache of shaped runs: the same number as `text_width`, looked up once per string, font and size instead of per glyph. |
| `system_font_files` | The font files `load_system_fonts` tries, in order, in temporary storage: `JAI_UI_FONT` and `JAI_UI_MONO_FONT` when they are set, then the platform's usual files. |
| `system_font_folders` | The folders where the platform keeps installed fonts, in temporary storage. |
| `text_offset_x` | Caret position in points at a UTF-8 byte boundary of the shaped line: before the character at `offset`, which is its right edge in right-to-left text. |
| `text_width` | The width in points of `string` drawn with `style`, including pair kerning for SANS. |
| `weighted` | The font `font` in `weight`: `.SANS` and `.MONO` become their heavier faces, and a font from `load_font` stays itself. |

---

Generated from [`stdlib/Extensions/Font/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Font/module.jai) and its doc comments.
