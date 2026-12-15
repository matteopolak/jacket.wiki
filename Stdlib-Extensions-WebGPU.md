# Extensions/WebGPU

> **API reference:** [Extensions/WebGPU on the docs site](https://jacket.matteopolak.com/api/Extensions/WebGPU) has every declaration with its signature, examples and source link.

WebGPU through the standard C API (`webgpu.h`). Natively the calls go to wgpu-native; in the browser
playground they go to the page's WebGPU. The declarations in `generated.jai` come from the webgpu-headers
project (BSD 3-Clause, `LICENSE-webgpu-headers` in this folder).

The `wgpu*` procedures and `WGPU*` types are the C API as is. The module adds what that API leaves to
the platform: `webgpu_request_adapter` and `webgpu_request_device` wait for the asynchronous
requests, `webgpu_create_surface` makes a surface for a window, `webgpu_surface_format` picks a format
for it, and `webgpu_present` shows a frame.

```jai,no_run
instance := wgpuCreateInstance(null);
adapter := webgpu_request_adapter(instance);
device := webgpu_request_device(instance, adapter);
queue := wgpuDeviceGetQueue(device);
```

## Import

```jai
#import "Extensions/WebGPU";
```

## Types

| Name | Summary |
| --- | --- |
| `WGPUAdapter` | defgroup Objects Objects |
| `WGPUAdapterInfo` | Default values can be set using @ref WGPU_ADAPTER_INFO_INIT as initializer. |
| `WGPUAdapterType` | defgroup Enumerations Enumerations |
| `WGPUBindGroupDescriptor` | Default values can be set using @ref WGPU_BIND_GROUP_DESCRIPTOR_INIT as initializer. |
| `WGPUBindGroupEntry` | Default values can be set using @ref WGPU_BIND_GROUP_ENTRY_INIT as initializer. |
| `WGPUBindGroupLayoutDescriptor` | Default values can be set using @ref WGPU_BIND_GROUP_LAYOUT_DESCRIPTOR_INIT as initializer. |
| `WGPUBindGroupLayoutEntry` | Default values can be set using @ref WGPU_BIND_GROUP_LAYOUT_ENTRY_INIT as initializer. |
| `WGPUBlendComponent` | Default values can be set using @ref WGPU_BLEND_COMPONENT_INIT as initializer. |
| `WGPUBlendState` | Default values can be set using @ref WGPU_BLEND_STATE_INIT as initializer. |
| `WGPUBufferBindingLayout` | Default values can be set using @ref WGPU_BUFFER_BINDING_LAYOUT_INIT as initializer. |
| `WGPUBufferDescriptor` | Default values can be set using @ref WGPU_BUFFER_DESCRIPTOR_INIT as initializer. |
| `WGPUBufferMapCallback` | See also @ref CallbackError. |
| `WGPUBufferMapCallbackInfo` | defgroup CallbackInfoStructs Callback Info Structs |
| `WGPUBufferUsage` | For reserved non-standard bitflag values, see @ref BitflagRegistry. |
| `WGPUCallbackMode` | The callback mode controls how a callback for an asynchronous operation may be fired. |
| `WGPUChainedStruct` | } |
| `WGPUColor` | An RGBA color. |
| `WGPUColorTargetState` | Default values can be set using @ref WGPU_COLOR_TARGET_STATE_INIT as initializer. |
| `WGPUColorWriteMask` | For reserved non-standard bitflag values, see @ref BitflagRegistry. |
| `WGPUCommandBufferDescriptor` | Default values can be set using @ref WGPU_COMMAND_BUFFER_DESCRIPTOR_INIT as initializer. |
| `WGPUCommandEncoderDescriptor` | Default values can be set using @ref WGPU_COMMAND_ENCODER_DESCRIPTOR_INIT as initializer. |
| `WGPUCompatibilityModeLimits` | Note: While Compatibility Mode is optional to implement, this extension struct is required to be supported (for both queries and requests) and behave as defined in the WebGPU spec. |
| `WGPUCompilationInfo` | This is an @ref ImplementationAllocatedStructChain root. |
| `WGPUCompilationInfoCallback` | See also @ref CallbackError. |
| `WGPUCompilationMessage` | This is an @ref ImplementationAllocatedStructChain root. |
| `WGPUCompositeAlphaMode` | Describes how frames are composited with other contents on the screen when @ref wgpuSurfacePresent is called. |
| `WGPUComputePassDescriptor` | Default values can be set using @ref WGPU_COMPUTE_PASS_DESCRIPTOR_INIT as initializer. |
| `WGPUComputePipelineDescriptor` | Default values can be set using @ref WGPU_COMPUTE_PIPELINE_DESCRIPTOR_INIT as initializer. |
| `WGPUComputeState` | Default values can be set using @ref WGPU_COMPUTE_STATE_INIT as initializer. |
| `WGPUConstantEntry` | Default values can be set using @ref WGPU_CONSTANT_ENTRY_INIT as initializer. |
| `WGPUCreateComputePipelineAsyncCallback` | See also @ref CallbackError. |
| `WGPUCreateRenderPipelineAsyncCallback` | See also @ref CallbackError. |
| `WGPUDepthStencilState` | Default values can be set using @ref WGPU_DEPTH_STENCIL_STATE_INIT as initializer. |
| `WGPUDevice` | TODO |
| `WGPUDeviceDescriptor` | Default values can be set using @ref WGPU_DEVICE_DESCRIPTOR_INIT as initializer. |
| `WGPUDeviceLostCallback` | See also @ref CallbackError. |
| `WGPUExtent3D` | Default values can be set using @ref WGPU_EXTENT_3D_INIT as initializer. |
| `WGPUExternalTexture` | A sampleable 2D texture that may perform 0-copy YUV sampling internally. |
| `WGPUExternalTextureBindingEntry` | Chained in an @ref WGPUBindGroupEntry to set it to an @ref WGPUExternalTexture. |
| `WGPUExternalTextureBindingLayout` | Chained in @ref WGPUBindGroupLayoutEntry to specify that the corresponding entries in an @ref WGPUBindGroup will contain an @ref WGPUExternalTexture. |
| `WGPUFeatureLevel` | See @ref WGPURequestAdapterOptions::featureLevel. |
| `WGPUFragmentState` | Default values can be set using @ref WGPU_FRAGMENT_STATE_INIT as initializer. |
| `WGPUFuture` | Opaque handle to an asynchronous operation. |
| `WGPUFutureWaitInfo` | Struct holding a future to wait on, and a `completed` boolean flag. |
| `WGPUInstanceDescriptor` | Default values can be set using @ref WGPU_INSTANCE_DESCRIPTOR_INIT as initializer. |
| `WGPUInstanceLimits` | Default values can be set using @ref WGPU_INSTANCE_LIMITS_INIT as initializer. |
| `WGPULimits` | Default values can be set using @ref WGPU_LIMITS_INIT as initializer. |
| `WGPUMapMode` | For reserved non-standard bitflag values, see @ref BitflagRegistry. |
| `WGPUMultisampleState` | Default values can be set using @ref WGPU_MULTISAMPLE_STATE_INIT as initializer. |
| `WGPUOrigin3D` | Default values can be set using @ref WGPU_ORIGIN_3D_INIT as initializer. |
| `WGPUPassTimestampWrites` | Default values can be set using @ref WGPU_PASS_TIMESTAMP_WRITES_INIT as initializer. |
| `WGPUPipelineLayoutDescriptor` | Default values can be set using @ref WGPU_PIPELINE_LAYOUT_DESCRIPTOR_INIT as initializer. |
| `WGPUPopErrorScopeCallback` | See also @ref CallbackError. |
| `WGPUPresentMode` | Describes when and in which order frames are presented on the screen when @ref wgpuSurfacePresent is called. |
| `WGPUPrimitiveState` | Default values can be set using @ref WGPU_PRIMITIVE_STATE_INIT as initializer. |
| `WGPUProc` | } |
| `WGPUProcAdapterAddRef` | Proc pointer type for @ref wgpuAdapterAddRef: > @copydoc wgpuAdapterAddRef |
| `WGPUProcAdapterGetFeatures` | Procs of Adapter |
| `WGPUProcAdapterGetInfo` | Proc pointer type for @ref wgpuAdapterGetInfo: > @copydoc wgpuAdapterGetInfo |
| `WGPUProcAdapterGetLimits` | Proc pointer type for @ref wgpuAdapterGetLimits: > @copydoc wgpuAdapterGetLimits |
| `WGPUProcAdapterHasFeature` | Proc pointer type for @ref wgpuAdapterHasFeature: > @copydoc wgpuAdapterHasFeature |
| `WGPUProcAdapterInfoFreeMembers` | Procs of AdapterInfo |
| `WGPUProcAdapterRelease` | Proc pointer type for @ref wgpuAdapterRelease: > @copydoc wgpuAdapterRelease |
| `WGPUProcAdapterRequestDevice` | Proc pointer type for @ref wgpuAdapterRequestDevice: > @copydoc wgpuAdapterRequestDevice |
| `WGPUProcBindGroupAddRef` | Proc pointer type for @ref wgpuBindGroupAddRef: > @copydoc wgpuBindGroupAddRef |
| `WGPUProcBindGroupLayoutAddRef` | Proc pointer type for @ref wgpuBindGroupLayoutAddRef: > @copydoc wgpuBindGroupLayoutAddRef |
| `WGPUProcBindGroupLayoutRelease` | Proc pointer type for @ref wgpuBindGroupLayoutRelease: > @copydoc wgpuBindGroupLayoutRelease |
| `WGPUProcBindGroupLayoutSetLabel` | Procs of BindGroupLayout |
| `WGPUProcBindGroupRelease` | Proc pointer type for @ref wgpuBindGroupRelease: > @copydoc wgpuBindGroupRelease |
| `WGPUProcBindGroupSetLabel` | Procs of BindGroup |
| `WGPUProcBufferAddRef` | Proc pointer type for @ref wgpuBufferAddRef: > @copydoc wgpuBufferAddRef |
| `WGPUProcBufferDestroy` | Procs of Buffer |
| `WGPUProcBufferGetConstMappedRange` | Proc pointer type for @ref wgpuBufferGetConstMappedRange: > @copydoc wgpuBufferGetConstMappedRange |
| `WGPUProcBufferGetMappedRange` | Proc pointer type for @ref wgpuBufferGetMappedRange: > @copydoc wgpuBufferGetMappedRange |
| `WGPUProcBufferGetMapState` | Proc pointer type for @ref wgpuBufferGetMapState: > @copydoc wgpuBufferGetMapState |
| `WGPUProcBufferGetSize` | Proc pointer type for @ref wgpuBufferGetSize: > @copydoc wgpuBufferGetSize |
| `WGPUProcBufferGetUsage` | Proc pointer type for @ref wgpuBufferGetUsage: > @copydoc wgpuBufferGetUsage |
| `WGPUProcBufferMapAsync` | Proc pointer type for @ref wgpuBufferMapAsync: > @copydoc wgpuBufferMapAsync |
| `WGPUProcBufferReadMappedRange` | Proc pointer type for @ref wgpuBufferReadMappedRange: > @copydoc wgpuBufferReadMappedRange |
| `WGPUProcBufferRelease` | Proc pointer type for @ref wgpuBufferRelease: > @copydoc wgpuBufferRelease |
| `WGPUProcBufferSetLabel` | Proc pointer type for @ref wgpuBufferSetLabel: > @copydoc wgpuBufferSetLabel |
| `WGPUProcBufferUnmap` | Proc pointer type for @ref wgpuBufferUnmap: > @copydoc wgpuBufferUnmap |
| `WGPUProcBufferWriteMappedRange` | Proc pointer type for @ref wgpuBufferWriteMappedRange: > @copydoc wgpuBufferWriteMappedRange |
| `WGPUProcCommandBufferAddRef` | Proc pointer type for @ref wgpuCommandBufferAddRef: > @copydoc wgpuCommandBufferAddRef |
| `WGPUProcCommandBufferRelease` | Proc pointer type for @ref wgpuCommandBufferRelease: > @copydoc wgpuCommandBufferRelease |
| `WGPUProcCommandBufferSetLabel` | Procs of CommandBuffer |
| `WGPUProcCommandEncoderAddRef` | Proc pointer type for @ref wgpuCommandEncoderAddRef: > @copydoc wgpuCommandEncoderAddRef |
| `WGPUProcCommandEncoderBeginComputePass` | Procs of CommandEncoder |
| `WGPUProcCommandEncoderBeginRenderPass` | Proc pointer type for @ref wgpuCommandEncoderBeginRenderPass: > @copydoc wgpuCommandEncoderBeginRenderPass |
| `WGPUProcCommandEncoderClearBuffer` | Proc pointer type for @ref wgpuCommandEncoderClearBuffer: > @copydoc wgpuCommandEncoderClearBuffer |
| `WGPUProcCommandEncoderCopyBufferToBuffer` | Proc pointer type for @ref wgpuCommandEncoderCopyBufferToBuffer: > @copydoc wgpuCommandEncoderCopyBufferToBuffer |
| `WGPUProcCommandEncoderCopyBufferToTexture` | Proc pointer type for @ref wgpuCommandEncoderCopyBufferToTexture: > @copydoc wgpuCommandEncoderCopyBufferToTexture |
| `WGPUProcCommandEncoderCopyTextureToBuffer` | Proc pointer type for @ref wgpuCommandEncoderCopyTextureToBuffer: > @copydoc wgpuCommandEncoderCopyTextureToBuffer |
| `WGPUProcCommandEncoderCopyTextureToTexture` | Proc pointer type for @ref wgpuCommandEncoderCopyTextureToTexture: > @copydoc wgpuCommandEncoderCopyTextureToTexture |
| `WGPUProcCommandEncoderFinish` | Proc pointer type for @ref wgpuCommandEncoderFinish: > @copydoc wgpuCommandEncoderFinish |
| `WGPUProcCommandEncoderInsertDebugMarker` | Proc pointer type for @ref wgpuCommandEncoderInsertDebugMarker: > @copydoc wgpuCommandEncoderInsertDebugMarker |
| `WGPUProcCommandEncoderPopDebugGroup` | Proc pointer type for @ref wgpuCommandEncoderPopDebugGroup: > @copydoc wgpuCommandEncoderPopDebugGroup |
| `WGPUProcCommandEncoderPushDebugGroup` | Proc pointer type for @ref wgpuCommandEncoderPushDebugGroup: > @copydoc wgpuCommandEncoderPushDebugGroup |
| `WGPUProcCommandEncoderRelease` | Proc pointer type for @ref wgpuCommandEncoderRelease: > @copydoc wgpuCommandEncoderRelease |
| `WGPUProcCommandEncoderResolveQuerySet` | Proc pointer type for @ref wgpuCommandEncoderResolveQuerySet: > @copydoc wgpuCommandEncoderResolveQuerySet |
| `WGPUProcCommandEncoderSetLabel` | Proc pointer type for @ref wgpuCommandEncoderSetLabel: > @copydoc wgpuCommandEncoderSetLabel |
| `WGPUProcCommandEncoderWriteTimestamp` | Proc pointer type for @ref wgpuCommandEncoderWriteTimestamp: > @copydoc wgpuCommandEncoderWriteTimestamp |
| `WGPUProcComputePassEncoderAddRef` | Proc pointer type for @ref wgpuComputePassEncoderAddRef: > @copydoc wgpuComputePassEncoderAddRef |
| `WGPUProcComputePassEncoderDispatchWorkgroups` | Procs of ComputePassEncoder |
| `WGPUProcComputePassEncoderDispatchWorkgroupsIndirect` | Proc pointer type for @ref wgpuComputePassEncoderDispatchWorkgroupsIndirect: > @copydoc wgpuComputePassEncoderDispatchWorkgroupsIndirect |
| `WGPUProcComputePassEncoderEnd` | Proc pointer type for @ref wgpuComputePassEncoderEnd: > @copydoc wgpuComputePassEncoderEnd |
| `WGPUProcComputePassEncoderInsertDebugMarker` | Proc pointer type for @ref wgpuComputePassEncoderInsertDebugMarker: > @copydoc wgpuComputePassEncoderInsertDebugMarker |
| `WGPUProcComputePassEncoderPopDebugGroup` | Proc pointer type for @ref wgpuComputePassEncoderPopDebugGroup: > @copydoc wgpuComputePassEncoderPopDebugGroup |
| `WGPUProcComputePassEncoderPushDebugGroup` | Proc pointer type for @ref wgpuComputePassEncoderPushDebugGroup: > @copydoc wgpuComputePassEncoderPushDebugGroup |
| `WGPUProcComputePassEncoderRelease` | Proc pointer type for @ref wgpuComputePassEncoderRelease: > @copydoc wgpuComputePassEncoderRelease |
| `WGPUProcComputePassEncoderSetBindGroup` | Proc pointer type for @ref wgpuComputePassEncoderSetBindGroup: > @copydoc wgpuComputePassEncoderSetBindGroup |
| `WGPUProcComputePassEncoderSetImmediates` | Proc pointer type for @ref wgpuComputePassEncoderSetImmediates: > @copydoc wgpuComputePassEncoderSetImmediates |
| `WGPUProcComputePassEncoderSetLabel` | Proc pointer type for @ref wgpuComputePassEncoderSetLabel: > @copydoc wgpuComputePassEncoderSetLabel |
| `WGPUProcComputePassEncoderSetPipeline` | Proc pointer type for @ref wgpuComputePassEncoderSetPipeline: > @copydoc wgpuComputePassEncoderSetPipeline |
| `WGPUProcComputePipelineAddRef` | Proc pointer type for @ref wgpuComputePipelineAddRef: > @copydoc wgpuComputePipelineAddRef |
| `WGPUProcComputePipelineGetBindGroupLayout` | Procs of ComputePipeline |
| `WGPUProcComputePipelineRelease` | Proc pointer type for @ref wgpuComputePipelineRelease: > @copydoc wgpuComputePipelineRelease |
| `WGPUProcComputePipelineSetLabel` | Proc pointer type for @ref wgpuComputePipelineSetLabel: > @copydoc wgpuComputePipelineSetLabel |
| `WGPUProcCreateInstance` | Global procs |
| `WGPUProcDeviceAddRef` | Proc pointer type for @ref wgpuDeviceAddRef: > @copydoc wgpuDeviceAddRef |
| `WGPUProcDeviceCreateBindGroup` | Procs of Device |
| `WGPUProcDeviceCreateBindGroupLayout` | Proc pointer type for @ref wgpuDeviceCreateBindGroupLayout: > @copydoc wgpuDeviceCreateBindGroupLayout |
| `WGPUProcDeviceCreateBuffer` | Proc pointer type for @ref wgpuDeviceCreateBuffer: > @copydoc wgpuDeviceCreateBuffer |
| `WGPUProcDeviceCreateCommandEncoder` | Proc pointer type for @ref wgpuDeviceCreateCommandEncoder: > @copydoc wgpuDeviceCreateCommandEncoder |
| `WGPUProcDeviceCreateComputePipeline` | Proc pointer type for @ref wgpuDeviceCreateComputePipeline: > @copydoc wgpuDeviceCreateComputePipeline |
| `WGPUProcDeviceCreateComputePipelineAsync` | Proc pointer type for @ref wgpuDeviceCreateComputePipelineAsync: > @copydoc wgpuDeviceCreateComputePipelineAsync |
| `WGPUProcDeviceCreatePipelineLayout` | Proc pointer type for @ref wgpuDeviceCreatePipelineLayout: > @copydoc wgpuDeviceCreatePipelineLayout |
| `WGPUProcDeviceCreateQuerySet` | Proc pointer type for @ref wgpuDeviceCreateQuerySet: > @copydoc wgpuDeviceCreateQuerySet |
| `WGPUProcDeviceCreateRenderBundleEncoder` | Proc pointer type for @ref wgpuDeviceCreateRenderBundleEncoder: > @copydoc wgpuDeviceCreateRenderBundleEncoder |
| `WGPUProcDeviceCreateRenderPipeline` | Proc pointer type for @ref wgpuDeviceCreateRenderPipeline: > @copydoc wgpuDeviceCreateRenderPipeline |
| `WGPUProcDeviceCreateRenderPipelineAsync` | Proc pointer type for @ref wgpuDeviceCreateRenderPipelineAsync: > @copydoc wgpuDeviceCreateRenderPipelineAsync |
| `WGPUProcDeviceCreateSampler` | Proc pointer type for @ref wgpuDeviceCreateSampler: > @copydoc wgpuDeviceCreateSampler |
| `WGPUProcDeviceCreateShaderModule` | Proc pointer type for @ref wgpuDeviceCreateShaderModule: > @copydoc wgpuDeviceCreateShaderModule |
| `WGPUProcDeviceCreateTexture` | Proc pointer type for @ref wgpuDeviceCreateTexture: > @copydoc wgpuDeviceCreateTexture |
| `WGPUProcDeviceDestroy` | Proc pointer type for @ref wgpuDeviceDestroy: > @copydoc wgpuDeviceDestroy |
| `WGPUProcDeviceGetAdapterInfo` | Proc pointer type for @ref wgpuDeviceGetAdapterInfo: > @copydoc wgpuDeviceGetAdapterInfo |
| `WGPUProcDeviceGetFeatures` | Proc pointer type for @ref wgpuDeviceGetFeatures: > @copydoc wgpuDeviceGetFeatures |
| `WGPUProcDeviceGetLimits` | Proc pointer type for @ref wgpuDeviceGetLimits: > @copydoc wgpuDeviceGetLimits |
| `WGPUProcDeviceGetLostFuture` | Proc pointer type for @ref wgpuDeviceGetLostFuture: > @copydoc wgpuDeviceGetLostFuture |
| `WGPUProcDeviceGetQueue` | Proc pointer type for @ref wgpuDeviceGetQueue: > @copydoc wgpuDeviceGetQueue |
| `WGPUProcDeviceHasFeature` | Proc pointer type for @ref wgpuDeviceHasFeature: > @copydoc wgpuDeviceHasFeature |
| `WGPUProcDevicePopErrorScope` | Proc pointer type for @ref wgpuDevicePopErrorScope: > @copydoc wgpuDevicePopErrorScope |
| `WGPUProcDevicePushErrorScope` | Proc pointer type for @ref wgpuDevicePushErrorScope: > @copydoc wgpuDevicePushErrorScope |
| `WGPUProcDeviceRelease` | Proc pointer type for @ref wgpuDeviceRelease: > @copydoc wgpuDeviceRelease |
| `WGPUProcDeviceSetLabel` | Proc pointer type for @ref wgpuDeviceSetLabel: > @copydoc wgpuDeviceSetLabel |
| `WGPUProcExternalTextureAddRef` | Proc pointer type for @ref wgpuExternalTextureAddRef: > @copydoc wgpuExternalTextureAddRef |
| `WGPUProcExternalTextureRelease` | Proc pointer type for @ref wgpuExternalTextureRelease: > @copydoc wgpuExternalTextureRelease |
| `WGPUProcExternalTextureSetLabel` | Procs of ExternalTexture |
| `WGPUProcGetInstanceFeatures` | Proc pointer type for @ref wgpuGetInstanceFeatures: > @copydoc wgpuGetInstanceFeatures |
| `WGPUProcGetInstanceLimits` | Proc pointer type for @ref wgpuGetInstanceLimits: > @copydoc wgpuGetInstanceLimits |
| `WGPUProcGetProcAddress` | Proc pointer type for @ref wgpuGetProcAddress: > @copydoc wgpuGetProcAddress |
| `WGPUProcHasInstanceFeature` | Proc pointer type for @ref wgpuHasInstanceFeature: > @copydoc wgpuHasInstanceFeature |
| `WGPUProcInstanceAddRef` | Proc pointer type for @ref wgpuInstanceAddRef: > @copydoc wgpuInstanceAddRef |
| `WGPUProcInstanceCreateSurface` | Procs of Instance |
| `WGPUProcInstanceGetWGSLLanguageFeatures` | Proc pointer type for @ref wgpuInstanceGetWGSLLanguageFeatures: > @copydoc wgpuInstanceGetWGSLLanguageFeatures |
| `WGPUProcInstanceHasWGSLLanguageFeature` | Proc pointer type for @ref wgpuInstanceHasWGSLLanguageFeature: > @copydoc wgpuInstanceHasWGSLLanguageFeature |
| `WGPUProcInstanceProcessEvents` | Proc pointer type for @ref wgpuInstanceProcessEvents: > @copydoc wgpuInstanceProcessEvents |
| `WGPUProcInstanceRelease` | Proc pointer type for @ref wgpuInstanceRelease: > @copydoc wgpuInstanceRelease |
| `WGPUProcInstanceRequestAdapter` | Proc pointer type for @ref wgpuInstanceRequestAdapter: > @copydoc wgpuInstanceRequestAdapter |
| `WGPUProcInstanceWaitAny` | Proc pointer type for @ref wgpuInstanceWaitAny: > @copydoc wgpuInstanceWaitAny |
| `WGPUProcPipelineLayoutAddRef` | Proc pointer type for @ref wgpuPipelineLayoutAddRef: > @copydoc wgpuPipelineLayoutAddRef |
| `WGPUProcPipelineLayoutRelease` | Proc pointer type for @ref wgpuPipelineLayoutRelease: > @copydoc wgpuPipelineLayoutRelease |
| `WGPUProcPipelineLayoutSetLabel` | Procs of PipelineLayout |
| `WGPUProcQuerySetAddRef` | Proc pointer type for @ref wgpuQuerySetAddRef: > @copydoc wgpuQuerySetAddRef |
| `WGPUProcQuerySetDestroy` | Procs of QuerySet |
| `WGPUProcQuerySetGetCount` | Proc pointer type for @ref wgpuQuerySetGetCount: > @copydoc wgpuQuerySetGetCount |
| `WGPUProcQuerySetGetType` | Proc pointer type for @ref wgpuQuerySetGetType: > @copydoc wgpuQuerySetGetType |
| `WGPUProcQuerySetRelease` | Proc pointer type for @ref wgpuQuerySetRelease: > @copydoc wgpuQuerySetRelease |
| `WGPUProcQuerySetSetLabel` | Proc pointer type for @ref wgpuQuerySetSetLabel: > @copydoc wgpuQuerySetSetLabel |
| `WGPUProcQueueAddRef` | Proc pointer type for @ref wgpuQueueAddRef: > @copydoc wgpuQueueAddRef |
| `WGPUProcQueueOnSubmittedWorkDone` | Procs of Queue |
| `WGPUProcQueueRelease` | Proc pointer type for @ref wgpuQueueRelease: > @copydoc wgpuQueueRelease |
| `WGPUProcQueueSetLabel` | Proc pointer type for @ref wgpuQueueSetLabel: > @copydoc wgpuQueueSetLabel |
| `WGPUProcQueueSubmit` | Proc pointer type for @ref wgpuQueueSubmit: > @copydoc wgpuQueueSubmit |
| `WGPUProcQueueWriteBuffer` | Proc pointer type for @ref wgpuQueueWriteBuffer: > @copydoc wgpuQueueWriteBuffer |
| `WGPUProcQueueWriteTexture` | Proc pointer type for @ref wgpuQueueWriteTexture: > @copydoc wgpuQueueWriteTexture |
| `WGPUProcRenderBundleAddRef` | Proc pointer type for @ref wgpuRenderBundleAddRef: > @copydoc wgpuRenderBundleAddRef |
| `WGPUProcRenderBundleEncoderAddRef` | Proc pointer type for @ref wgpuRenderBundleEncoderAddRef: > @copydoc wgpuRenderBundleEncoderAddRef |
| `WGPUProcRenderBundleEncoderDraw` | Procs of RenderBundleEncoder |
| `WGPUProcRenderBundleEncoderDrawIndexed` | Proc pointer type for @ref wgpuRenderBundleEncoderDrawIndexed: > @copydoc wgpuRenderBundleEncoderDrawIndexed |
| `WGPUProcRenderBundleEncoderDrawIndexedIndirect` | Proc pointer type for @ref wgpuRenderBundleEncoderDrawIndexedIndirect: > @copydoc wgpuRenderBundleEncoderDrawIndexedIndirect |
| `WGPUProcRenderBundleEncoderDrawIndirect` | Proc pointer type for @ref wgpuRenderBundleEncoderDrawIndirect: > @copydoc wgpuRenderBundleEncoderDrawIndirect |
| `WGPUProcRenderBundleEncoderFinish` | Proc pointer type for @ref wgpuRenderBundleEncoderFinish: > @copydoc wgpuRenderBundleEncoderFinish |
| `WGPUProcRenderBundleEncoderInsertDebugMarker` | Proc pointer type for @ref wgpuRenderBundleEncoderInsertDebugMarker: > @copydoc wgpuRenderBundleEncoderInsertDebugMarker |
| `WGPUProcRenderBundleEncoderPopDebugGroup` | Proc pointer type for @ref wgpuRenderBundleEncoderPopDebugGroup: > @copydoc wgpuRenderBundleEncoderPopDebugGroup |
| `WGPUProcRenderBundleEncoderPushDebugGroup` | Proc pointer type for @ref wgpuRenderBundleEncoderPushDebugGroup: > @copydoc wgpuRenderBundleEncoderPushDebugGroup |
| `WGPUProcRenderBundleEncoderRelease` | Proc pointer type for @ref wgpuRenderBundleEncoderRelease: > @copydoc wgpuRenderBundleEncoderRelease |
| `WGPUProcRenderBundleEncoderSetBindGroup` | Proc pointer type for @ref wgpuRenderBundleEncoderSetBindGroup: > @copydoc wgpuRenderBundleEncoderSetBindGroup |
| `WGPUProcRenderBundleEncoderSetImmediates` | Proc pointer type for @ref wgpuRenderBundleEncoderSetImmediates: > @copydoc wgpuRenderBundleEncoderSetImmediates |
| `WGPUProcRenderBundleEncoderSetIndexBuffer` | Proc pointer type for @ref wgpuRenderBundleEncoderSetIndexBuffer: > @copydoc wgpuRenderBundleEncoderSetIndexBuffer |
| `WGPUProcRenderBundleEncoderSetLabel` | Proc pointer type for @ref wgpuRenderBundleEncoderSetLabel: > @copydoc wgpuRenderBundleEncoderSetLabel |
| `WGPUProcRenderBundleEncoderSetPipeline` | Proc pointer type for @ref wgpuRenderBundleEncoderSetPipeline: > @copydoc wgpuRenderBundleEncoderSetPipeline |
| `WGPUProcRenderBundleEncoderSetVertexBuffer` | Proc pointer type for @ref wgpuRenderBundleEncoderSetVertexBuffer: > @copydoc wgpuRenderBundleEncoderSetVertexBuffer |
| `WGPUProcRenderBundleRelease` | Proc pointer type for @ref wgpuRenderBundleRelease: > @copydoc wgpuRenderBundleRelease |
| `WGPUProcRenderBundleSetLabel` | Procs of RenderBundle |
| `WGPUProcRenderPassEncoderAddRef` | Proc pointer type for @ref wgpuRenderPassEncoderAddRef: > @copydoc wgpuRenderPassEncoderAddRef |
| `WGPUProcRenderPassEncoderBeginOcclusionQuery` | Procs of RenderPassEncoder |
| `WGPUProcRenderPassEncoderDraw` | Proc pointer type for @ref wgpuRenderPassEncoderDraw: > @copydoc wgpuRenderPassEncoderDraw |
| `WGPUProcRenderPassEncoderDrawIndexed` | Proc pointer type for @ref wgpuRenderPassEncoderDrawIndexed: > @copydoc wgpuRenderPassEncoderDrawIndexed |
| `WGPUProcRenderPassEncoderDrawIndexedIndirect` | Proc pointer type for @ref wgpuRenderPassEncoderDrawIndexedIndirect: > @copydoc wgpuRenderPassEncoderDrawIndexedIndirect |
| `WGPUProcRenderPassEncoderDrawIndirect` | Proc pointer type for @ref wgpuRenderPassEncoderDrawIndirect: > @copydoc wgpuRenderPassEncoderDrawIndirect |
| `WGPUProcRenderPassEncoderEnd` | Proc pointer type for @ref wgpuRenderPassEncoderEnd: > @copydoc wgpuRenderPassEncoderEnd |
| `WGPUProcRenderPassEncoderEndOcclusionQuery` | Proc pointer type for @ref wgpuRenderPassEncoderEndOcclusionQuery: > @copydoc wgpuRenderPassEncoderEndOcclusionQuery |
| `WGPUProcRenderPassEncoderExecuteBundles` | Proc pointer type for @ref wgpuRenderPassEncoderExecuteBundles: > @copydoc wgpuRenderPassEncoderExecuteBundles |
| `WGPUProcRenderPassEncoderInsertDebugMarker` | Proc pointer type for @ref wgpuRenderPassEncoderInsertDebugMarker: > @copydoc wgpuRenderPassEncoderInsertDebugMarker |
| `WGPUProcRenderPassEncoderPopDebugGroup` | Proc pointer type for @ref wgpuRenderPassEncoderPopDebugGroup: > @copydoc wgpuRenderPassEncoderPopDebugGroup |
| `WGPUProcRenderPassEncoderPushDebugGroup` | Proc pointer type for @ref wgpuRenderPassEncoderPushDebugGroup: > @copydoc wgpuRenderPassEncoderPushDebugGroup |
| `WGPUProcRenderPassEncoderRelease` | Proc pointer type for @ref wgpuRenderPassEncoderRelease: > @copydoc wgpuRenderPassEncoderRelease |
| `WGPUProcRenderPassEncoderSetBindGroup` | Proc pointer type for @ref wgpuRenderPassEncoderSetBindGroup: > @copydoc wgpuRenderPassEncoderSetBindGroup |
| `WGPUProcRenderPassEncoderSetBlendConstant` | Proc pointer type for @ref wgpuRenderPassEncoderSetBlendConstant: > @copydoc wgpuRenderPassEncoderSetBlendConstant |
| `WGPUProcRenderPassEncoderSetImmediates` | Proc pointer type for @ref wgpuRenderPassEncoderSetImmediates: > @copydoc wgpuRenderPassEncoderSetImmediates |
| `WGPUProcRenderPassEncoderSetIndexBuffer` | Proc pointer type for @ref wgpuRenderPassEncoderSetIndexBuffer: > @copydoc wgpuRenderPassEncoderSetIndexBuffer |
| `WGPUProcRenderPassEncoderSetLabel` | Proc pointer type for @ref wgpuRenderPassEncoderSetLabel: > @copydoc wgpuRenderPassEncoderSetLabel |
| `WGPUProcRenderPassEncoderSetPipeline` | Proc pointer type for @ref wgpuRenderPassEncoderSetPipeline: > @copydoc wgpuRenderPassEncoderSetPipeline |
| `WGPUProcRenderPassEncoderSetScissorRect` | Proc pointer type for @ref wgpuRenderPassEncoderSetScissorRect: > @copydoc wgpuRenderPassEncoderSetScissorRect |
| `WGPUProcRenderPassEncoderSetStencilReference` | Proc pointer type for @ref wgpuRenderPassEncoderSetStencilReference: > @copydoc wgpuRenderPassEncoderSetStencilReference |
| `WGPUProcRenderPassEncoderSetVertexBuffer` | Proc pointer type for @ref wgpuRenderPassEncoderSetVertexBuffer: > @copydoc wgpuRenderPassEncoderSetVertexBuffer |
| `WGPUProcRenderPassEncoderSetViewport` | Proc pointer type for @ref wgpuRenderPassEncoderSetViewport: > @copydoc wgpuRenderPassEncoderSetViewport |
| `WGPUProcRenderPipelineAddRef` | Proc pointer type for @ref wgpuRenderPipelineAddRef: > @copydoc wgpuRenderPipelineAddRef |
| `WGPUProcRenderPipelineGetBindGroupLayout` | Procs of RenderPipeline |
| `WGPUProcRenderPipelineRelease` | Proc pointer type for @ref wgpuRenderPipelineRelease: > @copydoc wgpuRenderPipelineRelease |
| `WGPUProcRenderPipelineSetLabel` | Proc pointer type for @ref wgpuRenderPipelineSetLabel: > @copydoc wgpuRenderPipelineSetLabel |
| `WGPUProcSamplerAddRef` | Proc pointer type for @ref wgpuSamplerAddRef: > @copydoc wgpuSamplerAddRef |
| `WGPUProcSamplerRelease` | Proc pointer type for @ref wgpuSamplerRelease: > @copydoc wgpuSamplerRelease |
| `WGPUProcSamplerSetLabel` | Procs of Sampler |
| `WGPUProcShaderModuleAddRef` | Proc pointer type for @ref wgpuShaderModuleAddRef: > @copydoc wgpuShaderModuleAddRef |
| `WGPUProcShaderModuleGetCompilationInfo` | Procs of ShaderModule |
| `WGPUProcShaderModuleRelease` | Proc pointer type for @ref wgpuShaderModuleRelease: > @copydoc wgpuShaderModuleRelease |
| `WGPUProcShaderModuleSetLabel` | Proc pointer type for @ref wgpuShaderModuleSetLabel: > @copydoc wgpuShaderModuleSetLabel |
| `WGPUProcSupportedFeaturesFreeMembers` | Procs of SupportedFeatures |
| `WGPUProcSupportedInstanceFeaturesFreeMembers` | Procs of SupportedInstanceFeatures |
| `WGPUProcSupportedWGSLLanguageFeaturesFreeMembers` | Procs of SupportedWGSLLanguageFeatures |
| `WGPUProcSurfaceAddRef` | Proc pointer type for @ref wgpuSurfaceAddRef: > @copydoc wgpuSurfaceAddRef |
| `WGPUProcSurfaceCapabilitiesFreeMembers` | Procs of SurfaceCapabilities |
| `WGPUProcSurfaceConfigure` | Procs of Surface |
| `WGPUProcSurfaceGetCapabilities` | Proc pointer type for @ref wgpuSurfaceGetCapabilities: > @copydoc wgpuSurfaceGetCapabilities |
| `WGPUProcSurfaceGetCurrentTexture` | Proc pointer type for @ref wgpuSurfaceGetCurrentTexture: > @copydoc wgpuSurfaceGetCurrentTexture |
| `WGPUProcSurfacePresent` | Proc pointer type for @ref wgpuSurfacePresent: > @copydoc wgpuSurfacePresent |
| `WGPUProcSurfaceRelease` | Proc pointer type for @ref wgpuSurfaceRelease: > @copydoc wgpuSurfaceRelease |
| `WGPUProcSurfaceSetLabel` | Proc pointer type for @ref wgpuSurfaceSetLabel: > @copydoc wgpuSurfaceSetLabel |
| `WGPUProcSurfaceUnconfigure` | Proc pointer type for @ref wgpuSurfaceUnconfigure: > @copydoc wgpuSurfaceUnconfigure |
| `WGPUProcTextureAddRef` | Proc pointer type for @ref wgpuTextureAddRef: > @copydoc wgpuTextureAddRef |
| `WGPUProcTextureCreateView` | Procs of Texture |
| `WGPUProcTextureDestroy` | Proc pointer type for @ref wgpuTextureDestroy: > @copydoc wgpuTextureDestroy |
| `WGPUProcTextureGetDepthOrArrayLayers` | Proc pointer type for @ref wgpuTextureGetDepthOrArrayLayers: > @copydoc wgpuTextureGetDepthOrArrayLayers |
| `WGPUProcTextureGetDimension` | Proc pointer type for @ref wgpuTextureGetDimension: > @copydoc wgpuTextureGetDimension |
| `WGPUProcTextureGetFormat` | Proc pointer type for @ref wgpuTextureGetFormat: > @copydoc wgpuTextureGetFormat |
| `WGPUProcTextureGetHeight` | Proc pointer type for @ref wgpuTextureGetHeight: > @copydoc wgpuTextureGetHeight |
| `WGPUProcTextureGetMipLevelCount` | Proc pointer type for @ref wgpuTextureGetMipLevelCount: > @copydoc wgpuTextureGetMipLevelCount |
| `WGPUProcTextureGetSampleCount` | Proc pointer type for @ref wgpuTextureGetSampleCount: > @copydoc wgpuTextureGetSampleCount |
| `WGPUProcTextureGetTextureBindingViewDimension` | Proc pointer type for @ref wgpuTextureGetTextureBindingViewDimension: > @copydoc wgpuTextureGetTextureBindingViewDimension |
| `WGPUProcTextureGetUsage` | Proc pointer type for @ref wgpuTextureGetUsage: > @copydoc wgpuTextureGetUsage |
| `WGPUProcTextureGetWidth` | Proc pointer type for @ref wgpuTextureGetWidth: > @copydoc wgpuTextureGetWidth |
| `WGPUProcTextureRelease` | Proc pointer type for @ref wgpuTextureRelease: > @copydoc wgpuTextureRelease |
| `WGPUProcTextureSetLabel` | Proc pointer type for @ref wgpuTextureSetLabel: > @copydoc wgpuTextureSetLabel |
| `WGPUProcTextureViewAddRef` | Proc pointer type for @ref wgpuTextureViewAddRef: > @copydoc wgpuTextureViewAddRef |
| `WGPUProcTextureViewRelease` | Proc pointer type for @ref wgpuTextureViewRelease: > @copydoc wgpuTextureViewRelease |
| `WGPUProcTextureViewSetLabel` | Procs of TextureView |
| `WGPUQuerySetDescriptor` | Default values can be set using @ref WGPU_QUERY_SET_DESCRIPTOR_INIT as initializer. |
| `WGPUQueueDescriptor` | Default values can be set using @ref WGPU_QUEUE_DESCRIPTOR_INIT as initializer. |
| `WGPUQueueWorkDoneCallback` | See also @ref CallbackError. |
| `WGPURenderBundleDescriptor` | Default values can be set using @ref WGPU_RENDER_BUNDLE_DESCRIPTOR_INIT as initializer. |
| `WGPURenderBundleEncoderDescriptor` | Default values can be set using @ref WGPU_RENDER_BUNDLE_ENCODER_DESCRIPTOR_INIT as initializer. |
| `WGPURenderPassColorAttachment` | Default values can be set using @ref WGPU_RENDER_PASS_COLOR_ATTACHMENT_INIT as initializer. |
| `WGPURenderPassDepthStencilAttachment` | Default values can be set using @ref WGPU_RENDER_PASS_DEPTH_STENCIL_ATTACHMENT_INIT as initializer. |
| `WGPURenderPassDescriptor` | Default values can be set using @ref WGPU_RENDER_PASS_DESCRIPTOR_INIT as initializer. |
| `WGPURenderPassMaxDrawCount` | Default values can be set using @ref WGPU_RENDER_PASS_MAX_DRAW_COUNT_INIT as initializer. |
| `WGPURenderPipelineDescriptor` | Default values can be set using @ref WGPU_RENDER_PIPELINE_DESCRIPTOR_INIT as initializer. |
| `WGPURequestAdapterCallback` | See also @ref CallbackError. |
| `WGPURequestAdapterOptions` | Default values can be set using @ref WGPU_REQUEST_ADAPTER_OPTIONS_INIT as initializer. |
| `WGPURequestAdapterWebXROptions` | Extension providing requestAdapter options for implementations with WebXR interop (i.e. Wasm). |
| `WGPURequestDeviceCallback` | See also @ref CallbackError. |
| `WGPUSamplerBindingLayout` | Default values can be set using @ref WGPU_SAMPLER_BINDING_LAYOUT_INIT as initializer. |
| `WGPUSamplerDescriptor` | Default values can be set using @ref WGPU_SAMPLER_DESCRIPTOR_INIT as initializer. |
| `WGPUShaderModuleDescriptor` | Default values can be set using @ref WGPU_SHADER_MODULE_DESCRIPTOR_INIT as initializer. |
| `WGPUShaderSourceSPIRV` | Default values can be set using @ref WGPU_SHADER_SOURCE_SPIRV_INIT as initializer. |
| `WGPUShaderSourceWGSL` | Default values can be set using @ref WGPU_SHADER_SOURCE_WGSL_INIT as initializer. |
| `WGPUShaderStage` | For reserved non-standard bitflag values, see @ref BitflagRegistry. |
| `WGPUStatus` | Status code returned (synchronously) from many operations. |
| `WGPUStencilFaceState` | Default values can be set using @ref WGPU_STENCIL_FACE_STATE_INIT as initializer. |
| `WGPUStorageTextureBindingLayout` | Default values can be set using @ref WGPU_STORAGE_TEXTURE_BINDING_LAYOUT_INIT as initializer. |
| `WGPUStringView` | Nullable value defining a pointer+length view into a UTF-8 encoded string. |
| `WGPUSupportedFeatures` | Default values can be set using @ref WGPU_SUPPORTED_FEATURES_INIT as initializer. |
| `WGPUSupportedInstanceFeatures` | Default values can be set using @ref WGPU_SUPPORTED_INSTANCE_FEATURES_INIT as initializer. |
| `WGPUSupportedWGSLLanguageFeatures` | Default values can be set using @ref WGPU_SUPPORTED_WGSL_LANGUAGE_FEATURES_INIT as initializer. |
| `WGPUSurface` | An object used to continuously present image data to the user, see @ref Surfaces for more details. |
| `WGPUSurfaceCapabilities` | Filled by @ref wgpuSurfaceGetCapabilities with what's supported for @ref wgpuSurfaceConfigure for a pair of @ref WGPUSurface and @ref WGPUAdapter. |
| `WGPUSurfaceColorManagement` | Extension of @ref WGPUSurfaceConfiguration for color spaces and HDR. |
| `WGPUSurfaceConfiguration` | Options to @ref wgpuSurfaceConfigure for defining how a @ref WGPUSurface will be rendered to and presented to the user. |
| `WGPUSurfaceDescriptor` | The root descriptor for the creation of an @ref WGPUSurface with @ref wgpuInstanceCreateSurface. |
| `WGPUSurfaceGetCurrentTextureStatus` | The status enum for @ref wgpuSurfaceGetCurrentTexture. |
| `WGPUSurfaceSourceAndroidNativeWindow` | Chained in @ref WGPUSurfaceDescriptor to make an @ref WGPUSurface wrapping an Android [`ANativeWindow`](https://developer.android.com/ndk/reference/group/a-native-window). |
| `WGPUSurfaceSourceMetalLayer` | Chained in @ref WGPUSurfaceDescriptor to make an @ref WGPUSurface wrapping a [`CAMetalLayer`](https://developer.apple.com/documentation/quartzcore/cametallayer?language=objc). |
| `WGPUSurfaceSourceWaylandSurface` | Chained in @ref WGPUSurfaceDescriptor to make an @ref WGPUSurface wrapping a [Wayland](https://wayland.freedesktop.org/)... |
| `WGPUSurfaceSourceWindowsHWND` | Chained in @ref WGPUSurfaceDescriptor to make an @ref WGPUSurface wrapping a Windows [`HWND`](https://learn.microsoft.com/en-us/windows/apps/develop/ui-input/retrieve-hwnd). |
| `WGPUSurfaceSourceXCBWindow` | Chained in @ref WGPUSurfaceDescriptor to make an @ref WGPUSurface wrapping an [XCB](https://xcb.freedesktop.org/) `xcb_window_t`. |
| `WGPUSurfaceSourceXlibWindow` | Chained in @ref WGPUSurfaceDescriptor to make an @ref WGPUSurface wrapping an [Xlib](https://www.x.org/releases/current/doc/libX11/libX11/libX11.html) `Window`. |
| `WGPUSurfaceTexture` | Queried each frame from a @ref WGPUSurface to get a @ref WGPUTexture to render to along with some metadata. |
| `WGPUTexelCopyBufferInfo` | Default values can be set using @ref WGPU_TEXEL_COPY_BUFFER_INFO_INIT as initializer. |
| `WGPUTexelCopyBufferLayout` | Default values can be set using @ref WGPU_TEXEL_COPY_BUFFER_LAYOUT_INIT as initializer. |
| `WGPUTexelCopyTextureInfo` | Default values can be set using @ref WGPU_TEXEL_COPY_TEXTURE_INFO_INIT as initializer. |
| `WGPUTextureBindingLayout` | Default values can be set using @ref WGPU_TEXTURE_BINDING_LAYOUT_INIT as initializer. |
| `WGPUTextureBindingViewDimension` | Note: While Compatibility Mode is optional to implement, this extension struct is required to be accepted (but per the WebGPU spec, its contents are ignored on devices that have the @ref... |
| `WGPUTextureComponentSwizzle` | When accessed by a shader, the red/green/blue/alpha channels are replaced by the value corresponding to the component specified in r, g, b, and a, respectively unlike the JS API which uses a string... |
| `WGPUTextureComponentSwizzleDescriptor` | Default values can be set using @ref WGPU_TEXTURE_COMPONENT_SWIZZLE_DESCRIPTOR_INIT as initializer. |
| `WGPUTextureDescriptor` | Default values can be set using @ref WGPU_TEXTURE_DESCRIPTOR_INIT as initializer. |
| `WGPUTextureUsage` | For reserved non-standard bitflag values, see @ref BitflagRegistry. |
| `WGPUTextureViewDescriptor` | Default values can be set using @ref WGPU_TEXTURE_VIEW_DESCRIPTOR_INIT as initializer. |
| `WGPUUncapturedErrorCallback` | See also @ref CallbackError. |
| `WGPUVertexAttribute` | Default values can be set using @ref WGPU_VERTEX_ATTRIBUTE_INIT as initializer. |
| `WGPUVertexBufferLayout` | If `attributes` is empty *and* `stepMode` is @ref WGPUVertexStepMode_Undefined, indicates a "hole" in the parent @ref WGPUVertexState `buffers` array, with behavior equivalent to `null` in the JS API. |
| `WGPUVertexState` | Default values can be set using @ref WGPU_VERTEX_STATE_INIT as initializer. |
| `WGPUWaitStatus` | Status returned from a call to ::wgpuInstanceWaitAny. |

## Constants

| Name | Summary |
| --- | --- |
| `libwgpu` | wgpu-native, from target/native-libs (see docs/extensions/webgpu.md). |
| `WEBGPU_SURFACE_OCCLUDED` | wgpu-native's own wgpuSurfaceGetCurrentTexture status (wgpu.h, not webgpu.h): the window is not visible, so there is no texture this frame. |
| `WGPU_ARRAY_LAYER_COUNT_UNDEFINED` | Indicates no array layer count is specified. |
| `WGPU_COPY_STRIDE_UNDEFINED` | Indicates no copy stride is specified. |
| `WGPU_DEPTH_CLEAR_VALUE_UNDEFINED` | Indicates no depth clear value is specified. |
| `WGPU_DEPTH_SLICE_UNDEFINED` | Indicates no depth slice is specified. |
| `WGPU_FALSE` | 'False' value of @ref WGPUBool. |
| `WGPU_LIMIT_U32_UNDEFINED` | For `uint32_t` limits, indicates no limit value is specified. |
| `WGPU_LIMIT_U64_UNDEFINED` | For `uint64_t` limits, indicates no limit value is specified. |
| `WGPU_MIP_LEVEL_COUNT_UNDEFINED` | Indicates no mip level count is specified. |
| `WGPU_QUERY_SET_INDEX_UNDEFINED` | Indicates no query set index is specified. |
| `WGPU_STRLEN` | Sentinel value used in @ref WGPUStringView to indicate that the pointer is to a null-terminated string, rather than an explicitly-sized string. |
| `WGPU_TRUE` | 'True' value of @ref WGPUBool. |
| `WGPU_WHOLE_MAP_SIZE` | Indicates a size extending to the end of the buffer. |
| `WGPU_WHOLE_SIZE` | Indicates a size extending to the end of the buffer. |
| `WGPUBufferUsage_CopyDst` | The buffer can be used as the *destination* of a GPU-side copy operation. |
| `WGPUBufferUsage_CopySrc` | The buffer can be used as the *source* of a GPU-side copy operation. |
| `WGPUBufferUsage_Index` | The buffer can be used as an Index buffer when doing indexed drawing in a render pipeline. |
| `WGPUBufferUsage_Indirect` | The buffer can store arguments for an indirect draw call. |
| `WGPUBufferUsage_MapRead` | The buffer can be *mapped* on the CPU side in *read* mode (using @ref WGPUMapMode_Read). |
| `WGPUBufferUsage_MapWrite` | The buffer can be *mapped* on the CPU side in *write* mode (using @ref WGPUMapMode_Write). |
| `WGPUBufferUsage_None` | `0`. |
| `WGPUBufferUsage_QueryResolve` | The buffer can store the result of a timestamp or occlusion query. |
| `WGPUBufferUsage_Storage` | The buffer can be bound to a shader as a storage buffer. |
| `WGPUBufferUsage_Uniform` | The buffer can be bound to a shader as a uniform buffer. |
| `WGPUBufferUsage_Vertex` | The buffer can be used as a Vertex buffer when using a render pipeline. |
| `WGPUColorWriteMask_All` | `Red \| Green \| Blue \| Alpha`. |
| `WGPUColorWriteMask_None` | `0`. |
| `WGPUMapMode_None` | `0`. |
| `WGPUShaderStage_None` | `0`. |
| `WGPUTextureUsage_None` | `0`. |

## Procedures

| Name | Summary |
| --- | --- |
| `to_string` | A string for a view the implementation wrote (an adapter name, an error message). |
| `to_string_view` | A `WGPUStringView` for a Jai string, to pass where the C API wants text. |
| `webgpu_available` | Whether WebGPU can be used here. |
| `webgpu_canvas_size` | Browser only: the size in pixels of the page's canvas. |
| `webgpu_create_surface` | Makes a surface for a `Window_Creation` window. |
| `webgpu_dispatch_record` | Calls the callback of one finished request the host queued, with the arguments it recorded. |
| `webgpu_format_is_srgb` | Whether the GPU sRGB-encodes writes to `format`. |
| `webgpu_map_buffer` | Maps `size` bytes of `buffer` at `offset` for reading (`.Read`) or writing (`.Write`) and waits until they are mapped. |
| `webgpu_pop_error_scope` | Pops the device's innermost error scope and waits for it. |
| `webgpu_present` | Shows the frame drawn into the surface's current texture and waits until the next one is due. |
| `webgpu_read_texture` | Copies the base level of a 2D texture back to the CPU and returns its bytes, rows packed one after another. |
| `webgpu_request_adapter` | Requests an adapter (a GPU) and waits for it. |
| `webgpu_request_device` | Requests a device from an adapter and waits for it. |
| `webgpu_surface_format` | The format to configure `surface` with: one it supports that is not sRGB, unless `srgb` is set, so colours mean the same everywhere. |
| `webgpu_wait` | Processes events until `done` is set by a callback created with mode `.AllowProcessEvents` or `.AllowSpontaneous`. |
| `webgpu_window_size` | Native only: the size in pixels of the surface `window` shows. |
| `wgpuAdapterGetFeatures` | defgroup WGPUAdapterMethods WGPUAdapter methods |
| `wgpuAdapterGetInfo` | Returns Indicates if there was an @ref OutStructChainError. |
| `wgpuAdapterGetLimits` | Returns Indicates if there was an @ref OutStructChainError. |
| `wgpuAdapterInfoFreeMembers` | defgroup WGPUAdapterInfoMethods WGPUAdapterInfo methods |
| `wgpuBindGroupLayoutSetLabel` | defgroup WGPUBindGroupLayoutMethods WGPUBindGroupLayout methods |
| `wgpuBindGroupSetLabel` | defgroup WGPUBindGroupMethods WGPUBindGroup methods |
| `wgpuBufferDestroy` | defgroup WGPUBufferMethods WGPUBuffer methods |
| `wgpuBufferGetConstMappedRange` | Returns a const pointer to beginning of the mapped range. |
| `wgpuBufferGetMappedRange` | Returns a mutable pointer to beginning of the mapped range. |
| `wgpuBufferReadMappedRange` | Copies a range of data from the buffer mapping into the provided destination pointer. |
| `wgpuBufferWriteMappedRange` | Copies a range of data from the provided source pointer into the buffer mapping. |
| `wgpuCommandBufferSetLabel` | defgroup WGPUCommandBufferMethods WGPUCommandBuffer methods |
| `wgpuCommandEncoderBeginComputePass` | defgroup WGPUCommandEncoderMethods WGPUCommandEncoder methods |
| `wgpuCommandEncoderBeginRenderPass` | Returns This value is @ref ReturnedWithOwnership. |
| `wgpuCommandEncoderFinish` | Returns This value is @ref ReturnedWithOwnership. |
| `wgpuComputePassEncoderDispatchWorkgroups` | defgroup WGPUComputePassEncoderMethods WGPUComputePassEncoder methods |
| `wgpuComputePipelineGetBindGroupLayout` | defgroup WGPUComputePipelineMethods WGPUComputePipeline methods |
| `wgpuCreateInstance` | defgroup GlobalFunctions Global Functions |
| `wgpuDeviceCreateBindGroup` | defgroup WGPUDeviceMethods WGPUDevice methods |
| `wgpuDeviceCreateBindGroupLayout` | Returns This value is @ref ReturnedWithOwnership. |
| `wgpuDeviceCreateBuffer` | TODO |
| `wgpuDeviceCreateCommandEncoder` | Returns This value is @ref ReturnedWithOwnership. |
| `wgpuDeviceCreateComputePipeline` | Returns This value is @ref ReturnedWithOwnership. |
| `wgpuDeviceCreatePipelineLayout` | Returns This value is @ref ReturnedWithOwnership. |
| `wgpuDeviceCreateQuerySet` | Returns This value is @ref ReturnedWithOwnership. |
| `wgpuDeviceCreateRenderBundleEncoder` | Returns This value is @ref ReturnedWithOwnership. |
| `wgpuDeviceCreateRenderPipeline` | Returns This value is @ref ReturnedWithOwnership. |
| `wgpuDeviceCreateSampler` | Returns This value is @ref ReturnedWithOwnership. |
| `wgpuDeviceCreateShaderModule` | Returns This value is @ref ReturnedWithOwnership. |
| `wgpuDeviceCreateTexture` | Returns This value is @ref ReturnedWithOwnership. |
| `wgpuDeviceGetAdapterInfo` | Returns Indicates if there was an @ref OutStructChainError. |
| `wgpuDeviceGetFeatures` | Get the list of @ref WGPUFeatureName values supported by the device. |
| `wgpuDeviceGetLimits` | Returns Indicates if there was an @ref OutStructChainError. |
| `wgpuDeviceGetLostFuture` | Returns The @ref WGPUFuture for the device-lost event of the device. |
| `wgpuDeviceGetQueue` | Returns This value is @ref ReturnedWithOwnership. |
| `wgpuDevicePopErrorScope` | Pops an error scope to the current thread's error scope stack, asynchronously returning the result. |
| `wgpuDevicePushErrorScope` | Pushes an error scope to the current thread's error scope stack. |
| `wgpuExternalTextureSetLabel` | defgroup WGPUExternalTextureMethods WGPUExternalTexture methods |
| `wgpuGetInstanceFeatures` | Get the list of @ref WGPUInstanceFeatureName values supported by the instance. |
| `wgpuGetInstanceLimits` | Get the limits supported by the instance. |
| `wgpuGetProcAddress` | Returns the "procedure address" (function pointer) of the named function. |
| `wgpuHasInstanceFeature` | Check whether a particular @ref WGPUInstanceFeatureName is supported by the instance. |
| `wgpuInstanceCreateSurface` | defgroup WGPUInstanceMethods WGPUInstance methods |
| `wgpuInstanceGetWGSLLanguageFeatures` | Get the list of @ref WGPUWGSLLanguageFeatureName values supported by the instance. |
| `wgpuInstanceProcessEvents` | Processes asynchronous events on this `WGPUInstance`, calling any callbacks for asynchronous operations created with @ref WGPUCallbackMode_AllowProcessEvents. |
| `wgpuInstanceWaitAny` | Wait for at least one WGPUFuture in `futures` to complete, and call callbacks of the respective completed asynchronous operations. |
| `wgpuPipelineLayoutSetLabel` | defgroup WGPUPipelineLayoutMethods WGPUPipelineLayout methods |
| `wgpuQuerySetDestroy` | defgroup WGPUQuerySetMethods WGPUQuerySet methods |
| `wgpuQueueOnSubmittedWorkDone` | defgroup WGPUQueueMethods WGPUQueue methods |
| `wgpuQueueWriteBuffer` | Produces a @ref DeviceError both content-timeline (`size` alignment) and device-timeline errors defined by the WebGPU specification. |
| `wgpuRenderBundleEncoderDraw` | defgroup WGPURenderBundleEncoderMethods WGPURenderBundleEncoder methods |
| `wgpuRenderBundleEncoderFinish` | Returns This value is @ref ReturnedWithOwnership. |
| `wgpuRenderBundleSetLabel` | defgroup WGPURenderBundleMethods WGPURenderBundle methods |
| `wgpuRenderPassEncoderBeginOcclusionQuery` | defgroup WGPURenderPassEncoderMethods WGPURenderPassEncoder methods |
| `wgpuRenderPassEncoderSetViewport` | TODO |
| `wgpuRenderPipelineGetBindGroupLayout` | defgroup WGPURenderPipelineMethods WGPURenderPipeline methods |
| `wgpuSamplerSetLabel` | defgroup WGPUSamplerMethods WGPUSampler methods |
| `wgpuShaderModuleGetCompilationInfo` | defgroup WGPUShaderModuleMethods WGPUShaderModule methods |
| `wgpuSupportedFeaturesFreeMembers` | defgroup WGPUSupportedFeaturesMethods WGPUSupportedFeatures methods |
| `wgpuSupportedInstanceFeaturesFreeMembers` | defgroup WGPUSupportedInstanceFeaturesMethods WGPUSupportedInstanceFeatures methods |
| `wgpuSupportedWGSLLanguageFeaturesFreeMembers` | defgroup WGPUSupportedWGSLLanguageFeaturesMethods WGPUSupportedWGSLLanguageFeatures methods |
| `wgpuSurfaceCapabilitiesFreeMembers` | defgroup WGPUSurfaceCapabilitiesMethods WGPUSurfaceCapabilities methods |
| `wgpuSurfaceConfigure` | defgroup WGPUSurfaceMethods WGPUSurface methods |
| `wgpuSurfaceGetCapabilities` | Provides information on how `adapter` is able to use `surface`. |
| `wgpuSurfaceGetCurrentTexture` | Returns the @ref WGPUTexture to render to `surface` this frame along with metadata on the frame. |
| `wgpuSurfacePresent` | Shows `surface`'s current texture to the user. |
| `wgpuSurfaceSetLabel` | Modifies the label used to refer to `surface`. |
| `wgpuSurfaceUnconfigure` | Removes the configuration for `surface`. |
| `wgpuTextureCreateView` | defgroup WGPUTextureMethods WGPUTexture methods |
| `wgpuTextureViewSetLabel` | defgroup WGPUTextureViewMethods WGPUTextureView methods |

The docs site also lists 246 declarations that have no description.

---

Generated from [`stdlib/Extensions/WebGPU/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/WebGPU/module.jai) and its doc comments.
