# Adpcm

> **API reference:** [Adpcm on the docs site](https://jacket.matteopolak.com/api/Adpcm) has every declaration with its signature, examples and source link.

Decodes IMA (DVI) ADPCM audio to 16-bit PCM.

`IMA_ADPCM_decode` decodes a buffer of whole blocks described by an `Adpcm_Info`; `IMA_ADPCM_nibble` is
the per-code step it is built from. Output is interleaved
little-endian 16-bit samples.

## Import

```jai
#import "Adpcm";
```

## Types

| Name | Summary |
| --- | --- |
| `Adpcm_Channel` | The decoder state of one channel (the last sample and the step-table index), which `IMA_ADPCM_nibble` reads and updates. |
| `Adpcm_Info` | Describes the layout of IMA ADPCM data: the shape of one block. |

## Constants

| Name | Summary |
| --- | --- |
| `ADPCM_CHANNELS_MAX` | The most channels `IMA_ADPCM_decode` accepts. |
| `index_table` | The change to the state index after each 4-bit code. |
| `step_table` | The quantizer step size for each state index. |

## Procedures

| Name | Summary |
| --- | --- |
| `IMA_ADPCM_decode` | Decodes whole IMA ADPCM blocks from `input_block` into interleaved 16-bit little-endian PCM in `dest_buffer`, and returns the number of bytes written. |
| `IMA_ADPCM_nibble` | Decodes one 4-bit code with `state`, updates `state`, and returns the new sample. |

---

Generated from [`stdlib/Adpcm/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Adpcm/module.jai) and its doc comments.
