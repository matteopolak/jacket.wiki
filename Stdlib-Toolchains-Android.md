# Toolchains/Android

> **API reference:** [Toolchains/Android on the docs site](https://jacket.matteopolak.com/api/Toolchains/Android) has every declaration with its signature, examples and source link.

The target triple and NDK folders a build for Android hands to clang: the procedures of
[Android/Toolchain] that public code imports under this name.

## Import

```jai
#import "Toolchains/Android";
```

## Constants

| Name | Summary |
| --- | --- |
| `ANDROID_SDK_LEVEL` | Is the Android API level the module targets by default; the value of the `SDK_LEVEL` program parameter. |

## Procedures

| Name | Summary |
| --- | --- |
| `get_android_target_triple` | Returns the Android target triple for `cpu`, and the same triple with `ANDROID_SDK_LEVEL` appended. |
| `get_ndk_paths` | Returns the NDK's root, LLVM toolchain and sysroot folders, found with [android_find_ndk_path](Stdlib-Android-Toolchain). |

---

Generated from [`stdlib/Toolchains/Android/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Toolchains/Android/module.jai) and its doc comments.
