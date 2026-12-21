# Objective_C/AppKit

> **API reference:** [Objective_C/AppKit on the docs site](https://jacket.matteopolak.com/api/Objective_C/AppKit) has every declaration with its signature, examples and source link.

AppKit windows, panels and cursors on macOS, as classes to call through `Objective_C`.

`NSWindow` covers creating and configuring a window, `NSOpenPanel` and `NSSavePanel` the file dialogs, and
`NSCursor` the mouse cursor. `NSApplicationMain` starts the application's main loop.

## Import

```jai
#import "Objective_C/AppKit";
```

## Procedures

| Name | Summary |
| --- | --- |
| `NSApplicationLoad` | `NSApplicationLoad` should be called when loading a Cocoa bundle in a Carbon app in order to initialize `NSApplication` and other Cocoa objects. |
| `NSApplicationMain` | An Application's startup function. |

The docs site also lists 77 declarations that have no description.

---

Generated from [`stdlib/Objective_C/AppKit/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Objective_C/AppKit/module.jai) and its doc comments.
