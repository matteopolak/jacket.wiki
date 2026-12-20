# Android/GLES

> **API reference:** [Android/GLES on the docs site](https://jacket.matteopolak.com/api/Android/GLES) has every declaration with its signature, examples and source link.

Bindings to OpenGL ES 2.0 on Android: the entry points of the NDK's `GLES2/gl2.h` and the extensions of `gl2ext.h`.

A context comes from `Android/EGL` (`egl_create_context` makes an ES 2 context on the app's window); draw with these
procedures while it is current, then show the frame with `eglSwapBuffers`.

## Import

```jai
#import "Android/GLES";
```

The docs site also lists 2643 declarations that have no description.

---

Generated from [`stdlib/Android/GLES/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Android/GLES/module.jai) and its doc comments.
