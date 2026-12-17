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

## Types

| Name | Summary |
| --- | --- |
| `anon_enum` | Constants used in GPU crash dump decoding functions. |
| `GFSDK_Aftermath_AccessType` | `GFSDK_Aftermath_AccessType` |
| `GFSDK_Aftermath_AccessType_1` | `GFSDK_Aftermath_AccessType` |
| `GFSDK_Aftermath_Client` | `GFSDK_Aftermath_Client` |
| `GFSDK_Aftermath_Client_1` | `GFSDK_Aftermath_Client` |
| `GFSDK_Aftermath_Context_Status` | `GFSDK_Aftermath_Context_Status` |
| `GFSDK_Aftermath_Context_Status_1` | `GFSDK_Aftermath_Context_Status` |
| `GFSDK_Aftermath_Context_Type` | `GFSDK_Aftermath_Context_Type` |
| `GFSDK_Aftermath_Context_Type_1` | `GFSDK_Aftermath_Context_Type` |
| `GFSDK_Aftermath_ContextData` | `GFSDK_Aftermath_ContextData` |
| `GFSDK_Aftermath_ContextHandle` | `GFSDK_Aftermath_ContextHandle` |
| `GFSDK_Aftermath_ContextHandle__` | `GFSDK_Aftermath_ContextHandle` |
| `GFSDK_Aftermath_CrashDump_Status` | `GFSDK_Aftermath_CrashDump_Status` |
| `GFSDK_Aftermath_CrashDump_Status_1` | `GFSDK_Aftermath_CrashDump_Status` |
| `GFSDK_Aftermath_Device_Status` | `GFSDK_Aftermath_Device_Status` |
| `GFSDK_Aftermath_Device_Status_1` | `GFSDK_Aftermath_Device_Status` |
| `GFSDK_Aftermath_Engine` | `GFSDK_Aftermath_Engine` |
| `GFSDK_Aftermath_Engine_1` | `GFSDK_Aftermath_Engine` |
| `GFSDK_Aftermath_EventMarkerDataOwnership` | `GFSDK_Aftermath_EventMarkerDataOwnership` |
| `GFSDK_Aftermath_EventMarkerDataOwnership_1` | `GFSDK_Aftermath_EventMarkerDataOwnership` |
| `GFSDK_Aftermath_FaultType` | `GFSDK_Aftermath_FaultType` |
| `GFSDK_Aftermath_FaultType_1` | `GFSDK_Aftermath_FaultType` |
| `GFSDK_Aftermath_FeatureFlags` | `GFSDK_Aftermath_FeatureFlags` |
| `GFSDK_Aftermath_FeatureFlags_1` | `GFSDK_Aftermath_FeatureFlags` |
| `GFSDK_Aftermath_GpuCrashDump_BaseInfo` | `GFSDK_Aftermath_GpuCrashDump_BaseInfo` |
| `GFSDK_Aftermath_GpuCrashDump_Decoder` | `GFSDK_Aftermath_GpuCrashDump_Decoder` |
| `GFSDK_Aftermath_GpuCrashDump_Decoder__` | `GFSDK_Aftermath_GpuCrashDump_Decoder` |
| `GFSDK_Aftermath_GpuCrashDump_DeviceInfo` | `GFSDK_Aftermath_GpuCrashDump_DeviceInfo` |
| `GFSDK_Aftermath_GpuCrashDump_Editor` | `GFSDK_Aftermath_GpuCrashDump_Editor` |
| `GFSDK_Aftermath_GpuCrashDump_Editor__` | `GFSDK_Aftermath_GpuCrashDump_Editor` |
| `GFSDK_Aftermath_GpuCrashDump_EventMarkerInfo` | `GFSDK_Aftermath_GpuCrashDump_EventMarkerInfo` |
| `GFSDK_Aftermath_GpuCrashDump_GpuInfo` | `GFSDK_Aftermath_GpuCrashDump_GpuInfo` |
| `GFSDK_Aftermath_GpuCrashDump_PageFaultInfo` | `GFSDK_Aftermath_GpuCrashDump_PageFaultInfo` |
| `GFSDK_Aftermath_GpuCrashDump_ShaderInfo` | `GFSDK_Aftermath_GpuCrashDump_ShaderInfo` |
| `GFSDK_Aftermath_GpuCrashDump_SystemInfo` | `GFSDK_Aftermath_GpuCrashDump_SystemInfo` |
| `GFSDK_Aftermath_GpuCrashDumpDecoderFlags` | `GFSDK_Aftermath_GpuCrashDumpDecoderFlags` |
| `GFSDK_Aftermath_GpuCrashDumpDecoderFlags_1` | `GFSDK_Aftermath_GpuCrashDumpDecoderFlags` |
| `GFSDK_Aftermath_GpuCrashDumpDescriptionKey` | `GFSDK_Aftermath_GpuCrashDumpDescriptionKey` |
| `GFSDK_Aftermath_GpuCrashDumpDescriptionKey_1` | `GFSDK_Aftermath_GpuCrashDumpDescriptionKey` |
| `GFSDK_Aftermath_GpuCrashDumpFeatureFlags` | `GFSDK_Aftermath_GpuCrashDumpFeatureFlags` |
| `GFSDK_Aftermath_GpuCrashDumpFeatureFlags_1` | `GFSDK_Aftermath_GpuCrashDumpFeatureFlags` |
| `GFSDK_Aftermath_GpuCrashDumpFormatterFlags` | `GFSDK_Aftermath_GpuCrashDumpFormatterFlags` |
| `GFSDK_Aftermath_GpuCrashDumpFormatterFlags_1` | `GFSDK_Aftermath_GpuCrashDumpFormatterFlags` |
| `GFSDK_Aftermath_GpuCrashDumpWatchedApiFlags` | `GFSDK_Aftermath_GpuCrashDumpWatchedApiFlags` |
| `GFSDK_Aftermath_GpuCrashDumpWatchedApiFlags_1` | `GFSDK_Aftermath_GpuCrashDumpWatchedApiFlags` |
| `GFSDK_Aftermath_GraphicsApi` | `GFSDK_Aftermath_GraphicsApi` |
| `GFSDK_Aftermath_GraphicsApi_1` | `GFSDK_Aftermath_GraphicsApi` |
| `GFSDK_Aftermath_PageFaultInformation` | `GFSDK_Aftermath_PageFaultInformation` |
| `GFSDK_Aftermath_ResourceDescriptor` | `GFSDK_Aftermath_ResourceDescriptor` |
| `GFSDK_Aftermath_ResourceResidency` | `GFSDK_Aftermath_ResourceResidency` |
| `GFSDK_Aftermath_ResourceResidency_1` | `GFSDK_Aftermath_ResourceResidency` |
| `GFSDK_Aftermath_Result` | `GFSDK_Aftermath_Result` |
| `GFSDK_Aftermath_Result_1` | `GFSDK_Aftermath_Result` |
| `GFSDK_Aftermath_ShaderBinaryHash` | `GFSDK_Aftermath_ShaderBinaryHash` |
| `GFSDK_Aftermath_ShaderDebugInfoIdentifier` | `GFSDK_Aftermath_ShaderDebugInfoIdentifier` |
| `GFSDK_Aftermath_ShaderDebugName` | `GFSDK_Aftermath_ShaderDebugName` |
| `GFSDK_Aftermath_ShaderType` | `GFSDK_Aftermath_ShaderType` |
| `GFSDK_Aftermath_ShaderType_1` | `GFSDK_Aftermath_ShaderType` |
| `GFSDK_Aftermath_SpirvCode` | `GFSDK_Aftermath_SpirvCode` |
| `GFSDK_Aftermath_Version` | `GFSDK_Aftermath_Version` |
| `GFSDK_Aftermath_Version_1` | `GFSDK_Aftermath_Version` |
| `PFN_GFSDK_Aftermath_AddGpuCrashDumpDescription` | `GFSDK_Aftermath_AddGpuCrashDumpDescription` |
| `PFN_GFSDK_Aftermath_GpuCrashDumpCb` | `GFSDK_Aftermath_GpuCrashDumpCb` |
| `PFN_GFSDK_Aftermath_GpuCrashDumpDescriptionCb` | `GFSDK_Aftermath_GpuCrashDumpDescriptionCb` |
| `PFN_GFSDK_Aftermath_ResolveMarker` | `PFN_GFSDK_Aftermath_ResolveMarker` |
| `PFN_GFSDK_Aftermath_ResolveMarkerCb` | `GFSDK_Aftermath_ResolveMarkerCb` |
| `PFN_GFSDK_Aftermath_SetData` | `GFSDK_Aftermath_SetData` |
| `PFN_GFSDK_Aftermath_ShaderDebugInfoCb` | `GFSDK_Aftermath_ShaderDebugInfoCb` |
| `PFN_GFSDK_Aftermath_ShaderDebugInfoLookupCb` | `GFSDK_Aftermath_ShaderDebugInfoLookupCb` |
| `PFN_GFSDK_Aftermath_ShaderLookupCb` | `GFSDK_Aftermath_ShaderLookupCb` |
| `PFN_GFSDK_Aftermath_ShaderSourceDebugInfoLookupCb` | `GFSDK_Aftermath_ShaderSourceDebugInfoLookupCb` |

