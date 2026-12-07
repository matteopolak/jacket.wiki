# Extensions/Iprof_Trace

> **API reference:** [Extensions/Iprof_Trace on the docs site](https://jacket.matteopolak.com/api/Extensions/Iprof_Trace) has every declaration with its signature, examples and source link.

Optional, single-threaded Iprof timeline recording and a portable binary trace format.
Existing Iprof reports are unchanged. Import Iprof separately in manual or plugin mode.

## Import

```jai
#import "Extensions/Iprof_Trace";
```

## Types

| Name | Summary |
| --- | --- |
| `Frame` | A completed frame, including invocation order and nesting (recursive calls stay separate). |
| `Recorder` | Capture storage must stay at the same address until stop_capture. |
| `Span` | One invocation, in nanoseconds relative to its frame; parent is a preceding span or -1. |
| `Trace` | Owned zone names and completed frames. |

## Procedures

| Name | Summary |
| --- | --- |
| `decode_trace` | Decodes bytes with the same validation as load_trace; the result never borrows input memory. |
| `free_trace` | Releases all names, frames and spans; resets trace to an empty value. |
| `load_trace` | Loads a bounded JIPT v1 file, validating lengths, indices, containment and sibling order. |
| `save_trace` | Writes JIPT v1: eight-byte magic, little-endian u64 name/frame counts, length-prefixed UTF-8 names, then frames (duration, span count) and spans (zone, parent+1, start, end). |
| `start_capture` | Attaches to Iprof before opening zones; only one recorder can be attached. |
| `stop_capture` | Detaches and drops the unfinished frame. |

---

Generated from [`stdlib/Extensions/Iprof_Trace/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Iprof_Trace/module.jai) and its doc comments. Fix the source, not this page.
