# GL

> **API reference:** [GL on the docs site](https://jacket.matteopolak.com/api/GL) has every declaration with its signature, examples and source link.

OpenGL bindings with a loader.

Open a window with `Window_Creation`, call `gl_create_context` to make a context current, then call
the functions directly, such as `glClear` or `glDrawArrays`; they live in the global `gl`. Constants
(`GL_COLOR_BUFFER_BIT`) and the `GL*` types are module level.

```jai,no_run
#import "Window_Creation";
#import "GL";

window := create_window(800, 600, "gl");
gl_create_context(window, 3, 3);
glClearColor(0.1, 0.1, 0.2, 1);
glClear(GL_COLOR_BUFFER_BIT);
```

## Import

```jai
#import "GL";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `DUMP_GL_ERRORS` | `false` | Logs GL errors. |
| `ENABLE_ALL_EXTENSIONS` | `false` | Loads every extension procedure. |
| `DEFAULT_MSAA` | `4` | The sample count of new contexts. |

## Types

| Name | Summary |
| --- | --- |
| `GetProcAddressFunction` | Looks a GL function up by name and returns its address, or null if the context has none. |
| `GL_Procedures` | The loaded GL function pointers, one member per function, plus `gl_version_major`, `gl_version_minor` and a `bool` per core version and extension saying whether it is available. |
| `GLenum` | Datatypes |
| `GLfixed` | Miscellaneous Depth Buffer Accumulation Buffer Transformation Display Lists Drawing Functions Vertex Arrays (1.1) Lighting Raster functions Stenciling Texture mapping 1.1 functions Evaluators Fog... |
| `khronos_int32_t` | Miscellaneous Depth Buffer Accumulation Buffer Transformation Display Lists Drawing Functions Vertex Arrays (1.1) Lighting Raster functions Stenciling Texture mapping 1.1 functions Evaluators Fog... |

## Constants

| Name | Summary |
| --- | --- |
| `GL_2D` | Feedback |
| `GL_ACCUM_RED_BITS` | Accumulation buffer |
| `GL_ALPHA_TEST` | Alpha testing |
| `GL_ATTRIB_STACK_DEPTH` | Gets |
| `GL_AUTO_NORMAL` | Evaluators |
| `GL_BLEND` | Blending |
| `GL_BYTE` | Data types |
| `GL_CLAMP_TO_BORDER` | texture_border_clamp |
| `GL_CLIP_PLANE0` | User clipping planes |
| `GL_COMBINE` | texture_env_combine |
| `GL_COMPILE` | Display Lists |
| `GL_COMPRESSED_ALPHA` | texture_compression |
| `GL_CONSTANT_COLOR` | GL_ARB_imaging |
| `GL_CURRENT_BIT` | glPush/PopAttrib bits |
| `GL_DOT3_RGB` | texture_env_dot3 |
| `GL_FALSE` | Boolean values |
| `GL_FEEDBACK` | Render Mode |
| `GL_FOG` | Fog |
| `GL_FRONT_LEFT` | GL_FRONT 0x0404 GL_BACK 0x0405 GL_FRONT_AND_BACK 0x0408 |
| `GL_LIGHTING` | Lighting |
| `GL_LINE_SMOOTH` | Lines |
| `GL_LOGIC_OP` | Logic Ops |
| `GL_MAP_COLOR` | Pixel Mode / Transfer |
| `GL_MATRIX_MODE` | Matrix Mode |
| `GL_MAX_LIST_NESTING` | Implementation limits |
| `GL_MULTISAMPLE` | multisample |
| `GL_NEVER` | Depth buffer |
| `GL_NO_ERROR` | Errors |
| `GL_NONE` | Buffers, Pixel Drawing/Reading |
| `GL_NORMAL_MAP` | texture_cube_map |
| `GL_PERSPECTIVE_CORRECTION_HINT` | Hints |
| `GL_POINT` | Polygons |
| `GL_POINT_SMOOTH` | Points |
| `GL_POINTS` | Primitives |
| `GL_PROXY_TEXTURE_1D` | OpenGL 1.1 |
| `GL_RESCALE_NORMAL` | OpenGL 1.2 |
| `GL_SCISSOR_BOX` | Scissor box |
| `GL_SELECTION_BUFFER_POINTER` | Selection |
| `GL_STENCIL_BITS` | Stencil |
| `GL_TEXTURE0` | multitexture |
| `GL_TEXTURE_ENV` | Texture mapping |
| `GL_TRANSPOSE_MODELVIEW_MATRIX` | transpose_matrix |
| `GL_VENDOR` | Utility |
| `GL_VERTEX_ARRAY` | Vertex Arrays |

## Procedures

| Name | Summary |
| --- | --- |
| `_glGetActiveUniform` | Reads the name, size and type of active uniform `index` of `program`, like `glGetActiveAttrib`. |
| `_glGetAttribLocation` | Returns the location of the vertex attribute `name` in `program`, or -1 if there is none. |
| `_glShaderSource` | Sets the source of `shader` to `source`. |
| `DumpGLErrors` | Prints every pending GL error with `tag` and the caller's location, and returns whether there was any. |
| `DumpProgramInfoLog` | Prints the info log of `program`, labelled with `name`, to standard output. |
| `DumpShaderInfoLog` | Prints the info log of `shader`, labelled with `name`, to standard output. |
| `gl_create_context` | Makes an OpenGL context for `win` and sets it current. |
| `gl_enable_debug_output` | Logs the driver's debug messages through the context logger. |
| `gl_get_version` | The OpenGL version of the current context, as major and minor. |
| `gl_label_object` | Gives a GL object a name that debuggers and error messages show. |
| `gl_load` | Fills `procs` with the context's function pointers. |
| `gl_parse_version` | Splits a version macro name such as `GL_VERSION_3_3` into major and minor. |
| `gl_supports_extension` | Whether the current context offers the named extension. |
| `glx_create_context` | Makes a GLX context for `window` on the global X display and returns it with its framebuffer config and the MSAA sample count it got, or null when it can't be made (GLX older than 1.3 included). |
| `nsgl_create_context` | Makes an NSOpenGL context with no view attached and returns it with the MSAA sample count it got, or null when it can't be made. |
| `nsgl_get_proc_address` | Returns the address of the GL function `name`, or null if it isn't found. |
| `wgl_create_context` | Makes a WGL context for `hwnd`, sharing objects with `share` when given, makes it current, and returns it with the window's device context and the MSAA sample count it got. |

The docs site also lists 5406 declarations that have no description.

---

Generated from [`stdlib/GL/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/GL/module.jai) and its doc comments. Fix the source, not this page.
