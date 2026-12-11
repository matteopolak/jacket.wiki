# Toolchains/macOS

> **API reference:** [Toolchains/macOS on the docs site](https://jacket.matteopolak.com/api/Toolchains/macOS) has every declaration with its signature, examples and source link.

The target triple and SDK a build for macOS hands to clang.

The SDK is found with `xcrun`, so it needs Xcode or its command-line tools.

## Import

```jai
#import "Toolchains/macOS";
```

## Procedures

| Name | Summary |
| --- | --- |
| `get_macos_sdk_path` | The path of the macOS SDK, and whether it was found. |
| `get_macos_target_triple` | The clang target triple for macOS on `cpu`, with the minimum macOS version `major.minor` (`arm64-apple-macos11.0`). |

---

Generated from [`stdlib/Toolchains/macOS/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Toolchains/macOS/module.jai) and its doc comments.