## Procedures

| Name | Summary |
| --- | --- |
| `GFSDK_Aftermath_DisableGpuCrashDumps` | `GFSDK_Aftermath_DisableGpuCrashDumps` |
| `GFSDK_Aftermath_EnableGpuCrashDumps` | `GFSDK_Aftermath_EnableGpuCrashDumps` |
| `GFSDK_Aftermath_GetContextError` | `GFSDK_Aftermath_GetContextError` |
| `GFSDK_Aftermath_GetCrashDumpStatus` | `GFSDK_Aftermath_GetCrashDumpStatus` |
| `GFSDK_Aftermath_GetData` | `GFSDK_Aftermath_GetData` |
| `GFSDK_Aftermath_GetDeviceStatus` | `GFSDK_Aftermath_GetDeviceStatus` |
| `GFSDK_Aftermath_GetPageFaultInformation` | `GFSDK_Aftermath_GetPageFaultInformation` |
| `GFSDK_Aftermath_GetShaderDebugInfoIdentifier` | `GFSDK_Aftermath_GetShaderDebugInfoIdentifier` |
| `GFSDK_Aftermath_GetShaderHashForShaderInfo` | `GFSDK_Aftermath_GetShaderHashForShaderInfo` |
| `GFSDK_Aftermath_GpuCrashDump_CreateDecoder` | `GFSDK_Aftermath_GpuCrashDump_CreateDecoder` |
| `GFSDK_Aftermath_GpuCrashDump_CreateEditor` | `GFSDK_Aftermath_GpuCrashDump_CreateEditor` |
| `GFSDK_Aftermath_GpuCrashDump_DestroyDecoder` | `GFSDK_Aftermath_GpuCrashDump_DestroyDecoder` |
| `GFSDK_Aftermath_GpuCrashDump_DestroyEditor` | `GFSDK_Aftermath_GpuCrashDump_DestroyEditor` |
| `GFSDK_Aftermath_GpuCrashDump_GenerateJSON` | `GFSDK_Aftermath_GpuCrashDump_GenerateJSON` |
| `GFSDK_Aftermath_GpuCrashDump_GetActiveShadersInfo` | `GFSDK_Aftermath_GpuCrashDump_GetActiveShadersInfo` |
| `GFSDK_Aftermath_GpuCrashDump_GetActiveShadersInfoCount` | `GFSDK_Aftermath_GpuCrashDump_GetActiveShadersInfoCount` |
| `GFSDK_Aftermath_GpuCrashDump_GetBaseInfo` | `GFSDK_Aftermath_GpuCrashDump_GetBaseInfo` |
| `GFSDK_Aftermath_GpuCrashDump_GetDescription` | `GFSDK_Aftermath_GpuCrashDump_GetDescription` |
| `GFSDK_Aftermath_GpuCrashDump_GetDescriptionSize` | `GFSDK_Aftermath_GpuCrashDump_GetDescriptionSize` |
| `GFSDK_Aftermath_GpuCrashDump_GetDeviceInfo` | `GFSDK_Aftermath_GpuCrashDump_GetDeviceInfo` |
| `GFSDK_Aftermath_GpuCrashDump_GetEventMarkersInfo` | `GFSDK_Aftermath_GpuCrashDump_GetEventMarkersInfo` |
| `GFSDK_Aftermath_GpuCrashDump_GetEventMarkersInfoCount` | `GFSDK_Aftermath_GpuCrashDump_GetEventMarkersInfoCount` |
| `GFSDK_Aftermath_GpuCrashDump_GetGpuInfo` | `GFSDK_Aftermath_GpuCrashDump_GetGpuInfo` |
| `GFSDK_Aftermath_GpuCrashDump_GetGpuInfoCount` | `GFSDK_Aftermath_GpuCrashDump_GetGpuInfoCount` |
| `GFSDK_Aftermath_GpuCrashDump_GetJSON` | `GFSDK_Aftermath_GpuCrashDump_GetJSON` |
| `GFSDK_Aftermath_GpuCrashDump_GetPageFaultInfo` | `GFSDK_Aftermath_GpuCrashDump_GetPageFaultInfo` |
| `GFSDK_Aftermath_GpuCrashDump_GetPageFaultResourceInfo` | `GFSDK_Aftermath_GpuCrashDump_GetPageFaultResourceInfo` |
| `GFSDK_Aftermath_GpuCrashDump_GetSystemInfo` | `GFSDK_Aftermath_GpuCrashDump_GetSystemInfo` |
| `GFSDK_Aftermath_GpuCrashDumpEditor_AddDescription` | `GFSDK_Aftermath_GpuCrashDumpEditor_AddDescription` |
| `GFSDK_Aftermath_GpuCrashDumpEditor_GetCrashDumpData` | `GFSDK_Aftermath_GpuCrashDumpEditor_GetCrashDumpData` |
| `GFSDK_Aftermath_GpuCrashDumpEditor_ResolveEventMarkers` | `GFSDK_Aftermath_GpuCrashDumpEditor_ResolveEventMarkers` |
| `GFSDK_Aftermath_ReleaseContextHandle` | `GFSDK_Aftermath_API` `GFSDK_Aftermath_ReleaseContextHandle` |
| `GFSDK_Aftermath_SetEventMarker` | `GFSDK_Aftermath_SetEventMarker` |

The docs site also lists 52 declarations that have no description.

---

Generated from [`stdlib/nvidia_aftermath/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/nvidia_aftermath/module.jai) and its doc comments.
