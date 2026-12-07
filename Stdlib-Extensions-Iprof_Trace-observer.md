# Extensions/Iprof_Trace/observer

> **API reference:** [Extensions/Iprof_Trace/observer on the docs site](https://jacket.matteopolak.com/api/Extensions/Iprof_Trace/observer) has every declaration with its signature, examples and source link.

Internal bridge between Iprof and its optional timeline recorder.

## Import

```jai
#import "Extensions/Iprof_Trace/observer";
```

## Types

| Name | Summary |
| --- | --- |
| `Listener` | Receives enter (0), exit (1), or frame (2), using Iprof's monotonic clock. |

## Procedures

| Name | Summary |
| --- | --- |
| `emit` | Sends a clock sample without changing Iprof's aggregate accounting. |

---

Generated from [`stdlib/Extensions/Iprof_Trace/observer/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Iprof_Trace/observer/module.jai) and its doc comments. Fix the source, not this page.
