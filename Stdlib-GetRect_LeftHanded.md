# GetRect_LeftHanded

> **API reference:** [GetRect_LeftHanded on the docs site](https://jacket.matteopolak.com/api/GetRect_LeftHanded) has every declaration with its signature, examples and source link.

GetRect with y growing downwards: an immediate-mode UI whose widgets are procedure calls made
every frame, each given the rectangle it draws in, in pixels from the top-left corner.

Each frame: pass input events to `getrect_handle_event`, call `ui_per_frame_update`, call widgets
such as `button`, `slider`, `text_input` and `dropdown` with the `Rect` to draw in, then call
`draw_popups` last. Lay rectangles out with `get_rect` and the `cut_` procedures. A widget keeps
its state between frames under a hash of its call site and `identifier`, so give `identifier`
a distinct value when one call site draws several widgets.

`ui_init` sets the drawing procedures. Without `Draw_Procs` it draws with `Simp` when
`Type_Indicator` is `void`; with any other `Type_Indicator`, pass them.

## Import

```jai
#import "GetRect_LeftHanded";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `Type_Indicator` | `void` | `void` draws with `Simp`. To draw with something else, pass a type that has its own `Font` and texture procedures. |

## Types

| Name | Summary |
| --- | --- |
| `Auto_Complete` | A completion procedure for a text input and the data it receives. |
| `Background_Theme` | The fill and frame of a rectangle. |
| `Button_State` | A button's state, kept between frames. |
| `Button_Theme` | Colors, sizes and animation speeds of a button. |
| `Checkbox_State` | A checkbox's state, kept between frames. |
| `Checkbox_Theme` | A button theme with the colors of a selected checkbox. |
| `Color_Pick_Mode` | Which control the color picker shows. |
| `Color_Picker_State` | The color picker's state, kept between frames. |
| `Color_Picker_Theme` | Layout, colors and stashed colors of the color picker. |
| `Default_Themes` | The built-in themes, in the order of `default_theme_procs`. |
| `Draw_Procs` | The drawing and input procedures the UI calls. |
| `Dropdown_State` | A dropdown's state, kept between frames. |
| `Dropdown_Theme` | Themes of a dropdown's current value and of its choices. |
| `Label_Theme` | How text inside a widget is drawn. |
| `Margin` | Which axes a margin applies to. |
| `Number_Input_State` | A number input's state, kept between frames. |
| `Number_Input_Theme` | A text input theme that also says whether typed values are clamped. |
| `Occlusion_Record` | A rectangle that blocks input to widgets drawn under it, and the widget that owns it. |
| `Overall_Theme` | Every widget theme plus the colors and sizes they share. |
| `Pointer_Image` | The mouse cursor a widget asks for. |
| `Rect` | An axis-aligned rectangle: `x` and `y` are one corner, `w` and `h` the size. |
| `Rectangle_Shape` | Corner rounding and frame thickness of a drawn rectangle. |
| `Resize_Controls` | The edges and corners a subwindow can be resized by, and how resizing snaps. |
| `Scrollable_Region_State` | A scrollable region's state, kept between frames. |
| `Scrollable_Region_Theme` | Margins, scrollbar and backgrounds of a scrollable region. |
| `Selection` | A text selection, as line and character positions. |
| `Size_Computation` | How a theme size is turned into pixels. |
| `Slidable_Region_State` | A slidable region's state, kept between frames. |
| `Slidable_Region_Theme` | Orientation, divider and backgrounds of a region split by a draggable divider. |
| `Slider_Format_Text_Mode` | Whether a slider's text is shown or being edited. |
| `Slider_State` | A slider's state, kept between frames. |
| `Slider_Theme` | Look, input behavior and text formatting of a slider. |
| `Status_Flags` | What a widget's rectangle is doing this frame. |
| `Subwindow_Info` | What the caller supplies for a subwindow: its rectangle, title and draw procedure. |
| `Subwindow_State` | A subwindow's state, kept between frames. |
| `Subwindow_Theme` | Title bar, border, resize handles and margins of a subwindow. |
| `Text_Alignment` | Where a label sits inside its rectangle. |
| `Text_Input_Action` | What a text input can be asked to do to its activation. |
| `Text_Input_State` | A text input's editing state, kept between frames. |
| `Text_Input_Theme` | A button theme plus the colors and metrics of text editing. |
| `Text_Result_Action` | What happened to a text input this frame. |
| `Tooltip` | The tooltip requested this frame. |
| `VBase3` | Anything with `x`, `y` and `z` floats; the constraint of `darken`, `whiten` and `brighten`. |

## Constants

| Name | Summary |
| --- | --- |
| `EPSILON` | The smallest difference that the editors treat as a change. |
| `KNUTH_GOLDEN_RATIO_64` | The 64-bit golden-ratio multiplier, `0x9e3779b97f4a7c15`, the same constant `combine_hashes` multiplies by. |
| `MAX_STASHED_COLORS` | How many colors the color picker keeps in its stash. |
| `THEME_COUNT` | How many default themes there are. |

## Procedures

| Name | Summary |
| --- | --- |
| `activate` | Makes `state` the active input, deactivating other active widgets. |
| `active_widget_add` | Registers `widget` as active, so that it receives events and is kept alive across frames. |
| `active_widget_deactivate_all` | Deactivates every active widget except `except`, running each widget's deactivate callback. |
| `active_widget_remove` | Unregisters `widget` from the active and grabbing sets without running its deactivate callback. |
| `add_subwindow` | Registers the subwindow described by `info` to be drawn this frame, and returns its state. |
| `adjust_resize_control` | Returns `f` with only the edges that `theme.resize_controls` allows. |
| `append_text` | Inserts `s` at the end of the text of `state` with `insert_text`, clearing any selection first so that nothing is replaced. |
| `backsolve_disc_point_from_rgb` | Returns the position in the picker's disc that stands for `rgb`. |
| `backspace_from_cursor` | Deletes the selection, or the character before the cursor, or the word before it when `by_word` is true. |
| `base_checkbox` | Draws a button that shows as selected when `selected` is true, and returns whether it was clicked. |
| `begin_scrollable_region` | Starts a region that clips and scrolls its content, and returns its state and the area to lay content in. |
| `bound` | Returns the smallest `Rect` that contains both `a` and `b`. |
| `break_into_lines` | Splits `s` at every newline byte (10) and returns the lines without the newlines. |
| `brighten` | Returns `color` with `value` added to its x, y and z components. |
| `button` | Draws a button in `r` and handles its input. |
| `checkbox_flags` | Draws a checkbox labeled `text` for the `button_value` bits of the flags in `current_value`. |
| `clamp_insert_point` | Moves the cursor of `state` into the text and onto a character boundary. |
| `clear_text` | Empties the text of `state`, puts the cursor at 0 and clears the selection. |
| `color_picker` | Draws a color picker in `r` and returns what the user did this frame. |
| `combine_hashes` | Mixes `b` into the running hash `a` and returns the result. |
| `copy_selection_to_clipboard` | Writes the selected bytes to the clipboard, and removes them from the text when `cut` is true. |
| `core_draw_button` | Draws a button's rectangle, optional texture and text from `state` without handling input. |
| `core_draw_button_label` | Draws `text` centered by the theme's label settings inside `r`, with its color blended toward the hover and pressed text colors of `theme`. |
| `cut_bottom` | Splits `rect` into a strip of height about `amount` at its bottom edge and the remainder above it. |
| `cut_left` | Splits `rect` into a strip of width about `amount` at its left edge and the remainder to the right of it. |
| `cut_right` | Splits `rect` into a strip of width about `amount` at its right edge and the remainder to the left of it. |
| `cut_top` | Splits `rect` into a strip of height about `amount` at its top edge and the remainder below it. |
| `darken` | Returns `color` with its x, y and z components scaled toward 0 by `t`. |
| `default_text_baseline` | Returns the distance from the `y` edge of a rectangle `height` tall to the baseline of text in `font`, so that the text is centred vertically in it. |
| `deselect` | Marks `selection` as not active and resets its lines to -1; the character offsets are left as they were. |
| `draw` | Draws `state` in `r`: the background, then its text as a label. |
| `draw_arrow` | Draws the triangle `p4`, `p5`, `p6` filled with the button theme's text color. |
| `draw_dropdown_popup` | Draws the open list of one dropdown and handles picking an entry. |
| `draw_popups` | Draws every popup requested this frame, dropdown lists first and then subwindows, and clears the requests. |
| `draw_resize_corner` | Handles and draws the resize corner of the subwindow occupying `r`. |
| `draw_subwindow` | Draws one open subwindow and handles its dragging, closing and resizing. |
| `draw_text_input_background` | Draws the background of a text input in `r`, in its pressed look while `active` is true. |
| `dropdown` | Draws a drop-down list of `choices` showing the current one, and returns whether the selection changed. |
| `dropdown_deactivate` | Closes the dropdown that `widget` belongs to. |
| `em` | Returns `x` times the width of one em in `font`, in pixels. |
| `end_scrollable_region` | Ends the region started by `begin_scrollable_region`, draws its scrollbar and applies scrolling. |
| `events_occluded` | Returns true if the pointer is over a rectangle recorded as an occluder that the widget does not belong to. |
| `expand` | Returns `rect` grown by `amount` pixels on all four sides. |
| `find_or_create_state` | Returns the persistent state of type `T` stored under `hash`, creating it default-initialized the first time. |
| `finish` | Ends a `slidable_region` by popping the scissor of the pane being drawn. |
| `get_active_tooltip` | Returns the tooltip set by `tooltip` this frame, or an empty one if none was set. |
| `get_aspect` | Returns the width of `r` divided by its height. |
| `get_colors_and_thickness_for_button` | Returns the surface color, frame color and frame thickness a button is drawn with right now. |
| `get_hash` | Returns a 64-bit id for a call site, used to key widget state between frames. |
| `get_initial_value` | Returns the value recorded by `set_initial_value`, converted to `T`. |
| `get_insert_point_for_cursor` | Returns the byte offset of the character boundary nearest to the horizontal position `cursor_x`, for text drawn from `current_frame_text_x`. |
| `get_pointer_from_resize_control` | Returns the pointer image for dragging the edges in `flags`: diagonal for a corner, horizontal or vertical for an edge, and `.NORMAL` for none. |
| `get_quad` | Returns the four corners of `r` in drawing order. |
| `get_rect` | Returns the `Rect` with origin `x`, `y` and size `w` by `h`. |
| `get_result` | Returns the text of `state`. |
| `get_roundedness_for_rect` | Returns a length in pixels derived from `roundedness`, limited to the size of `r`. |
| `get_selection_endpoints` | Returns the `x` positions of the left and right edges of the part of `text` from byte `start_character` up to byte `end_character`, for text drawn from `text_x`. |
| `get_status_flags` | Returns the mouse status of `r`: `.OVER` and `.FOCUS` when the pointer is inside it, plus `.DOWN` while the left button is held and `.PRESSED` on the frame it went down. |
| `get_title_bar_height` | Returns the height in pixels of the title bar of a subwindow with `theme`, or 0 if it has no title bar. |
| `get_y_range` | Returns the vertical extent of a line of text whose baseline is at `text_y`, as `y0 <= y1`. |
| `getrect_handle_event` | Feeds one input event to the library. |
| `getrect_set_pointer_image` | Changes the mouse cursor to `image` on behalf of `widget`. |
| `handle_event` | Applies one input event to `state`; ignored while the input is inactive or disabled. |
| `has_focus` | Returns true if the pointer is over `rect` and not hidden behind an occluder or outside the scissor. |
| `hsv_to_argb` | Returns `hsv` as an opaque RGBA color, with the hue in degrees. |
| `init_pointers` | Creates the native cursors used by `getrect_set_pointer_image`, replacing any created before. |
| `insert_clipboard_at_cursor` | Inserts the clipboard text at the cursor with `insert_text`, replacing the selection. |
| `insert_text` | Inserts a sanitized copy of `s` at the cursor, replacing the selection if there is one, and returns whether it fit. |
| `intersect` | Returns the area covered by both `a` and `b`. |
| `is_grabbing` | Returns true while any active widget has grabbed the pointer, for example a slider being dragged. |
| `is_inside` | Returns whether the point `x`, `y` lies inside `r`, edges included. |
| `is_visible_in_scissor` | Returns whether the point `x`, `y` is inside the current scissor rectangle, or true when no scissor is set. |
| `label` | Draws `text` inside `r` using `theme` and returns the width in pixels the text needs. |
| `label_from_prepared_text` | Draws the text last prepared for `font` with its origin at the `x` and `y` of `r`, in `theme.text_color`. |
| `maybe_diagonalize` | Returns `flag` with `low` added when `mouse` is within `margin` of the start of the span from `x` of length `w`, or `high` when it is within `margin` of the end. |
| `move_cursor_left` | Moves the cursor one character left, to the previous character boundary. |
| `move_cursor_left_by_word` | Moves the cursor to the start of the previous word. |
| `move_cursor_right` | Moves the cursor one character right, to the next character boundary. |
| `move_cursor_right_by_word` | Moves the cursor to the start of the next word, or to the end of the text after the last word. |
| `move_cursor_to_beginning` | Moves the cursor to the start of the text. |
| `move_cursor_to_end` | Moves the cursor to the end of the text. |
| `my_draw_text` | Draws `text` in `font` with its origin at pixel (`x`, `y`), without alignment or clipping. |
| `navigate_history_backward` | Shows the previous history entry, stopping at the oldest. |
| `navigate_history_forward` | Shows the next history entry; past the newest it restores the text saved by `activate`. |
| `number_input` | Draws a text field showing `value` and updates it when a number is entered. |
| `occluder_finish` | Ends the occluder begun by `occluder_start` for `widget`. |
| `occluder_start` | Begins an input-blocking rectangle owned by `widget`. |
| `occlusion_per_frame_update` | Promotes the occluders recorded during the last frame to the current set used for hit testing. |
| `occlusion_per_window_update` | Sets the current window for occlusion testing. |
| `pop_scissor` | Restores the scissor that was current before the last `push_scissor`, or clears it if there was none. |
| `press_enter` | Handles the Enter key: finishes the input, or inserts a newline when `shift_pressed` is true. |
| `press_escape` | Handles the Escape key: restores the text saved by `activate`, raises `.ESCAPED` and deactivates the input. |
| `press_tab` | Handles the Tab key by cycling through the completions of the state's `auto_complete`. |
| `push_scissor` | Intersects `_rect` with the current scissor, if one is set, and makes that the scissor, saving the previous one. |
| `radio_button` | Draws a radio button labeled `text` that selects `button_value` in `current_value`. |
| `raise` | Moves the subwindow to the end of the popup list, so that it is drawn last, on top of the others. |
| `refresh_input_from_history` | Sets the text of `state` to the history entry at `command_history_index`, or to the text saved by `activate` when the index is outside the history. |
| `require_texture` | Returns a texture loaded from the image bytes `data`, loading it on the first request and caching it by content. |
| `rescale` | Returns `r` scaled by the ratio of the current render target size to `old_w` by `old_h`. |
| `reset` | Empties `state`, discards its pending result actions and deactivates it. |
| `rounded_rectangle` | Draws `r` as a filled rectangle with optional rounded corners and a frame, and returns the frame thickness and corner radius used, in pixels. |
| `sanitize` | Returns a copy of `s` with every malformed UTF-8 byte replaced by U+FFFD and every NUL byte removed. |
| `seek_left_one_utf8_character` | Returns the byte offset of the start of the character before byte offset `_point`. |
| `seek_left_one_word` | Returns the byte offset of the start of the word before byte offset `point`. |
| `seek_right_one_word` | Returns the byte offset of the start of the word after byte offset `point`. |
| `select_all` | Selects the whole text of `state` and puts the cursor at the end. |
| `selection_was_modified` | Sets `selection.active` to whether its start and end differ, in line or in character offset. |
| `set_and_maybe_clamp` | Stores `new_value` converted to `T` in `pointer`, limited to `min_value` and `max_value` where a clamp flag is set. |
| `set_current_color_rgb` | Sets the current color of `state` to `rgb`. |
| `set_default_theme` | Sets the theme that widgets use when they are passed a null theme. |
| `set_global_divider_thickness_in_pixels` | Sets the divider thickness, in pixels, used by `slidable_region` themes whose divider thickness type is `.ABSOLUTE_FROM_GLOBAL`. |
| `set_global_frame_thickness_in_pixels` | Sets the frame thickness, in pixels, used by shapes whose frame thickness type is `.ABSOLUTE_FROM_GLOBAL`. |
| `set_global_initial_divider_position_in_pixels` | Sets the starting divider position, in pixels from the first edge, used by `slidable_region` themes whose initial position type is `.ABSOLUTE_FROM_GLOBAL`. |
| `set_global_rounding_radius_in_pixels` | Sets the corner radius, in pixels, used by shapes whose roundedness type is `.ABSOLUTE_FROM_GLOBAL`. |
| `set_global_slider_nub_thickness_in_pixels` | Sets the nub width, in pixels, used by `slider` themes whose nub thickness type is `.ABSOLUTE_FROM_GLOBAL`. |
| `set_initial_value` | Records `value` in `state` as the value the slider had when the drag began. |
| `set_input` | Replaces the text of `state` with `_s` and puts the cursor at the end. |
| `set_original_and_current_color_rgb` | Sets both the color that Revert restores and the current color of `state` to `rgb`. |
| `set_scissor` | Makes `r` the scissor rectangle, replacing the current one without saving it. |
| `set_text` | Replaces the text of `state` with a sanitized copy of `s`. |
| `set_theme_from_base_colors` | Fills the main color fields of `theme` from five base colors. |
| `shrink` | Returns `rect` reduced by `amount` pixels on all four sides, the inverse of `expand`. |
| `shrink_x` | Returns `rect` reduced by `amount` pixels on its left and right sides. |
| `shrink_y` | Returns `rect` reduced by `amount` pixels on its low-y and high-y sides. |
| `slidable_region` | Splits `r` into two panes separated by a draggable divider and returns the panes. |
| `slider` | Draws a slider for `value` between `min_value` and `max_value` and edits it in place. |
| `start_resizing` | Starts a resize drag of the subwindow at the current pointer position. |
| `start_selecting` | Starts a selection at the cursor if there is none. |
| `subwindow_rect_from_content_rect` | Returns the rectangle of a subwindow whose content area is `content_rect`, grown by the title bar height. |
| `switch_to_bottom_rect` | Alias of `switch_to_second_rect`, for a region with `.VERTICAL` orientation. |
| `switch_to_right_rect` | Alias of `switch_to_second_rect`, for a region with `.HORIZONTAL` orientation. |
| `switch_to_second_rect` | Ends drawing in the first pane of a `slidable_region`, draws the second pane's background and clips to it. |
| `switch_window` | Makes `window` the target of subsequent widget calls and refreshes the mouse position for it. |
| `text_input` | Draws a single-line text input in `_r` and returns what the user did this frame. |
| `text_input_deactivate` | Deactivates the `Text_Input_State` that `widget` belongs to; stored as its `deactivate_proc`. |
| `text_origin` | Returns the `x` and `y` at which a label's text is drawn inside `r`. |
| `text_size` | Returns the width and height in pixels that `text` takes in `font`. |
| `to_vec3` | Returns `v2` as a `Vector3` with z set to 0. |
| `tooltip` | Sets the tooltip for the current frame. |
| `ui_get_button_state` | Returns the state of `key` for the current frame as `Key_Current_State` flags. |
| `ui_init` | Initializes the library with a draw procedure table and a default font. |
| `ui_per_frame_update` | Starts a UI frame for `window` and returns the same pair as `switch_window`. |
| `update_action_durations` | Advances the press-flash timer of a button and returns the flash strength. |
| `update_dragging` | Applies the pointer's movement since the last call to `full` while the subwindow is being moved or resized. |
| `update_over_state` | Advances the hover and pressed fade of `state` by `dt` seconds toward the `.OVER` and `.DOWN` bits of `status`. |
| `update_production_value_button` | Updates the animation state of a button-like widget that is drawn by something other than `button`. |
| `whiten` | Returns `color` with its x, y and z components blended toward 1 by `t`. |
| `windows_per_frame_update` | Clears the per-frame key edges (`.START` and `.END`) and the recorded wheel movement, keeping `.DOWN`. |

---

Generated from [`stdlib/GetRect_LeftHanded/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/GetRect_LeftHanded/module.jai) and its doc comments. Fix the source, not this page.
