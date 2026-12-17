# Input

> **API reference:** [Input on the docs site](https://jacket.matteopolak.com/api/Input) has every declaration with its signature, examples and source link.

Keyboard, mouse, touch and window events for windows made with `Window_Creation`.

Call `update_window_events` once per frame, then read `events_this_frame` for what happened and
`input_button_states` for what is held. Each state is a `Key_Current_State` bit set indexed by
`Key_Code`.

```jai,no_run
#import "Window_Creation";
#import "Input";

window := create_window(800, 600, "input");
while true {
    update_window_events();
    for events_this_frame {
        if it.type == .QUIT return;
        if it.type == .KEYBOARD && it.key_code == .ESCAPE return;
    }
    if input_button_states[Key_Code.MOUSE_BUTTON_LEFT] & .START print("click at %, %\n", mouse_delta_x, mouse_delta_y);
}
```

## Import

```jai
#import "Input";
```

## Types

| Name | Summary |
| --- | --- |
| `Event` | One input event. |
| `Event_Type` | What kind of thing an `Event` reports. |
| `Key_Code` | Keys, mouse buttons and gamepad buttons. |
| `Key_Current_State` | The state of a key or button this frame. |
| `Wheel_Delta` | How far the mouse wheel turned along each axis, in the units of `Event.wheel_delta`. |
| `Window_Event_Type` | What happened to the window, for events of type `.WINDOW`. |
| `Window_Move_Record` | A window's new position, from `get_window_moves`. |
| `Window_Resize_Record` | A window's new size, from `get_window_resizes`. |

## Constants

| Name | Summary |
| --- | --- |
| `GAMEPAD_BUTTON_COUNT` | The most buttons a gamepad has. |
| `NUM_BUTTON_STATES` | How many entries the button state table needs: one for each `Key_Code`, up to `TOUCH`. |
| `WHEEL_DELTA` | The wheel delta of one notch of a mouse wheel. |

## Procedures

| Name | Summary |
| --- | --- |
| `add_resize_record` | Records a resize for `get_window_resizes`. |
| `get_key_code` | Maps an X11 key symbol to a `Key_Code`. |
| `get_vk` | Returns the Windows virtual-key code for `key`, or 0 when it has none. |
| `get_window_moves` | The windows moved since the last `update_window_events`. |
| `get_window_resizes` | The windows resized since the last `update_window_events`. |
| `input_per_frame_event_and_flag_update` | Starts a new frame: drops this frame's events and resize or move records, zeroes the mouse deltas and clears the `START` and `END` flags while keeping `DOWN`. |
| `MyWindowProc` | The window procedure behind every window; it turns Win32 messages into events. |
| `set_custom_cursor_handling` | Tells the library whether the program manages the mouse cursor itself. |
| `update_window_events` | Collects the events of all windows into `events_this_frame` and the button states. |

---

Generated from [`stdlib/Input/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Input/module.jai) and its doc comments.
