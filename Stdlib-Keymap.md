# Keymap

> **API reference:** [Keymap on the docs site](https://jacket.matteopolak.com/api/Keymap) has every declaration with its signature, examples and source link.

Keyboard and mouse bindings that call procedures or pass command strings to a handler.

A `Keymap_Set` holds named `Keymap`s. Register procedures with `add_proc`, bind keys with `load_from_file`, and pass input events to
`handle_event`.

## Import

```jai
#import "Keymap";
```

## Types

| Name | Summary |
| --- | --- |
| `Key_Hold_Proc` | Called with `true` when a bound key goes down and `false` when it is released. |
| `Key_Press_Proc` | Called when a bound key is pressed. |
| `Keymap` | A list of bindings and the procedures they can call. |
| `Keymap_Set` | The keymaps of a program. |
| `Single_Key_Mapping` | One key with its modifiers, bound either to a registered procedure or to a command string. |

## Procedures

| Name | Summary |
| --- | --- |
| `add_proc` | Registers a procedure under `name` so bindings can refer to it. |
| `handle_event` | Runs the binding that matches `event` in the first enabled keymap that has one. |
| `keymap_handle_event` | Like `handle_event`, but for a single keymap. |
| `load_from_file` | Reads bindings from a file into the set. |
| `print_to_builder` | Writes the bindings of every keymap in the set in the format `load_from_file` reads. |
| `reset_keymap` | Clears the bindings of one keymap and frees them. |

---

Generated from [`stdlib/Keymap/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Keymap/module.jai) and its doc comments. Fix the source, not this page.
