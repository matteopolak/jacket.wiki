# Remap_Context

> **API reference:** [Remap_Context on the docs site](https://jacket.matteopolak.com/api/Remap_Context) has every declaration with its signature, examples and source link.

Turns a context built by another program into this program's `#Context`: `remap_context` returns
it, `Remap_Context()` installs it for the rest of the scope.

## Import

```jai
#import "Remap_Context";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `VERBOSE` | `true` | Warns about a context it cannot map; `false` silences it. |

## Procedures

| Name | Summary |
| --- | --- |
| `Remap_Context` | Makes `remap_context()` the context for the rest of the enclosing scope, so code that received a context built by another program (a plugin, say) runs with one laid out the way this program expects. |
| `remap_context` | Returns the current context as this program's `#Context`. |

---

Generated from [`stdlib/Remap_Context/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Remap_Context/module.jai) and its doc comments. Fix the source, not this page.
