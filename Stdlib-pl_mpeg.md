# pl_mpeg

> **API reference:** [pl_mpeg on the docs site](https://jacket.matteopolak.com/api/pl_mpeg) has every declaration with its signature, examples and source link.

Bindings to pl_mpeg, an MPEG-1 video and MP2 audio decoder with an MPEG-PS demuxer.

`plm_create_with_filename` and `plm_create_with_memory` open a program stream; `plm_decode` advances it, and the
callbacks set with `plm_set_video_decode_callback` and `plm_set_audio_decode_callback` receive each frame and block of
samples. `plm_video_create_with_buffer` decodes a bare MPEG-1 video stream, one `plm_video_decode` call per frame.

## Import

```jai
#import "pl_mpeg";
```

## Types

| Name | Summary |
| --- | --- |
| `plm_audio_decode_callback` | Callback function type for decoded audio samples used by the high-level `plm_*` interface |
| `plm_buffer_load_callback` | Callback function for `plm_buffer` when it needs more data |
| `plm_buffer_seek_callback` | Callback function for `plm_buffer` when it needs to seek |
| `plm_buffer_tell_callback` | Callback function for `plm_buffer` when it needs to tell the position |
| `plm_frame_t` | Decoded Video Frame width and height denote the desired display size of the frame. |
| `plm_plane_t` | Decoded Video Plane The byte length of the data is width * height. |
| `plm_video_decode_callback` | Callback function type for decoded video frames used by the high-level `plm_*` interface |

## Constants

| Name | Summary |
| --- | --- |
| `PLM_AUDIO_SAMPLES_PER_FRAME` | Decoded Audio Samples Samples are stored as normalized (-1, 1) float either interleaved, or if `PLM_AUDIO_SEPARATE_CHANNELS` is defined, in two separate arrays. |
| `PLM_DEMUX_PACKET_PRIVATE` | Various Packet Types |
| `PLM_PACKET_INVALID_TS` | Demuxed MPEG PS packet The type maps directly to the various MPEG-PES start codes. |

## Procedures

| Name | Summary |
| --- | --- |
| `plm_audio_create_with_buffer` | Create an audio decoder with a `plm_buffer` as source. |
| `plm_audio_decode` | Decode and return one "frame" of audio and advance the internal time by (PLM_AUDIO_SAMPLES_PER_FRAME/samplerate) seconds. |
| `plm_audio_destroy` | Destroy an audio decoder and free all data. |
| `plm_audio_get_samplerate` | Get the samplerate in samples per second. |
| `plm_audio_get_time` | Get the current internal time in seconds. |
| `plm_audio_has_ended` | Get whether the file has ended. |
| `plm_audio_has_header` | Get whether a frame header was found and we can accurately report on samplerate. |
| `plm_audio_rewind` | Rewind the internal buffer. |
| `plm_audio_set_time` | Set the current internal time in seconds. |
| `plm_buffer_create_for_appending` | Create an empty buffer with an initial capacity. |
| `plm_buffer_create_with_callbacks` | Create a buffer instance with custom callbacks for loading, seeking and telling the position. |
| `plm_buffer_create_with_capacity` | Create an empty buffer with an initial capacity. |
| `plm_buffer_create_with_file` | Create a buffer instance with a file handle. |
| `plm_buffer_create_with_filename` | Create a buffer instance with a filename. |
| `plm_buffer_create_with_memory` | Create a buffer instance with a pointer to memory as source. |
| `plm_buffer_destroy` | Destroy a buffer instance and free all data |
| `plm_buffer_get_remaining` | Get the number of remaining (yet unread) bytes in the buffer. |
| `plm_buffer_get_size` | Get the total size. |
| `plm_buffer_has_ended` | Get whether the read position of the buffer is at the end and no more data is expected. |
| `plm_buffer_rewind` | Rewind the buffer back to the beginning. |
| `plm_buffer_set_load_callback` | Set a callback that is called whenever the buffer needs more data |
| `plm_buffer_signal_end` | Mark the current byte length as the end of this buffer and signal that no more data is expected to be written to it. |
| `plm_buffer_write` | Copy data into the buffer. |
| `plm_create_with_buffer` | Create a plmpeg instance with a `plm_buffer` as source. |
| `plm_create_with_file` | Create a plmpeg instance with a file handle. |
| `plm_create_with_filename` | Create a plmpeg instance with a filename. |
| `plm_create_with_memory` | Create a plmpeg instance with a pointer to memory as source. |
| `plm_decode` | Advance the internal timer by seconds and decode video/audio up to this time. |
| `plm_decode_audio` | Decode and return one audio frame. |
| `plm_decode_video` | Decode and return one video frame. |
| `plm_demux_create` | Create a demuxer with a `plm_buffer` as source. |
| `plm_demux_decode` | Decode and return the next packet. |
| `plm_demux_destroy` | Destroy a demuxer and free all data. |
| `plm_demux_get_duration` | Get the duration for the specified packet type - i.e. the span between the the first PTS and the last PTS in the data source. |
| `plm_demux_get_num_audio_streams` | Returns the number of audio streams found in the system header. |
| `plm_demux_get_num_video_streams` | Returns the number of video streams found in the system header. |
| `plm_demux_get_start_time` | Get the PTS of the first packet of this type. |
| `plm_demux_has_ended` | Get whether the file has ended. |
| `plm_demux_has_headers` | Returns TRUE/FALSE whether pack and system headers have been found. |
| `plm_demux_probe` | Probe the file for the actual number of video/audio streams. |
| `plm_demux_rewind` | Rewind the internal buffer. |
| `plm_demux_seek` | Seek to a packet of the specified type with a PTS just before specified time. |
| `plm_destroy` | Destroy a plmpeg instance and free all data. |
| `plm_frame_to_rgb` | Convert the YCrCb data of a frame into interleaved R G B data. |
| `plm_get_audio_enabled` | Get or set whether audio decoding is enabled. |
| `plm_get_audio_lead_time` | Get or set the audio lead time in seconds - the time in which audio samples are decoded in advance (or behind) the video decode time. |
| `plm_get_duration` | Get the video duration of the underlying source in seconds. |
| `plm_get_framerate` | Get the framerate of the video stream in frames per second. |
| `plm_get_loop` | Get or set looping. |
| `plm_get_num_audio_streams` | Get the number of audio streams (0--4) reported in the system header. |
| `plm_get_num_video_streams` | Get the number of video streams (0--1) reported in the system header. |
| `plm_get_samplerate` | Get the samplerate of the audio stream in samples per second. |
| `plm_get_time` | Get the current internal time in seconds. |
| `plm_get_video_enabled` | Get or set whether video decoding is enabled. |
| `plm_get_width` | Get the display width/height of the video stream. |
| `plm_has_ended` | Get whether the file has ended. |
| `plm_has_headers` | Get whether we have headers on all available streams and we can report the number of video/audio streams, video dimensions, framerate and audio samplerate. |
| `plm_probe` | Probe the MPEG-PS data to find the actual number of video and audio streams within the buffer. |
| `plm_rewind` | Rewind all buffers back to the beginning. |
| `plm_seek` | Seek to the specified time, clamped between 0 -- duration. |
| `plm_seek_frame` | Similar to `plm_seek`, but will not call the `video_decode_callback`, `audio_decode_callback` or make any attempts to sync audio. |
| `plm_set_audio_decode_callback` | Set the callback for decoded audio samples used with `plm_decode`. |
| `plm_set_audio_stream` | Set the desired audio stream (0--3). |
| `plm_set_video_decode_callback` | Set the callback for decoded video frames used with `plm_decode`. |
| `plm_video_create_with_buffer` | Create a video decoder with a `plm_buffer` as source. |
| `plm_video_decode` | Decode and return one frame of video and advance the internal time by 1/framerate seconds. |
| `plm_video_destroy` | Destroy a video decoder and free all data. |
| `plm_video_get_framerate` | Get the framerate in frames per second. |
| `plm_video_get_time` | Get the current internal time in seconds. |
| `plm_video_get_width` | Get the display width/height. |
| `plm_video_has_ended` | Get whether the file has ended. |
| `plm_video_has_header` | Get whether a sequence header was found and we can accurately report on dimensions and framerate. |
| `plm_video_rewind` | Rewind the internal buffer. |
| `plm_video_set_no_delay` | Set "no delay" mode. |
| `plm_video_set_time` | Set the current internal time in seconds. |

The docs site also lists 26 declarations that have no description.

---

Generated from [`stdlib/pl_mpeg/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/pl_mpeg/module.jai) and its doc comments.
