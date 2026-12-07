# linux_build

> **API reference:** [linux_build on the docs site](https://jacket.matteopolak.com/api/linux_build) has every declaration with its signature, examples and source link.

A build plugin that links Linux x86-64 executables from a Windows host. Enable it with `+linux_build`.

It sets the target to Linux with the X64 backend and a custom link step that runs `ld.lld.exe` from a Linux
cross toolchain. The toolchain root is the `LINUX_MULTIARCH_ROOT` environment variable, or
`C:/UnrealToolchains/v21_clang-15.0.1-centos7` when it is empty. The module does not compile on other hosts.

## Import

```jai
#import "linux_build";
```

## Procedures

| Name | Summary |
| --- | --- |
| `add_source` | Does nothing. |
| `before_intercept` | Sets the plugin's workspace to the Linux target with the X64 backend and a custom link command. |
| `get_plugin` | Allocates the plugin and returns it, or null if allocation fails. |

---

Generated from [`stdlib/linux_build/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/linux_build/module.jai) and its doc comments. Fix the source, not this page.
