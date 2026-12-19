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

## Constants

| Name | Summary |
| --- | --- |
| `WIN_TIMEOUT_INFINITE` | `WIN_TIMEOUT_INFINITE` is the timeout that never ends, `INFINITE`, for waits such as `GetQueuedCompletionStatus`. |

## Procedures

| Name | Summary |
| --- | --- |
| `_beginthreadex` | process.h |
| `getenv` | stdlib.h |
| `uid` | The GUID that `text` spells in registry form, `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX` in hex digits of either case, with or without the surrounding braces. |

The docs site also lists 4 declarations that have no description.

---

Generated from [`stdlib/Windows/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Windows/module.jai) and its doc comments.
