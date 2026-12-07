# Extensions/UI

> **API reference:** [Extensions/UI on the docs site](https://jacket.matteopolak.com/api/Extensions/UI) has every declaration with its signature, examples and source link.

A native user interface library for jaic programs.

Windows, rendering and text are our own: the window comes from `Window_Creation`, drawing from
`Extensions/WebGPU` (Metal, Vulkan or D3D12 natively, the page's WebGPU in the playground) and
text from FreeType into a glyph atlas. The widget tree is retained and keyed but declared with
plain calls every frame, so the app owns its data and the library owns scroll offsets, focus and
cursors. Containers are `for` blocks.

```jai,no_run
#import "Basic";
#import "Extensions/UI";

App :: struct {
    count: int;
}

main :: () {
    app: App;
    run_app(.{ title = "Counter", width = 320, height = 200 }, *app, build);
}

build :: (app: *App) {
    for column(.{ gap = 8, padding = 16 }) {
        label(tprint("Clicked % times", app.count));
        if button("Click me") app.count += 1;
    }
}
```

Tests drive the same `build` procedures without a window or a GPU (`headless`, `frame`, `click`,
`layout_dump`).

## Import

```jai
#import "Extensions/UI";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `DEBUG_WARNINGS` | `true` | Warns about layout mistakes, such as focusable elements with no size. |

## Types

| Name | Summary |
| --- | --- |
| `Align` | How a container places children across its axis. |
| `App_Options` | Options for `run_app`. |
| `App_Window` | What `run_app` can tell the app about the window. |
| `Atlas` | The glyph atlas: a one-channel texture filled row by row, uploaded by the renderer when `version` changes. |
| `Axis` | Which way a container lays out its children. |
| `Batch` | A run of instances drawn with one scissor rectangle. |
| `Button_Options` | Options for `button`. |
| `Button_Variant` | Looks of a button. |
| `Color` | A colour with straight (not premultiplied) alpha, each channel 0 to 1. |
| `Container` | An open container, returned by `row`, `column` and the other containers so `for` can close it. |
| `Cursor_Kind` | The mouse cursor shapes widgets ask for. |
| `Draw_Cmd` | One display list entry. |
| `Draw_Kind` | What a display list entry draws. |
| `Draw_List` | The display list of a frame plus the clip stack used while building it. |
| `Editor_Options` | Options for `text_editor` and `text_field`. |
| `Find_Query` | How `find` picks a node: every field that is set must match. |
| `Font` | A loaded font file. |
| `Font_Metrics` | Vertical metrics in points. |
| `Font_Slot` | Which font a piece of text uses. |
| `Glyph` | Where a glyph is in the atlas and how to place it. |
| `Headless_Options` | Options for `headless`. |
| `Highlight_Proc` | A procedure that colours one line of text by appending spans (unlisted text uses the default colour). |
| `Highlight_Span` | A coloured range of one line, produced by an editor's highlight procedure. |
| `Input_Event` | A queued input event. |
| `Input_Kind` | What an input event is. |
| `Input_State` | The pointer, modifiers and the keyboard events a frame sees. |
| `Instance_Data` | One entry of the instance buffer, as the shader reads it. |
| `Justify` | How a container places children along its axis when none of them grow. |
| `Key_Result` | What `handle_key` did. |
| `Modifiers` | Which modifier keys are held. |
| `Mouse_Button` | Mouse buttons. |
| `Node` | One widget in the tree. |
| `Node_Events` | What happened to a node this frame, from the input events routed to it. |
| `Node_Kind` | How a node lays out and paints. |
| `Paint_Proc` | A procedure that paints a node's rectangle. |
| `Rect` | An axis-aligned rectangle: `x`, `y` is the top left corner. |
| `Rendered_Image` | Pixels read back from an offscreen render: rows top to bottom, 4 bytes per pixel (R, G, B, A). |
| `Renderer` | A renderer bound to one window or to an offscreen target. |
| `Role` | What a widget is, kept on its node for tests, for tools and for a later accessibility export. |
| `Split` | An open split: the two panes are visited with `for pane: split(...)`. |
| `Split_Options` | Options for `split`. |
| `Style` | Layout and paint options for a container or widget. |
| `Tab_Options` | Options for `tab`. |
| `Tab_Result` | What a click on a tab did. |
| `Text_Edit` | A piece of text being edited. |
| `Text_Mark` | A range of the text drawn with a background: search results, diagnostics, matching brackets. |
| `Text_Options` | Options for text: all optional. |
| `Text_Style` | How text is drawn. |
| `Text_System` | Everything text needs: fonts, the glyph cache and the atlas. |
| `Theme` | The look of the library's widgets. |
| `Theme_Mode` | Light or dark defaults for `default_theme`. |
| `UI_Hooks` | Platform services the library needs but does not own, set by `run_app`. |
| `UI_State` | All the state of one UI: its tree, fonts, input and the frame being drawn. |
| `Unit` | What a movement or deletion covers. |

## Procedures

| Name | Summary |
| --- | --- |
| `add_synthetic_font` | Add a fixed-metrics font (no glyphs are drawn) to the next slot. |
| `begin_container` | Open a container as the current parent; `end_container` closes it. |
| `begin_frame` | Start a frame: reset the per-frame arena, clear the display list and open the root container. |
| `button` | A push button. |
| `caret_position` | Where the caret is, as a zero-based line and a byte column within it. |
| `checkbox` | A checkbox with a caption. |
| `click` | Move the pointer to the centre of `node` and click it. |
| `click_at` | Click at a point in the window. |
| `column` | A container that lays its children out top to bottom. |
| `contains` | Whether the point lies inside `rect`. |
| `contents` | The whole text, as a copy in temporary storage. |
| `copy_selection` | Copy the selection to the clipboard. |
| `create_offscreen_renderer` | Create a renderer drawing into an offscreen texture of `width` by `height` pixels, for tests and screenshots. |
| `create_window_renderer` | Create a renderer drawing into `window`'s surface. |
| `current_ui` | The UI being built (`context.ui`). |
| `cut_selection` | Copy the selection to the clipboard and delete it. |
| `default_theme` | The built-in theme for `mode`. |
| `delete_by` | Delete one `unit` before (`direction` -1) or after (1) the caret, or the selection if there is one. |
| `delete_selection` | Delete the selection. |
| `destroy_renderer` | Release the renderer and its GPU objects. |
| `divider` | Draws and drags the divider between split panes. |
| `draw_image` | Draw borrowed, straight-alpha RGBA8 pixels stretched into `rect`. |
| `draw_rect` | Fill `rect` with `color`; `radius` rounds the corners and `border` draws an outline inside. |
| `draw_text` | Draw one line of `text` with its top left at (`x`, `y`) and return its width in points. |
| `draw_text_baseline` | Draw one line of `text` with its baseline at `baseline`, returning its width in points. |
| `end_container` | Close the innermost open container. |
| `end_frame` | Finish the frame: drop nodes nobody declared, lay the tree out and fix focus. |
| `events_of` | What happened to `node` this frame. |
| `find` | The first node matching `query`, in tree order, or null. |
| `find_label` | The first node with this label. |
| `find_role` | The nth node with this role. |
| `focus_node` | Give keyboard focus to `node`. |
| `font_metrics` | Ascent, descent and line height of a font slot at `size` points. |
| `for_expansion` | Close the container when its `for` body is done. |
| `frame` | Run one frame with the app's `build` procedure. |
| `frame_allocator` | The allocator of the per-frame arena: memory that lives until the next frame begins. |
| `frame_string` | A copy of `text` that lives until the next frame, for strings a node keeps. |
| `free_draw_list` | Release the display list. |
| `free_text_edit` | Release the text and its history. |
| `free_text_system` | Release every font and the glyph cache. |
| `free_ui` | Release everything a UI owns. |
| `get_glyph` | The glyph for `code` in a font slot at `size` points, rasterized into the atlas on first use. |
| `glyph_advance` | Horizontal advance of one code point in points (a tab is four spaces). |
| `handle_key` | Apply one KEY or TEXT input event to `edit`. |
| `has_selection` | Whether any text is selected. |
| `headless` | A UI that is not attached to a window. |
| `hex` | A colour from a `0xRRGGBB` number. |
| `index_at_x` | The byte offset in `string_to_measure` of the grapheme boundary nearest to horizontal position `x`. |
| `insert_newline` | Insert a line break, repeating the current line's leading blanks. |
| `insert_tab` | Insert spaces up to the next multiple of `width` columns. |
| `insert_text` | Replace the selection (or insert at the caret) with `text`. |
| `inset` | `rect` shrunk by `amount` on every side. |
| `intersect` | The overlap of two rectangles (zero-sized when they do not touch). |
| `key` | Give the next widget an explicit key, for items in a list whose order changes. |
| `label` | One line of text. |
| `layout_dump` | The tree as indented text: role, label or text, and the rectangle of each node. |
| `layout_tree` | Measure and arrange the whole tree for the window's size. |
| `list_item` | A row in a list or tree: highlighted when `selected`, indented by `indent` points. |
| `load_font` | Open the font file at `path` into the next slot. |
| `load_font_data` | Open a font from bytes (which the text system keeps and frees). |
| `load_fonts_from` | `load_system_fonts` for these candidate files: the first sans file that loads, the first monospace file that loads, then every fallback that loads. |
| `load_system_fonts` | Load the platform's usual fonts: a sans font into slot 0, a monospace font into slot 1, then a few fallbacks for symbols and CJK. |
| `move_by` | Move the caret one `unit` left or right. |
| `move_caret` | Put the caret at `offset` (clamped), selecting from the old anchor when `extend` is set. |
| `move_vertically` | Move the caret `lines` lines up (negative) or down, keeping its horizontal position. |
| `offset_by` | Offset one `unit` to the left (`direction` -1) or right (1) of `from`. |
| `pair_kerning` | Pair adjustment in points. |
| `panel` | A column on the theme's panel colour. |
| `paste_clipboard` | Replace the selection with the clipboard's text. |
| `pop_clip` | End the innermost `push_clip`. |
| `pop_ui` | Restore the UI that was current before the matching `push_ui`. |
| `present` | Draw the UI's display list into the window. |
| `primary` | Whether the platform's main shortcut modifier is held. |
| `push_clip` | Restrict drawing to `rect` (intersected with the clip already in force) until `pop_clip`. |
| `push_ui` | Make `ui` the current UI for the code that follows (a second window, or tests). |
| `redo_edit` | Redo the last undone step. |
| `release_fonts_from` | Frees the fonts in slots `first` and up, leaving the earlier ones. |
| `render_to_image` | Draw the UI's display list offscreen and read the pixels back. |
| `request_frame` | Ask for another frame (animation, a blinking caret). |
| `reset_atlas_if_full` | Forget the cached glyphs and clear the atlas, when it ran out of room. |
| `reset_draw_list` | Empty the display list for a new frame. |
| `resize` | Change the logical size of the window a UI draws into. |
| `resize_target` | Match the target to a new size in pixels (a window resize). |
| `rgb` | A colour from 0 to 255 channels. |
| `round_half_up` | `value` rounded to the nearest whole number (halves go up). |
| `row` | A container that lays its children out left to right. |
| `run_app` | Open a window and run `build` for every frame until the window closes. |
| `run_app_with` | Like `run_app`, for a UI the caller owns (to set the theme or hooks first, or to inspect it after). |
| `scroll` | A column whose content scrolls vertically (horizontally with `axis = .HORIZONTAL`) when it is larger than the space it is given. |
| `select_all` | Select all the text. |
| `select_line_at` | Select the whole line containing `offset`, including its line break. |
| `select_word_at` | Select the word around `offset`. |
| `selected_text` | The selected text, valid until the next edit. |
| `selection_range` | The selected range as (start, end) byte offsets. |
| `send_command` | Queues a command from a menu item with no keyboard equivalent. |
| `send_composition` | Queue marked UTF-8 text. |
| `send_key` | Queue a key press. |
| `send_menu_action` | Queues a native menu selection through the same input path as its shortcut. |
| `send_mouse_down` | Queue a button press at the position of the last queued move. |
| `send_mouse_move` | Queue a pointer move to (`x`, `y`) in points. |
| `send_mouse_up` | Queue a button release at the position of the last queued move. |
| `send_scroll` | Queue wheel or trackpad scrolling; positive `dy` scrolls the content up (towards its end). |
| `send_text` | Queue typed text, one event per code point. |
| `separator` | A horizontal rule in a column (a vertical one in a row). |
| `set_contents` | Replace everything with `text` and put the caret at the start. |
| `set_scale` | Set the device scale; glyphs rasterized at another scale stay in the cache under their own size. |
| `set_theme` | Replace the theme of the UI being built. |
| `spacer` | Empty space that grows to fill what is left in its row or column. |
| `split` | Two panes with a draggable divider. |
| `stack` | A container whose children overlap, each filling it (or placed by `align`). |
| `state` | The retained value of type `T` stored on a node, created zeroed on first use and kept until the node leaves the tree. |
| `tab` | One tab in a `tab_bar`, drawn selected when `active`. |
| `tab_bar` | A row of tabs. |
| `text_editor` | A multi-line text editor over `edit`: line numbers, selection, scrolling, undo and the clipboard. |
| `text_field` | A single-line text field over `edit`. |
| `text_offset_x` | Caret position in points at a UTF-8 byte boundary, including the pair adjustment to the next glyph. |
| `text_width` | The width in points of `string` drawn with `style`, including pair kerning for SANS. |
| `theme` | The theme of the UI being built. |
| `ui_time` | The frame's current time in seconds. |
| `undo_edit` | Undo the last step and put the caret where it belongs. |
| `visible_lines` | The visible rows of an editor as (first line, last line, line height), from its last layout. |
| `wake_in` | Ask for a frame in `seconds` even if no input arrives (animation, a blinking caret). |
| `warn_zero_size_focusables` | A focusable widget with no room is reported once: it cannot be seen or clicked, and nothing else says why. |
| `widget` | Declare a widget: find or create its node, make it the next child of the open container and return it. |
| `with_alpha` | `color` with its alpha replaced. |
| `write_screenshot` | Draw the UI's last frame offscreen and write it to `path` as a PNG. |

---

Generated from [`stdlib/Extensions/UI/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/UI/module.jai) and its doc comments. Fix the source, not this page.
