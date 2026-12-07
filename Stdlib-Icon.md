# Icon

> **API reference:** [Icon on the docs site](https://jacket.matteopolak.com/api/Icon) has every declaration with its signature, examples and source link.

A build plugin that sets the icon of a Windows executable after the compiler writes it. Enable it with
`+Icon -icon app.ico`.

The icon must be an `.ico` file. Setting it needs a Windows compiler host and a Windows target; on any other
combination the plugin logs that and leaves the executable unchanged.

## Import

```jai
#import "Icon";
```

## Constants

| Name | Summary |
| --- | --- |
| `HELP_STRING` | The text the plugin prints as its help. |

## Procedures

| Name | Summary |
| --- | --- |
| `get_plugin` | Allocates the plugin and returns it, or null if allocation fails. |
| `message` | After the executable is written (`POST_WRITE_EXECUTABLE`), sets its icon to the file given by `-icon`. |

---

Generated from [`stdlib/Icon/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Icon/module.jai) and its doc comments. Fix the source, not this page.
