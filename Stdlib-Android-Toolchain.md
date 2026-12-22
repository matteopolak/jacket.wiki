# Android/Toolchain

> **API reference:** [Android/Toolchain on the docs site](https://jacket.matteopolak.com/api/Android/Toolchain) has every declaration with its signature, examples and source link.

Builds and signs Android apps and installs them on a device.

- Projects: `generate_android_project` writes a Gradle project from an `Android_Project_Config`.
- Builds: `android_generate_apk` makes an APK with Gradle or the SDK command-line tools, as chosen by
  `Android_Build_Options`. The NDK is located with `android_find_ndk_path`.
- Devices: `adb`, `adb_install` and `adb_push` run `adb` from the SDK.


Program parameters, one setting for the whole program (`#import "Android/Toolchain"()(SDK_LEVEL = 33)`):
`SDK_LEVEL` (default 34) is the default target API level and `ENABLE_ARM_LSE` (default true) lets the compiler
assume the ARM LSE atomics.

Tools are found through `ANDROID_HOME` and its older names, `JAVA_HOME` and the NDK variables, and are run as
child processes. Strings and arrays that a procedure returns are owned by the caller unless its docs say
they point into temporary storage. Most malformed-input failures log an error and also fail an assertion.

## Import

```jai
#import "Android/Toolchain";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `SDK_LEVEL` | `34` | The Android API level to build against and target. |
| `ENABLE_ARM_LSE` | `true` | Targets arm64 CPUs with the LSE atomic instructions. |

## Types

| Name | Summary |
| --- | --- |
| `Android_Build_Options` | Holds the settings of an APK build, passed to `android_generate_apk`. |
| `Android_Default_Theme` | A framework theme for the generated app. |
| `Android_Project_Config` | The settings of an app, used to write its Gradle project and its manifest. |

## Constants

| Name | Summary |
| --- | --- |
| `ANDROID_SDK_LEVEL` | Is the Android API level the module targets by default; the value of the `SDK_LEVEL` program parameter. |

## Procedures

| Name | Summary |
| --- | --- |
| `adb` | Runs `adb` with `command_args` and returns whether it exited with status 0. |
| `adb_install` | Installs the APK at `apk_path` with `adb install`; returns `true` on success. |
| `adb_push` | Copies `local_source` to `remote_destination` on the device with `adb push`. |
| `android_check_for_adb_and_select_device` | Picks the device that later `adb` calls target, at compile time. |
| `android_find_ndk_path` | Finds the Android NDK and returns `true` and its root folder, which the caller frees. |
| `android_generate_apk` | Builds the project at `project_path` with Gradle and returns `true` and the APK path. |
| `copy_android_libcpp` | Copies the NDK's `libc++_shared.so` for `cpu_target` into `output_dir`, creating the folder. |
| `generate_android_project` | Writes a Gradle project for `config` into `config.project_path`. |
| `get_android_project_jni_architecture_name` | Returns the Android ABI folder name for `cpu_target`: `x86_64` or `arm64-v8a`; any other CPU fails an assertion. |
| `get_android_target_triple` | Returns the Android target triple for `cpu`, and the same triple with `ANDROID_SDK_LEVEL` appended. |
| `get_ndk_paths` | Returns the NDK's root, LLVM toolchain and sysroot folders, found with `android_find_ndk_path`. |
| `Megabytes` | Returns `x` mebibytes in bytes. |
| `run_android_link_command` | Links the compiler's objects with the NDK's clang as a custom link step. |

---

Generated from [`stdlib/Android/Toolchain/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Android/Toolchain/module.jai) and its doc comments.
