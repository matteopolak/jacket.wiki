# Toolchains/iOS

> **API reference:** [Toolchains/iOS on the docs site](https://jacket.matteopolak.com/api/Toolchains/iOS) has every declaration with its signature, examples and source link.

The target triple and SDK a build for iOS, or its simulator, hands to clang.

The SDKs are found with `xcrun`, so they need Xcode with its iOS platforms.

## Import

```jai
#import "Toolchains/iOS";
```

## Procedures

| Name | Summary |
| --- | --- |
| `get_ios_sdk_path` | The path of the iOS SDK, or of the simulator's SDK. |
| `get_ios_target_triple` | The clang target triple for iOS on `cpu` (`arm64-apple-ios`), or for its simulator (`arm64-apple-ios-simulator`). |

---

Generated from [`stdlib/Toolchains/iOS/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Toolchains/iOS/module.jai) and its doc comments.
