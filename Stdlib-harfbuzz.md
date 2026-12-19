# harfbuzz

> **API reference:** [harfbuzz on the docs site](https://jacket.matteopolak.com/api/harfbuzz) has every declaration with its signature, examples and source link.

Bindings to HarfBuzz, a text shaper: it turns a run of text in one script, language and direction
into the glyphs of a font and where they go.

Make a face from the font's bytes with `hb_blob_create` and `hb_face_create`, then a font with
`hb_font_create`. Put the text in a buffer (`hb_buffer_create`, `hb_buffer_add_utf8`), set its
direction, script and language or guess them with `hb_buffer_guess_segment_properties`, and call
`hb_shape`. `hb_buffer_get_glyph_infos` and `hb_buffer_get_glyph_positions` give the glyphs.

## Import

```jai
#import "harfbuzz";
```

## Types

| Name | Summary |
| --- | --- |
| `hb_bool_t` | Data type for booleans. |
| `hb_buffer_cluster_level_t` | monotone order. |
| `hb_buffer_content_type_t` | The type of #hb_buffer_t contents. |
| `hb_buffer_diff_flags_t` | buffer. |
| `hb_buffer_flags_t` | can be applied to this buffer. |
| `hb_buffer_message_func_t` | A callback method for #hb_buffer_t. |
| `hb_buffer_serialize_flags_t` | reflect absolute glyph positions. |
| `hb_buffer_serialize_format_t` | The buffer serialization and de-serialization format used in `hb_buffer_serialize_glyphs` and... |
| `hb_codepoint_t` | Data type for holding Unicode codepoints. |
| `hb_color_line_get_color_stops_func_t` | actual number of feature tags returned (may be zero) |
| `hb_color_line_get_extend_func_t` | A virtual method for the `hb_color_line_t` to fetches the extend mode. |
| `hb_color_line_t` | A struct containing color information for a gradient. |
| `hb_color_stop_t` | Information about a color stop on a color line. |
| `hb_color_t` | Data type for holding color values. |
| `hb_destroy_func_t` | A virtual method for destroy user-data callbacks. |
| `hb_direction_t` | The direction of a text segment or buffer. |
| `hb_draw_close_path_func_t` | A virtual method for the #hb_draw_funcs_t to perform a "close-path" draw operation. |
| `hb_draw_cubic_to_func_t` | A virtual method for the #hb_draw_funcs_t to perform a "cubic-to" draw operation. |
| `hb_draw_get_budget_func_t` | Fetches the configured work-budget policy. |
| `hb_draw_get_budget_remaining_func_t` | Fetches the address of the live work budget. |
| `hb_draw_line_cap_t` | stroke width. |
| `hb_draw_line_to_func_t` | A virtual method for the #hb_draw_funcs_t to perform a "line-to" draw operation. |
| `hb_draw_move_to_func_t` | A virtual method for the #hb_draw_funcs_t to perform a "move-to" draw operation. |
| `hb_draw_quadratic_to_func_t` | A virtual method for the #hb_draw_funcs_t to perform a "quadratic-to" draw operation. |
| `hb_draw_set_budget_func_t` | Sets the work-budget policy and recharges the live work budget. @budget is #HB_BUDGET_DEFAULT, |
| `hb_draw_state_t` | `hb_draw_state_t` |
| `hb_feature_t` | feature. |
| `hb_font_draw_glyph_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_draw_glyph_or_fail_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_extents_t` | Font-wide extent values, measured in scaled units. |
| `hb_font_get_font_extents_func_t` | This method should retrieve the extents for a font. |
| `hb_font_get_font_h_extents_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_font_v_extents_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_advance_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_advances_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_contour_point_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_extents_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_from_name_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_h_advance_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_h_advances_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_h_kerning_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_h_origin_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_h_origins_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_kerning_func_t` | This method should retrieve the kerning-adjustment value for a glyph-pair in the specified font, for horizontal text segments. |
| `hb_font_get_glyph_name_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_origin_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_origins_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_shape_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_v_advance_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_v_advances_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_v_kerning_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_v_origin_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_glyph_v_origins_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_nominal_glyph_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_nominal_glyphs_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_get_variation_glyph_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_paint_glyph_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_font_paint_glyph_or_fail_func_t` | A virtual method for the #hb_font_funcs_t of an #hb_font_t object. |
| `hb_get_table_tags_func_t` | number of table tags returned (may be zero) |
| `hb_glyph_extents_t` | Glyph extent values, measured in font units. |
| `hb_glyph_flags_t` | cluster this glyph is part of, then both sides need to be re-shaped, as the result might be different. |
| `hb_glyph_info_t` | #hb_glyph_info_t, or whatever the client passes to `hb_buffer_add`. |
| `hb_glyph_position_t` | direction. |
| `hb_language_t` | Data type for languages. |
| `hb_mask_t` | Data type for bitmasks. |
| `hb_memory_mode_t` | modify the data. |
| `hb_paint_color_func_t` | A virtual method for the #hb_paint_funcs_t to paint a color everywhere within the current clip. |
| `hb_paint_color_glyph_func_t` | A virtual method for the #hb_paint_funcs_t to render a color glyph by glyph index. |
| `hb_paint_composite_mode_t` | (unbounded) |
| `hb_paint_custom_palette_color_func_t` | A virtual method for #hb_paint_funcs_t to fetch a custom palette override color for `color_index`. |
| `hb_paint_extend_t` | interval |
| `hb_paint_fill_glyph_func_t` | A virtual method for the #hb_paint_funcs_t to fill a glyph's shape with a solid color. |
| `hb_paint_get_budget_func_t` | Fetches the configured work-budget policy. |
| `hb_paint_get_budget_remaining_func_t` | Fetches the address of the live work budget. |
| `hb_paint_image_func_t` | A virtual method for the #hb_paint_funcs_t to paint a glyph image. |
| `hb_paint_linear_gradient_func_t` | A virtual method for the #hb_paint_funcs_t to paint a linear gradient everywhere within the current clip. |
| `hb_paint_pop_clip_func_t` | A virtual method for the #hb_paint_funcs_t to undo the effect of a prior call to the |
| `hb_paint_pop_group_func_t` | A virtual method for the #hb_paint_funcs_t to undo the effect of a prior call to the |
| `hb_paint_pop_transform_func_t` | A virtual method for the #hb_paint_funcs_t to undo the effect of a prior call to the |
| `hb_paint_push_clip_glyph_func_t` | A virtual method for the #hb_paint_funcs_t to clip subsequent paint calls to the outline of a glyph. |
| `hb_paint_push_clip_path_end_func_t` | A virtual method for the #hb_paint_funcs_t to close the clip path started by the |
| `hb_paint_push_clip_path_start_func_t` | draw funcs. |
| `hb_paint_push_clip_rectangle_func_t` | A virtual method for the #hb_paint_funcs_t to clip subsequent paint calls to a rectangle. |
| `hb_paint_push_group_for_func_t` | A virtual method for the #hb_paint_funcs_t to use an intermediate surface for subsequent paint calls, with the compositing mode known in advance. |
| `hb_paint_push_group_func_t` | A virtual method for the #hb_paint_funcs_t to use an intermediate surface for subsequent paint calls. |
| `hb_paint_push_transform_func_t` | A virtual method for the #hb_paint_funcs_t to apply a transform to subsequent paint calls. |
| `hb_paint_radial_gradient_func_t` | A virtual method for the #hb_paint_funcs_t to paint a radial gradient everywhere within the current clip. |
| `hb_paint_set_budget_func_t` | Sets the work-budget policy and recharges the live work budget. @budget is #HB_BUDGET_DEFAULT, |
| `hb_paint_sweep_gradient_func_t` | A virtual method for the #hb_paint_funcs_t to paint a sweep gradient everywhere within the current clip. |
| `hb_paint_sweep_gradient_tile_func_t` | Callback invoked once per (a0, a1) sector of a sweep gradient tiling. |
| `hb_position_t` | Data type for holding a single coordinate value. |
| `hb_reference_table_func_t` | Callback function for `hb_face_create_for_tables`. |
| `hb_script_t` | https://docs.google.com/spreadsheets/d/1Y90M0Ie3MUJ6UVCRDOypOtijlMDLNNyyLk36T6iMu0o |
| `hb_segment_properties_t` | The structure that holds various text properties of an #hb_buffer_t. |
| `hb_style_tag_t` | interpreted as "Roman" (non-italic); a value of 1 can be interpreted as (fully) italic. |
| `hb_tag_t` | Data type for tag identifiers. |
| `hb_unicode_combining_class_func_t` | A virtual method for the #hb_unicode_funcs_t structure. |
| `hb_unicode_combining_class_t` | consonant signs, even if nonspacing |
| `hb_unicode_compose_func_t` | A virtual method for the #hb_unicode_funcs_t structure. |
| `hb_unicode_decompose_compatibility_func_t` | decomposition into |
| `hb_unicode_decompose_func_t` | A virtual method for the #hb_unicode_funcs_t structure. |
| `hb_unicode_eastasian_width_func_t` | A virtual method for the #hb_unicode_funcs_t structure. |
| `hb_unicode_general_category_func_t` | A virtual method for the #hb_unicode_funcs_t structure. |
| `hb_unicode_general_category_t` | Unicode Character Database property: `General_Category` (gc) |
| `hb_unicode_mirroring_func_t` | A virtual method for the #hb_unicode_funcs_t structure. |
| `hb_unicode_script_func_t` | A virtual method for the #hb_unicode_funcs_t structure. |
| `hb_user_data_key_t` | Data structure for holding user-data keys. |
| `hb_variation_t` | Data type for holding variation data. |

## Constants

| Name | Summary |
| --- | --- |
| `HB_BUDGET_DEFAULT` | Use the implementation's finite default work budget. |
| `HB_BUDGET_UNLIMITED` | Use an effectively unlimited work budget. |
| `HB_CODEPOINT_INVALID` | Unused #hb_codepoint_t value. |
| `HB_FEATURE_GLOBAL_END` | Special setting for #hb_feature_t.end to apply the feature from to the end of the buffer. |
| `HB_FEATURE_GLOBAL_START` | Special setting for #hb_feature_t.start to apply the feature from the start of the buffer. |
| `HB_LANGUAGE_INVALID` | An unset #hb_language_t. |
| `HB_MAP_VALUE_INVALID` | Unset #hb_map_t value. |
| `HB_SET_VALUE_INVALID` | Unset #hb_set_t value. |
| `HB_TAG_MAX` | Maximum possible unsigned #hb_tag_t. |
| `HB_TAG_MAX_SIGNED` | Maximum possible signed #hb_tag_t. |
| `HB_TAG_NONE` | Unset #hb_tag_t. |
| `HB_UNICODE_MAX` | Maximum valid Unicode code point. |

## Procedures

| Name | Summary |
| --- | --- |
| `hb_blob_create_sub_blob` | Always creates with `MEMORY_MODE_READONLY`. |
| `hb_buffer_add` | Filling the buffer in |
| `hb_buffer_clear_contents` | Content API. |
| `hb_buffer_diff` | Compare the contents of two buffers, report types of differences. |
| `hb_buffer_get_glyph_infos` | Getting glyphs out of the buffer |
| `hb_direction_from_string` | len=-1 means str is NUL-terminated |
| `hb_draw_funcs_set_close_path_func` | Sets close-path callback to the draw functions object. |
| `hb_draw_funcs_set_cubic_to_func` | Sets cubic-to callback to the draw functions object. |
| `hb_draw_funcs_set_get_budget_func` | Sets the budget-policy getter callback. |
| `hb_draw_funcs_set_get_budget_remaining_func` | Sets the live-budget getter callback. |
| `hb_draw_funcs_set_line_to_func` | Sets line-to callback to the draw functions object. |
| `hb_draw_funcs_set_move_to_func` | Sets move-to callback to the draw functions object. |
| `hb_draw_funcs_set_quadratic_to_func` | Sets quadratic-to callback to the draw functions object. |
| `hb_draw_funcs_set_set_budget_func` | Sets the budget setter callback. |
| `hb_face_builder_create` | Builder face. |
| `hb_face_collect_unicodes` | Character set. |
| `hb_face_create_for_tables` | calls `destroy()` when not needing `user_data` anymore |
| `hb_font_create` | Fonts are very light-weight objects |
| `hb_font_create_without_funcs_or_fail` | Constructs a new font object with the same initial properties as `hb_font_create`, but without setting up default font functions. |
| `hb_font_draw_glyph` | Older alias for `hb_font_draw_glyph_or_fail` with no return value. |
| `hb_font_funcs_set_draw_glyph_func` | Sets the implementation function for #hb_font_draw_glyph_func_t. |
| `hb_font_funcs_set_draw_glyph_or_fail_func` | Sets the implementation function for #hb_font_draw_glyph_or_fail_func_t. |
| `hb_font_funcs_set_font_h_extents_func` | Sets the implementation function for #hb_font_get_font_h_extents_func_t. |
| `hb_font_funcs_set_font_v_extents_func` | Sets the implementation function for #hb_font_get_font_v_extents_func_t. |
| `hb_font_funcs_set_glyph_contour_point_func` | Sets the implementation function for #hb_font_get_glyph_contour_point_func_t. |
| `hb_font_funcs_set_glyph_extents_func` | Sets the implementation function for #hb_font_get_glyph_extents_func_t. |
| `hb_font_funcs_set_glyph_from_name_func` | Sets the implementation function for #hb_font_get_glyph_from_name_func_t. |
| `hb_font_funcs_set_glyph_h_advance_func` | Sets the implementation function for #hb_font_get_glyph_h_advance_func_t. |
| `hb_font_funcs_set_glyph_h_advances_func` | Sets the implementation function for #hb_font_get_glyph_h_advances_func_t. |
| `hb_font_funcs_set_glyph_h_kerning_func` | Sets the implementation function for #hb_font_get_glyph_h_kerning_func_t. |
| `hb_font_funcs_set_glyph_h_origin_func` | Sets the implementation function for #hb_font_get_glyph_h_origin_func_t. |
| `hb_font_funcs_set_glyph_h_origins_func` | Sets the implementation function for #hb_font_get_glyph_h_origins_func_t. |
| `hb_font_funcs_set_glyph_name_func` | Sets the implementation function for #hb_font_get_glyph_name_func_t. |
| `hb_font_funcs_set_glyph_shape_func` | Sets the implementation function for #hb_font_get_glyph_shape_func_t, which is the same as |
| `hb_font_funcs_set_glyph_v_advance_func` | Sets the implementation function for #hb_font_get_glyph_v_advance_func_t. |
| `hb_font_funcs_set_glyph_v_advances_func` | Sets the implementation function for #hb_font_get_glyph_v_advances_func_t. |
| `hb_font_funcs_set_glyph_v_kerning_func` | Sets the implementation function for #hb_font_get_glyph_v_kerning_func_t. |
| `hb_font_funcs_set_glyph_v_origin_func` | Sets the implementation function for #hb_font_get_glyph_v_origin_func_t. |
| `hb_font_funcs_set_glyph_v_origins_func` | Sets the implementation function for #hb_font_get_glyph_v_origins_func_t. |
| `hb_font_funcs_set_nominal_glyph_func` | Sets the implementation function for #hb_font_get_nominal_glyph_func_t. |
| `hb_font_funcs_set_nominal_glyphs_func` | Sets the implementation function for #hb_font_get_nominal_glyphs_func_t. |
| `hb_font_funcs_set_paint_glyph_func` | Sets the implementation function for #hb_font_paint_glyph_func_t. |
| `hb_font_funcs_set_paint_glyph_or_fail_func` | Sets the implementation function for #hb_font_paint_glyph_or_fail_func_t. |
| `hb_font_funcs_set_variation_glyph_func` | Sets the implementation function for #hb_font_get_variation_glyph_func_t. |
| `hb_font_get_glyph` | Calls either `hb_font_get_nominal_glyph` if `variation_selector` is 0, otherwise calls... |
| `hb_font_get_h_extents` | func dispatch |
| `hb_font_glyph_from_string` | Parses gidDDD and uniUUUU strings automatically. |
| `hb_font_glyph_to_string` | Generates gidDDD if glyph has no name. |
| `hb_font_paint_glyph` | Paints color glyph; if failed, draws outline glyph. |
| `hb_font_set_funcs_data` | Be *very* careful with this function! |
| `hb_font_set_ppem` | A zero value means "no hinting in that direction" |
| `hb_font_set_ptem` | Point size per EM. |
| `hb_map_allocation_successful` | Returns false if allocation has failed before |
| `hb_map_next` | Pass -1 in for idx to get started. |
| `hb_paint_funcs_set_color_func` | Sets the paint-color callback on the paint functions struct. |
| `hb_paint_funcs_set_color_glyph_func` | Sets the color-glyph callback on the paint functions struct. |
| `hb_paint_funcs_set_custom_palette_color_func` | Sets the custom-palette-color callback on @funcs. |
| `hb_paint_funcs_set_fill_glyph_func` | Sets the fill-glyph callback on the paint functions struct. |
| `hb_paint_funcs_set_get_budget_func` | Sets the budget-policy getter callback. |
| `hb_paint_funcs_set_get_budget_remaining_func` | Sets the live-budget getter callback. |
| `hb_paint_funcs_set_image_func` | Sets the paint-image callback on the paint functions struct. |
| `hb_paint_funcs_set_linear_gradient_func` | Sets the linear-gradient callback on the paint functions struct. |
| `hb_paint_funcs_set_pop_clip_func` | Sets the pop-clip callback on the paint functions struct. |
| `hb_paint_funcs_set_pop_group_func` | Sets the pop-group callback on the paint functions struct. |
| `hb_paint_funcs_set_pop_transform_func` | Sets the pop-transform callback on the paint functions struct. |
| `hb_paint_funcs_set_push_clip_glyph_func` | Sets the push-clip-glyph callback on the paint functions struct. |
| `hb_paint_funcs_set_push_clip_path_end_func` | Sets the push-clip-path-end callback on the paint functions struct. |
| `hb_paint_funcs_set_push_clip_path_start_func` | Sets the push-clip-path-start callback on the paint functions struct. |
| `hb_paint_funcs_set_push_clip_rectangle_func` | Sets the push-clip-rect callback on the paint functions struct. |
| `hb_paint_funcs_set_push_group_for_func` | Sets the push-group-for callback on the paint functions struct. |
| `hb_paint_funcs_set_push_group_func` | Sets the push-group callback on the paint functions struct. |
| `hb_paint_funcs_set_push_transform_func` | Sets the push-transform callback on the paint functions struct. |
| `hb_paint_funcs_set_radial_gradient_func` | Sets the radial-gradient callback on the paint functions struct. |
| `hb_paint_funcs_set_set_budget_func` | Sets the budget setter callback. |
| `hb_paint_funcs_set_sweep_gradient_func` | Sets the sweep-gradient callback on the paint functions struct. |
| `hb_paint_push_transform` | Manual API |
| `hb_paint_reduce_linear_anchors` | Gradient helpers for paint backends. |
| `hb_script_from_iso15924_tag` | Script functions |
| `hb_set_allocation_successful` | Returns false if allocation has failed before |
| `hb_set_get_max` | Returns `HB_SET_VALUE_INVALID` if set empty. |
| `hb_set_get_min` | Returns `HB_SET_VALUE_INVALID` if set empty. |
| `hb_set_next` | Pass `HB_SET_VALUE_INVALID` in to get started. |
| `hb_set_next_many` | Pass `HB_SET_VALUE_INVALID` in to get started. |
| `hb_set_next_range` | Pass `HB_SET_VALUE_INVALID` for first and last to get started. |
| `hb_set_previous` | Pass `HB_SET_VALUE_INVALID` in to get started. |
| `hb_set_previous_range` | Pass `HB_SET_VALUE_INVALID` for first and last to get started. |
| `hb_tag_from_string` | len=-1 means str is NUL-terminated. |
| `hb_tag_to_string` | buf should have 4 bytes. |
| `hb_unicode_combining_class` | Retrieves the Canonical Combining Class (ccc) property of code point @unicode. |
| `hb_unicode_eastasian_width` | Don't use. |
| `hb_unicode_funcs_get_default` | just give me the best implementation you've got there. |
| `hb_unicode_funcs_set_combining_class_func` | Sets the implementation function for #hb_unicode_combining_class_func_t. |
| `hb_unicode_funcs_set_compose_func` | Sets the implementation function for #hb_unicode_compose_func_t. |
| `hb_unicode_funcs_set_decompose_compatibility_func` | Sets the implementation function for #hb_unicode_decompose_compatibility_func_t. |
| `hb_unicode_funcs_set_decompose_func` | Sets the implementation function for #hb_unicode_decompose_func_t. |
| `hb_unicode_funcs_set_eastasian_width_func` | Sets the implementation function for #hb_unicode_eastasian_width_func_t. |
| `hb_unicode_funcs_set_general_category_func` | Sets the implementation function for #hb_unicode_general_category_func_t. |
| `hb_unicode_funcs_set_mirroring_func` | Sets the implementation function for #hb_unicode_mirroring_func_t. |
| `hb_unicode_funcs_set_script_func` | Sets the implementation function for #hb_unicode_script_func_t. |
| `hb_unicode_general_category` | Retrieves the General Category (gc) property of code point @unicode. |
| `hb_unicode_mirroring` | Retrieves the Bi-directional Mirroring Glyph code point defined for code point @unicode. |
| `hb_unicode_script` | Retrieves the #hb_script_t script to which code point @unicode belongs. |

The docs site also lists 345 declarations that have no description.

---

Generated from [`stdlib/harfbuzz/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/harfbuzz/module.jai) and its doc comments.
