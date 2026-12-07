# lz4

> **API reference:** [lz4 on the docs site](https://jacket.matteopolak.com/api/lz4) has every declaration with its signature, examples and source link.

Bindings to LZ4, a fast block compressor.

`LZ4_compressBound` gives the buffer size `LZ4_compress_default` needs, and `LZ4_decompress_safe`
decompresses a block into a buffer of known capacity.

## Import

```jai
#import "lz4";
```

## Types

| Name | Summary |
| --- | --- |
| `LZ4_streamDecode_t` | -********************************************** Streaming Decompression Functions Bufferless synchronous API ********************************************** |
| `LZ4_streamDecode_t_internal` | LZ4_streamDecode_t : Never ever use below internal definitions directly ! |

## Constants

| Name | Summary |
| --- | --- |
| `LZ4_HASH_SIZE_U32` | required as macro for static allocation |
| `LZ4_HASHLOG` | -************************************************************ Private Definitions ************************************************************* Do not use these definitions directly. |
| `LZ4_MAX_INPUT_SIZE` | 2 113 929 216 bytes |
| `LZ4_MEMORY_USAGE_MIN` | These are absolute limits, they should not be changed by users |
| `LZ4_STREAM_MINSIZE` | static size, for inter-version compatibility |
| `LZ4_STREAMHC_MINSIZE` | static size, for inter-version compatibility |
| `LZ4_VERSION_MAJOR` | for breaking interface changes |
| `LZ4_VERSION_MINOR` | for new (non-breaking) interface capabilities |
| `LZ4_VERSION_RELEASE` | for tweaks, bug-fixes, or development |
| `LZ4HC_CLEVEL_MIN` | --- Useful constants --- |

## Procedures

| Name | Summary |
| --- | --- |
| `LZ4_attach_dictionary` | LZ4_attach_dictionary() : stable since v1.10.0 |
| `LZ4_attach_HC_dictionary` | LZ4_attach_HC_dictionary() : stable since v1.10.0 This API allows for the efficient re-use of a static dictionary many times. |
| `LZ4_compress` | Obsolete compression functions (since v1.7.3) |
| `LZ4_compress_default` | -************************************ Simple Functions ************************************ LZ4_compress_default() : Compresses 'srcSize' bytes from buffer 'src' into already allocated 'dst' buffer... |
| `LZ4_compress_destSize` | LZ4_compress_destSize() : Reverse the logic : compresses as much data as possible from 'src' buffer into already allocated buffer 'dst', of size >= 'dstCapacity'. |
| `LZ4_compress_fast` | LZ4_compress_fast() : Same as LZ4_compress_default(), but allows selection of "acceleration" factor. |
| `LZ4_compress_fast_continue` | LZ4_compress_fast_continue() : Compress 'src' content using data from previously compressed blocks, for better compression ratio. 'dst' buffer must be already allocated. |
| `LZ4_compress_HC` | -************************************ Block Compression ************************************ LZ4_compress_HC() : Compress data from `src` into `dst`, using the powerful but slower "HC" algorithm. |
| `LZ4_compress_HC_continue_destSize` | LZ4_compress_HC_continue_destSize() : v1.9.0+ Similar to LZ4_compress_HC_continue(), but will read as much data as possible from `src` to fit into `targetDstSize` budget. |
| `LZ4_compress_HC_destSize` | LZ4_compress_HC_destSize() : v1.9.0+ Will compress as much data as possible from `src` to fit into `targetDstSize` budget. |
| `LZ4_compressBound` | LZ4_compressBound() : Provides the maximum size that LZ4 compression may output in a "worst case" scenario (input data not compressible) This function is primarily useful for memory allocation... |
| `LZ4_compressHC` | deprecated compression functions |
| `LZ4_create` | Obsolete streaming functions (since v1.7.0) degraded functionality; do not use! |
| `LZ4_createStreamHC` | LZ4_createStreamHC() and LZ4_freeStreamHC() : These functions create and release memory for LZ4 HC streaming state. |
| `LZ4_decoderRingBufferSize` | LZ4_decoderRingBufferSize() : v1.8.2+ Note : in a ring buffer scenario (optional), blocks are presumed decompressed next to each other up to the moment there is not enough remaining space for next... |
| `LZ4_decompress_fast` | Obsolete LZ4_decompress_fast variants (since v1.9.0) : These functions used to be faster than LZ4_decompress_safe(), but this is no longer the case. |
| `LZ4_decompress_safe` | LZ4_decompress_safe() : |
| `LZ4_decompress_safe_continue` | LZ4_decompress_safe_continue() : This decoding function allows decompression of consecutive blocks in "streaming" mode. |
| `LZ4_decompress_safe_partial` | LZ4_decompress_safe_partial() : Decompress an LZ4 compressed block, of size 'srcSize' at position 'src', into destination buffer 'dst' of size 'dstCapacity'. |
| `LZ4_decompress_safe_partial_usingDict` | LZ4_decompress_safe_partial_usingDict() : Behaves the same as LZ4_decompress_safe_partial() with the added ability to specify a memory segment for past data. |
| `LZ4_decompress_safe_usingDict` | LZ4_decompress_safe_usingDict() : Works the same as a combination of LZ4_setStreamDecode() followed by LZ4_decompress_safe_continue() However, it's stateless: it doesn't need any LZ4_streamDecode_t... |
| `LZ4_decompress_safe_withPrefix64k` | Obsolete streaming decoding functions (since v1.7.0) |
| `LZ4_initStream` | LZ4_initStream() : v1.9.0+ An LZ4_stream_t structure must be initialized at least once. |
| `LZ4_initStreamHC` | LZ4_initStreamHC() : v1.9.0+ Required before first use of a statically allocated LZ4_streamHC_t. |
| `LZ4_loadDict` | LZ4_loadDict() : Use this function to reference a static dictionary into LZ4_stream_t. |
| `LZ4_loadDictSlow` | LZ4_loadDictSlow() : v1.10.0+ Same as LZ4_loadDict(), but uses a bit more cpu to reference the dictionary content more thoroughly. |
| `LZ4_resetStream` | LZ4_resetStream() : An LZ4_stream_t structure must be initialized at least once. |
| `LZ4_resetStream_fast` | LZ4_resetStream_fast() : v1.9.0+ Use this to prepare an LZ4_stream_t for a new chain of dependent blocks (e.g., LZ4_compress_fast_continue()). |
| `LZ4_resetStreamHC` | LZ4_resetStreamHC() is now replaced by LZ4_initStreamHC(). |
| `LZ4_resetStreamHC_fast` | These functions compress data in successive blocks of any size, using previous blocks as dictionary, to improve compression ratio. |
| `LZ4_saveDict` | LZ4_saveDict() : If last 64KB data cannot be guaranteed to remain available at its current memory location, save it into a safer place (char* safeBuffer). |
| `LZ4_setStreamDecode` | LZ4_setStreamDecode() : An LZ4_streamDecode_t context can be allocated once and re-used multiple times. |
| `LZ4_sizeofState` | LZ4_compress_fast_extState() : Same as LZ4_compress_fast(), using an externally allocated memory space for its state. |
| `LZ4_sizeofStateHC` | LZ4_compress_HC_extStateHC() : Same as LZ4_compress_HC(), but using an externally allocated memory segment for `state`. |
| `LZ4_uncompress` | Obsolete decompression functions (since v1.8.0) |

The docs site also lists 67 declarations that have no description.

---

Generated from [`stdlib/lz4/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/lz4/module.jai) and its doc comments. Fix the source, not this page.
