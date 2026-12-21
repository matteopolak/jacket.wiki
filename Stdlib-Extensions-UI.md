# Extensions/UI

> **API reference:** [Extensions/UI on the docs site](https://jacket.matteopolak.com/api/Extensions/UI) has every declaration with its signature, examples and source link.

A native user interface library for jaic programs.

On Android the app's window comes from `Extensions/Android_App`; `run_app`, native menus and the clipboard are desktop
only, and a window the UI would open itself cannot be made.

Windows, rendering and text are our own: the window comes from `Window_Creation`, drawing from
`Extensions/WebGPU` (Metal, Vulkan or D3D12 natively, the page's WebGPU in the playground) and
text from FreeType into a glyph atlas. Widgets are built once. What changes over time lives in
signals (`signal`, `memo`), and each text, style or paint that reads one is
redone alone when it changes. A frame with nothing changed does nothing. Containers are `for`
blocks.

```jai,no_run,skip_on(android)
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
| `Bundled_Theme` | One of the bundled themes. |
| `Button_Options` | Options for `button`. |
| `Button_Variant` | How a button looks. |
| `Close_Handler` | What to do when the user closes a window with its OS frame. |
| `Color` | The library's colour: `Color` from `Extensions/Color`, linear light with straight (not premultiplied) alpha. |
| `Color_Picker_Options` | Options for `color_picker` and `color_picker_popup`. |
| `Cursor_Kind` | The mouse cursor shapes widgets ask for. |
| `Disclosure` | The chevron of a tree row. |
| `Dock` | The docking layout of a UI. |
| `Dock_Surface` | Which theme colour a docked panel is drawn in, when the dock shows its groups as panels. |
| `Dock_Zone` | Where a pane goes relative to a group: into its tabs, or beside it. |
| `Drag_Payload` | What a drag carries: a kind that targets filter on, a number and a pointer for the app's use, and the text shown in the ghost. |
| `Drag_Source` | A drag source. |
| `Drag_State` | The drag in progress. |
| `Draw_Cmd` | One display list entry. |
| `Draw_Kind` | What a display list entry draws. |
| `Draw_List` | The display list of a frame plus the clip stack used while building it. |
| `Drop_Check` | A procedure that says whether a target would take a payload of the kind it accepts, such as a slot that wants one component type. |
| `Drop_Handler` | A procedure that is told about a drag over or onto a target. |
| `Drop_Info` | Where a drop or a hover happened, for the target to decide what it means. |
| `Drop_Mark` | How a drop target shows that it would take the payload under the pointer. |
| `Drop_Target` | A drop target. |
| `Drop_Zone` | Where in a target a drop lands: the middle, or one of the four edges. |
| `Dropdown_Options` | Options for `dropdown`. |
| `Each_Item` | One row of an `each`, as its row procedure sees it. |
| `Edit_Unit` | What a movement or deletion covers. |
| `Editor_Options` | Options for `text_editor` and `text_field`. |
| `Effect` | A procedure that runs again when what it read changes. |
| `Empty_Action` | One row of an empty state. |
| `Empty_State_Options` | Options for `empty_state`. |
| `Find_Query` | How `find` picks a node: every field that is set must match. |
| `Frame_Stats` | What a frame did, counted since the last `reset_stats`. |
| `Gpu` | An instance, adapter, device and queue. |
| `Gpu_Input_Handler` | A procedure called with a pane's input. |
| `Gpu_Resize_Handler` | A procedure called when a pane's size in pixels changes. |
| `Gpu_View_Event` | One input event for a `gpu_view` pane. |
| `Gpu_View_Event_Kind` | What happened to a `gpu_view` pane. |
| `Gpu_View_Options` | Options for `gpu_view`. |
| `Handler` | A procedure and the data it is called with. |
| `Headless_Options` | Options for `headless`. |
| `Highlight_Proc` | A procedure that colours one line of text by appending spans (unlisted text uses the default colour). |
| `Highlight_Span` | A coloured range of one line, produced by an editor's highlight procedure. |
| `Icon` | The icons. |
| `Icon_Options` | Options for the `icon` widget. |
| `Input_Event` | A queued input event. |
| `Input_Handler` | A handler for the input events routed to a node: keys, text, composition and commands while the node is focused, and mouse events while it is pressed. |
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
| `Menu_Bar_Menu` | One menu of a menu bar: a title and its items, fixed or filled in each time the menu opens. |
| `Menu_Entry` | One entry of a menu. |
| `Menu_Options` | Options for `open_menu` and `context_menu`. |
| `Modifiers` | Which modifier keys are held. |
| `Mouse_Button` | Mouse buttons. |
| `Node` | One widget in the tree. |
| `Node_Kind` | How a node lays out and paints. |
| `Node_Role` | What a widget is, kept on its node for tests, for tools and for a later accessibility export. |
| `Node_Style` | Layout and paint options for a container or widget. |
| `Overlay` | One open popup. |
| `Overlay_Keys` | A key handler of an overlay. |
| `Overlay_Kind` | What an overlay is for. |
| `Paint_Proc` | A procedure that records a node's drawing. |
| `Palette_Command` | One line of a command palette. |
| `Palette_Options` | Options for `command_palette`. |
| `Popup` | A handle to an open popup. |
| `Popup_Options` | Options for `popup`. |
| `Popup_Placement` | Where a popup goes relative to its anchor rectangle. |
| `Reactive` | The reactive graph of one UI, or of a test. |
| `Reactive_Error` | One reported mistake. |
| `Reactive_Error_Kind` | What a mistake in the reactive graph was. |
| `Rendered_Image` | Pixels read back from an offscreen render: rows top to bottom, 4 bytes per pixel (R, G, B, A). |
| `Renderer` | A renderer bound to one window or to an offscreen target. |
| `Renderer_Stats` | What the renderer did, counted since the last `reset_stats`. |
| `Scope` | Owns what is created while it is current. |
| `Scrollbar` | The state of one scrollbar of a widget. |
| `Scrollbar_Part` | Where a press on a scrollbar landed. |
| `Scrollbar_Rects` | The strip of a scrollbar and its thumb, in window points. |
| `Selection_Span` | The selected range of a `Text_Edit`, as byte offsets. |
| `Semantic_Modifiers` | The modifiers of a language server's semantic token, in the order of its legend (bit 0 is `declaration`). |
| `Shadow` | A soft shadow behind a node. |
| `Slider_Options` | Options for `slider`. |
| `Split_Node` | One node of a `Split_Tree`: a leaf, or a split of two nodes. |
| `Split_Options` | Options for `split`. |
| `Split_Pane` | An open split, returned by `split` so `for` can lay out its two panes. |
| `Split_Tree` | The shape of panes: leaves with ids the app picks, and splits that give their first side a share of the room. |
| `Suggest_Docs` | What builds the side panel for an item: `proc(data, id, width)` declares the widgets, as a popup's build procedure does, in a column `width` points wide. |
| `Suggest_Item` | One suggestion. |
| `Suggest_Kind` | What a suggestion is. |
| `Suggest_Options` | Options for `suggest_list`. |
| `Suggest_Pick` | What a suggestion callback runs: `proc(data, id)` with the id of an item. |
| `Syntax_Role` | What a piece of code is, for colouring it: each role has a colour in the theme, `syntax_` followed by the role's name. |
| `Tab_Item` | One tab. |
| `Tab_Options` | Options for `tab`. |
| `Tab_Strip_Model` | What `tab_strip` asks of the program. |
| `Terminal_Options` | Options for `terminal_view`. |
| `Text_Edit` | A piece of text being edited. |
| `Text_Mark` | A range of the text drawn with a background: search results, diagnostics, matching brackets. |
| `Text_Options` | What a text widget needs beyond its string. |
| `Theme` | The look of the library's widgets: every colour, size and space they use. |
| `Theme_Mode` | The built-in palettes for `default_theme`. |
| `Timer` | A handler waiting to run once `due` passes, made by `after`. |
| `Title_Bar` | Who draws a window's title bar. |
| `Tooltip_State` | The tooltip that is pending or shown. |
| `Tree_Item` | One row of a tree. |
| `Tree_Model` | What `tree_view` asks of the program. |
| `UI_Hooks` | Platform services the library needs but does not own, set by `run_app`. |
| `UI_Rect` | An axis-aligned rectangle: `x`, `y` is the top left corner. |
| `UI_State` | All the state of one UI: its tree, fonts, input and display list. |
| `UI_Window` | One window of a UI: the `UI_State` that draws it and the OS side, if there is one. |
| `Virtual_Options` | How a `virtual_list` sizes and builds its rows. |
| `Widget_Container` | An open container, returned by `row`, `column` and the other containers so `for` can close it. |
| `Window_Id` | Names one window of a UI. |
| `Window_Options` | Options for `open_window`. |

## Constants

| Name | Summary |
| --- | --- |
| `BUNDLED_DATA_THEMES` | The bundled themes made from upstream palettes, with the theme file of each. |
| `DEFAULT_THEME_ID` | The id of the theme the editors start with. |
| `EDITOR_THEME_SCALE` | The size the editors scale the built-in theme by: body text is 14.3 points at zoom 1. |
| `IDLE_CHECK_SECONDS` | Where the system announces the pointer, an idle program still looks up this often, for what has no event (a monitor change). |
| `MAIN_WINDOW` | The window a UI starts with. |
| `MIN_ZOOM` | Smallest and largest zoom `set_zoom` accepts. |
| `POINTER_NEAR_SECONDS` | The pointer is read, not announced, so an idle program looks at it this often while it is over a window or a button is held, and this often otherwise to notice it coming back. |
| `PUSH_DEPTH` | How many times one `Reactive` or UI can be pushed while it is already pushed. |
| `SCROLLBAR_END` | between the thumb's range and the track's ends |
| `SCROLLBAR_HOLD_SECONDS` | how long the bar stays after the view moved or the pointer left |
| `SCROLLBAR_MARGIN` | between the thumb and the edge |
| `SCROLLBAR_THICK` | the thumb under the pointer |
| `SCROLLBAR_ZONE` | the strip along the edge that takes presses and hover |
| `SPLIT_MIN_PANE` | The smallest a pane gets when the divider is dragged, in points. |
| `TOOLTIP_DELAY_SECONDS` | Seconds the pointer rests on a node before its tooltip appears. |
| `TOOLTIP_MAX_WIDTH` | The widest a tooltip grows, in points, before its text wraps onto another line. |
| `ZOOM_STEPS` | The zooms Zoom In and Zoom Out step through, smallest first. |

## Procedures

| Name | Summary |
| --- | --- |
| `after` | Run `handler` once the UI's clock has passed `seconds` from now. |
| `animating` | Whether any animation is still running: the platform loop keeps drawing frames while it is. |
| `any_needs_frame` | Whether any window has work for `frame`. |
| `app_focused` | Whether one of the app's windows has keyboard focus. |
| `begin_container` | Open a container as the current parent; `end_container` closes it. |
| `begin_panel` | Start a rounded panel like a docked one: the colour of `surface`, `Theme.panel_radius` corners and the thin outline on all four sides, drawn above what the panel holds. |
| `bind` | Run `proc(data, node)` as an effect: it runs now and again whenever a signal or memo it read changes. |
| `bundled_theme` | The bundled theme `id`: its colours, with the sizes and spacing of `base`. |
| `bundled_themes` | The bundled themes, in the order a menu lists them: the built-in ones, then the others. |
| `button` | A push button. |
| `cancel_drag` | Stop a drag without dropping. |
| `caption_size` | The size of captions, keycaps and other small print: the theme's `caption_size`. |
| `caret_of` | The caret's byte offset. |
| `caret_popup` | A popup anchored at the caret of `edit`: hover text, a completion list. |
| `caret_position` | Where the caret is, as a zero-based line and a byte column within it. |
| `changing` | The text of `edit`, about to be changed through it. |
| `checkbox` | A check box with an optional caption, over a boolean signal. |
| `clear_errors` | Forget the reported errors. |
| `click` | Move the pointer to the centre of `node` and click it. |
| `click_at` | Click at a point in the window. |
| `close` | Release the GPU objects. |
| `close_all_popups` | Close every popup that a click outside would close. |
| `close_handler` | A `Close_Handler` that calls `proc(data, ui, window)`. |
| `close_popup` | Close a popup, and the popups that belong to it. |
| `color_hex` | A colour as `#RRGGBB`, or `#RRGGBBAA` when it is not opaque. |
| `color_picker` | A colour picker, built where it is called. |
| `color_picker_popup` | Opens the picker in a popup below `anchor` (a swatch's `rect`). |
| `color_to_hsv` | The hue, saturation and value of a colour, each 0 to 1, measured on its encoded sRGB values. |
| `column` | A container that lays its children out top to bottom. |
| `command_palette` | Open a command palette over the window, with its field focused. |
| `container_bar_at` | The scroll container, from `node` outward, whose bar is under the point, and which of its bars it is (0 vertical). |
| `container_bar_rects` | The container's two bars, from where it is scrolled. |
| `contains` | Whether the point lies inside `rect`. |
| `contents` | The whole text, as a copy in temporary storage. |
| `context_menu` | Open a menu with its top left at the pointer, which is how a right click shows one. |
| `copy_selection` | Copy the selection to the clipboard. |
| `create_dock` | Make the dock of a UI. |
| `create_gpu` | Make the GPU objects. |
| `create_offscreen_renderer` | Create a renderer drawing into an offscreen texture of `width` by `height` pixels, for tests and screenshots. |
| `create_window_renderer` | Create a renderer drawing into `window`'s surface. |
| `current_ui` | The UI being built (`context.ui`). |
| `cut_selection` | Copy the selection to the clipboard and delete it. |
| `default_theme` | The built-in theme for `mode`. |
| `delete_by` | Delete one `unit` before (`direction` -1) or after (1) the caret, or the selection if there is one. |
| `delete_selection` | Delete the selection. |
| `divider` | The draggable bar between the two panes of a split. |
| `dock_central` | Mark the pane that takes the space a window gains or gives up, the scene or game view of an editor. |
| `dock_close_pane` | Close a pane's tab. |
| `dock_detach` | Move a pane into a window of its own, with its content's top left at a point on the screen. |
| `dock_hide_header` | Show a pane with no tab header when it is alone in its group, the way an editor area shows only its own document tabs. |
| `dock_is_open` | Whether a pane with this id is registered and shown in a window. |
| `dock_load` | Replace the layout with one written by `dock_save`. |
| `dock_move` | Move a pane next to another pane's group: into its tabs, or splitting it on one side. |
| `dock_pane` | Add a pane, or change the title and builder of the pane with this id. |
| `dock_panels` | Draw every group of the dock as a rounded panel on the window: a background of its pane's `dock_surface` colour, the corners of `Theme.panel_radius`, and `Theme.panel_gap` around and between the... |
| `dock_redock` | Put every pane of a window the dock opened back into the main window, and close the window. |
| `dock_remove_pane` | Take a pane away for good: its tab closes and its id is forgotten, so a later `dock_pane` with the same id makes a new pane at the end of the main window's first group. |
| `dock_save` | The layout as JSON: the splits and tab groups of the main window and of each window the dock opened, with the ids of their panes. |
| `dock_select` | Make a pane the selected tab of its group. |
| `dock_selected` | Whether a pane is the selected tab of its group. |
| `dock_surface` | Choose the theme colour of a pane's panel (see `dock_panels`). |
| `dock_view` | Show the dock in the current window. |
| `dock_window` | The window a pane is shown in, or no window (`Window_Id.{}`) if it is closed. |
| `drag_scrollbar` | The pointer moved with a thumb held. |
| `drag_source` | Let a node be dragged, carrying a payload. |
| `dragging` | The payload being dragged, or null when no drag is under way. |
| `draw_arc` | Stroke part of a circle, with round ends. |
| `draw_checkbox` | Draw the box of a check box, as `checkbox` does, for widgets that paint their own: a faint fill and a soft edge when off; the accent with a crisp tick when on, or a dash when `mixed`. |
| `draw_checkerboard` | Draw a checkerboard, the backdrop that shows a colour's transparency. |
| `draw_circle` | Fill a circle. |
| `draw_circle_outline` | Outline a circle: the line is `width` points thick and lies inside `radius`. |
| `draw_ellipse` | Fill an ellipse, or outline it when `outline` is above zero (the line lies inside the radii). |
| `draw_gpu_view` | Draw a texture the app rendered on the UI's GPU, stretched into `rect` and shown opaque. |
| `draw_icon` | Draw an icon into the middle of `rect`, as large as fits. |
| `draw_image` | Draw borrowed, straight-alpha RGBA8 pixels stretched into `rect`. |
| `draw_input_box` | Draw the box of an input with the shared input look, for widgets that paint their own. |
| `draw_line` | Draw a straight line of `width` points with round ends. |
| `draw_polygon` | Fill a convex polygon in one piece, so a translucent fill has no seams. |
| `draw_polyline` | Draw connected lines through `points`, each `width` points thick, with round joints. |
| `draw_rect` | Fill `rect` with `color`; `radius` rounds the corners and `border` draws an outline inside. |
| `draw_rect_gradient` | Fill `rect` with a gradient from `from` to `to`. |
| `draw_scrollbar` | Draws the thumb and, behind it while the pointer is on the bar, its track. |
| `draw_shadow` | Draw a soft shadow of a rounded rectangle: it fades from the rectangle's edge outwards over `blur` points. |
| `draw_text` | Draw one line of `text` with its top left at (`x`, `y`) and return its width in points. |
| `draw_text_baseline` | Draw one line of `text` with its baseline at `baseline`, returning its width in points. |
| `draw_triangle` | Fill a triangle. |
| `drop_check` | A `Drop_Check` that calls `proc(data, payload)`. |
| `drop_handler` | A `Drop_Handler` that calls `proc(data, payload, info)`. |
| `drop_refused_under_pointer` | The drop target the pointer is over that would not take the payload: it is of another kind, or its `can_drop` said no. |
| `drop_target` | Let a node receive drops of one kind of payload. |
| `drop_target_under_pointer` | The node that would take the drop if the pointer were released now, or null. |
| `drop_zone` | The zone of the target that a drop or a hover is at. |
| `drop_zone_in` | The zone of `rect` that a point is in, and the part of `rect` a payload dropped there takes. |
| `dropdown` | A drop-down list: shows the chosen string and opens a menu of the choices below it. |
| `each` | Build one row for each index `0..count(data) - 1`, identified by `key(data, index)`. |
| `editor_theme` | The theme of the editors built on this library: the built-in theme for `mode`, scaled by `EDITOR_THEME_SCALE`. |
| `effect` | A new effect, owned by the current scope. |
| `ellipsize` | `text` shortened with a trailing "…" so it is at most `room` points wide in `style`. |
| `empty_note` | One plain line for a pane that has nothing to offer, such as "No messages". |
| `empty_state` | The title and rows of a pane with nothing in it, centred in the space it is given. |
| `end_container` | Close the innermost open container. |
| `end_panel` | End the panel `begin_panel` started. |
| `errors` | The errors reported since the last `clear_errors`. |
| `file_icon` | The icon for a file or folder by its name: Jai source is the Jai logo, other source code braces, images a texture, audio a waveform, fonts a glyph, shaders a shader, other text and data a page... |
| `file_tint` | The colour of the icon for a file or folder by its name: `icon_tint` of its icon, with the data and markup formats told apart (JSON, Markdown, configuration and web files each have their own), and a... |
| `find` | The first node matching `query`, in tree order, or null. |
| `find_label` | The first node with this label. |
| `find_role` | The nth node with this role. |
| `fit_text` | `text` shortened with a trailing "…" so it fits the room `node` has: its own width, and no further than the right edge of its parent. |
| `flush` | Run every effect that is stale, shallowest first, until none is. |
| `focus_node` | Give keyboard focus to `node`. |
| `for_expansion` | Close the container when its `for` body is done. |
| `frame` | Run one frame: apply queued input, run due timers, run the effects that signals made stale, then lay out and paint what changed. |
| `frame_all` | Run a frame on every open window, repeating while one window's work made more for another, then release the windows that were closed. |
| `free` | Dispose everything in `reactive` and release it. |
| `get` | The signal's value. |
| `gpu_input_handler` | A `Gpu_Input_Handler` that calls `proc(data, event)`. |
| `gpu_resize_handler` | A `Gpu_Resize_Handler` that calls `proc(data, width, height)`. |
| `gpu_view` | Show a texture view the app renders into, stretched over the pane and drawn opaque. |
| `gpu_view_size` | The size in pixels the pane last told its `on_resize` handler: its rectangle times the window's scale. |
| `handle_key` | Apply one KEY or TEXT input event to `edit`. |
| `handler` | A `Handler` that calls `proc(data)`. |
| `has_selection` | Whether any text is selected. |
| `has_selection_of` | Whether anything is selected, as a tracked read. |
| `headless` | A UI that is not attached to a window. |
| `hover_scrollbars` | The pointer moved with no button held: the bar under it shows firmly, the one it left fades. |
| `hsv_to_color` | A colour from hue, saturation and value, which are measured on the encoded sRGB values as in every colour picker. |
| `icon` | A small icon. |
| `icon_tint` | The colour the editors give an icon of a kind of file or thing: folders gold, scripts violet, images orange. |
| `idle_wait_seconds` | How long an idle program may sleep: until the earliest timer of any window, or the next look at the pointer. |
| `input_appearance` | The look every input shares (text fields, drop-downs and the like): a soft fill a shade deeper than the panel with no visible border, a little lighter under the pointer, and a ring only while the... |
| `insert_filtered` | Insert `text` in place of the selection, without its line breaks when `single_line`. |
| `insert_newline` | Insert a line break, repeating the current line's leading blanks. |
| `insert_tab` | Insert spaces up to the next multiple of `width` columns. |
| `insert_text` | Replace the selection (or insert at the caret) with `text`. |
| `inset` | `rect` shrunk by `amount` on every side. |
| `interaction_of` | The node's pointer and keyboard state. |
| `intersect` | The overlap of two rectangles (zero-sized when they do not touch). |
| `is_open` | Whether the popup is still open. |
| `label` | One line of text. |
| `layout_dump` | The tree as indented text: role, label or text, and the rectangle of each node. |
| `list_item` | A row of text that is never selected. |
| `lowered_extension` | The extension of `name` in lower case, written into `buffer`. |
| `make_scrollbars` | Give a scroll container its scrollbar state. |
| `make_tab_bar` | A tab bar on the window rather than on the editor surface: with `floating`, nothing is painted behind the tabs, so a panel below them shows with its own edge. |
| `mark_window_drag` | Marks `node` as part of the window's title bar: where nothing clickable lies, a press drags the window and a double click maximizes it. |
| `memo` | A new memo, owned by the current scope. |
| `menu_bar` | A row of menu titles along the top of a window. |
| `menu_separator` | A rule between groups of items: `.[ item, menu_separator(), other ]`. |
| `mix_color` | The colour a fraction `t` of the way from `a` to `b`, mixed the way the eye does (in sRGB, not in the linear values the theme holds). |
| `mount` | Build the app's widgets: run `build(app)` once, inside the UI's root scope. |
| `move_by` | Move the caret one `unit` left or right. |
| `move_caret` | Put the caret at `offset` (clamped), selecting from the old anchor when `extend` is set. |
| `move_vertically` | Move the caret `lines` lines up (negative) or down, keeping its horizontal position. |
| `move_visually` | Move the caret one place left (`direction` -1) or right (1) as the line shows it, so in right-to-left text left goes forward. |
| `needs_frame` | Whether `frame` has work to do: queued input, a stale effect, a node waiting to be laid out or painted, or a timer that is due. |
| `next_wake` | The time of the earliest timer, or 0 when there is none. |
| `offset_by` | Offset one `unit` to the left (`direction` -1) or right (1) of `from`. |
| `on_cleanup` | Run `proc(data)` when the current scope or effect run is disposed or runs again. |
| `open_menu` | Open a menu against a rectangle, below it unless `options.placement` says otherwise. |
| `open_menu_bar_menu` | Open the menu of a menu bar by index, as a click on its title does. |
| `open_popup_count` | How many popups and menus are open. |
| `open_window` | Open another window on `ui`, and build its widgets with `build(app)`. |
| `operator==` | Whether two ids name the same window. |
| `optical_shift` | How far a line of text in a text node is moved down from the top of its line box so that the middle of its letters, halfway between the top of a capital and the top of a lowercase "x", sits on the... |
| `palette_match` | Whether the letters of `query` appear in `text` in order, ignoring case and spaces: "sv as" finds "Save As". |
| `palette_matches` | Which bytes of `text` the letters of `query` match: the next letter of the query, skipping spaces, is matched by the next letter of the text that equals it, ignoring case. |
| `panel` | A column on the theme's surface colour. |
| `parse_color` | A colour from `#RRGGBB` or `#RRGGBBAA`. |
| `parse_hex_color` | A colour from `#RRGGBB`, `#RRGGBBAA` or the same without the `#`. |
| `paste_clipboard` | Replace the selection with the clipboard's text. |
| `peek` | The signal's value, without making the reader depend on it. |
| `pending` | Whether any effect is waiting to run. |
| `pixel_rect` | `rect` with its edges moved to the nearest whole device pixels. |
| `place_window` | Move and resize a window: its content's rectangle on the screen, in points. |
| `pointer_wait` | How long a window lets an idle program sleep for the pointer's sake: not at all where the system announces the pointer, else the time to the next look at it. |
| `pop_clip` | End the innermost `push_clip`. |
| `pop_reactive` | Restore the `Reactive` that was current before the matching `push_reactive`. |
| `pop_scope` | Go back to the owner that was current before the matching `push_scope`. |
| `pop_ui` | Restore the UI that was current before the matching `push_ui`. |
| `popup` | Open a popup and build its content. |
| `popup_node` | The container node of an open popup, or null. |
| `present` | Draw the UI's display list into the window. |
| `press_scrollbar` | A left press on a bar: takes the thumb, or pages the view towards the press. |
| `primary_held` | Whether the platform's main shortcut modifier is held. |
| `push_clip` | Restrict drawing to `rect` (intersected with the clip already in force) until `pop_clip`. |
| `push_reactive` | Make `reactive` the one that `signal` and the rest use, until `pop_reactive`. |
| `push_scope` | Make `target` the owner of what is created next, until `pop_scope`. |
| `push_ui` | Make `ui` the current UI for the code that follows: its reactive graph receives new signals and its tree new widgets. |
| `redo_edit` | Redo the last undone step. |
| `refresh_gpu_view` | Draw the pane again with the same texture view: the app rendered into the texture and the new picture should reach the window. |
| `release` | Release a UI that was allocated with `New`: everything `free` releases, then the block itself. |
| `release_scrollbar` | The left button went up: lets go of a held thumb. |
| `render_to_image` | Draw the UI's display list offscreen and read the pixels back. |
| `reset_draw_list` | Empty the display list for a new frame. |
| `reset_stats` | Zero the counters in `ui.stats`. |
| `resize` | Change the logical size of the window a UI draws into. |
| `resize_target` | Match the target to a new size in pixels (a window resize). |
| `restart_blink` | Show the cursor solid and start its blink over: the user typed or the shell drew. |
| `rgb` | A colour from sRGB bytes, as image files, hex codes and colour pickers give them. |
| `route_event` | Queue an OS event on the window it came from: the event's `window` picks the window, so two windows never see each other's input. |
| `row` | A container that lays its children out left to right. |
| `run_app` | Open a window, run `build` once and run frames until the window closes. |
| `scaled_theme` | A copy of `theme` with every length (text sizes, corner radii, padding, gaps, control and icon sizes) multiplied by `factor`. |
| `scope` | A new scope, owned by the current scope. |
| `scoped_new` | Zeroed memory for one `T`, freed when the current scope or effect run is disposed or runs again. |
| `screen_point` | The screen position of a point in a window's content. |
| `scroll` | A container that clips its children and scrolls them with the wheel when they do not fit. |
| `scroll_content` | Scrolls a scroll container or a `virtual_list` by `dx` and `dy` points, as the wheel does. |
| `scroll_to` | Scroll a `virtual_list` just far enough that the row named `key` is in view. |
| `scroll_to_index` | Scroll a `virtual_list` just far enough that row `index` is in view. |
| `scrollbar_color` | The colour of a thumb: the text colour, faint, and firmer under the pointer. |
| `scrollbar_done` | The time the bar has fully faded, for a widget to keep drawing until then. |
| `scrollbar_offset` | The offset that puts the thumb's grabbed point under `pointer` (the x or y of the mouse), for a bar over `content` points of which `view` show. |
| `scrollbar_pair_drag` | Moves a held thumb to the pointer at (`x`, `y`). |
| `scrollbar_pair_fading` | Whether a bar still needs drawing again as it fades, at `now`. |
| `scrollbar_pair_rects` | The two scrollbars of a view over `area`, the vertical one first. |
| `scrollbar_part` | What a point at (`x`, `y`) is on. |
| `scrollbar_press` | A press at (`x`, `y`): the thumb is taken, the strip beside it moves `offset` by one `page` towards the press. |
| `scrollbar_rects` | The scrollbar of a view that shows `area.h` (or `area.w`) of `content` points, scrolled by `offset`. |
| `scrollbar_strength` | How visible a bar is at `now`: 1 while it is held, under the pointer or recently used, then fading to 0. |
| `scrollbar_track_color` | The colour behind a thumb while the pointer is on its bar. |
| `scrollbar_wake` | Keep the bar visible for the hold time from `now`. |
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
| `send_wheel` | Queue turns of a notched mouse wheel. |
| `separator` | A one point rule across the parent's axis. |
| `set` | Store a new value. |
| `set_contents` | Replace everything with `text` and put the caret at the start. |
| `set_disclosure` | Shows another chevron on a row made with `List_Item_Options.disclosure`, such as when its folder opens. |
| `set_item_icon` | Shows another icon (and colour; alpha 0 is the muted text colour) on a row made with `List_Item_Options.icon`, such as an open folder. |
| `set_label` | Replace the node's label, which names it to tests and a later accessibility export. |
| `set_marks` | Replace the marks drawn over the text: search results, diagnostics, matching brackets. |
| `set_style` | Replace the node's style. |
| `set_text` | Replace the node's text. |
| `set_text_style` | Replace the node's text style. |
| `set_theme` | Replace the theme of the UI being built. |
| `set_title_insets` | Changes the space the title bar reserves, for example when a window enters full screen, and lays the top row out again. |
| `set_value` | Replace the node's value, for the same. |
| `set_vsync` | Turn waiting for the display on or off for every window of the app (see `set_vsync` for a renderer). |
| `set_window_scale` | Give a window another pixel scale, as when it moves to a monitor with a different one. |
| `set_zoom` | Zoom every window of a UI: layout, fonts, hit-testing and drawing all grow or shrink together. |
| `share_text` | Show the text of `owner` in `view` too. |
| `shortcut_chip` | A keyboard shortcut as a small keycap: caption-sized secondary text on a faint plate. |
| `show` | Build `when_true` while `condition(data)` is true and `when_false` while it is false. |
| `signal` | A new signal holding `value`, owned by the current scope. |
| `slider` | A horizontal slider on `value`. |
| `small_size` | The size of secondary text: a point under body text. |
| `spacer` | Empty space that takes `grow` shares of what is left over. |
| `split` | Two panes with a draggable divider. |
| `split_count` | How many leaves the tree has. |
| `split_has` | Whether a leaf with this id is in the tree. |
| `split_leaf` | Split a leaf in two: the leaf keeps one side and the new leaf takes the other, half the room each. |
| `split_leaves` | The ids of the leaves from left to right and top to bottom. |
| `split_remove` | Take a leaf out. |
| `split_share` | The share of its parent split that a leaf's side takes, 0 to 1; 1 for the only leaf, 0 for an id the tree does not have. |
| `split_tree` | A tree of one leaf. |
| `split_tree_load` | Replace the tree with one written by `split_tree_save`. |
| `split_tree_save` | The tree as JSON. |
| `split_view` | Show a tree: its leaves side by side and stacked as it says, with a divider between the sides that drags. |
| `stack` | A container whose children overlap, each filling it (or placed by `align`). |
| `stepped_zoom` | The step after `zoom`: the nearest one above it (`bigger`) or below it. |
| `suggest_color` | The colour of the icon for a kind of suggestion, from the current theme's code colours: procedures in the function colour, types in the type colour, fields in the property colour, constants, keywords... |
| `suggest_docs` | A `Suggest_Docs` that calls `proc(data, id, width)`. |
| `suggest_icon` | The icon for a kind of suggestion: a cube for procedures, brackets for variables, a framed box for structs, a bulleted list for enums, a key for keywords and so on. |
| `suggest_list` | Open a suggestion list against `anchor`, below it or above when there is no room under it. |
| `suggest_move` | Move the highlight by `rows`: negative goes up. |
| `suggest_pick` | A `Suggest_Pick` that calls `proc(data, id)`. |
| `suggest_query` | Narrow the list to the items `query` matches: its letters in order in the item's `filter_text`, or the label, ignoring case. |
| `suggest_refresh_docs` | Build the side panel again: its content changed, as when a server answered with the item's documentation. |
| `suggest_replace` | Replace the items, as when a server sends a fuller list for what was typed. |
| `suggest_selected` | The id of the highlighted item, or -1 when nothing is listed or the list is closed. |
| `suggest_shown` | How many rows match the typed word now. |
| `suggest_toggle_docs` | Show the side panel if it is hidden and hide it if it shows. |
| `syntax_color` | The colour a theme gives a code role. |
| `syntax_role` | The code role of a semantic token, from the type name and modifiers `jailsp` sends. |
| `tab` | A tab that is never active and never dirty. |
| `tab_bar` | A row of tabs. |
| `tab_strip` | Show the tabs of the open documents in a tab bar. |
| `terminal_blink` | With focus and a blinking cursor, tick once per blink period so the cursor is painted in the right phase. |
| `terminal_cell_size` | The size in points of one cell of a terminal made by `terminal_view`. |
| `terminal_changed` | Repaint a terminal after its session was changed from outside the widget (a test feeding the grid). |
| `terminal_version` | A signal that changes whenever the terminal's screen, selection or scroll position does; read it in a binding to show something that follows the screen, such as its title. |
| `terminal_view` | Show a terminal session. |
| `text_buffer` | The text a view shows: its own, or the one it shares. |
| `text_changed` | A change to the shared text: keep this view's caret and selection on the same text, and tell its widget. |
| `text_editor` | A multi-line text editor over `edit`: line numbers, selection, scrolling, undo and the clipboard. |
| `text_field` | A single-line text field over `edit`. |
| `text_offset_at` | The byte offset of the text under a point of a `text_editor`, and whether the point is over text: inside the widget, right of the line numbers and not past the end of its line. |
| `text_range_rect` | Where bytes `start` to `end` of one line of a `text_editor` are drawn, in window points; the rectangle of a word for a popup to hang from. |
| `theme` | The theme of the UI being built. |
| `theme_from_json` | Read a theme written by `theme_to_json`. |
| `theme_to_json` | The theme as JSON: each colour as a hex string (8 bits a channel) and each size as a number. |
| `title_drag_area` | Empty space in the top row that drags the window. |
| `title_leading_inset` | Space at the start of the top row for the system's close, minimize and zoom buttons (macOS). |
| `title_size` | The size of titles: the theme's `title_size`. |
| `tooltip` | Give a node a tooltip, shown near the pointer after it rests on the node (or on a child of it without a tooltip of its own). |
| `tree_view` | Show a tree. |
| `ui_time` | The frame's current time in seconds. |
| `ui_zoom` | The zoom of a UI's windows: 1 unless `set_zoom` changed it. |
| `undo_edit` | Undo the last step and put the caret where it belongs. |
| `update_drag_source` | Change what a drag source carries, for a source whose value changes after it was made (a field that shows the text it carries). |
| `update_scrollbars` | Draw each showing or fading bar again, a few times a second, and let go of the ones that have faded. |
| `vertical_separator` | A one point rule down the parent: a divider between toolbar groups. |
| `virtual_list` | A scrolling list of `count(data)` rows that builds only the rows in view. |
| `visible_lines` | The visible rows of an editor as (first line, last line, line height), from its last layout. |
| `wake_scrollbar` | Show the container's bar for the hold time and draw it again as it fades. |
| `widget` | Declare a widget: make its node, as the next child of the open container, and return it. |
| `window_at` | The window whose content covers a screen position, preferring the one opened last, or `Window_Id.{}` when none does. |
| `window_controls` | The minimize, maximize and close buttons, for platforms that leave them to the program (Windows). |
| `window_count` | How many windows are open. |
| `window_hit_at` | What a point of the window is for the system: the caption, one of the three buttons, or the content. |
| `window_id` | Which window a UI draws. |
| `window_ids` | The ids of the open windows, the first window first. |
| `window_rect` | Where a window's content is on the screen and how big it is, in points. |
| `window_scale` | The physical pixels per point of a window's display: 2 on a Retina display, 1 on an ordinary one. |
| `window_ui` | The UI that draws `window`: queue input on it and run its frames. |
| `with_alpha` | `color` with its alpha replaced. |
| `write_screenshot` | Draw the UI's last frame offscreen and write it to `path` as a PNG. |
| `zoom_after_key` | The zoom a key press asks for, if it is a zoom shortcut: the primary key (Cmd on macOS, Ctrl elsewhere) with `+` or `=` to zoom in, `-` to zoom out, `0` for the normal size. |

The docs site also lists 12 declarations that have no description.

---

Generated from [`stdlib/Extensions/UI/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/UI/module.jai) and its doc comments.
