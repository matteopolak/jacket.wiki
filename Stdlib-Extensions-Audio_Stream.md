# Extensions/Audio_Stream

> **API reference:** [Extensions/Audio_Stream on the docs site](https://jacket.matteopolak.com/api/Extensions/Audio_Stream) has every declaration with its signature, examples and source link.

Bounded, seekable decoding of WAV PCM/IMA ADPCM and Ogg Vorbis files.
A reader owns its file and scratch block; it never loads the whole recording. Tags come from
Vorbis comments and from a WAV file's RIFF INFO list.

## Import

```jai
#import "Extensions/Audio_Stream";
```

## Types

| Name | Summary |
| --- | --- |
| `Reader` | An open decoder. |

## Procedures

| Name | Summary |
| --- | --- |
| `close` | Releases file handles, comments and block buffers. |
| `open` | Opens a file and copies its tags: Vorbis ARTIST, ALBUM, TITLE, GENRE, DATE, TRACKNUMBER and COMMENT comments, or the matching items (IART, IPRD, INAM, IGNR, ICRD, ITRK, ICMT) of a WAV file's... |
| `read` | Reads interleaved signed 16-bit samples into caller storage. |
| `seek` | Moves to an exact source frame; out-of-range requests clamp to the recording's ends. |

---

Generated from [`stdlib/Extensions/Audio_Stream/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Audio_Stream/module.jai) and its doc comments.
