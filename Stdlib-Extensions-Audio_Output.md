# Extensions/Audio_Output

> **API reference:** [Extensions/Audio_Output on the docs site](https://jacket.matteopolak.com/api/Extensions/Audio_Output) has every declaration with its signature, examples and source link.

Audio output with a producer callback or a ring buffer, and pause and seek that take effect at
once. This module is the controller: it holds no device. A `Audio_Sink` is whatever plays frames
(`Extensions/Audio_Device` is one, on SDL3), so the logic runs, and is tested, without hardware.

- `Audio_Producer` fills interleaved `s16` frames on request; the output pulls from it in `feed`.
- Or write frames yourself with `write` when there is no producer.
- `pause`, `resume` and `seek` reach the sink before they return: `seek` drops everything buffered,
  in the ring and in the sink, and starts the new position at once.
- `position` counts source frames heard, not frames queued.

```jai
Tone :: struct {
    next: s64;
}
Held :: struct {
    frames: s64;
    paused: bool;
}

fill :: (data: *void, out: [] s16) -> s64 {
    tone := cast(*Tone) data;
    for out {
        out[it_index] = cast,trunc(s16) (tone.next + it_index);
    }
    tone.next += out.count;
    return out.count;
}

seek_to :: (data: *void, frame: s64) -> bool {
    (cast(*Tone) data).next = frame;
    return true;
}

put :: (data: *void, samples: [] s16) -> bool {
    (cast(*Held) data).frames += samples.count;
    return true;
}

queued :: (data: *void) -> s64 {
    return (cast(*Held) data).frames;
}
clear :: (data: *void) {
    (cast(*Held) data).frames = 0;
}
pause_to :: (data: *void, paused: bool) {
    (cast(*Held) data).paused = paused;
}

tone: Tone;
held: Held;
output := make_output(.{ *held, put, queued, clear, pause_to, null }, .{ *tone, fill, seek_to }, 48000, 1);
defer close_output(*output);

feed(*output);
assert(held.frames == queued_limit(*output));
assert(seek(*output, 1000) && position(*output) == 1000);
pause(*output);
assert(held.paused);
```

Everything on an `Audio_Output` belongs to one thread; call `feed` every few milliseconds from it,
as often as the latency you want to hold. A `Audio_Ring` alone is safe between one writing and one
reading thread.

## Import

```jai
#import "Extensions/Audio_Output";
```

## Types

| Name | Summary |
| --- | --- |
| `Audio_Output_Options` | Sizes in frames; 0 picks a default for the sample rate. |
| `Audio_Producer` | Where audio comes from. |
| `Audio_Ring` | A queue of whole frames. |
| `Audio_Sink` | What plays the audio. |

## Procedures

| Name | Summary |
| --- | --- |
| `close_output` | Closes the sink (if it has `close`) and frees the buffers. |
| `feed` | Moves audio along: fills the ring from the producer, then tops the sink up to its target. |
| `has_failed` | True after a sink or producer failure; the output does nothing more until it is closed. |
| `is_finished` | True once the producer has ended and everything it gave has been played. |
| `make_output` | An output for `rate` frames a second of `channels` interleaved channels. |
| `make_ring` | A ring that holds `frames` frames of `channels` samples. |
| `pause` | Stops playing now: the sink is paused before this returns, so nothing already queued is heard. |
| `position` | The source frame being heard: where the last seek started plus what the sink has played since. |
| `queued_limit` | The most frames the sink holds unplayed. |
| `resume` | Plays on from exactly where `pause` stopped. |
| `ring_clear` | Drops everything in the ring. |
| `ring_read` | Moves up to `output.count / channels` frames out of the ring and returns how many. |
| `ring_readable` | Frames that can be read. |
| `ring_writable` | Frames that can be written. |
| `ring_write` | Appends the whole frames of `samples` that fit and returns how many frames it took; a trailing partial frame is ignored. |
| `seek` | Moves to source frame `frame` (below 0 means 0). |
| `write` | Appends frames for a caller that is its own producer. |

The docs site also lists 3 declarations that have no description.

---

Generated from [`stdlib/Extensions/Audio_Output/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Audio_Output/module.jai) and its doc comments.
