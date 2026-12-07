# nvidia_aftermath

> **API reference:** [nvidia_aftermath on the docs site](https://jacket.matteopolak.com/api/nvidia_aftermath) has every declaration with its signature, examples and source link.

Bindings to NVIDIA Nsight Aftermath, which collects GPU crash dumps from Direct3D 11, Direct3D 12 and Vulkan programs.

`GFSDK_Aftermath_EnableGpuCrashDumps` turns on crash-dump collection before the device is created, and
`GFSDK_Aftermath_DX12_Initialize` attaches it to a Direct3D 12 device. The Direct3D entry points exist on
Windows only; the Vulkan ones are on both systems. The Aftermath library has to be installed with the NVIDIA SDK.

## Import

```jai
#import "nvidia_aftermath";
```

The docs site also lists 156 declarations that have no description.

---

Generated from [`stdlib/nvidia_aftermath/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/nvidia_aftermath/module.jai) and its doc comments. Fix the source, not this page.
