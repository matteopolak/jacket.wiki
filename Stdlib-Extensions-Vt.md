# Extensions/Vt

> **API reference:** [Extensions/Vt on the docs site](https://jacket.matteopolak.com/api/Extensions/Vt) has every declaration with its signature, examples and source link.

A sans-IO parser for terminal output: the DEC ANSI state machine behind escape sequences. Feed it
bytes in any chunking and it calls you back with printable text, control bytes and CSI, ESC, OSC
and DCS sequences. A `Vt_Parser` owns nothing, so there is nothing to free. Slices in a
`Vt_Action` are borrowed until the callback returns.

```jai
#import "Extensions/Vt";

count_prints :: (data: *void, action: Vt_Action) {
    if action.kind != .PRINT return;
    count := cast(*int) data;
    count.* += 1;
}

printed := 0;
parser: Vt_Parser;
error := vt_feed(*parser, "hi\x1b[31m!", count_prints, *printed);
assert(error.kind == .NONE && printed == 3);
```

## Import

```jai
#import "Extensions/Vt";
```

## Types

| Name | Summary |
| --- | --- |
| `Vt_Action` | A parsed event passed to a `Vt_Callback`. |
| `Vt_Callback` | Receives each `Vt_Action`; `data` is what you gave `vt_feed`. |
| `Vt_Error` | The outcome of `vt_feed`; `kind` is `.NONE` on success. |
| `Vt_Error_Kind` | Why `vt_feed` reported a problem. |
| `Vt_Kind` | What a `Vt_Action` reports. |
| `Vt_Options` | Limits and modes for a `Vt_Parser`; set them before the first `vt_feed`. |
| `Vt_Param` | One numeric parameter of a control sequence. |
| `Vt_Parser` | Zero initialization is ready to feed; no allocation or free is needed. |
| `Vt_State` | The parser's position in the escape-sequence grammar, between bytes. |

## Procedures

| Name | Summary |
| --- | --- |
| `vt_feed` | Parses `bytes` and calls `callback` for each action, in order. |
| `vt_finish` | Ends a stream: emits U+FFFD for an incomplete UTF-8 character and `.DCS_UNHOOK` for an open device control string, then resets the parser to ground. |

---

Generated from [`stdlib/Extensions/Vt/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Vt/module.jai) and its doc comments. Fix the source, not this page.
