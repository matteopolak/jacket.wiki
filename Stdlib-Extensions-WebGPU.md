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

## Constants

| Name | Summary |
| --- | --- |
| `libwgpu` | wgpu-native, from target/native-libs (see docs/extensions/webgpu.md). |
| `WEBGPU_SURFACE_OCCLUDED` | wgpu-native's own wgpuSurfaceGetCurrentTexture status (wgpu.h, not webgpu.h): the window is not visible, so there is no texture this frame. |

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
| `wgpuInstanceProcessEvents` | Runs the callbacks of requests that have finished, after letting the page settle its promises. |
| `wgpuInstanceWaitAny` | Waits until one of `futures` completes or `timeoutNS` passes, then runs the callbacks of the finished futures, whatever their mode. |

The docs site also lists 419 declarations that have no description.

---

Generated from [`stdlib/Extensions/WebGPU/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/WebGPU/module.jai) and its doc comments. Fix the source, not this page.
