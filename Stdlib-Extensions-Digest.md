# Extensions/Digest

> **API reference:** [Extensions/Digest on the docs site](https://jacket.matteopolak.com/api/Extensions/Digest) has every declaration with its signature, examples and source link.

Digests, checksums and fast hashes, in one shape.

`digest(.SHA256, data)` gives a result of exactly the right size; `begin`, `update` and `finish` do the same in
pieces; `to_hex` and `from_hex` turn results into text and back. MD5, SHA-1 and SHA-2 are written in Jai, so they run
on every target, the interpreter and wasm included, and their code has no data-dependent branch or lookup. CRC-32,
CRC-32C, Adler-32, FNV-1a and xxHash are here as well, and `checksum` gives them as plain integers.

Three things to know. MD5 and SHA-1 are broken: use them for formats and protocols that ask for them, not for
security. No digest is for storing passwords (use a slow, salted password hash). And a digest is not a message
authentication code: a digest of key and data is not authentication, so use `hmac` (and `equal` to compare codes). `hkdf` derives keys
from a secret.

```jai
#import "Extensions/Digest";
sum := digest(.SHA256, "abc");
assert(to_hex(sum) == "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad");
assert(checksum(.CRC32, "123456789") == 0xCBF43926);
```

## Import

```jai
#import "Extensions/Digest";
```

## Types

| Name | Summary |
| --- | --- |
| `Algorithm` | Every summary this module can compute. |

## Procedures

| Name | Summary |
| --- | --- |
| `adler32` | The Adler-32 of `data`, as `checksum(.ADLER32, data, value)` gives it, without the code of a hasher. |
| `begin` | A running computation for `A`, empty so far. |
| `block_size` | The input block size of `algorithm` in bytes, as HMAC needs it; `0` for the algorithms that read their input a byte at a time. |
| `checksum` | A checksum or fast hash as one integer, for the algorithms of 32 or 64 bits (`CRC32`, `CRC32C`, `ADLER32`, `XXH32`, `XXH64`, `FNV1A_32`, `FNV1A_64`). |
| `combine` | Mixes two hashes into one, for a key with several parts. |
| `copy` | A snapshot of a running computation, to hash a shared prefix once and continue two ways. |
| `crc32` | The CRC-32 of `data`, as `checksum(.CRC32, data, value)` gives it, without the code that a hasher of any algorithm carries: a program that only takes CRCs checks far less. |
| `digest` | The result of `A` over `data`, a `string` or a `[] u8`. |
| `digest_file` | The result of `A` over the whole file at `path`, read in blocks so a large file is never held in memory. |
| `digest_size` | The size of the result of `algorithm` in bytes. |
| `equal` | Whether two results are the same bytes, in time that does not depend on where they differ. |
| `equal_bytes` | Whether two results are the same bytes. |
| `finish` | Ends the computation and returns the result. |
| `fnv1a` | FNV-1a, 64 bits: tiny, for short strings. |
| `from_hex` | The result written by `to_hex`, in either case. |
| `fx_hash` | A multiply-and-fold hash: the cheapest, and good for integers and short keys. |
| `hkdf` | Derives `output.count` bytes of key from the input keying material `ikm`, an optional `salt` and an optional context `info` (HKDF, RFC 5869): the two steps above in one call. |
| `hkdf_expand` | The second step of HKDF: fills `output` with keys derived from the pseudorandom key `prk` and the context `info`, which may be empty. |
| `hkdf_extract` | The first step of HKDF (RFC 5869): a pseudorandom key from input keying material `ikm` and an optional `salt`, which may be empty. |
| `hmac` | The message authentication code of `data` under `key` (HMAC, RFC 2104), as long as the digest of `A`: `SHA224`, `SHA256`, `SHA384`, `SHA512` or `SHA512_256`, and the weak `MD5` and `SHA1` that older... |
| `is_cryptographic` | Whether `algorithm` is meant to resist an attacker who wants two inputs with one result. |
| `meow` | Meow, folded to 64 bits (the two lanes xor-ed): for large byte views. |
| `meow_lanes` | The two little-endian 64-bit lanes of the Meow hash of `bytes`, as the reference writes them. |
| `pbkdf2_hmac` | Derives `output.count` bytes of key from a `password` and a `salt` by repeating HMAC `iterations` times (PBKDF2, RFC 8018), for storing password verifiers and for protocols that ask for it, such as... |
| `reset` | Starts over with the same algorithm and seed. |
| `to_hex` | The result as lowercase hex (`upper` for capitals), in temporary storage. |
| `update` | Feeds `data`, a `string` or a `[] u8`. |
| `write_hex` | Hex into your buffer; `false` if it does not fit (`2 * N` bytes are needed). |
| `xxh3` | XXH3, 64 bits, with seed 0: fast on long strings, and the value other programs get from XXH3. |
| `xxh3_fold` | The high and low halves of a 64 by 64 bit product, xored together. |
| `xxh64` | XXH64 of the key, so a string gives the value other programs get from XXH64 with seed 0. |

The docs site also lists 30 declarations that have no description.

---

Generated from [`stdlib/Extensions/Digest/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Digest/module.jai) and its doc comments.
