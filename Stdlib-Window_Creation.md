# Window_Creation

> **API reference:** [Window_Creation on the docs site](https://jacket.matteopolak.com/api/Window_Creation) has every declaration with its signature, examples and source link.

Opens native windows (Cocoa, Win32 or X11) with an OpenGL surface. In a browser only
`get_mouse_pointer_position` exists, and it reads the page's canvas.

`create_window` makes one; `get_dimensions`, `get_mouse_pointer_position` and `toggle_fullscreen`
query and change it. Read input with the `Input` module.

```jai,no_run
#import "Window_Creation";
#import "Input";

window := create_window(800, 600, "hello");
assert(window != WT.INVALID_WINDOW);
while true {
    update_window_events();
    for events_this_frame if it.type == .QUIT return;
}
```

## Import

```jai
#import "Window_Creation";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `DEFAULT_MSAA` | `4` | The sample count of new windows. |

## Types

| Name | Summary |
| --- | --- |
| `Saved_Window_Info` | The position and size to restore after leaving full screen; `toggle_fullscreen` fills it in. |
| `Window_Type` | The native window handle. |

## Constants

| Name | Summary |
| --- | --- |
| `SECONDARY_WINDOW_STYLE` | The Win32 window style of a window other than the main one. |

## Procedures

| Name | Summary |
| --- | --- |
| `create_window` | Opens a window and returns it, or a null window when it could not be made. |
| `get_dimensions` | Where the window's drawing area is on the screen and how big it is: `x, y, width, height, success`. |
| `get_mouse_pointer_position` | Where the mouse is, in window coordinates: `x, y, success`. |
| `init_mac_app` | Starts the Cocoa application object. |
| `toggle_fullscreen` | Switches the window between full screen and its normal size. |

---

Generated from [`stdlib/Window_Creation/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Window_Creation/module.jai) and its doc comments.
