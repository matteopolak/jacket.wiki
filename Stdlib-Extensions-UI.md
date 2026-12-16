# Extensions/UI

> **API reference:** [Extensions/UI on the docs site](https://jacket.matteopolak.com/api/Extensions/UI) has every declaration with its signature, examples and source link.

A native user interface library for jaic programs.

Windows, rendering and text are our own: the window comes from `Window_Creation`, drawing from
`Extensions/WebGPU` (Metal, Vulkan or D3D12 natively, the page's WebGPU in the playground) and
text from FreeType into a glyph atlas. Widgets are built once. What changes over time lives in
signals (`signal`, `memo`), and each text, style or paint that reads one is
redone alone when it changes. A frame with nothing changed does nothing. Containers are `for`
blocks.

```jai,no_run
#import "Basic";
#import "Extensions/UI";

Counter :: struct {
    count: *Signal(int);
}

main :: () {
    app: Counter;
    run_app(.{ title = "Counter", width = 320, height = 200 }, *app, build);
}

build :: (app: *Counter) {
    app.count = signal(0);
    for column(.{ gap = 8, padding = 16 }) {
        label(app, (app: *Counter) -> string {
            return tprint("Clicked % times", get(app.count));
        });
        button("Click me", .{ on_click = handler(app, (app: *Counter) {
            set(app.count, peek(app.count) + 1);
        }) });
    }
}
```

Tests build the same procedures without a window or a GPU (`headless`, `mount`, `frame`,
`click`, `layout_dump`) and count the work a change causes in `ui.stats`.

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
| `App_Options` | Options for `run_app`. |
| `App_Window` | What `run_app` can tell the app about the window. |
| `Button_Options` | Options for `button`. |
| `Button_Variant` | How a button looks. |
| `Color` | A colour with straight (not premultiplied) alpha, each channel 0 to 1. |
| `Cursor_Kind` | The mouse cursor shapes widgets ask for. |
| `Draw_Cmd` | One display list entry. |
| `Draw_Kind` | What a display list entry draws. |
| `Draw_List` | The display list of a frame plus the clip stack used while building it. |
| `Each_Item` | One row of an `each`, as its row procedure sees it. |
| `Edit_Unit` | What a movement or deletion covers. |
| `Editor_Options` | Options for `text_editor` and `text_field`. |
| `Effect` | A procedure that runs again when what it read changes. |
| `Find_Query` | How `find` picks a node: every field that is set must match. |
| `Font_Metrics` | Vertical metrics in points. |
| `Font_Slot` | Which font a piece of text uses. |
| `Frame_Stats` | What a frame did, counted since the last `reset_stats`. |
| `Handler` | A procedure and the data it is called with. |
| `Headless_Options` | Options for `headless`. |
| `Highlight_Proc` | A procedure that colours one line of text by appending spans (unlisted text uses the default colour). |
| `Highlight_Span` | A coloured range of one line, produced by an editor's highlight procedure. |
| `Input_Event` | A queued input event. |
| `Input_Handler` | A handler for the input events routed to a node: keys, text, composition and commands while the node is focused, and mouse events while it is pressed or, for scrolls, under the pointer. |
| `Input_Kind` | What an input event is. |
| `Input_State` | The queued events, the pointer and the modifiers. |
| `Interaction` | What the pointer and keyboard are doing to a node. |
| `Key_Handler` | A handler for keys and commands before the focused node sees them: global shortcuts. |
| `Key_Result` | What `handle_key` did. |
| `Layout_Align` | How a container places children across its axis. |
| `Layout_Axis` | Which way a container lays out its children. |
| `Layout_Justify` | How a container places children along its axis when none of them grow. |
| `List_Item_Options` | Options for `list_item`. |
| `Measure_Proc` | A procedure that gives a LEAF's natural size. |
| `Modifiers` | Which modifier keys are held. |
| `Mouse_Button` | Mouse buttons. |
| `Node` | One widget in the tree. |
| `Node_Kind` | How a node lays out and paints. |
| `Node_Role` | What a widget is, kept on its node for tests, for tools and for a later accessibility export. |
| `Node_Style` | Layout and paint options for a container or widget. |
| `Paint_Proc` | A procedure that records a node's drawing. |
| `Reactive` | The reactive graph of one UI, or of a test. |
| `Reactive_Error` | One reported mistake. |
| `Reactive_Error_Kind` | What a mistake in the reactive graph was. |
| `Rendered_Image` | Pixels read back from an offscreen render: rows top to bottom, 4 bytes per pixel (R, G, B, A). |
| `Renderer` | A renderer bound to one window or to an offscreen target. |
| `Scope` | Owns what is created while it is current. |
| `Selection_Span` | The selected range of a `Text_Edit`, as byte offsets. |
| `Split_Options` | Options for `split`. |
| `Split_Pane` | An open split, returned by `split` so `for` can lay out its two panes. |
| `Tab_Options` | Options for `tab`. |
| `Text_Edit` | A piece of text being edited. |
| `Text_Mark` | A range of the text drawn with a background: search results, diagnostics, matching brackets. |
| `Text_Options` | What a text widget needs beyond its string. |
| `Text_Style` | How text is drawn. |
| `Text_System` | Everything text needs: fonts, the glyph cache and the atlas. |
| `Theme` | The look of the library's widgets. |
| `Theme_Mode` | Light or dark defaults for `default_theme`. |
| `Timer` | A handler waiting to run once `due` passes, made by `after`. |
| `UI_Hooks` | Platform services the library needs but does not own, set by `run_app`. |
| `UI_Rect` | An axis-aligned rectangle: `x`, `y` is the top left corner. |
| `UI_State` | All the state of one UI: its tree, fonts, input and display list. |
| `Virtual_Options` | How a `virtual_list` sizes and builds its rows. |
| `Widget_Container` | An open container, returned by `row`, `column` and the other containers so `for` can close it. |

## Constants

| Name | Summary |
| --- | --- |
| `PUSH_DEPTH` | How many times one `Reactive` or UI can be pushed while it is already pushed. |

## Procedures

| Name | Summary |
| --- | --- |
| `after` | Run `handler` once the UI's clock has passed `seconds` from now. |
| `begin_container` | Open a container as the current parent; `end_container` closes it. |
| `bind` | Run `proc(data, node)` as an effect: it runs now and again whenever a signal or memo it read changes. |
| `button` | A push button. |
| `caret_of` | The caret's byte offset. |
| `caret_position` | Where the caret is, as a zero-based line and a byte column within it. |
| `checkbox` | A check box with an optional caption, over a boolean signal. |
| `clear_errors` | Forget the reported errors. |
| `click` | Move the pointer to the centre of `node` and click it. |
| `click_at` | Click at a point in the window. |
| `close` | Release the renderer and its GPU objects. |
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
| `divider` | The draggable bar between the two panes of a split. |
| `draw_image` | Draw borrowed, straight-alpha RGBA8 pixels stretched into `rect`. |
| `draw_rect` | Fill `rect` with `color`; `radius` rounds the corners and `border` draws an outline inside. |
| `draw_text` | Draw one line of `text` with its top left at (`x`, `y`) and return its width in points. |
| `draw_text_baseline` | Draw one line of `text` with its baseline at `baseline`, returning its width in points. |
| `each` | Build one row for each index `0..count(data) - 1`, identified by `key(data, index)`. |
| `effect` | A new effect, owned by the current scope. |
| `end_container` | Close the innermost open container. |
| `errors` | The errors reported since the last `clear_errors`. |
| `find` | The first node matching `query`, in tree order, or null. |
| `find_label` | The first node with this label. |
| `find_role` | The nth node with this role. |
| `flush` | Run every effect that is stale, shallowest first, until none is. |
| `focus_node` | Give keyboard focus to `node`. |
| `font_metrics` | Ascent, descent and line height of a font slot at `size` points. |
| `for_expansion` | Close the container when its `for` body is done. |
| `frame` | Run one frame: apply queued input, run due timers, run the effects that signals made stale, then lay out and paint what changed. |
| `free` | Dispose everything in `reactive` and release it. |
| `get` | The signal's value. |
| `glyph_advance` | Horizontal advance of one code point in points (a tab is four spaces). |
| `handle_key` | Apply one KEY or TEXT input event to `edit`. |
| `handler` | A `Handler` that calls `proc(data)`. |
| `has_selection` | Whether any text is selected. |
| `has_selection_of` | Whether anything is selected, as a tracked read. |
| `headless` | A UI that is not attached to a window. |
| `hex` | A colour from a `0xRRGGBB` number. |
| `index_at_x` | The byte offset in `string_to_measure` of the grapheme boundary nearest to horizontal position `x`. |
| `insert_filtered` | Insert `text` in place of the selection, without its line breaks when `single_line`. |
| `insert_newline` | Insert a line break, repeating the current line's leading blanks. |
| `insert_tab` | Insert spaces up to the next multiple of `width` columns. |
| `insert_text` | Replace the selection (or insert at the caret) with `text`. |
| `inset` | `rect` shrunk by `amount` on every side. |
| `interaction_of` | The node's pointer and keyboard state. |
| `intersect` | The overlap of two rectangles (zero-sized when they do not touch). |
| `label` | One line of text. |
| `layout_dump` | The tree as indented text: role, label or text, and the rectangle of each node. |
| `list_item` | A row of text that is never selected. |
| `load_font` | Open the font file at `path` into the next slot. |
| `load_font_data` | Open a font from bytes (which the text system keeps and frees). |
| `load_system_fonts` | Load the platform's usual fonts: a sans font into slot 0, a monospace font into slot 1, then a few fallbacks for symbols and CJK. |
| `memo` | A new memo, owned by the current scope. |
| `mount` | Build the app's widgets: run `build(app)` once, inside the UI's root scope. |
| `move_by` | Move the caret one `unit` left or right. |
| `move_caret` | Put the caret at `offset` (clamped), selecting from the old anchor when `extend` is set. |
| `move_vertically` | Move the caret `lines` lines up (negative) or down, keeping its horizontal position. |
| `needs_frame` | Whether `frame` has work to do: queued input, a stale effect, a node waiting to be laid out or painted, or a timer that is due. |
| `next_wake` | The time of the earliest timer, or 0 when there is none. |
| `offset_by` | Offset one `unit` to the left (`direction` -1) or right (1) of `from`. |
| `on_cleanup` | Run `proc(data)` when the current scope or effect run is disposed or runs again. |
| `pair_kerning` | Pair adjustment in points. |
| `panel` | A column on the theme's surface colour. |
| `paste_clipboard` | Replace the selection with the clipboard's text. |
| `peek` | The signal's value, without making the reader depend on it. |
| `pending` | Whether any effect is waiting to run. |
| `pop_clip` | End the innermost `push_clip`. |
| `pop_reactive` | Restore the `Reactive` that was current before the matching `push_reactive`. |
| `pop_scope` | Go back to the owner that was current before the matching `push_scope`. |
| `pop_ui` | Restore the UI that was current before the matching `push_ui`. |
| `present` | Draw the UI's display list into the window. |
| `primary_held` | Whether the platform's main shortcut modifier is held. |
| `push_clip` | Restrict drawing to `rect` (intersected with the clip already in force) until `pop_clip`. |
| `push_reactive` | Make `reactive` the one that `signal` and the rest use, until `pop_reactive`. |
| `push_scope` | Make `target` the owner of what is created next, until `pop_scope`. |
| `push_ui` | Make `ui` the current UI for the code that follows: its reactive graph receives new signals and its tree new widgets. |
| `redo_edit` | Redo the last undone step. |
| `release` | Release a UI that was allocated with `New`: everything `free` releases, then the block itself. |
| `render_to_image` | Draw the UI's display list offscreen and read the pixels back. |
| `reset_draw_list` | Empty the display list for a new frame. |
| `reset_stats` | Zero the counters in `ui.stats`. |
| `resize` | Change the logical size of the window a UI draws into. |
| `resize_target` | Match the target to a new size in pixels (a window resize). |
| `rgb` | A colour from 0 to 255 channels. |
| `row` | A container that lays its children out left to right. |
| `run_app` | Open a window, run `build` once and run frames until the window closes. |
| `scope` | A new scope, owned by the current scope. |
| `scoped_new` | Zeroed memory for one `T`, freed when the current scope or effect run is disposed or runs again. |
| `scroll` | A container that clips its children and scrolls them with the wheel when they do not fit. |
| `scroll_to` | Scroll a `virtual_list` just far enough that the row named `key` is in view. |
| `scroll_to_index` | Scroll a `virtual_list` just far enough that row `index` is in view. |
| `select_all` | Select all the text. |
| `select_line_at` | Select the whole line containing `offset`, including its line break. |
| `select_word_at` | Select the word around `offset`. |
| `selected_text` | The selected text, valid until the next edit. |
| `selection_of` | The selected range as (start, end), as a tracked read. |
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
| `separator` | A one point rule across the parent's axis. |
| `set` | Store a new value. |
| `set_contents` | Replace everything with `text` and put the caret at the start. |
| `set_label` | Replace the node's label, which names it to tests and a later accessibility export. |
| `set_marks` | Replace the marks drawn over the text: search results, diagnostics, matching brackets. |
| `set_scale` | Set the device scale; glyphs rasterized at another scale stay in the cache under their own size. |
| `set_style` | Replace the node's style. |
| `set_text` | Replace the node's text. |
| `set_text_style` | Replace the node's text style. |
| `set_theme` | Replace the theme of the UI being built. |
| `set_value` | Replace the node's value, for the same. |
| `shaped_width` | Width of `string_to_measure` in points, from the cache of shaped runs: the same number as `text_width`, looked up once per string, font and size instead of per glyph. |
| `show` | Build `when_true` while `condition(data)` is true and `when_false` while it is false. |
| `signal` | A new signal holding `value`, owned by the current scope. |
| `spacer` | Empty space that takes `grow` shares of what is left over. |
| `split` | Two panes with a draggable divider. |
| `stack` | A container whose children overlap, each filling it (or placed by `align`). |
| `tab` | A tab that is never active and never dirty. |
| `tab_bar` | A row of tabs. |
| `text_editor` | A multi-line text editor over `edit`: line numbers, selection, scrolling, undo and the clipboard. |
| `text_field` | A single-line text field over `edit`. |
| `text_offset_x` | Caret position in points at a UTF-8 byte boundary, including the pair adjustment to the next glyph. |
| `text_width` | The width in points of `string` drawn with `style`, including pair kerning for SANS. |
| `theme` | The theme of the UI being built. |
| `ui_time` | The frame's current time in seconds. |
| `undo_edit` | Undo the last step and put the caret where it belongs. |
| `virtual_list` | A scrolling list of `count(data)` rows that builds only the rows in view. |
| `visible_lines` | The visible rows of an editor as (first line, last line, line height), from its last layout. |
| `widget` | Declare a widget: make its node, as the next child of the open container, and return it. |
| `with_alpha` | `color` with its alpha replaced. |
| `write_screenshot` | Draw the UI's last frame offscreen and write it to `path` as a PNG. |

---

Generated from [`stdlib/Extensions/UI/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/UI/module.jai) and its doc comments.
