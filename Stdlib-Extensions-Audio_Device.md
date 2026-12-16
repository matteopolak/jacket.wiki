# Extensions/Audio_Device

> **API reference:** [Extensions/Audio_Device on the docs site](https://jacket.matteopolak.com/api/Extensions/Audio_Device) has every declaration with its signature, examples and source link.

Plays an [Audio_Output](Stdlib-Extensions-Audio_Output) on the system's default audio device, through SDL3's audio streams.
`Extensions/Audio_Output` holds the buffering, pause and seek logic and runs without a device; this
module is the sink that sends its frames to hardware.

```jai,no_run
#import "Extensions/Audio_Output";

fill :: (data: *void, out: [] s16) -> s64 {
    for *out it.* = 0;
    return out.count;
}

device: Audio_Device;
if open_device(*device, 48000, 2, .{ null, fill, null }) {
    defer close_device(*device);
    feed(*device.output); // call this every few milliseconds
    pause(*device.output);
}
```

Pause and seek reach the device before they return. After [pause](Stdlib-Extensions-Audio_Output) the device stops pulling at
once. [seek](Stdlib-Extensions-Audio_Output) clears the stream's queue; what the device itself already took (a buffer of a few
milliseconds, set by the driver) may still sound. [position](Stdlib-Extensions-Audio_Output) counts frames still queued in the
stream as unplayed, so it can run ahead of what is audible by that device buffer.

## Import

```jai
#import "Extensions/Audio_Device";
```

## Types

| Name | Summary |
| --- | --- |
| `Audio_Device` | An open playback device and the output feeding it. |

## Procedures

| Name | Summary |
| --- | --- |
| `close_device` | Stops the device and frees everything. |
| `open_device` | Opens the default playback device for `rate` frames a second of `channels` interleaved 16-bit channels (SDL converts to what the hardware wants) and starts it. |

---

Generated from [`stdlib/Extensions/Audio_Device/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Audio_Device/module.jai) and its doc comments.
