# Extensions/Md5

> **API reference:** [Extensions/Md5 on the docs site](https://jacket.matteopolak.com/api/Extensions/Md5) has every declaration with its signature, examples and source link.

MD5 (RFC 1321) with a raw 16-byte digest and an incremental interface.

The `md5` module returns the digest as hex text only, and only for a string held whole in memory. This one hands back
the 16 bytes themselves (to compare, store or feed to another hash) and lets you hash data as it arrives, in pieces of
any size. Both agree with the RFC 1321 test suite.

MD5 is broken as a security measure: collisions are cheap to make. Use it for checksums and for formats that ask for
it, not for signatures or passwords.

```jai
#import "Extensions/Md5";
digest := md5_digest("abc");
hex := md5_hex(digest);
defer free(hex);
assert(hex == "900150983cd24fb0d6963f7d28e17f72");

// The same digest from pieces.
state := md5_begin();
md5_update(*state, "a");
md5_update(*state, "bc");
assert(md5_digests_equal(md5_finish(*state), digest));
```

## Import

```jai
#import "Extensions/Md5";
```

## Types

| Name | Summary |
| --- | --- |
| `Md5_Digest` | The 16 bytes of an MD5 digest, first byte first, as RFC 1321 writes them. |
| `Md5_State` | A running MD5 computation. |

## Procedures

| Name | Summary |
| --- | --- |
| `md5_begin` | A state for an empty input. |
| `md5_digest` | The digest of `data` held whole in memory. |
| `md5_digests_equal` | Whether two digests are the same 16 bytes. |
| `md5_finish` | Ends the computation and returns the digest. |
| `md5_hex` | The digest as 32 lowercase hex characters, in a string the caller frees. |
| `md5_update` | Adds `data` to the input. |

---

Generated from [`stdlib/Extensions/Md5/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Md5/module.jai) and its doc comments.
