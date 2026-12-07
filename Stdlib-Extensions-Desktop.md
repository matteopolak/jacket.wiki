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
| `Menu_Item` | A flat native menu entry. |
| `Native_Menu` | An owned menu installation, used on the window's thread. macOS allows one installation per application; Windows allows one per window. |

## Procedures

| Name | Summary |
| --- | --- |
| `create_native_menu` | Linux has no native menu backend; returns null. |
| `destroy_native_menu` | Releases a menu; a no-op on Linux. |
| `detach_text_input` | Restores the original native view class/window procedure before destroying the window. |
| `get_pixel_scale` | The desktop pixel scale of a window, as a multiple of 96 DPI (2 on a Retina display, 1.25 at 120 DPI). |
| `menu_command` | WM_COMMAND carries a menu/accelerator ID in LOWORD; controls have a nonzero lParam. |
| `native_file_dialog` | Linux returns UNSUPPORTED without opening a dialog. |
| `poll_native_menu` | Takes the next selected action ID, or zero when empty. |
| `set_text_input_rect` | Enables composition and positions candidate UI at a caret in top-left window points. |
| `translate_accelerator` | Called before TranslateMessage; consumed accelerators must not also become keyboard/text input. |
| `update_events` | Pumps Input while enabling this extension's menu shortcuts and IME decoding. |
| `valid_menu` | Checks IDs, titles and shortcut uniqueness without contacting a window server. |

---

Generated from [`stdlib/Extensions/Desktop/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Desktop/module.jai) and its doc comments. Fix the source, not this page.
