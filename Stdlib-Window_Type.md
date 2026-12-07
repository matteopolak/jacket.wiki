# Window_Type

> **API reference:** [Window_Type on the docs site](https://jacket.matteopolak.com/api/Window_Type) has every declaration with its signature, examples and source link.

The type of a native window handle, so code can pass windows around without importing the
system's window module: an X11 `Window` on Linux, an `HWND` on Windows, an `NSWindow` pointer
on macOS and an `ANativeWindow` pointer on Android.

## Import

```jai
#import "Window_Type";
```

## Types

| Name | Summary |
| --- | --- |
| `Window_Type` | The native window handle on this system; `INVALID_WINDOW` is the one that names no window. |

## Constants

| Name | Summary |
| --- | --- |
| `INVALID_WINDOW` | The value that names no window. |

---

Generated from [`stdlib/Window_Type/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Window_Type/module.jai) and its doc comments. Fix the source, not this page.
