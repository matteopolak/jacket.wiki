# Windows

> **API reference:** [Windows on the docs site](https://jacket.matteopolak.com/api/Windows) has every declaration with its signature, examples and source link.

Bindings to the Win32 API: kernel32, user32, gdi32 and other system libraries, with their types and
constants.

## Import

```jai
#import "Windows";
```

## Types

| Name | Summary |
| --- | --- |
| `_XINPUT_CAPABILITIES` | Defines the structure for what kind of abilities the joystick has such abilities are things such as if the joystick has the ability to send and receive audio, if the joystick is in fact a driving... |
| `_XINPUT_GAMEPAD` | Defines the structure of an xbox 360 joystick. |
| `_XINPUT_KEYSTROKE` | Defines the structure for a joystick input event which is retrieved using the function `XInputGetKeystroke` |
| `_XINPUT_VIBRATION` | Defines the structure of how much vibration is set on both the right and left motors in a joystick. |
| `IUnknown` | The COM base interface: its table is `vtable` and its slots are `#cpp_method`s. |
| `Msvc_Destructor_Flags` | The flags the MSVC scalar deleting destructor takes: whether it frees the object, and whether the object is an array. |
| `OS_Error_Code` | `OS_Error_Code` is the type of a system error code: the `u32` that `GetLastError` returns. |
| `PXINPUT_CAPABILITIES` | Defines the structure for what kind of abilities the joystick has such abilities are things such as if the joystick has the ability to send and receive audio, if the joystick is in fact a driving... |
| `PXINPUT_GAMEPAD` | Defines the structure of an xbox 360 joystick. |
| `PXINPUT_KEYSTROKE` | Defines the structure for a joystick input event which is retrieved using the function `XInputGetKeystroke` |
| `PXINPUT_VIBRATION` | Defines the structure of how much vibration is set on both the right and left motors in a joystick. |
| `XINPUT_CAPABILITIES` | Defines the structure for what kind of abilities the joystick has such abilities are things such as if the joystick has the ability to send and receive audio, if the joystick is in fact a driving... |
| `XINPUT_GAMEPAD` | Defines the structure of an xbox 360 joystick. |
| `XINPUT_KEYSTROKE` | Defines the structure for a joystick input event which is retrieved using the function `XInputGetKeystroke` |
| `XINPUT_VIBRATION` | Defines the structure of how much vibration is set on both the right and left motors in a joystick. |

## Constants

| Name | Summary |
| --- | --- |
| `BATTERY_DEVTYPE_GAMEPAD` | Defines the status of the battery if one is used in the attached joystick. |
| `D2DERR_WRONG_STATE` | may be defined from d2derr.h |
| `ERROR_IPSEC_IKE_QM_LIMIT` |  |
| `EXCEPTION_NONCONTINUABLE` | http://www.nynaeve.net/?p=99 |
| `GUID_DEVINTERFACE_HID` | The HID device interface class, {4D1E55B2-F16F-11CF-88CB-001111000030}. |
| `IDC_ARROW` | winuser.h: MAKEINTRESOURCEW of the cursor identifiers. |
| `SUBLANG_HAUSA_NIGERIA` | `SUBLANG_HAUSA_NIGERIA_LATIN` is what MS defines |
| `SUBLANG_LAO_LAO_PDR` | `SUBLANG_LAO_LAO` is what MS defines |
| `SUBLANG_ROMANSH_SWITZERLAND` | ??? #define `SUBLANG_ROMANIAN_MOLDOVA` 0x01 ??? |
| `SUBLANG_SYRIAC_SYRIA` | `SUBLANG_SYRIAC_SYRIA` is what MSDN mentions |
| `VK_PAD_A` | Defines the codes which are returned by `XInputGetKeystroke` |
| `WIN_TIMEOUT_INFINITE` | `WIN_TIMEOUT_INFINITE` is the timeout that never ends, `INFINITE`, for waits such as `GetQueuedCompletionStatus`. |
| `WOW64_CONTEXT_i386` | Field Names From (See _fields_ section) |
| `XBOX_GUID` | The identifier of an Xbox controller's device interface, as the controller's driver publishes it. |
| `XINPUT_CAPS_VOICE_SUPPORTED` | These are used with the `XInputGetCapabilities` function to determine the abilities to the joystick which has been plugged in. |
| `XINPUT_DEVTYPE_GAMEPAD` | Defines what type of abilities the type of joystick has `DEVTYPE_GAMEPAD` is available for all joysticks, however there may be more specific identifiers for other joysticks which are being used. |
| `XINPUT_GAMEPAD_DPAD_UP` | Bitmasks for the joysticks buttons, determines what has been pressed on the joystick, these need to be mapped to whatever device you're using instead of an xbox 360 joystick |
| `XINPUT_GAMEPAD_LEFT_THUMB_DEADZONE` | Deadzones are for analogue joystick controls on the joypad which determine when input should be assumed to be in the middle of the pad. |
| `XINPUT_KEYSTROKE_KEYDOWN` | Defines the flags used to determine if the user is pushing down on a button, not holding a button, etc |
| `XUSER_MAX_COUNT` | How many joysticks can be used with this library. |

## Procedures

| Name | Summary |
| --- | --- |
| `_beginthreadex` | process.h |
| `getenv` | stdlib.h |
| `operator==` | guiddef.h: two GUIDs are equal when all 16 bytes are, as its C++ `operator==` compares them. |
| `uid` | The GUID that `text` spells in registry form, `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX` in hex digits of either case, with or without the surrounding braces. |

The docs site also lists 28018 declarations that have no description.

---

Generated from [`stdlib/Windows/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Windows/module.jai) and its doc comments.
