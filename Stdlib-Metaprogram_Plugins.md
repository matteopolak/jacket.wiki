# Metaprogram_Plugins

> **API reference:** [Metaprogram_Plugins on the docs site](https://jacket.matteopolak.com/api/Metaprogram_Plugins) has every declaration with its signature, examples and source link.

Reads `+Plugin` command-line arguments and starts the plugins they name.

`parse_plugin_arguments` splits an argument list into the requested plugins and the remaining arguments.
`init_plugins` imports those plugin modules, creates the plugins and calls their `init`. Call
`init_plugins`, even with an empty list, from any metaprogram that imports this module.

## Import

```jai
#import "Metaprogram_Plugins";
```

## Types

| Name | Summary |
| --- | --- |
| `Plugin_To_Create` | A plugin requested on the command line: the module `name` and the `options` that follow it. |

## Procedures

| Name | Summary |
| --- | --- |
| `init_plugins` | Imports are supplied once; the typed indirect call waits for its declared body. |
| `parse_plugin_arguments` | Splits `args`, starting at `starting_index`, into plugin requests and the remaining arguments. |

---

Generated from [`stdlib/Metaprogram_Plugins/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Metaprogram_Plugins/module.jai) and its doc comments. Fix the source, not this page.
