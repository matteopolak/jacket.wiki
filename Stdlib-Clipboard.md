# Clipboard

> **API reference:** [Clipboard on the docs site](https://jacket.matteopolak.com/api/Clipboard) has every declaration with its signature, examples and source link.

Reads and writes the system clipboard: text with `os_clipboard_get_text` and
`os_clipboard_set_text`, images with `os_clipboard_set_bitmap`. On Linux it uses X11, and each
procedure has an overload that takes the X11 window to act for.

A failure the system reports fails an `assert`.

```jai,only(linux, macos, windows) no_run
os_clipboard_set_text("copied");
text := os_clipboard_get_text();
assert(text == "copied");
free(text);
```

## Import

```jai
#import "Clipboard";
```

## Procedures

| Name | Summary |
| --- | --- |
| `os_clipboard_get_text` | Returns a copy of the clipboard's text, allocated with `context.allocator`, or an empty string when it holds none. |
| `os_clipboard_set_bitmap` | Replaces the clipboard's contents with an image of `width` by `height` pixels, `channels` bytes each (3 for RGB, 4 for RGBA), rows top first; `flip` takes the rows bottom first. |
| `os_clipboard_set_text` | Replaces the clipboard's contents with `text`. |

---

Generated from [`stdlib/Clipboard/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Clipboard/module.jai) and its doc comments. Fix the source, not this page.
