# Simp

> **API reference:** [Simp on the docs site](https://jacket.matteopolak.com/api/Simp) has every declaration with its signature, examples and source link.

A small 2D renderer on OpenGL: coloured shapes, textures, text and render targets, drawn through
immediate-mode calls.

Make a window with `Window_Creation`, choose it with `set_render_target`, then each frame call
`update_window`, `clear_render_target`, draw, and `swap_buffers`. Pick a shader first
(`set_shader_for_color` or `set_shader_for_images`), then draw with `immediate_quad`, or send
single corners with `immediate_vertex`. `load_font` and `draw_text` put text on screen. Textures come
from `texture_load_from_file` or `texture_load_from_memory`.

The default coordinate system has its origin at the bottom left with y growing up; pass
`.LEFT_HANDED` to `set_render_target` for the top left with y growing down.

```jai,no_run
#import "Window_Creation";
#import "Input";

window := create_window(800, 600, "simp");
set_render_target(window);
font := load_font("", "Roboto-Regular.ttf", 24);

while true {
    update_window_events();
    for events_this_frame if it.type == .QUIT return;
    update_window(window);

    clear_render_target(0.1, 0.1, 0.15, 1);
    set_shader_for_color();
    immediate_quad(100, 100, 300, 200, .{ 0.9, 0.3, 0.2, 1 });
    draw_text(font, 100, 300, "Hello");
    swap_buffers(window);
}
```

## Import

```jai
#import "Simp";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `render_api` | `Render_API.OPENGL` | The graphics API to draw with. `.NONE` draws nothing. |

## Types

| Name | Summary |
| --- | --- |
| `Bitmap` | A decoded image in CPU memory. |
| `Dynamic_Font` | A font at one size: its metrics, its glyphs and the run of text last prepared with it. |
| `Font_Coverage_Table` | Which glyph ids a lookup applies to: a list (format 1) or ranges of ids (format 2). |
| `Font_Effects` | Options for laying out and drawing text. |
| `Font_Feature` | An OpenType substitution feature: `lookup_lists` are indices read straight from the font; `lookup_tables` are filled in the first time the feature is used (`expanded`). |
| `Font_Line` | A row of a `Font_Page` that glyphs of similar height are packed into. |
| `Font_Lookup_Subtable` | One substitution subtable: a constant `delta_glyph_id`, a list of `glyphs`, or a `sequence_table`, by `format`. |
| `Font_Lookup_Table` | A set of substitution subtables. |
| `Font_Page` | A bitmap that glyphs are drawn into, and its copy on the graphics card. |
| `Font_Quad` | One glyph of a prepared run, placed in drawing units with its texture coordinates. |
| `Font_Range_Record` | A range of glyph ids covered by a lookup, and the coverage index of its first id. |
| `Font_Sequence_Table_Entry` | The glyphs one input glyph can be replaced by. |
| `Glyph_Data` | A glyph drawn into a `Font_Page`: where its coverage is, and how it sits on the baseline. |
| `Immediate_State` | The triangles queued by the `immediate_` procedures and the drawing target they go to. |
| `Immediate_Vertex` | One corner of a queued triangle. |
| `Loaded_Font` | A font file read into memory with FreeType. |
| `Pixel_Read_Platform` | The part of a `Pending_Readback` that belongs to the graphics API: the two framebuffers and the pixel buffer. |
| `Render_API` | The graphics API to draw with. |
| `Shader` | A shader program and where its inputs are. |
| `Simp_Coordinate_System` | Where the origin is: `RIGHT_HANDED` is the bottom left with y growing up, `LEFT_HANDED` the top left with y growing down. |
| `Texture` | An image on the graphics card. |
| `Texture_Flags` | Properties of a `Texture`. |
| `Texture_Format` | How the texels of a bitmap or texture are laid out. |
| `Texture_Platform_Specific` | The part of a `Texture` that belongs to the graphics API. |
| `Window_Info` | What Simp keeps for each window it draws into. |
| `Window_Info_Platform_Specific` | The part of a `Window_Info` that belongs to the platform. |

## Procedures

| Name | Summary |
| --- | --- |
| `accumulate_glyphs_from_font` | Copies the glyph table entries of `source` into `dest`, replacing those with the same key. |
| `append_prepare_text` | Adds the glyphs of `s` to the run; byte offsets count from the start of this piece. |
| `backend_create_render_target` | Makes the OpenGL storage for `texture`, which has its size and format set, and marks it a render target. |
| `backend_draw_immediate_vertices` | Draws the first `num_vertices` queued corners as triangles with the current shader, which defaults to the colour shader. |
| `backend_flush` | Sends the queued OpenGL commands to the driver. |
| `backend_init` | Prepares the OpenGL context of `info.window` and records its size, pixel scale and sample count in `info`. |
| `backend_realloc_texture` | Replaces the storage of `texture` with `bitmap`, keeping its OpenGL name and so its framebuffer attachments. |
| `backend_resize_render_target` | Sets the viewport to the window's current size. |
| `backend_set_render_target` | Binds the window's default framebuffer and sets the viewport to its size. |
| `backend_set_texture` | Binds `texture` to texture unit 0 and points the shader's `diffuse_texture` at it. |
| `backend_tweak_projection_matrix` | Adjusts a projection for the graphics API. |
| `backend_update_shader_parameter_locations` | Looks up the attribute and uniform locations of `s` by name: `position`, `color_scale`, `normal`, `tangent`, `uv_0`, `uv_1` and `diffuse_texture`. |
| `backend_update_texture` | Copies `bitmap` into `texture`, reallocating first when the size, format, mipmap count or colour space differ. |
| `backend_use_shader` | Makes `s` the active shader program. |
| `begin_prepare_text` | Starts a run of text for `append_prepare_text`. |
| `bitmap_alloc` | Gives `bitmap` pixel storage of the given size and format, freeing what it held. |
| `bitmap_build_mipmaps` | Replaces the bitmap's pixels with the same image followed by each half-size level, down to 1 by 1. |
| `bitmap_load` | Reads an image file into `bitmap`. |
| `bitmap_load_from_memory` | Like `bitmap_load`, for an image that is already in memory. |
| `bitmap_save` | Writes `bitmap` to an image file. |
| `clear_render_target` | Fills the current render target with one colour, and clears its depth and stencil. |
| `clear_scissor` | Lifts the limit set by `set_scissor`. |
| `convert_to_temporary_glyphs` | Replaces the font's prepared run with the glyphs of `s`. |
| `deinit` | Frees the bitmap's pixels if it owns them, and empties it. |
| `destroy` | Frees a loaded font. |
| `disable_window` | Stops Simp from drawing to `window`. |
| `draw_generated_quads` | Draws the quads in `font.current_quads`, each tinted by `color` and its own colour. |
| `draw_prepared_text` | Draws the text last given to `prepare_text`, so a text drawn many times is laid out once. |
| `draw_text` | Draws `text` in one line and returns its width in pixels. |
| `enable_window` | Lets Simp draw to `window` again after `disable_window`. |
| `end_prepare_text` | Closes the run and lays its glyphs out as `font.current_quads`, with the pen at the origin and the baseline at `y = 0`. |
| `ensure_fonts_are_initted` | Starts FreeType if it isn't running. |
| `find_loaded_font` | The font already loaded from this file name, or null. |
| `find_or_create_glyph` | The glyph of `utf32` in `font`, packed into a texture page first if the font has not drawn it yet. |
| `find_window_info` | What Simp keeps for `window`, or null if it has not drawn into that window yet. |
| `generate_quads_for_prepared_text` | Fills `font.current_quads` with one quad per prepared glyph, laid out from the pen at `x` with the baseline at `y`, both in drawing units. |
| `get_baseline_height` | The distance from the top of a line to its baseline, in pixels. |
| `get_character_width_in_pixels` | The width in pixels of the one UTF-8 character at `utf8`. |
| `get_font_at_size` | Loads a font file at a size, reusing the font if that file was loaded at that size before. |
| `get_glyph_width_in_pixels` | How far the pen moves after `glyph`, in pixels. |
| `get_image_bytes_per_texel` | The size of one texel in bytes, or 0 for the block compressed formats. |
| `get_image_size` | The bytes an image of this format and size takes, and the bytes in one row (or one row of blocks). |
| `get_render_dimensions` | The size of the window's drawing area in window units. |
| `get_shader_program` | Compiles a shader from its source text and returns the GL program, or 0 if it doesn't compile. |
| `glyph_id_to_hash_key` | Returns a glyph id as the integer key of the glyph tables. |
| `immediate_begin` | Starts a new batch. |
| `immediate_flush` | Draws the batch now. |
| `immediate_quad` | Adds a rectangle from two corners, in one colour. |
| `immediate_reset` | Throws away the corners waiting in the batch without drawing them. |
| `immediate_set_2d_projection` | Sets the projection to map the drawing units of a render target of the given size onto the screen, for the current coordinate system. |
| `immediate_set_shader` | Selects the shader for the next corners, drawing the batch first if the shader changes. |
| `immediate_set_texture` | Selects the texture for the next corners, drawing the batch first if the texture changes. |
| `immediate_triangle` | Adds a triangle to the batch, with a colour and texture coordinate for each corner. |
| `immediate_vertex` | Adds one corner to the batch. |
| `init_fonts` | Starts FreeType and optionally sets the size of the glyph atlas pages (at least 64 by 64). |
| `is_latin` | Returns whether `utf32` is in the Latin ranges: up to U+024F, or U+2000 to U+218F. |
| `is_supported` | Whether the graphics card can use a texture of this format. |
| `isdigit` | Returns whether `utf32` is an ASCII digit, `0` to `9`. |
| `load_font` | Loads a font file at one size. |
| `load_font_part_2` | Initializes `result` as `loaded_font` at `pixel_height` device pixels. |
| `make_loaded_font` | Reads a font from memory and registers it under `name`. |
| `pixel_read_begin` | Starts copying the pixels of `source` back to the CPU without waiting for them. |
| `pixel_read_end` | Waits for the read to finish and returns the pixels as a `Bitmap`; free it with `deinit`. |
| `pixel_read_is_done` | Whether the pixels `pixel_read_begin` asked for have arrived. |
| `prepare_text` | Lays `text` out and returns its width in pixels. |
| `prepare_window` | Prepares `window` for drawing, remembering it on first use, and returns the sample count it got. |
| `release_font` | Lets go of a font. |
| `set_parameter` | Sets a matrix uniform of a shader by name. |
| `set_projection` | Sends the current projection to the current shader. |
| `set_render_target` | Chooses where drawing goes, and what the coordinates mean. |
| `set_scissor` | Limits drawing to a box, in the coordinates of the current render target. |
| `set_shader_for_color` | Draws the following triangles in plain colours, with no texture. |
| `set_shader_for_images` | Draws the following triangles with `texture`, scaled by their colours. |
| `set_shader_for_text` | Draws the following triangles with the text shader, which colours glyph coverage from the texture. |
| `set_unknown_character` | Picks the character drawn for code points the font lacks. |
| `swap_buffers` | Shows what was drawn to `window`. |
| `texture_create_render_target` | Makes an empty texture that can be drawn into: make it current with `set_render_target`, then draw as usual. |
| `texture_destroy` | Frees the texture's storage on the graphics card. |
| `texture_load_from_bitmap` | Uploads `bitmap` to the graphics card as `texture`. |
| `texture_load_from_file` | Reads an image file and uploads it as `map`. |
| `texture_load_from_memory` | Like `texture_load_from_file`, for an image that is already in memory. |
| `update_window` | Tells Simp the window may have changed size or scale. |

---

Generated from [`stdlib/Simp/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Simp/module.jai) and its doc comments.
