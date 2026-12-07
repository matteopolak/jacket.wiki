# md5

> **API reference:** [md5 on the docs site](https://jacket.matteopolak.com/api/md5) has every declaration with its signature, examples and source link.

MD5 digests as hex strings: `md5` for checksums and legacy formats.

```jai
digest := md5("abc");
defer free(digest);
assert(digest == "900150983cd24fb0d6963f7d28e17f72");
```

## Import

```jai
#import "md5";
```

## Procedures

| Name | Summary |
| --- | --- |
| `md5` | Returns the MD5 digest of `input` as 32 lowercase hex characters, in a string the caller frees. |

---

Generated from [`stdlib/md5/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/md5/module.jai) and its doc comments. Fix the source, not this page.
