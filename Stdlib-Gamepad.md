# Gamepad

> **API reference:** [Gamepad on the docs site](https://jacket.matteopolak.com/api/Gamepad) has every declaration with its signature, examples and source link.

The state of the first connected game controller, read through SDL.

Call `update_gamepad` once per frame, then look at the global `gamepad`: `buttons` is indexed by
`Gamepad_Code`, and the sticks and triggers are floats. With `gamepad.generate_events` set, button
changes also arrive as events in the `Input` module.

```jai,no_run
#import "Gamepad";

while true {
    update_gamepad();
    if !gamepad.connected continue;
    if gamepad.buttons[Gamepad_Code.A] & .START print("jump\n");
    print("stick: %\n", gamepad.left_stick);
}
```

## Import

```jai
#import "Gamepad";
```

## Types

| Name | Summary |
| --- | --- |
| `Gamepad` | The current state of a controller. |
| `Gamepad_Code` | The buttons of a controller. |
| `libevdev` | Opaque struct representing an evdev device. |
| `libevdev_device_log_func_t` | Logging function called by library-internal logging for a specific libevdev context. |
| `libevdev_log_func_t` | Logging function called by library-internal logging. |
| `libevdev_uinput_open_mode` | Creation of uinput devices based on existing libevdev devices. |

## Procedures

| Name | Summary |
| --- | --- |
| `init_gamepad` | Starts the controller backend. |
| `libevdev_change_fd` | Change the fd for this device, without re-reading the actual device. |
| `libevdev_disable_event_code` | Forcibly disable an event code on this device, even if the underlying device provides it. |
| `libevdev_disable_event_type` | Forcibly disable an event type on this device, even if the underlying device provides it. |
| `libevdev_disable_property` | Returns 0 on success or -1 on failure |
| `libevdev_enable_event_code` | Forcibly enable an event code on this device, even if the underlying device does not support it. |
| `libevdev_enable_event_type` | Forcibly enable an event type on this device, even if the underlying device does not support it. |
| `libevdev_enable_property` | Returns 0 on success or -1 on failure |
| `libevdev_event_code_from_code_name` | Look up an event code by its name. |
| `libevdev_event_code_from_code_name_n` | Look up an event code by its name. |
| `libevdev_event_code_from_name` | Look up an event code by its type and name. |
| `libevdev_event_code_from_name_n` | Look up an event code by its type and name. |
| `libevdev_event_code_get_name` | Returns the name of the given event code (e.g. `ABS_X`) or NULL for an invalid type or code |
| `libevdev_event_is_code` | Helper function to check if an event is of a specific type and code. |
| `libevdev_event_is_type` | Helper function to check if an event is of a specific type. |
| `libevdev_event_type_from_code_name` | Look up an event type for a event code name. |
| `libevdev_event_type_from_code_name_n` | Look up an event type for a event code name. |
| `libevdev_event_type_from_name` | Look up an event-type by its name. |
| `libevdev_event_type_from_name_n` | Look up an event-type by its name. |
| `libevdev_event_type_get_max` | Returns the max value defined for the given event type, e.g. `ABS_MAX` for a type of `EV_ABS`, or -1 for an invalid type. |
| `libevdev_event_type_get_name` | Returns the name of the given event type (e.g. `EV_ABS`) or NULL for an invalid type |
| `libevdev_event_value_from_name` | Look up an event value by its type, code and name. |
| `libevdev_event_value_from_name_n` | Look up an event value by its type, code and name. |
| `libevdev_event_value_get_name` | This function resolves the event value for a code. |
| `libevdev_fetch_event_value` | Fetch the current value of the event type. |
| `libevdev_fetch_slot_value` | Fetch the current value of the code for the given slot. |
| `libevdev_free` | Clean up and free the libevdev struct. |
| `libevdev_get_abs_flat` | Get the axis flat for the given axis, as advertised by the kernel. |
| `libevdev_get_abs_fuzz` | Get the axis fuzz for the given axis, as advertised by the kernel. |
| `libevdev_get_abs_info` | Get the axis info for the given axis, as advertised by the kernel. |
| `libevdev_get_abs_maximum` | Get the maximum axis value for the given axis, as advertised by the kernel. |
| `libevdev_get_abs_minimum` | Get the minimum axis value for the given axis, as advertised by the kernel. |
| `libevdev_get_abs_resolution` | Get the axis resolution for the given axis, as advertised by the kernel. |
| `libevdev_get_current_slot` | Get the currently active slot. |
| `libevdev_get_driver_version` | Returns the driver version for this device |
| `libevdev_get_event_value` | Behaviour of this function is undefined if the device does not provide the event. |
| `libevdev_get_fd` | Returns the previously set fd, or -1 if none had been set previously. |
| `libevdev_get_id_bustype` | Returns the device's bus type |
| `libevdev_get_id_product` | Returns the device's product ID |
| `libevdev_get_id_vendor` | Returns the device's vendor ID |
| `libevdev_get_id_version` | Returns the device's firmware version |
| `libevdev_get_log_priority` | Return the current log priority level. |
| `libevdev_get_name` | Retrieve the device's name, either as set by the caller or as read from the kernel. |
| `libevdev_get_num_slots` | Get the number of slots supported by this device. |
| `libevdev_get_phys` | Retrieve the device's physical location, either as set by the caller or as read from the kernel. |
| `libevdev_get_repeat` | Get the repeat delay and repeat period values for this device. |
| `libevdev_get_slot_value` | Return the current value of the code for the given slot. |
| `libevdev_get_uniq` | Retrieve the device's unique identifier, either as set by the caller or as read from the kernel. |
| `libevdev_grab` | Grab or ungrab the device through a kernel EVIOCGRAB. |
| `libevdev_has_event_code` | Returns 1 if the device supports this event type and code, or 0 otherwise. |
| `libevdev_has_event_pending` | Check if there are events waiting for us. |
| `libevdev_has_event_type` | Returns 1 if the device supports this event type, or 0 otherwise. |
| `libevdev_has_property` | Returns 1 if the device provides this input property, or 0 otherwise. |
| `libevdev_kernel_set_abs_info` | Set the device's `EV_ABS` axis to the value defined in the abs parameter. |
| `libevdev_kernel_set_led_value` | Turn an LED on or off. |
| `libevdev_kernel_set_led_values` | Turn multiple LEDs on or off simultaneously. |
| `libevdev_new` | Initialize a new libevdev device. |
| `libevdev_new_from_fd` | Initialize a new libevdev device from the given fd. |
| `libevdev_next_event` | Get the next event from the device. |
| `libevdev_property_from_name` | Look up an input property by its name. |
| `libevdev_property_from_name_n` | Look up an input property by its name. |
| `libevdev_property_get_name` | Returns the name of the given input prop (e.g. `INPUT_PROP_BUTTONPAD`) or NULL for an invalid property |
| `libevdev_remove_ff_effect` | Removes the force feedback effect from the given device |
| `libevdev_set_abs_flat` | Change the flat for the given `EV_ABS` event code, if the code exists. |
| `libevdev_set_abs_fuzz` | Change the fuzz for the given `EV_ABS` event code, if the code exists. |
| `libevdev_set_abs_info` | Change the abs info for the given `EV_ABS` event code, if the code exists. |
| `libevdev_set_abs_maximum` | Change the maximum for the given `EV_ABS` event code, if the code exists. |
| `libevdev_set_abs_minimum` | Change the minimum for the given `EV_ABS` event code, if the code exists. |
| `libevdev_set_abs_resolution` | Change the resolution for the given `EV_ABS` event code, if the code exists. |
| `libevdev_set_clock_id` | Set the clock ID to be used for timestamps. |
| `libevdev_set_device_log_function` | Set a printf-style logging handler for library-internal logging for this device context. |
| `libevdev_set_event_value` | Set the value for a given event type and code. |
| `libevdev_set_fd` | Set the fd for this struct and initialize internal data. |
| `libevdev_set_id_bustype` | **Note:** This function may be called before `libevdev_set_fd`. |
| `libevdev_set_id_product` | **Note:** This function may be called before `libevdev_set_fd`. |
| `libevdev_set_id_vendor` | **Note:** This function may be called before `libevdev_set_fd`. |
| `libevdev_set_id_version` | **Note:** This function may be called before `libevdev_set_fd`. |
| `libevdev_set_log_function` | Set a printf-style logging handler for library-internal logging. |
| `libevdev_set_log_priority` | Define the minimum level to be printed to the log handler. |
| `libevdev_set_name` | Change the device's name as returned by `libevdev_get_name`. |
| `libevdev_set_phys` | Change the device's physical location as returned by `libevdev_get_phys`. |
| `libevdev_set_slot_value` | Set the value for a given code for the given slot. |
| `libevdev_set_uniq` | Change the device's unique identifier as returned by `libevdev_get_uniq`. |
| `libevdev_uinput_create_from_device` | Create a uinput device based on the given libevdev device. |
| `libevdev_uinput_destroy` | Destroy a previously created uinput device and free associated memory. |
| `libevdev_uinput_get_devnode` | Return the device node representing this uinput device. |
| `libevdev_uinput_get_fd` | Return the file descriptor used to create this uinput device. |
| `libevdev_uinput_get_syspath` | Return the syspath representing this uinput device. |
| `libevdev_uinput_write_event` | Post an event through the uinput device. |
| `libevdev_upload_ff_effect` | Uploads a force feedback effect to the given device. |
| `update_gamepad` | Reads the controller and refreshes `gamepad`. |

The docs site also lists 6 declarations that have no description.

---

Generated from [`stdlib/Gamepad/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Gamepad/module.jai) and its doc comments.
