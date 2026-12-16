# stb_vorbis

> **API reference:** [stb_vorbis on the docs site](https://jacket.matteopolak.com/api/stb_vorbis) has every declaration with its signature, examples and source link.

Bindings to stb_vorbis, an Ogg Vorbis decoder.

`stb_vorbis_decode_filename` and `stb_vorbis_decode_memory` decode a whole stream to 16-bit samples, and
`stb_vorbis_open_filename` and `stb_vorbis_open_memory` open a stream to decode it in pieces.

## Import

```jai
#import "stb_vorbis";
```

## Types

| Name | Summary |
| --- | --- |
| `stb_vorbis_alloc` | normally `stb_vorbis` uses `malloc()` to allocate memory at startup, and `alloca()` to allocate temporary memory during a frame on the stack. |
| `STBVorbisError` | ERROR CODES |

## Procedures

| Name | Summary |
| --- | --- |
| `stb_vorbis_close` | close an ogg vorbis file and free all memory in use |
| `stb_vorbis_decode_frame_pushdata` | create a vorbis decoder by passing in the initial data block containing the ogg&vorbis headers (you don't need to do parse them, just provide the first N bytes of the file--you're told if it's not... |
| `stb_vorbis_flush_pushdata` | decode a frame of audio sample data if possible from the passed-in data block |
| `stb_vorbis_get_comment` | get ogg comments |
| `stb_vorbis_get_error` | get the last error detected (clears it, too) |
| `stb_vorbis_get_file_offset` | returns the current seek point within the file, or offset from the beginning of the memory buffer. |
| `stb_vorbis_get_frame_float` | these functions return the total length of the vorbis stream |
| `stb_vorbis_get_info` | get general information about the file |
| `stb_vorbis_get_playback_sample_offset` | this function returns the count of returned samples from the beginning of the file. |
| `stb_vorbis_get_sample_offset` | this function returns the offset (in samples) from the beginning of the file that will be returned by the next decode, if it is known, or -1 otherwise. after a `flush_pushdata()` call, this may take... |
| `stb_vorbis_get_samples_float_interleaved` | Channel coercion rules: Let M be the number of channels requested, and N the number of channels present, and Cn be the nth channel; let stereo L be the sum of all L and center channels, and stereo R... |
| `stb_vorbis_open_file` | create an ogg vorbis decoder from a filename via `fopen()`. on failure, returns NULL and sets *error (possibly to `VORBIS_file_open_failure`). |
| `stb_vorbis_open_file_section` | create an ogg vorbis decoder from an open FILE *, looking for a stream at the _current_ seek point (ftell). on failure, returns NULL and sets *error. note that... |
| `stb_vorbis_open_memory` | decode an entire file and output the data interleaved into a `malloc()`ed buffer stored in *output. |
| `stb_vorbis_open_pushdata` | this API allows you to get blocks of data from any source and hand them to `stb_vorbis`. you have to buffer them; `stb_vorbis` will tell... |
| `stb_vorbis_seek_start` | these functions seek in the Vorbis file to (approximately) '`sample_number`'. after calling `seek_frame()`, the next call to `get_frame_*()` will include the specified sample. after calling... |
| `stb_vorbis_stream_length_in_samples` | this function is equivalent to `stb_vorbis_seek(f,0)` |

The docs site also lists 21 declarations that have no description.

---

Generated from [`stdlib/stb_vorbis/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/stb_vorbis/module.jai) and its doc comments.
