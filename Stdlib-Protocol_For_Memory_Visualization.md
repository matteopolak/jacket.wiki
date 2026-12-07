# Protocol_For_Memory_Visualization

> **API reference:** [Protocol_For_Memory_Visualization on the docs site](https://jacket.matteopolak.com/api/Protocol_For_Memory_Visualization) has every declaration with its signature, examples and source link.

Wire records that Basic's memory debugger sends to a separate memory viewer.

Each message starts with a `Vis_Protocol_Tag`. The debugger opens with `Memory_Debugger_Version_Info`,
defines strings (`String_Info`), procedures (`Packed_Stack_Trace_Procedure_Info`) and stack traces
(`Single_Stack_Trace_Info`) once, then sends `Summary_Info` followed by its live, allocated and freed
records. Records are sent as raw bytes, so their layout (and the width of address fields, which follows
the target's pointer size) is part of the protocol; `VIS_PROTOCOL_VERSION` changes when it does.

## Import

```jai
#import "Protocol_For_Memory_Visualization";
```

## Types

| Name | Summary |
| --- | --- |
| `Alloc_And_Free_Traces` | The pair of allocation-site and free-site traces that identifies where an allocation was made and released. |
| `Allocs_This_Frame` | An allocation made since the previous usage update. |
| `Frees_This_Frame` | An allocation released since the previous usage update, with the trace of the place that freed it. |
| `Memory_Debugger_Version_Info` | The first message of a session: tells the viewer to reset its state and which protocol and default allocator the program uses. |
| `Packed_Packed_Stack_Trace` | A stack trace paired with its nodes: the `Single_Stack_Trace_Info` header and the nodes it describes. |
| `Packed_Stack_Trace_Procedure_Info` | Describes a procedure that appears in stack traces: its name and file (as `String_Id` values), source position and address in the sending program. |
| `Packed_Summary` | Live allocations from one allocation site, with the amount allocated since the viewer's last update. |
| `Single_Stack_Trace_Info` | Starts the definition of one stack trace: `num_nodes` stack trace nodes follow the record in the same message. |
| `String_Info` | Defines the string `index`. |
| `Summary_Common` | The fields shared by the usage records: how many allocations and bytes, the trace of the allocation site (`address` of a... |
| `Summary_Info` | Starts a usage update: the counts of `Packed_Summary`, `Allocs_This_Frame` and... |
| `Vis_Protocol_Tag` | Identifies the kind of record a message starts with. |

## Constants

| Name | Summary |
| --- | --- |
| `MEMORY_VISUALIZATION_CHANNEL_NAME` | The name of the channel the debugger and the viewer connect through. |
| `VIS_PROTOCOL_VERSION` | The version of this protocol, sent to the viewer in `Memory_Debugger_Version_Info.version`. |

## Procedures

| Name | Summary |
| --- | --- |
| `compare_alloc_and_free_traces` | Returns whether `a` and `b` have the same allocation-site and free-site trace pointers. |

---

Generated from [`stdlib/Protocol_For_Memory_Visualization/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Protocol_For_Memory_Visualization/module.jai) and its doc comments. Fix the source, not this page.
