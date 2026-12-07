# Wav_File

> **API reference:** [Wav_File on the docs site](https://jacket.matteopolak.com/api/Wav_File) has every declaration with its signature, examples and source link.

Reads the format and sample data of a WAV file held in memory: `get_wav_header` accepts PCM and IMA
ADPCM and returns `success = false` for anything else.

For a recording too large to load whole, or one that needs seeking, use `Extensions/Audio_Stream`. It
reads WAV (this module reads its headers) and Ogg Vorbis from a file in blocks, with memory bounded
whatever the file size, and decodes to interleaved `s16` frames.

## Import

```jai
#import "Wav_File";
```

## Types

| Name | Summary |
| --- | --- |
| `Waveformatex` | The format chunk of a WAV file: encoding, channels, sample rate and sample size. |

## Constants

| Name | Summary |
| --- | --- |
| `WAVE_FORMAT_DVI_ADPCM` | `Waveformatex.wFormatTag` value for IMA/DVI ADPCM data, which `get_wav_header` accepts. |
| `WAVE_FORMAT_PCM` | `Waveformatex.wFormatTag` value for uncompressed PCM data, which `get_wav_header` accepts. |

## Procedures

| Name | Summary |
| --- | --- |
| `get_wav_header` | Reads the format and sample data out of a WAV file held in memory. |

---

Generated from [`stdlib/Wav_File/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Wav_File/module.jai) and its doc comments. Fix the source, not this page.
