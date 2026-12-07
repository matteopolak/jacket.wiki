# Android/EGL

> **API reference:** [Android/EGL on the docs site](https://jacket.matteopolak.com/api/Android/EGL) has every declaration with its signature, examples and source link.

Bindings to EGL on Android, with helpers that set up an OpenGL ES 2 context on a native window.

`egl_create_context` chooses a configuration, creates the context and a window surface, and returns the handles.

## Import

```jai
#import "Android/EGL";
```

## Constants

| Name | Summary |
| --- | --- |
| `EGL_NO_CONTEXT` | The value of no context. |
| `EGL_NO_DISPLAY` | The value of no display. |
| `EGL_NO_IMAGE` | The value of no image. |
| `EGL_NO_SURFACE` | The value of no surface. |
| `EGL_NO_SYNC` | The value of no sync object. |

## Procedures

| Name | Summary |
| --- | --- |
| `egl_create_context` | Choose a real ES2 window configuration; report the actual native sample count. |

The docs site also lists 871 declarations that have no description.

---

Generated from [`stdlib/Android/EGL/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Android/EGL/module.jai) and its doc comments. Fix the source, not this page.
