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
| `Frame_Queue` | The frames a program has submitted that the GPU has not finished. |
| `Surface_Step` | What to do about a window's surface once the window has `width` by `height` pixels and the surface is configured for `configured_width` by `configured_height` (zero when it is not). |
| `WGPUAdapter` | Opaque, non-dispatchable handles to WebGPU objects. |
| `WGPUAdapterInfo` | Default values can be set using `WGPU_ADAPTER_INFO_INIT` as initializer. |
| `WGPUAdapterType` | Enums. |
| `WGPUBindGroupDescriptor` | Default values can be set using `WGPU_BIND_GROUP_DESCRIPTOR_INIT` as initializer. |
| `WGPUBindGroupEntry` | Default values can be set using `WGPU_BIND_GROUP_ENTRY_INIT` as initializer. |
| `WGPUBindGroupLayoutDescriptor` | Default values can be set using `WGPU_BIND_GROUP_LAYOUT_DESCRIPTOR_INIT` as initializer. |
| `WGPUBindGroupLayoutEntry` | Default values can be set using `WGPU_BIND_GROUP_LAYOUT_ENTRY_INIT` as initializer. |
| `WGPUBlendComponent` | Default values can be set using `WGPU_BLEND_COMPONENT_INIT` as initializer. |
| `WGPUBlendState` | Default values can be set using `WGPU_BLEND_STATE_INIT` as initializer. |
| `WGPUBufferBindingLayout` | Default values can be set using `WGPU_BUFFER_BINDING_LAYOUT_INIT` as initializer. |
| `WGPUBufferDescriptor` | Default values can be set using `WGPU_BUFFER_DESCRIPTOR_INIT` as initializer. |
| `WGPUBufferMapCallback` | See also `CallbackError`. |
| `WGPUBufferMapCallbackInfo` | Callback info structures that are used in asynchronous functions. |
| `WGPUBufferUsage` | For reserved non-standard bitflag values, see `BitflagRegistry`. |
| `WGPUCallbackMode` | The callback mode controls how a callback for an asynchronous operation may be fired. |
| `WGPUChainedStruct` | Structures used to extend descriptors. |
| `WGPUColor` | An RGBA color. |
| `WGPUColorTargetState` | Default values can be set using `WGPU_COLOR_TARGET_STATE_INIT` as initializer. |
| `WGPUColorWriteMask` | For reserved non-standard bitflag values, see `BitflagRegistry`. |
| `WGPUCommandBufferDescriptor` | Default values can be set using `WGPU_COMMAND_BUFFER_DESCRIPTOR_INIT` as initializer. |
| `WGPUCommandEncoderDescriptor` | Default values can be set using `WGPU_COMMAND_ENCODER_DESCRIPTOR_INIT` as initializer. |
| `WGPUCompatibilityModeLimits` | **Note:** While Compatibility Mode is optional to implement, this extension struct is required to be supported (for both queries and requests) and behave as defined in the WebGPU spec. |
| `WGPUCompilationInfo` | This is an `ImplementationAllocatedStructChain` root. |
| `WGPUCompilationInfoCallback` | See also `CallbackError`. |
| `WGPUCompilationMessage` | This is an `ImplementationAllocatedStructChain` root. |
| `WGPUCompositeAlphaMode` | Describes how frames are composited with other contents on the screen when `wgpuSurfacePresent` is called. |
| `WGPUComputePassDescriptor` | Default values can be set using `WGPU_COMPUTE_PASS_DESCRIPTOR_INIT` as initializer. |
| `WGPUComputePipelineDescriptor` | Default values can be set using `WGPU_COMPUTE_PIPELINE_DESCRIPTOR_INIT` as initializer. |
| `WGPUComputeState` | Default values can be set using `WGPU_COMPUTE_STATE_INIT` as initializer. |
| `WGPUConstantEntry` | Default values can be set using `WGPU_CONSTANT_ENTRY_INIT` as initializer. |
| `WGPUCreateComputePipelineAsyncCallback` | See also `CallbackError`. |
| `WGPUCreateRenderPipelineAsyncCallback` | See also `CallbackError`. |
| `WGPUDepthStencilState` | Default values can be set using `WGPU_DEPTH_STENCIL_STATE_INIT` as initializer. |
| `WGPUDevice` | TODO |
| `WGPUDeviceDescriptor` | Default values can be set using `WGPU_DEVICE_DESCRIPTOR_INIT` as initializer. |
| `WGPUDeviceLostCallback` | See also `CallbackError`. |
| `WGPUExtent3D` | Default values can be set using `WGPU_EXTENT_3D_INIT` as initializer. |
| `WGPUExternalTexture` | A sampleable 2D texture that may perform 0-copy YUV sampling internally. |
| `WGPUExternalTextureBindingEntry` | Chained in an `WGPUBindGroupEntry` to set it to an `WGPUExternalTexture`. |
| `WGPUExternalTextureBindingLayout` | Chained in `WGPUBindGroupLayoutEntry` to specify that the corresponding entries in an `WGPUBindGroup` will... |
| `WGPUFeatureLevel` | See `WGPURequestAdapterOptions::featureLevel`. |
| `WGPUFragmentState` | Default values can be set using `WGPU_FRAGMENT_STATE_INIT` as initializer. |
| `WGPUFuture` | Opaque handle to an asynchronous operation. |
| `WGPUFutureWaitInfo` | Struct holding a future to wait on, and a `completed` boolean flag. |
| `WGPUInstanceDescriptor` | Default values can be set using `WGPU_INSTANCE_DESCRIPTOR_INIT` as initializer. |
| `WGPUInstanceLimits` | Default values can be set using `WGPU_INSTANCE_LIMITS_INIT` as initializer. |
| `WGPULimits` | Default values can be set using `WGPU_LIMITS_INIT` as initializer. |
| `WGPUMapMode` | For reserved non-standard bitflag values, see `BitflagRegistry`. |
| `WGPUMultisampleState` | Default values can be set using `WGPU_MULTISAMPLE_STATE_INIT` as initializer. |
| `WGPUOrigin3D` | Default values can be set using `WGPU_ORIGIN_3D_INIT` as initializer. |
| `WGPUPassTimestampWrites` | Default values can be set using `WGPU_PASS_TIMESTAMP_WRITES_INIT` as initializer. |
| `WGPUPipelineLayoutDescriptor` | Default values can be set using `WGPU_PIPELINE_LAYOUT_DESCRIPTOR_INIT` as initializer. |
| `WGPUPopErrorScopeCallback` | See also `CallbackError`. |
| `WGPUPresentMode` | Describes when and in which order frames are presented on the screen when `wgpuSurfacePresent` is called. |
| `WGPUPrimitiveState` | Default values can be set using `WGPU_PRIMITIVE_STATE_INIT` as initializer. |
| `WGPUProcAdapterAddRef` | Proc pointer type for `wgpuAdapterAddRef`: |
| `WGPUProcAdapterGetFeatures` | Procs of Adapter |
| `WGPUProcAdapterGetInfo` | Proc pointer type for `wgpuAdapterGetInfo`: |
| `WGPUProcAdapterGetLimits` | Proc pointer type for `wgpuAdapterGetLimits`: |
| `WGPUProcAdapterHasFeature` | Proc pointer type for `wgpuAdapterHasFeature`: |
| `WGPUProcAdapterInfoFreeMembers` | Procs of AdapterInfo |
| `WGPUProcAdapterRelease` | Proc pointer type for `wgpuAdapterRelease`: |
| `WGPUProcAdapterRequestDevice` | Proc pointer type for `wgpuAdapterRequestDevice`: |
| `WGPUProcBindGroupAddRef` | Proc pointer type for `wgpuBindGroupAddRef`: |
| `WGPUProcBindGroupLayoutAddRef` | Proc pointer type for `wgpuBindGroupLayoutAddRef`: |
| `WGPUProcBindGroupLayoutRelease` | Proc pointer type for `wgpuBindGroupLayoutRelease`: |
| `WGPUProcBindGroupLayoutSetLabel` | Procs of BindGroupLayout |
| `WGPUProcBindGroupRelease` | Proc pointer type for `wgpuBindGroupRelease`: |
| `WGPUProcBindGroupSetLabel` | Procs of BindGroup |
| `WGPUProcBufferAddRef` | Proc pointer type for `wgpuBufferAddRef`: |
| `WGPUProcBufferDestroy` | Procs of Buffer |
| `WGPUProcBufferGetConstMappedRange` | Proc pointer type for `wgpuBufferGetConstMappedRange`: |
| `WGPUProcBufferGetMappedRange` | Proc pointer type for `wgpuBufferGetMappedRange`: |
| `WGPUProcBufferGetMapState` | Proc pointer type for `wgpuBufferGetMapState`: |
| `WGPUProcBufferGetSize` | Proc pointer type for `wgpuBufferGetSize`: |
| `WGPUProcBufferGetUsage` | Proc pointer type for `wgpuBufferGetUsage`: |
| `WGPUProcBufferMapAsync` | Proc pointer type for `wgpuBufferMapAsync`: |
| `WGPUProcBufferReadMappedRange` | Proc pointer type for `wgpuBufferReadMappedRange`: |
| `WGPUProcBufferRelease` | Proc pointer type for `wgpuBufferRelease`: |
| `WGPUProcBufferSetLabel` | Proc pointer type for `wgpuBufferSetLabel`: |
| `WGPUProcBufferUnmap` | Proc pointer type for `wgpuBufferUnmap`: |
| `WGPUProcBufferWriteMappedRange` | Proc pointer type for `wgpuBufferWriteMappedRange`: |
| `WGPUProcCommandBufferAddRef` | Proc pointer type for `wgpuCommandBufferAddRef`: |
| `WGPUProcCommandBufferRelease` | Proc pointer type for `wgpuCommandBufferRelease`: |
| `WGPUProcCommandBufferSetLabel` | Procs of CommandBuffer |
| `WGPUProcCommandEncoderAddRef` | Proc pointer type for `wgpuCommandEncoderAddRef`: |
| `WGPUProcCommandEncoderBeginComputePass` | Procs of CommandEncoder |
| `WGPUProcCommandEncoderBeginRenderPass` | Proc pointer type for `wgpuCommandEncoderBeginRenderPass`: |
| `WGPUProcCommandEncoderClearBuffer` | Proc pointer type for `wgpuCommandEncoderClearBuffer`: |
| `WGPUProcCommandEncoderCopyBufferToBuffer` | Proc pointer type for `wgpuCommandEncoderCopyBufferToBuffer`: |
| `WGPUProcCommandEncoderCopyBufferToTexture` | Proc pointer type for `wgpuCommandEncoderCopyBufferToTexture`: |
| `WGPUProcCommandEncoderCopyTextureToBuffer` | Proc pointer type for `wgpuCommandEncoderCopyTextureToBuffer`: |
| `WGPUProcCommandEncoderCopyTextureToTexture` | Proc pointer type for `wgpuCommandEncoderCopyTextureToTexture`: |
| `WGPUProcCommandEncoderFinish` | Proc pointer type for `wgpuCommandEncoderFinish`: |
| `WGPUProcCommandEncoderInsertDebugMarker` | Proc pointer type for `wgpuCommandEncoderInsertDebugMarker`: |
| `WGPUProcCommandEncoderPopDebugGroup` | Proc pointer type for `wgpuCommandEncoderPopDebugGroup`: |
| `WGPUProcCommandEncoderPushDebugGroup` | Proc pointer type for `wgpuCommandEncoderPushDebugGroup`: |
| `WGPUProcCommandEncoderRelease` | Proc pointer type for `wgpuCommandEncoderRelease`: |
| `WGPUProcCommandEncoderResolveQuerySet` | Proc pointer type for `wgpuCommandEncoderResolveQuerySet`: |
| `WGPUProcCommandEncoderSetLabel` | Proc pointer type for `wgpuCommandEncoderSetLabel`: |
| `WGPUProcCommandEncoderWriteTimestamp` | Proc pointer type for `wgpuCommandEncoderWriteTimestamp`: |
| `WGPUProcComputePassEncoderAddRef` | Proc pointer type for `wgpuComputePassEncoderAddRef`: |
| `WGPUProcComputePassEncoderDispatchWorkgroups` | Procs of ComputePassEncoder |
| `WGPUProcComputePassEncoderDispatchWorkgroupsIndirect` | Proc pointer type for `wgpuComputePassEncoderDispatchWorkgroupsIndirect`: |
| `WGPUProcComputePassEncoderEnd` | Proc pointer type for `wgpuComputePassEncoderEnd`: |
| `WGPUProcComputePassEncoderInsertDebugMarker` | Proc pointer type for `wgpuComputePassEncoderInsertDebugMarker`: |
| `WGPUProcComputePassEncoderPopDebugGroup` | Proc pointer type for `wgpuComputePassEncoderPopDebugGroup`: |
| `WGPUProcComputePassEncoderPushDebugGroup` | Proc pointer type for `wgpuComputePassEncoderPushDebugGroup`: |
| `WGPUProcComputePassEncoderRelease` | Proc pointer type for `wgpuComputePassEncoderRelease`: |
| `WGPUProcComputePassEncoderSetBindGroup` | Proc pointer type for `wgpuComputePassEncoderSetBindGroup`: |
| `WGPUProcComputePassEncoderSetImmediates` | Proc pointer type for `wgpuComputePassEncoderSetImmediates`: |
| `WGPUProcComputePassEncoderSetLabel` | Proc pointer type for `wgpuComputePassEncoderSetLabel`: |
| `WGPUProcComputePassEncoderSetPipeline` | Proc pointer type for `wgpuComputePassEncoderSetPipeline`: |
| `WGPUProcComputePipelineAddRef` | Proc pointer type for `wgpuComputePipelineAddRef`: |
| `WGPUProcComputePipelineGetBindGroupLayout` | Procs of ComputePipeline |
| `WGPUProcComputePipelineRelease` | Proc pointer type for `wgpuComputePipelineRelease`: |
| `WGPUProcComputePipelineSetLabel` | Proc pointer type for `wgpuComputePipelineSetLabel`: |
| `WGPUProcCreateInstance` | Global procs |
| `WGPUProcDeviceAddRef` | Proc pointer type for `wgpuDeviceAddRef`: |
| `WGPUProcDeviceCreateBindGroup` | Procs of Device |
| `WGPUProcDeviceCreateBindGroupLayout` | Proc pointer type for `wgpuDeviceCreateBindGroupLayout`: |
| `WGPUProcDeviceCreateBuffer` | Proc pointer type for `wgpuDeviceCreateBuffer`: |
| `WGPUProcDeviceCreateCommandEncoder` | Proc pointer type for `wgpuDeviceCreateCommandEncoder`: |
| `WGPUProcDeviceCreateComputePipeline` | Proc pointer type for `wgpuDeviceCreateComputePipeline`: |
| `WGPUProcDeviceCreateComputePipelineAsync` | Proc pointer type for `wgpuDeviceCreateComputePipelineAsync`: |
| `WGPUProcDeviceCreatePipelineLayout` | Proc pointer type for `wgpuDeviceCreatePipelineLayout`: |
| `WGPUProcDeviceCreateQuerySet` | Proc pointer type for `wgpuDeviceCreateQuerySet`: |
| `WGPUProcDeviceCreateRenderBundleEncoder` | Proc pointer type for `wgpuDeviceCreateRenderBundleEncoder`: |
| `WGPUProcDeviceCreateRenderPipeline` | Proc pointer type for `wgpuDeviceCreateRenderPipeline`: |
| `WGPUProcDeviceCreateRenderPipelineAsync` | Proc pointer type for `wgpuDeviceCreateRenderPipelineAsync`: |
| `WGPUProcDeviceCreateSampler` | Proc pointer type for `wgpuDeviceCreateSampler`: |
| `WGPUProcDeviceCreateShaderModule` | Proc pointer type for `wgpuDeviceCreateShaderModule`: |
| `WGPUProcDeviceCreateTexture` | Proc pointer type for `wgpuDeviceCreateTexture`: |
| `WGPUProcDeviceDestroy` | Proc pointer type for `wgpuDeviceDestroy`: |
| `WGPUProcDeviceGetAdapterInfo` | Proc pointer type for `wgpuDeviceGetAdapterInfo`: |
| `WGPUProcDeviceGetFeatures` | Proc pointer type for `wgpuDeviceGetFeatures`: |
| `WGPUProcDeviceGetLimits` | Proc pointer type for `wgpuDeviceGetLimits`: |
| `WGPUProcDeviceGetLostFuture` | Proc pointer type for `wgpuDeviceGetLostFuture`: |
| `WGPUProcDeviceGetQueue` | Proc pointer type for `wgpuDeviceGetQueue`: |
| `WGPUProcDeviceHasFeature` | Proc pointer type for `wgpuDeviceHasFeature`: |
| `WGPUProcDevicePopErrorScope` | Proc pointer type for `wgpuDevicePopErrorScope`: |
| `WGPUProcDevicePushErrorScope` | Proc pointer type for `wgpuDevicePushErrorScope`: |
| `WGPUProcDeviceRelease` | Proc pointer type for `wgpuDeviceRelease`: |
| `WGPUProcDeviceSetLabel` | Proc pointer type for `wgpuDeviceSetLabel`: |
| `WGPUProcExternalTextureAddRef` | Proc pointer type for `wgpuExternalTextureAddRef`: |
| `WGPUProcExternalTextureRelease` | Proc pointer type for `wgpuExternalTextureRelease`: |
| `WGPUProcExternalTextureSetLabel` | Procs of ExternalTexture |
| `WGPUProcGetInstanceFeatures` | Proc pointer type for `wgpuGetInstanceFeatures`: |
| `WGPUProcGetInstanceLimits` | Proc pointer type for `wgpuGetInstanceLimits`: |
| `WGPUProcGetProcAddress` | Proc pointer type for `wgpuGetProcAddress`: |
| `WGPUProcHasInstanceFeature` | Proc pointer type for `wgpuHasInstanceFeature`: |
| `WGPUProcInstanceAddRef` | Proc pointer type for `wgpuInstanceAddRef`: |
| `WGPUProcInstanceCreateSurface` | Procs of Instance |
| `WGPUProcInstanceGetWGSLLanguageFeatures` | Proc pointer type for `wgpuInstanceGetWGSLLanguageFeatures`: |
| `WGPUProcInstanceHasWGSLLanguageFeature` | Proc pointer type for `wgpuInstanceHasWGSLLanguageFeature`: |
| `WGPUProcInstanceProcessEvents` | Proc pointer type for `wgpuInstanceProcessEvents`: |
| `WGPUProcInstanceRelease` | Proc pointer type for `wgpuInstanceRelease`: |
| `WGPUProcInstanceRequestAdapter` | Proc pointer type for `wgpuInstanceRequestAdapter`: |
| `WGPUProcInstanceWaitAny` | Proc pointer type for `wgpuInstanceWaitAny`: |
| `WGPUProcPipelineLayoutAddRef` | Proc pointer type for `wgpuPipelineLayoutAddRef`: |
| `WGPUProcPipelineLayoutRelease` | Proc pointer type for `wgpuPipelineLayoutRelease`: |
| `WGPUProcPipelineLayoutSetLabel` | Procs of PipelineLayout |
| `WGPUProcQuerySetAddRef` | Proc pointer type for `wgpuQuerySetAddRef`: |
| `WGPUProcQuerySetDestroy` | Procs of QuerySet |
| `WGPUProcQuerySetGetCount` | Proc pointer type for `wgpuQuerySetGetCount`: |
| `WGPUProcQuerySetGetType` | Proc pointer type for `wgpuQuerySetGetType`: |
| `WGPUProcQuerySetRelease` | Proc pointer type for `wgpuQuerySetRelease`: |
| `WGPUProcQuerySetSetLabel` | Proc pointer type for `wgpuQuerySetSetLabel`: |
| `WGPUProcQueueAddRef` | Proc pointer type for `wgpuQueueAddRef`: |
| `WGPUProcQueueOnSubmittedWorkDone` | Procs of Queue |
| `WGPUProcQueueRelease` | Proc pointer type for `wgpuQueueRelease`: |
| `WGPUProcQueueSetLabel` | Proc pointer type for `wgpuQueueSetLabel`: |
| `WGPUProcQueueSubmit` | Proc pointer type for `wgpuQueueSubmit`: |
| `WGPUProcQueueWriteBuffer` | Proc pointer type for `wgpuQueueWriteBuffer`: |
| `WGPUProcQueueWriteTexture` | Proc pointer type for `wgpuQueueWriteTexture`: |
| `WGPUProcRenderBundleAddRef` | Proc pointer type for `wgpuRenderBundleAddRef`: |
| `WGPUProcRenderBundleEncoderAddRef` | Proc pointer type for `wgpuRenderBundleEncoderAddRef`: |
| `WGPUProcRenderBundleEncoderDraw` | Procs of RenderBundleEncoder |
| `WGPUProcRenderBundleEncoderDrawIndexed` | Proc pointer type for `wgpuRenderBundleEncoderDrawIndexed`: |
| `WGPUProcRenderBundleEncoderDrawIndexedIndirect` | Proc pointer type for `wgpuRenderBundleEncoderDrawIndexedIndirect`: |
| `WGPUProcRenderBundleEncoderDrawIndirect` | Proc pointer type for `wgpuRenderBundleEncoderDrawIndirect`: |
| `WGPUProcRenderBundleEncoderFinish` | Proc pointer type for `wgpuRenderBundleEncoderFinish`: |
| `WGPUProcRenderBundleEncoderInsertDebugMarker` | Proc pointer type for `wgpuRenderBundleEncoderInsertDebugMarker`: |
| `WGPUProcRenderBundleEncoderPopDebugGroup` | Proc pointer type for `wgpuRenderBundleEncoderPopDebugGroup`: |
| `WGPUProcRenderBundleEncoderPushDebugGroup` | Proc pointer type for `wgpuRenderBundleEncoderPushDebugGroup`: |
| `WGPUProcRenderBundleEncoderRelease` | Proc pointer type for `wgpuRenderBundleEncoderRelease`: |
| `WGPUProcRenderBundleEncoderSetBindGroup` | Proc pointer type for `wgpuRenderBundleEncoderSetBindGroup`: |
| `WGPUProcRenderBundleEncoderSetImmediates` | Proc pointer type for `wgpuRenderBundleEncoderSetImmediates`: |
| `WGPUProcRenderBundleEncoderSetIndexBuffer` | Proc pointer type for `wgpuRenderBundleEncoderSetIndexBuffer`: |
| `WGPUProcRenderBundleEncoderSetLabel` | Proc pointer type for `wgpuRenderBundleEncoderSetLabel`: |
| `WGPUProcRenderBundleEncoderSetPipeline` | Proc pointer type for `wgpuRenderBundleEncoderSetPipeline`: |
| `WGPUProcRenderBundleEncoderSetVertexBuffer` | Proc pointer type for `wgpuRenderBundleEncoderSetVertexBuffer`: |
| `WGPUProcRenderBundleRelease` | Proc pointer type for `wgpuRenderBundleRelease`: |
| `WGPUProcRenderBundleSetLabel` | Procs of RenderBundle |
| `WGPUProcRenderPassEncoderAddRef` | Proc pointer type for `wgpuRenderPassEncoderAddRef`: |
| `WGPUProcRenderPassEncoderBeginOcclusionQuery` | Procs of RenderPassEncoder |
| `WGPUProcRenderPassEncoderDraw` | Proc pointer type for `wgpuRenderPassEncoderDraw`: |
| `WGPUProcRenderPassEncoderDrawIndexed` | Proc pointer type for `wgpuRenderPassEncoderDrawIndexed`: |
| `WGPUProcRenderPassEncoderDrawIndexedIndirect` | Proc pointer type for `wgpuRenderPassEncoderDrawIndexedIndirect`: |
| `WGPUProcRenderPassEncoderDrawIndirect` | Proc pointer type for `wgpuRenderPassEncoderDrawIndirect`: |
| `WGPUProcRenderPassEncoderEnd` | Proc pointer type for `wgpuRenderPassEncoderEnd`: |
| `WGPUProcRenderPassEncoderEndOcclusionQuery` | Proc pointer type for `wgpuRenderPassEncoderEndOcclusionQuery`: |
| `WGPUProcRenderPassEncoderExecuteBundles` | Proc pointer type for `wgpuRenderPassEncoderExecuteBundles`: |
| `WGPUProcRenderPassEncoderInsertDebugMarker` | Proc pointer type for `wgpuRenderPassEncoderInsertDebugMarker`: |
| `WGPUProcRenderPassEncoderPopDebugGroup` | Proc pointer type for `wgpuRenderPassEncoderPopDebugGroup`: |
| `WGPUProcRenderPassEncoderPushDebugGroup` | Proc pointer type for `wgpuRenderPassEncoderPushDebugGroup`: |
| `WGPUProcRenderPassEncoderRelease` | Proc pointer type for `wgpuRenderPassEncoderRelease`: |
| `WGPUProcRenderPassEncoderSetBindGroup` | Proc pointer type for `wgpuRenderPassEncoderSetBindGroup`: |
| `WGPUProcRenderPassEncoderSetBlendConstant` | Proc pointer type for `wgpuRenderPassEncoderSetBlendConstant`: |
| `WGPUProcRenderPassEncoderSetImmediates` | Proc pointer type for `wgpuRenderPassEncoderSetImmediates`: |
| `WGPUProcRenderPassEncoderSetIndexBuffer` | Proc pointer type for `wgpuRenderPassEncoderSetIndexBuffer`: |
| `WGPUProcRenderPassEncoderSetLabel` | Proc pointer type for `wgpuRenderPassEncoderSetLabel`: |
| `WGPUProcRenderPassEncoderSetPipeline` | Proc pointer type for `wgpuRenderPassEncoderSetPipeline`: |
| `WGPUProcRenderPassEncoderSetScissorRect` | Proc pointer type for `wgpuRenderPassEncoderSetScissorRect`: |
| `WGPUProcRenderPassEncoderSetStencilReference` | Proc pointer type for `wgpuRenderPassEncoderSetStencilReference`: |
| `WGPUProcRenderPassEncoderSetVertexBuffer` | Proc pointer type for `wgpuRenderPassEncoderSetVertexBuffer`: |
| `WGPUProcRenderPassEncoderSetViewport` | Proc pointer type for `wgpuRenderPassEncoderSetViewport`: |
| `WGPUProcRenderPipelineAddRef` | Proc pointer type for `wgpuRenderPipelineAddRef`: |
| `WGPUProcRenderPipelineGetBindGroupLayout` | Procs of RenderPipeline |
| `WGPUProcRenderPipelineRelease` | Proc pointer type for `wgpuRenderPipelineRelease`: |
| `WGPUProcRenderPipelineSetLabel` | Proc pointer type for `wgpuRenderPipelineSetLabel`: |
| `WGPUProcSamplerAddRef` | Proc pointer type for `wgpuSamplerAddRef`: |
| `WGPUProcSamplerRelease` | Proc pointer type for `wgpuSamplerRelease`: |
| `WGPUProcSamplerSetLabel` | Procs of Sampler |
| `WGPUProcShaderModuleAddRef` | Proc pointer type for `wgpuShaderModuleAddRef`: |
| `WGPUProcShaderModuleGetCompilationInfo` | Procs of ShaderModule |
| `WGPUProcShaderModuleRelease` | Proc pointer type for `wgpuShaderModuleRelease`: |
| `WGPUProcShaderModuleSetLabel` | Proc pointer type for `wgpuShaderModuleSetLabel`: |
| `WGPUProcSupportedFeaturesFreeMembers` | Procs of SupportedFeatures |
| `WGPUProcSupportedInstanceFeaturesFreeMembers` | Procs of SupportedInstanceFeatures |
| `WGPUProcSupportedWGSLLanguageFeaturesFreeMembers` | Procs of SupportedWGSLLanguageFeatures |
| `WGPUProcSurfaceAddRef` | Proc pointer type for `wgpuSurfaceAddRef`: |
| `WGPUProcSurfaceCapabilitiesFreeMembers` | Procs of SurfaceCapabilities |
| `WGPUProcSurfaceConfigure` | Procs of Surface |
| `WGPUProcSurfaceGetCapabilities` | Proc pointer type for `wgpuSurfaceGetCapabilities`: |
| `WGPUProcSurfaceGetCurrentTexture` | Proc pointer type for `wgpuSurfaceGetCurrentTexture`: |
| `WGPUProcSurfacePresent` | Proc pointer type for `wgpuSurfacePresent`: |
| `WGPUProcSurfaceRelease` | Proc pointer type for `wgpuSurfaceRelease`: |
| `WGPUProcSurfaceSetLabel` | Proc pointer type for `wgpuSurfaceSetLabel`: |
| `WGPUProcSurfaceUnconfigure` | Proc pointer type for `wgpuSurfaceUnconfigure`: |
| `WGPUProcTextureAddRef` | Proc pointer type for `wgpuTextureAddRef`: |
| `WGPUProcTextureCreateView` | Procs of Texture |
| `WGPUProcTextureDestroy` | Proc pointer type for `wgpuTextureDestroy`: |
| `WGPUProcTextureGetDepthOrArrayLayers` | Proc pointer type for `wgpuTextureGetDepthOrArrayLayers`: |
| `WGPUProcTextureGetDimension` | Proc pointer type for `wgpuTextureGetDimension`: |
| `WGPUProcTextureGetFormat` | Proc pointer type for `wgpuTextureGetFormat`: |
| `WGPUProcTextureGetHeight` | Proc pointer type for `wgpuTextureGetHeight`: |
| `WGPUProcTextureGetMipLevelCount` | Proc pointer type for `wgpuTextureGetMipLevelCount`: |
| `WGPUProcTextureGetSampleCount` | Proc pointer type for `wgpuTextureGetSampleCount`: |
| `WGPUProcTextureGetTextureBindingViewDimension` | Proc pointer type for `wgpuTextureGetTextureBindingViewDimension`: |
| `WGPUProcTextureGetUsage` | Proc pointer type for `wgpuTextureGetUsage`: |
| `WGPUProcTextureGetWidth` | Proc pointer type for `wgpuTextureGetWidth`: |
| `WGPUProcTextureRelease` | Proc pointer type for `wgpuTextureRelease`: |
| `WGPUProcTextureSetLabel` | Proc pointer type for `wgpuTextureSetLabel`: |
| `WGPUProcTextureViewAddRef` | Proc pointer type for `wgpuTextureViewAddRef`: |
| `WGPUProcTextureViewRelease` | Proc pointer type for `wgpuTextureViewRelease`: |
| `WGPUProcTextureViewSetLabel` | Procs of TextureView |
| `WGPUQuerySetDescriptor` | Default values can be set using `WGPU_QUERY_SET_DESCRIPTOR_INIT` as initializer. |
| `WGPUQueueDescriptor` | Default values can be set using `WGPU_QUEUE_DESCRIPTOR_INIT` as initializer. |
| `WGPUQueueWorkDoneCallback` | See also `CallbackError`. |
| `WGPURenderBundleDescriptor` | Default values can be set using `WGPU_RENDER_BUNDLE_DESCRIPTOR_INIT` as initializer. |
| `WGPURenderBundleEncoderDescriptor` | Default values can be set using `WGPU_RENDER_BUNDLE_ENCODER_DESCRIPTOR_INIT` as initializer. |
| `WGPURenderPassColorAttachment` | Default values can be set using `WGPU_RENDER_PASS_COLOR_ATTACHMENT_INIT` as initializer. |
| `WGPURenderPassDepthStencilAttachment` | Default values can be set using `WGPU_RENDER_PASS_DEPTH_STENCIL_ATTACHMENT_INIT` as initializer. |
| `WGPURenderPassDescriptor` | Default values can be set using `WGPU_RENDER_PASS_DESCRIPTOR_INIT` as initializer. |
| `WGPURenderPassMaxDrawCount` | Default values can be set using `WGPU_RENDER_PASS_MAX_DRAW_COUNT_INIT` as initializer. |
| `WGPURenderPipelineDescriptor` | Default values can be set using `WGPU_RENDER_PIPELINE_DESCRIPTOR_INIT` as initializer. |
| `WGPURequestAdapterCallback` | See also `CallbackError`. |
| `WGPURequestAdapterOptions` | Default values can be set using `WGPU_REQUEST_ADAPTER_OPTIONS_INIT` as initializer. |
| `WGPURequestAdapterWebXROptions` | Extension providing requestAdapter options for implementations with WebXR interop (i.e. Wasm). |
| `WGPURequestDeviceCallback` | See also `CallbackError`. |
| `WGPUSamplerBindingLayout` | Default values can be set using `WGPU_SAMPLER_BINDING_LAYOUT_INIT` as initializer. |
| `WGPUSamplerDescriptor` | Default values can be set using `WGPU_SAMPLER_DESCRIPTOR_INIT` as initializer. |
| `WGPUShaderModuleDescriptor` | Default values can be set using `WGPU_SHADER_MODULE_DESCRIPTOR_INIT` as initializer. |
| `WGPUShaderSourceSPIRV` | Default values can be set using `WGPU_SHADER_SOURCE_SPIRV_INIT` as initializer. |
| `WGPUShaderSourceWGSL` | Default values can be set using `WGPU_SHADER_SOURCE_WGSL_INIT` as initializer. |
| `WGPUShaderStage` | For reserved non-standard bitflag values, see `BitflagRegistry`. |
| `WGPUStatus` | Status code returned (synchronously) from many operations. |
| `WGPUStencilFaceState` | Default values can be set using `WGPU_STENCIL_FACE_STATE_INIT` as initializer. |
| `WGPUStorageTextureBindingLayout` | Default values can be set using `WGPU_STORAGE_TEXTURE_BINDING_LAYOUT_INIT` as initializer. |
| `WGPUStringView` | Nullable value defining a pointer+length view into a UTF-8 encoded string. |
| `WGPUSupportedFeatures` | Default values can be set using `WGPU_SUPPORTED_FEATURES_INIT` as initializer. |
| `WGPUSupportedInstanceFeatures` | Default values can be set using `WGPU_SUPPORTED_INSTANCE_FEATURES_INIT` as initializer. |
| `WGPUSupportedWGSLLanguageFeatures` | Default values can be set using `WGPU_SUPPORTED_WGSL_LANGUAGE_FEATURES_INIT` as initializer. |
| `WGPUSurface` | An object used to continuously present image data to the user, see `Surfaces` for more details. |
| `WGPUSurfaceCapabilities` | Filled by `wgpuSurfaceGetCapabilities` with what's supported for `wgpuSurfaceConfigure` for a pair... |
| `WGPUSurfaceColorManagement` | Extension of `WGPUSurfaceConfiguration` for color spaces and HDR. |
| `WGPUSurfaceConfiguration` | Options to `wgpuSurfaceConfigure` for defining how a `WGPUSurface` will be rendered to and presented to the user. |
| `WGPUSurfaceDescriptor` | The root descriptor for the creation of an `WGPUSurface` with `wgpuInstanceCreateSurface`. |
| `WGPUSurfaceGetCurrentTextureStatus` | The status enum for `wgpuSurfaceGetCurrentTexture`. |
| `WGPUSurfaceSourceAndroidNativeWindow` | Chained in `WGPUSurfaceDescriptor` to make an `WGPUSurface` wrapping an Android... |
| `WGPUSurfaceSourceMetalLayer` | Chained in `WGPUSurfaceDescriptor` to make an `WGPUSurface` wrapping a... |
| `WGPUSurfaceSourceWaylandSurface` | Chained in `WGPUSurfaceDescriptor` to make an `WGPUSurface` wrapping a... |
| `WGPUSurfaceSourceWindowsHWND` | Chained in `WGPUSurfaceDescriptor` to make an `WGPUSurface` wrapping a Windows... |
| `WGPUSurfaceSourceXCBWindow` | Chained in `WGPUSurfaceDescriptor` to make an `WGPUSurface` wrapping an [XCB](https://xcb.freedesktop.org/)... |
| `WGPUSurfaceSourceXlibWindow` | Chained in `WGPUSurfaceDescriptor` to make an `WGPUSurface` wrapping an... |
| `WGPUSurfaceTexture` | Queried each frame from a `WGPUSurface` to get a `WGPUTexture` to render to along with some metadata. |
| `WGPUTexelCopyBufferInfo` | Default values can be set using `WGPU_TEXEL_COPY_BUFFER_INFO_INIT` as initializer. |
| `WGPUTexelCopyBufferLayout` | Default values can be set using `WGPU_TEXEL_COPY_BUFFER_LAYOUT_INIT` as initializer. |
| `WGPUTexelCopyTextureInfo` | Default values can be set using `WGPU_TEXEL_COPY_TEXTURE_INFO_INIT` as initializer. |
| `WGPUTextureBindingLayout` | Default values can be set using `WGPU_TEXTURE_BINDING_LAYOUT_INIT` as initializer. |
| `WGPUTextureBindingViewDimension` | **Note:** While Compatibility Mode is optional to implement, this extension struct is required to be accepted (but per the WebGPU spec, its contents are ignored on devices that have the... |
| `WGPUTextureComponentSwizzle` | When accessed by a shader, the red/green/blue/alpha channels are replaced by the value corresponding to the component specified in r, g, b, and a, respectively unlike the JS API which uses a string... |
| `WGPUTextureComponentSwizzleDescriptor` | Default values can be set using `WGPU_TEXTURE_COMPONENT_SWIZZLE_DESCRIPTOR_INIT` as initializer. |
| `WGPUTextureDescriptor` | Default values can be set using `WGPU_TEXTURE_DESCRIPTOR_INIT` as initializer. |
| `WGPUTextureUsage` | For reserved non-standard bitflag values, see `BitflagRegistry`. |
| `WGPUTextureViewDescriptor` | Default values can be set using `WGPU_TEXTURE_VIEW_DESCRIPTOR_INIT` as initializer. |
| `WGPUUncapturedErrorCallback` | See also `CallbackError`. |
| `WGPUVertexAttribute` | Default values can be set using `WGPU_VERTEX_ATTRIBUTE_INIT` as initializer. |
| `WGPUVertexBufferLayout` | If `attributes` is empty *and* `stepMode` is `WGPUVertexStepMode_Undefined`, indicates a "hole" in the parent `WGPUVertexState` `buffers` array, with... |
| `WGPUVertexState` | Default values can be set using `WGPU_VERTEX_STATE_INIT` as initializer. |
| `WGPUWaitStatus` | Status returned from a call to ::wgpuInstanceWaitAny. |

## Constants

| Name | Summary |
| --- | --- |
| `libwgpu` | wgpu-native, from target/native-libs (see docs/extensions/webgpu.md). |
| `Native_Size` | The C `size_t`, which is as wide as a pointer: the type of the length of a `WGPUStringView` and of the sizes and counts of the C API that are not 64 bits wide on every target. |
| `WEBGPU_SURFACE_OCCLUDED` | wgpu-native's own wgpuSurfaceGetCurrentTexture status (wgpu.h, not webgpu.h): the window is not visible, so there is no texture this frame. |
| `WGPU_ARRAY_LAYER_COUNT_UNDEFINED` | Indicates no array layer count is specified. |
| `WGPU_COPY_STRIDE_UNDEFINED` | Indicates no copy stride is specified. |
| `WGPU_DEPTH_CLEAR_VALUE_UNDEFINED` | Indicates no depth clear value is specified. |
| `WGPU_DEPTH_SLICE_UNDEFINED` | Indicates no depth slice is specified. |
| `WGPU_FALSE` | 'False' value of `WGPUBool`. |
| `WGPU_LIMIT_U32_UNDEFINED` | For `uint32_t` limits, indicates no limit value is specified. |
| `WGPU_LIMIT_U64_UNDEFINED` | For `uint64_t` limits, indicates no limit value is specified. |
| `WGPU_MIP_LEVEL_COUNT_UNDEFINED` | Indicates no mip level count is specified. |
| `WGPU_QUERY_SET_INDEX_UNDEFINED` | Indicates no query set index is specified. |
| `WGPU_STRLEN` | Sentinel value used in `WGPUStringView` to indicate that the pointer is to a null-terminated string, rather than an explicitly-sized string. |
| `WGPU_TRUE` | 'True' value of `WGPUBool`. |
| `WGPU_WHOLE_MAP_SIZE` | Indicates a size extending to the end of the buffer. |
| `WGPU_WHOLE_SIZE` | Indicates a size extending to the end of the buffer. |
| `WGPUBufferUsage_CopyDst` | The buffer can be used as the *destination* of a GPU-side copy operation. |
| `WGPUBufferUsage_CopySrc` | The buffer can be used as the *source* of a GPU-side copy operation. |
| `WGPUBufferUsage_Index` | The buffer can be used as an Index buffer when doing indexed drawing in a render pipeline. |
| `WGPUBufferUsage_Indirect` | The buffer can store arguments for an indirect draw call. |
| `WGPUBufferUsage_MapRead` | The buffer can be *mapped* on the CPU side in *read* mode (using `WGPUMapMode_Read`). |
| `WGPUBufferUsage_MapWrite` | The buffer can be *mapped* on the CPU side in *write* mode (using `WGPUMapMode_Write`). |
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
| `webgpu_frame_submitted` | Counts a frame as in flight until the GPU finishes the commands submitted so far to `queue`. |
| `webgpu_frames_drain` | Waits until the GPU has finished every frame counted by `webgpu_frame_submitted`. |
| `webgpu_frames_have_room` | Whether another frame may be submitted: fewer than `limit` are in flight. |
| `webgpu_frames_update` | Lets the callbacks of frames the GPU has finished run. |
| `webgpu_map_buffer` | Maps `size` bytes of `buffer` at `offset` for reading (`.Read`) or writing (`.Write`) and waits until they are mapped. |
| `webgpu_pop_error_scope` | Pops the device's innermost error scope and waits for it. |
| `webgpu_present` | Shows the frame drawn into the surface's current texture and waits until the next one is due. |
| `webgpu_present_mode` | How to present to `surface`: `.Fifo` waits for the display (vsync, which every surface has); without `vsync` it is `.Mailbox`, which shows the newest frame at the next refresh without tearing, or... |
| `webgpu_read_texture` | Copies the base level of a 2D texture back to the CPU and returns its bytes, rows packed one after another. |
| `webgpu_request_adapter` | Requests an adapter (a GPU) and waits for it. |
| `webgpu_request_device` | Requests a device from an adapter and waits for it. |
| `webgpu_surface_format` | The format to configure `surface` with: one it supports that is not sRGB, unless `srgb` is set, so colours mean the same everywhere. |
| `webgpu_surface_step` | Decides when to configure a surface for a window's new size. |
| `webgpu_wait` | Processes events until `done` is set by a callback created with mode `.AllowProcessEvents` or `.AllowSpontaneous`. |
| `webgpu_window_size` | Native only: the size in pixels of the surface `window` shows. |
| `wgpuAdapterGetFeatures` | Functions whose first argument has type `WGPUAdapter`. |
| `wgpuAdapterGetInfo` | Returns Indicates if there was an `OutStructChainError`. |
| `wgpuAdapterGetLimits` | Returns Indicates if there was an `OutStructChainError`. |
| `wgpuAdapterInfoFreeMembers` | Functions whose first argument has type `WGPUAdapterInfo`. |
| `wgpuBindGroupLayoutSetLabel` | Functions whose first argument has type `WGPUBindGroupLayout`. |
| `wgpuBindGroupSetLabel` | Functions whose first argument has type `WGPUBindGroup`. |
| `wgpuBufferDestroy` | Functions whose first argument has type `WGPUBuffer`. |
| `wgpuBufferGetConstMappedRange` | Returns a const pointer to beginning of the mapped range. |
| `wgpuBufferGetMappedRange` | Returns a mutable pointer to beginning of the mapped range. |
| `wgpuBufferReadMappedRange` | Copies a range of data from the buffer mapping into the provided destination pointer. |
| `wgpuBufferWriteMappedRange` | Copies a range of data from the provided source pointer into the buffer mapping. |
| `wgpuCommandBufferSetLabel` | Functions whose first argument has type `WGPUCommandBuffer`. |
| `wgpuCommandEncoderBeginComputePass` | Functions whose first argument has type `WGPUCommandEncoder`. |
| `wgpuCommandEncoderBeginRenderPass` | Returns This value is `ReturnedWithOwnership`. |
| `wgpuCommandEncoderFinish` | Returns This value is `ReturnedWithOwnership`. |
| `wgpuComputePassEncoderDispatchWorkgroups` | Functions whose first argument has type `WGPUComputePassEncoder`. |
| `wgpuComputePipelineGetBindGroupLayout` | Functions whose first argument has type `WGPUComputePipeline`. |
| `wgpuCreateInstance` | Functions that are not specific to an object. |
| `wgpuDeviceCreateBindGroup` | Functions whose first argument has type `WGPUDevice`. |
| `wgpuDeviceCreateBindGroupLayout` | Returns This value is `ReturnedWithOwnership`. |
| `wgpuDeviceCreateBuffer` | TODO |
| `wgpuDeviceCreateCommandEncoder` | Returns This value is `ReturnedWithOwnership`. |
| `wgpuDeviceCreateComputePipeline` | Returns This value is `ReturnedWithOwnership`. |
| `wgpuDeviceCreatePipelineLayout` | Returns This value is `ReturnedWithOwnership`. |
| `wgpuDeviceCreateQuerySet` | Returns This value is `ReturnedWithOwnership`. |
| `wgpuDeviceCreateRenderBundleEncoder` | Returns This value is `ReturnedWithOwnership`. |
| `wgpuDeviceCreateRenderPipeline` | Returns This value is `ReturnedWithOwnership`. |
| `wgpuDeviceCreateSampler` | Returns This value is `ReturnedWithOwnership`. |
| `wgpuDeviceCreateShaderModule` | Returns This value is `ReturnedWithOwnership`. |
| `wgpuDeviceCreateTexture` | Returns This value is `ReturnedWithOwnership`. |
| `wgpuDeviceGetAdapterInfo` | Returns Indicates if there was an `OutStructChainError`. |
| `wgpuDeviceGetFeatures` | Get the list of `WGPUFeatureName` values supported by the device. |
| `wgpuDeviceGetLimits` | Returns Indicates if there was an `OutStructChainError`. |
| `wgpuDeviceGetLostFuture` | Returns the `WGPUFuture` for the device-lost event of the device. |
| `wgpuDeviceGetQueue` | Returns This value is `ReturnedWithOwnership`. |
| `wgpuDevicePopErrorScope` | Pops an error scope to the current thread's error scope stack, asynchronously returning the result. |
| `wgpuDevicePushErrorScope` | Pushes an error scope to the current thread's error scope stack. |
| `wgpuExternalTextureSetLabel` | Functions whose first argument has type `WGPUExternalTexture`. |
| `wgpuGetInstanceFeatures` | Get the list of `WGPUInstanceFeatureName` values supported by the instance. |
| `wgpuGetInstanceLimits` | Get the limits supported by the instance. |
| `wgpuGetProcAddress` | Returns the "procedure address" (function pointer) of the named function. |
| `wgpuHasInstanceFeature` | Check whether a particular `WGPUInstanceFeatureName` is supported by the instance. |
| `wgpuInstanceCreateSurface` | Functions whose first argument has type `WGPUInstance`. |
| `wgpuInstanceGetWGSLLanguageFeatures` | Get the list of `WGPUWGSLLanguageFeatureName` values supported by the instance. |
| `wgpuInstanceProcessEvents` | Processes asynchronous events on this `WGPUInstance`, calling any callbacks for asynchronous operations created with `WGPUCallbackMode_AllowProcessEvents`. |
| `wgpuInstanceWaitAny` | Wait for at least one WGPUFuture in `futures` to complete, and call callbacks of the respective completed asynchronous operations. |
| `wgpuPipelineLayoutSetLabel` | Functions whose first argument has type `WGPUPipelineLayout`. |
| `wgpuQuerySetDestroy` | Functions whose first argument has type `WGPUQuerySet`. |
| `wgpuQueueOnSubmittedWorkDone` | Functions whose first argument has type `WGPUQueue`. |
| `wgpuQueueWriteBuffer` | Produces a `DeviceError` both content-timeline (`size` alignment) and device-timeline errors defined by the WebGPU specification. |
| `wgpuRenderBundleEncoderDraw` | Functions whose first argument has type `WGPURenderBundleEncoder`. |
| `wgpuRenderBundleEncoderFinish` | Returns This value is `ReturnedWithOwnership`. |
| `wgpuRenderBundleSetLabel` | Functions whose first argument has type `WGPURenderBundle`. |
| `wgpuRenderPassEncoderBeginOcclusionQuery` | Functions whose first argument has type `WGPURenderPassEncoder`. |
| `wgpuRenderPassEncoderSetViewport` | TODO |
| `wgpuRenderPipelineGetBindGroupLayout` | Functions whose first argument has type `WGPURenderPipeline`. |
| `wgpuSamplerSetLabel` | Functions whose first argument has type `WGPUSampler`. |
| `wgpuShaderModuleGetCompilationInfo` | Functions whose first argument has type `WGPUShaderModule`. |
| `wgpuSupportedFeaturesFreeMembers` | Functions whose first argument has type `WGPUSupportedFeatures`. |
| `wgpuSupportedInstanceFeaturesFreeMembers` | Functions whose first argument has type `WGPUSupportedInstanceFeatures`. |
| `wgpuSupportedWGSLLanguageFeaturesFreeMembers` | Functions whose first argument has type `WGPUSupportedWGSLLanguageFeatures`. |
| `wgpuSurfaceCapabilitiesFreeMembers` | Functions whose first argument has type `WGPUSurfaceCapabilities`. |
| `wgpuSurfaceConfigure` | Functions whose first argument has type `WGPUSurface`. |
| `wgpuSurfaceGetCapabilities` | Provides information on how `adapter` is able to use `surface`. |
| `wgpuSurfaceGetCurrentTexture` | Returns the `WGPUTexture` to render to `surface` this frame along with metadata on the frame. |
| `wgpuSurfacePresent` | Shows `surface`'s current texture to the user. |
| `wgpuSurfaceSetLabel` | Modifies the label used to refer to `surface`. |
| `wgpuSurfaceUnconfigure` | Removes the configuration for `surface`. |
| `wgpuTextureCreateView` | Functions whose first argument has type `WGPUTexture`. |
| `wgpuTextureViewSetLabel` | Functions whose first argument has type `WGPUTextureView`. |

The docs site also lists 247 declarations that have no description.

---

Generated from [`stdlib/Extensions/WebGPU/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/WebGPU/module.jai) and its doc comments.
