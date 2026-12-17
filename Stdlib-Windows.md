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
| `Msvc_Destructor_Flags` | The flags the MSVC scalar deleting destructor takes: whether it frees the object, and whether the object is an array. |
| `OS_Error_Code` | `OS_Error_Code` is the type of a system error code: the `u32` that `GetLastError` returns. |

## Constants

| Name | Summary |
| --- | --- |
| `GUID_DEVINTERFACE_HID` | The HID device interface class, {4D1E55B2-F16F-11CF-88CB-001111000030}. |
| `IDC_ARROW` | winuser.h: MAKEINTRESOURCEW of the cursor identifiers. |
| `WIN_TIMEOUT_INFINITE` | `WIN_TIMEOUT_INFINITE` is the timeout that never ends, `INFINITE`, for waits such as `GetQueuedCompletionStatus`. |
| `XBOX_GUID` | The identifier of an Xbox controller's device interface, as the controller's driver publishes it. |

## Procedures

| Name | Summary |
| --- | --- |
| `_beginthreadex` | process.h |
| `getenv` | stdlib.h |
| `uid` | The GUID that `text` spells in registry form, `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX` in hex digits of either case, with or without the surrounding braces. |

The docs site also lists 26 declarations that have no description.

---

Generated from [`stdlib/Windows/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Windows/module.jai) and its doc comments.
