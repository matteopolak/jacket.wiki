# Windows_Registry

> **API reference:** [Windows_Registry on the docs site](https://jacket.matteopolak.com/api/Windows_Registry) has every declaration with its signature, examples and source link.

The Windows registry functions and their constants are part of the `Windows` module, generated from `winreg.h`:
`RegOpenKeyExW`, `RegGetValueA`, `KEY_READ`, `RRF_RT_REG_SZ`, `HKEY_CURRENT_USER` and the rest. This module
declares nothing of its own, so a program that imports it beside `Windows` sees each name once.

```jai,no_run,only(windows)
#import "Windows";
#import "Windows_Registry";

size: u32 = 4;
major: u32;
RegGetValueA(HKEY_LOCAL_MACHINE, "SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion", "CurrentMajorVersionNumber", RRF_RT_REG_DWORD, null, *major, *size);
```

## Import

```jai
#import "Windows_Registry";
```

---

Generated from [`stdlib/Windows_Registry/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Windows_Registry/module.jai) and its doc comments. Fix the source, not this page.
