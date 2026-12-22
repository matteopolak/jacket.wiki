# Extensions/Desktop

> **API reference:** [Extensions/Desktop on the docs site](https://jacket.matteopolak.com/api/Extensions/Desktop) has every declaration with its signature, examples and source link.

Native menus, file dialogs and opt-in text services for desktop windows.

## Import

```jai
#import "Extensions/Desktop";
```

## Types

| Name | Summary |
| --- | --- |
| `Composition_Event` | An owned composition update, ordered before Input.events_this_frame[position]. |
| `Dialog_Kind` | OPEN selects an existing file; SAVE selects an output path; FOLDER selects a directory. |
| `Dialog_Result` | A dialog outcome with an owned UTF-8 path. |
| `Dialog_Status` | ACCEPTED, CANCELLED, UNSUPPORTED or FAILED. |
| `Enabled_Proc` | Whether an item can be chosen right now. |
| `Item_State` | What a menu remembers about one entry after creation. |
| `Menu_Item` | A flat native menu entry. |
| `Monitor` | One monitor. |
| `Mouse_Cursor` | The mouse cursor shapes a window can show over its content. |
| `Native_Menu` | An owned menu installation, used on the window's thread. macOS allows one installation per application; Windows allows one per window. |
| `Scale_Event` | A window whose pixel scale changed, for example because it moved to a display with another scale or the desktop's text DPI was edited. |
| `Title_Insets` | Space a window's own title bar leaves for the system's controls, in points. |
| `Window_Action` | The things a title bar's buttons ask of the window. |
| `Window_Hit` | What a point of a window is, for dragging and resizing a window that draws its own title bar. |
| `Window_Hit_Proc` | Answers what lies at a point of the window, in the units `Input` reports the mouse in with the origin at the top left of the content. |

## Procedures

| Name | Summary |
| --- | --- |
| `close_window` | Closes a window made by `Window_Creation` and releases what this extension holds for it: composition state, the scale watch and queued events. |
| `create_native_menu` | Linux has no native menu backend; returns null. |
| `destroy_native_menu` | Releases a menu; a no-op on Linux. |
| `detach_text_input` | Restores the original native view class/window procedure before destroying the window. |
| `discard_menus` | Destroys the menus a failed creation made: those inside the menu bar go with it, the others one by one. |
| `fit_window_size` | The size to open a window at when the program would like `width` by `height`. |
| `get_monitors` | The monitors that are on, the primary one first. |
| `get_mouse_cursor` | The shape `set_mouse_cursor` last gave `window`; ARROW for a window it has not been called on. |
| `get_pixel_scale` | The desktop pixel scale of a window, as a multiple of 96 DPI (2 on a Retina display, 1.25 at 120 DPI). |
| `get_title_insets` | The space the title bar's controls take now. |
| `get_window_rect` | Where a window's drawing area is on the screen: `x, y, width, height, ok`. |
| `is_menu_item_checked` | Whether the entry at `action` shows a check mark. |
| `menu_command` | WM_COMMAND carries a menu/accelerator ID in LOWORD; controls have a nonzero lParam. |
| `monitor_at` | The monitor that contains a point, or null when it is off every monitor. |
| `native_file_dialog` | Linux returns UNSUPPORTED without opening a dialog. |
| `poll_native_menu` | Takes the next selected action ID, or zero when empty. |
| `refresh_enabled` | Runs the predicates, so the entries a menu shows, or a shortcut would run, are enabled as the program says. |
| `resolve_window_hit` | Resolves a point against the window's resize edges first, then against what the program says is there. |
| `set_integrated_title_bar` | Makes the title bar part of the window's content, and returns the space the system's controls need. |
| `set_menu_item_checked` | Shows or hides the check mark of an entry. |
| `set_mouse_cursor` | Shows `cursor` over the content of `window` from now on. |
| `set_text_input_rect` | Enables composition and positions candidate UI at a caret in top-left window points. |
| `set_window_rect` | Move and resize a window's drawing area, as the window system allows. |
| `show_checked` | Shows the entry's check mark; a no-op on Linux. |
| `translate_accelerator` | Called before TranslateMessage; consumed accelerators must not also become keyboard/text input. |
| `update_events` | Pumps Input while enabling this extension's menu shortcuts and IME decoding. |
| `valid_menu` | Checks IDs, titles, menu paths and shortcut uniqueness without contacting a window server. |
| `wait_for_events` | Waits until the system has an event for the program or `seconds` have passed, whichever comes first, so a program with nothing to draw sleeps instead of asking again and again. |
| `watch_pixel_scale` | Starts reporting scale changes of `window` through `scale_events`. |
| `watch_pointer` | Makes pointer movement into, over and out of `window` wake `wait_for_events`, so a program need not look at the pointer again and again. |
| `window_action` | Does what a title bar button asks of the window. |

---

Generated from [`stdlib/Extensions/Desktop/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Desktop/module.jai) and its doc comments.
