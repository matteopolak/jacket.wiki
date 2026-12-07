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
| `libevdev` | ingroup init |
| `libevdev_device_log_func_t` | ingroup logging |
| `libevdev_grab_mode` | ingroup init |
| `libevdev_led_value` | ingroup kernel |
| `libevdev_log_func_t` | ingroup logging |
| `libevdev_log_priority` | ingroup logging |
| `libevdev_read_flag` | ingroup events |
| `libevdev_read_status` | ingroup events |
| `libevdev_uinput_open_mode` | defgroup uinput uinput device creation |

## Procedures

| Name | Summary |
| --- | --- |
| `init_gamepad` | Starts the controller backend. |
| `libevdev_change_fd` | ingroup init |
| `libevdev_disable_event_code` | ingroup kernel |
| `libevdev_disable_event_type` | ingroup kernel |
| `libevdev_disable_property` | ingroup kernel |
| `libevdev_enable_event_code` | ingroup kernel |
| `libevdev_enable_event_type` | ingroup kernel |
| `libevdev_enable_property` | ingroup kernel |
| `libevdev_event_code_from_code_name` | ingroup misc |
| `libevdev_event_code_from_code_name_n` | ingroup misc |
| `libevdev_event_code_from_name` | ingroup misc |
| `libevdev_event_code_from_name_n` | ingroup misc |
| `libevdev_event_code_get_name` | ingroup misc |
| `libevdev_event_is_code` | ingroup misc |
| `libevdev_event_is_type` | ingroup misc |
| `libevdev_event_type_from_code_name` | ingroup misc |
| `libevdev_event_type_from_code_name_n` | ingroup misc |
| `libevdev_event_type_from_name` | ingroup misc |
| `libevdev_event_type_from_name_n` | ingroup misc |
| `libevdev_event_type_get_max` | ingroup misc |
| `libevdev_event_type_get_name` | ingroup misc |
| `libevdev_event_value_from_name` | ingroup misc |
| `libevdev_event_value_from_name_n` | ingroup misc |
| `libevdev_event_value_get_name` | ingroup misc |
| `libevdev_fetch_event_value` | ingroup bits |
| `libevdev_fetch_slot_value` | ingroup mt |
| `libevdev_free` | ingroup init |
| `libevdev_get_abs_flat` | ingroup bits |
| `libevdev_get_abs_fuzz` | ingroup bits |
| `libevdev_get_abs_info` | ingroup bits |
| `libevdev_get_abs_maximum` | ingroup bits |
| `libevdev_get_abs_minimum` | ingroup bits |
| `libevdev_get_abs_resolution` | ingroup bits |
| `libevdev_get_current_slot` | ingroup mt |
| `libevdev_get_driver_version` | ingroup bits |
| `libevdev_get_event_value` | ingroup bits |
| `libevdev_get_fd` | ingroup init |
| `libevdev_get_id_bustype` | ingroup bits |
| `libevdev_get_id_product` | ingroup bits |
| `libevdev_get_id_vendor` | ingroup bits |
| `libevdev_get_id_version` | ingroup bits |
| `libevdev_get_log_priority` | ingroup logging |
| `libevdev_get_name` | ingroup bits |
| `libevdev_get_num_slots` | ingroup mt |
| `libevdev_get_phys` | ingroup bits |
| `libevdev_get_repeat` | ingroup bits |
| `libevdev_get_slot_value` | ingroup mt |
| `libevdev_get_uniq` | ingroup bits |
| `libevdev_grab` | ingroup init |
| `libevdev_has_event_code` | ingroup bits |
| `libevdev_has_event_pending` | ingroup events |
| `libevdev_has_event_type` | ingroup bits |
| `libevdev_has_property` | ingroup bits |
| `libevdev_kernel_set_abs_info` | ingroup kernel |
| `libevdev_kernel_set_led_value` | ingroup kernel |
| `libevdev_kernel_set_led_values` | ingroup kernel |
| `libevdev_new` | ingroup init |
| `libevdev_new_from_fd` | ingroup init |
| `libevdev_next_event` | ingroup events |
| `libevdev_property_from_name` | ingroup misc |
| `libevdev_property_from_name_n` | ingroup misc |
| `libevdev_property_get_name` | ingroup misc |
| `libevdev_set_abs_flat` | ingroup kernel |
| `libevdev_set_abs_fuzz` | ingroup kernel |
| `libevdev_set_abs_info` | ingroup kernel |
| `libevdev_set_abs_maximum` | ingroup kernel |
| `libevdev_set_abs_minimum` | ingroup kernel |
| `libevdev_set_abs_resolution` | ingroup kernel |
| `libevdev_set_clock_id` | ingroup kernel |
| `libevdev_set_device_log_function` | ingroup logging |
| `libevdev_set_event_value` | ingroup kernel |
| `libevdev_set_fd` | ingroup init |
| `libevdev_set_id_bustype` | ingroup kernel |
| `libevdev_set_id_product` | ingroup kernel |
| `libevdev_set_id_vendor` | ingroup kernel |
| `libevdev_set_id_version` | ingroup kernel |
| `libevdev_set_log_function` | ingroup logging |
| `libevdev_set_log_priority` | ingroup logging |
| `libevdev_set_name` | ingroup kernel |
| `libevdev_set_phys` | ingroup kernel |
| `libevdev_set_slot_value` | ingroup kernel |
| `libevdev_set_uniq` | ingroup kernel |
| `libevdev_uinput_create_from_device` | ingroup uinput |
| `libevdev_uinput_destroy` | ingroup uinput |
| `libevdev_uinput_get_devnode` | ingroup uinput |
| `libevdev_uinput_get_fd` | ingroup uinput |
| `libevdev_uinput_get_syspath` | ingroup uinput |
| `libevdev_uinput_write_event` | ingroup uinput |
| `update_gamepad` | Reads the controller and refreshes `gamepad`. |

The docs site also lists 1 declaration that has no description.

---

Generated from [`stdlib/Gamepad/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Gamepad/module.jai) and its doc comments. Fix the source, not this page.
