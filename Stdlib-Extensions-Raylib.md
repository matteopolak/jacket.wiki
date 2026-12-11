# Extensions/Raylib

> **API reference:** [Extensions/Raylib on the docs site](https://jacket.matteopolak.com/api/Extensions/Raylib) has every declaration with its signature, examples and source link.

Bindings to raylib 6.2, a small library for windows, 2D and 3D drawing, input and audio, on macOS, Linux
and Windows (x64 and arm64). The names are raylib's C names; raylib's own documentation and its
cheatsheet describe each procedure. raylib's copyright and zlib license are in `LICENSE.txt`;
`docs/extensions/raylib.md` covers regenerating `declarations.jai`.

```jai,no_run
#import "Extensions/Raylib";

InitWindow(800, 450, "raylib");
SetTargetFPS(60);
while !WindowShouldClose() {
    BeginDrawing();
    ClearBackground(RAYWHITE);
    DrawText("Hello from Jai", 190, 200, 20, LIGHTGRAY);
    EndDrawing();
}
CloseWindow();
```

## Import

```jai
#import "Extensions/Raylib";
```

## Types

| Name | Summary |
| --- | --- |
| `AudioCallback` | Audio Loading and Playing Functions (Module: audio) |
| `AudioStream` | AudioStream, custom audio stream |
| `AutomationEvent` | Automation event |
| `AutomationEventList` | Automation event list |
| `BlendMode` | Color blending modes (pre-defined) |
| `BoneInfo` | Bone, skeletal animation bone |
| `BoundingBox` | BoundingBox |
| `Camera` | Camera, defines position/orientation in 3d space |
| `Camera2D` | Camera2D, defines position/orientation in 2d space |
| `Camera3D` | Camera, defines position/orientation in 3d space |
| `CameraMode` | Camera system modes |
| `CameraProjection` | Camera projection |
| `Color` | Color, 4 components, R8G8B8A8 (32bit) |
| `ConfigFlags` | Enumerators Definition System/Window config flags NOTE: Every bit registers one state (use it with bit masks) By default all flags are set to 0 |
| `CubemapLayout` | Cubemap layouts |
| `FilePathList` | File path list |
| `Font` | Font, font texture and GlyphInfo array data |
| `FontType` | Font type, defines generation method |
| `GamepadAxis` | Gamepad axes |
| `GamepadButton` | Gamepad buttons |
| `Gesture` | Gesture NOTE: Provided as bit-wise flags to enable only desired gestures |
| `GlyphInfo` | GlyphInfo, font characters glyphs info |
| `Image` | Image, pixel data stored in CPU memory (RAM) |
| `KeyboardKey` | Keyboard keys (US keyboard layout) NOTE: Use GetKeyPressed() to allow redefining required keys for alternative layouts |
| `Material` | Material, includes shader and maps |
| `MaterialMap` | MaterialMap |
| `MaterialMapIndex` | Material map index |
| `Matrix` | Matrix, 4x4 components, column major, OpenGL style, right-handed |
| `Mesh` | Mesh, vertex data and vao/vbo |
| `Model` | Model, meshes, materials and animation data |
| `ModelAnimation` | ModelAnimation, contains a full animation sequence |
| `ModelAnimPose` | Anim pose, an array of Transform[] |
| `ModelSkeleton` | Skeleton, animation bones hierarchy |
| `MouseButton` | Mouse buttons |
| `MouseCursor` | Mouse cursor |
| `Music` | Music, audio stream, anything longer than ~10 seconds should be streamed |
| `NPatchInfo` | NPatchInfo, n-patch layout info |
| `NPatchLayout` | N-patch layout |
| `PixelFormat` | Pixel formats NOTE: Support depends on OpenGL version and platform |
| `Quaternion` | Quaternion, 4 components (Vector4 alias) |
| `Ray` | Ray, ray for raycasting |
| `RayCollision` | RayCollision, ray hit information |
| `Rectangle` | Rectangle, 4 components |
| `RenderTexture` | RenderTexture, fbo for texture rendering |
| `RenderTexture2D` | RenderTexture2D, same as RenderTexture |
| `rlBlendMode` | Color blending modes (pre-defined) |
| `rlCullMode` | Face culling mode |
| `rlDrawCall` | Draw call type NOTE: Only texture changes register a new draw, other state-change-related elements are not used at this moment (vaoId, shaderId, matrices), raylib forces a batch draw call if any of... |
| `rlFramebufferAttachTextureType` | Framebuffer texture attachment type |
| `rlFramebufferAttachType` | Framebuffer attachment type NOTE: By default up to 8 color channels defined, but it can be more |
| `rlGlVersion` | OpenGL version |
| `rlPixelFormat` | Texture pixel formats NOTE: Support depends on OpenGL version |
| `rlRenderBatch` | rlRenderBatch type |
| `rlShaderAttributeDataType` | Shader attribute data types |
| `rlShaderLocationIndex` | Shader location point type |
| `rlShaderUniformDataType` | Shader uniform data type |
| `rlTextureFilter` | Texture parameters: filter mode NOTE 1: Filtering considers mipmaps if available in the texture NOTE 2: Filter is accordingly set for minification and magnification |
| `rlTraceLogLevel` | Trace log level NOTE: Organized by priority level |
| `rlVertexBuffer` | Dynamic vertex buffers (position + texcoords + colors + indices arrays) |
| `Shader` | Shader |
| `ShaderAttributeDataType` | Shader attribute data types |
| `ShaderLocationIndex` | Shader location index NOTE: Some locations are tried to be set automatically on shader loading, but only if default attributes/uniforms names are found, check config.h for names |
| `ShaderUniformDataType` | Shader uniform data type |
| `Sound` | Sound |
| `Texture` | Texture, tex data stored in GPU memory (VRAM) |
| `Texture2D` | Texture2D, same as Texture |
| `TextureCubemap` | TextureCubemap, same as Texture |
| `TextureFilter` | Texture parameters: filter mode NOTE 1: Filtering considers mipmaps if available in the texture NOTE 2: Filter is accordingly set for minification and magnification |
| `TextureWrap` | Texture parameters: wrap mode |
| `TraceLogCallback` | Callbacks to hook some internal functions WARNING: These callbacks are intended for advanced users |
| `TraceLogLevel` | Trace log level NOTE: Organized by priority level |
| `Transform` | Transform, vertex transformation data |
| `Vector2` | Vector2, 2 components |
| `Vector3` | Vector3, 3 components |
| `Vector4` | Vector4, 4 components |
| `VrDeviceInfo` | VrDeviceInfo, Head-Mounted-Display device parameters |
| `VrStereoConfig` | VrStereoConfig, VR stereo rendering configuration for simulator |
| `Wave` | Wave, audio wave data |

## Constants

| Name | Summary |
| --- | --- |
| `BLEND_ADD_COLORS` | Blend textures adding colors (alternative) |
| `BLEND_ADDITIVE` | Blend textures adding colors |
| `BLEND_ALPHA` | Blend textures considering alpha (default) |
| `BLEND_ALPHA_PREMULTIPLY` | Blend premultiplied textures considering alpha |
| `BLEND_CUSTOM` | Blend textures using custom src/dst factors (use rlSetBlendFactors()) |
| `BLEND_CUSTOM_SEPARATE` | Blend textures using custom rgb/alpha separate src/dst factors (use rlSetBlendFactorsSeparate()) |
| `BLEND_MULTIPLIED` | Blend textures multiplying colors |
| `BLEND_SUBTRACT_COLORS` | Blend textures subtracting colors (alternative) |
| `CAMERA_CUSTOM` | Camera custom, controlled by user (UpdateCamera() does nothing) |
| `CAMERA_FIRST_PERSON` | Camera first person |
| `CAMERA_FREE` | Camera free mode |
| `CAMERA_ORBITAL` | Camera orbital, around target, zoom supported |
| `CAMERA_ORTHOGRAPHIC` | Orthographic projection |
| `CAMERA_PERSPECTIVE` | Perspective projection |
| `CAMERA_THIRD_PERSON` | Camera third person |
| `CUBEMAP_LAYOUT_AUTO_DETECT` | Automatically detect layout type |
| `CUBEMAP_LAYOUT_CROSS_FOUR_BY_THREE` | Layout is defined by a 4x3 cross with cubemap faces |
| `CUBEMAP_LAYOUT_CROSS_THREE_BY_FOUR` | Layout is defined by a 3x4 cross with cubemap faces |
| `CUBEMAP_LAYOUT_LINE_HORIZONTAL` | Layout is defined by a horizontal line with faces |
| `CUBEMAP_LAYOUT_LINE_VERTICAL` | Layout is defined by a vertical line with faces |
| `FLAG_BORDERLESS_WINDOWED_MODE` | Set to run program in borderless windowed mode |
| `FLAG_FULLSCREEN_MODE` | Set to run program in fullscreen |
| `FLAG_INTERLACED_HINT` | Set to try enabling interlaced video format (for V3D) |
| `FLAG_MSAA_4X_HINT` | Set to try enabling MSAA 4X |
| `FLAG_VSYNC_HINT` | Set to try enabling V-Sync on GPU |
| `FLAG_WINDOW_ALWAYS_RUN` | Set to allow windows running while minimized |
| `FLAG_WINDOW_HIDDEN` | Set to hide window |
| `FLAG_WINDOW_HIGHDPI` | Set to support HighDPI |
| `FLAG_WINDOW_MAXIMIZED` | Set to maximize window (expanded to monitor) |
| `FLAG_WINDOW_MINIMIZED` | Set to minimize window (iconify) |
| `FLAG_WINDOW_MOUSE_PASSTHROUGH` | Set to support mouse passthrough, only supported when FLAG_WINDOW_UNDECORATED |
| `FLAG_WINDOW_RESIZABLE` | Set to allow resizable window |
| `FLAG_WINDOW_TOPMOST` | Set to window always on top |
| `FLAG_WINDOW_TRANSPARENT` | Set to allow transparent framebuffer |
| `FLAG_WINDOW_UNDECORATED` | Set to disable window decoration (frame and buttons) |
| `FLAG_WINDOW_UNFOCUSED` | Set to window non focused |
| `FONT_BITMAP` | Bitmap font generation, no anti-aliasing |
| `FONT_DEFAULT` | Default font generation, anti-aliased |
| `FONT_SDF` | SDF font generation, requires external shader |
| `GAMEPAD_AXIS_LEFT_TRIGGER` | Gamepad back trigger left, pressure level: [1..-1] |
| `GAMEPAD_AXIS_LEFT_X` | Gamepad left stick X axis |
| `GAMEPAD_AXIS_LEFT_Y` | Gamepad left stick Y axis |
| `GAMEPAD_AXIS_RIGHT_TRIGGER` | Gamepad back trigger right, pressure level: [1..-1] |
| `GAMEPAD_AXIS_RIGHT_X` | Gamepad right stick X axis |
| `GAMEPAD_AXIS_RIGHT_Y` | Gamepad right stick Y axis |
| `GAMEPAD_BUTTON_LEFT_FACE_DOWN` | Gamepad left DPAD down button |
| `GAMEPAD_BUTTON_LEFT_FACE_LEFT` | Gamepad left DPAD left button |
| `GAMEPAD_BUTTON_LEFT_FACE_RIGHT` | Gamepad left DPAD right button |
| `GAMEPAD_BUTTON_LEFT_FACE_UP` | Gamepad left DPAD up button |
| `GAMEPAD_BUTTON_LEFT_THUMB` | Gamepad joystick pressed button left |
| `GAMEPAD_BUTTON_LEFT_TRIGGER_1` | Gamepad top/back trigger left (first), it could be a trailing button |
| `GAMEPAD_BUTTON_LEFT_TRIGGER_2` | Gamepad top/back trigger left (second), it could be a trailing button |
| `GAMEPAD_BUTTON_MIDDLE` | Gamepad center buttons, middle one (i.e. PS3: PS, Xbox: XBOX) |
| `GAMEPAD_BUTTON_MIDDLE_LEFT` | Gamepad center buttons, left one (i.e. PS3: Select) |
| `GAMEPAD_BUTTON_MIDDLE_RIGHT` | Gamepad center buttons, right one (i.e. PS3: Start) |
| `GAMEPAD_BUTTON_RIGHT_FACE_DOWN` | Gamepad right button down (i.e. PS3: Cross, Xbox: A) |
| `GAMEPAD_BUTTON_RIGHT_FACE_LEFT` | Gamepad right button left (i.e. PS3: Square, Xbox: X) |
| `GAMEPAD_BUTTON_RIGHT_FACE_RIGHT` | Gamepad right button right (i.e. PS3: Circle, Xbox: B) |
| `GAMEPAD_BUTTON_RIGHT_FACE_UP` | Gamepad right button up (i.e. PS3: Triangle, Xbox: Y) |
| `GAMEPAD_BUTTON_RIGHT_THUMB` | Gamepad joystick pressed button right |
| `GAMEPAD_BUTTON_RIGHT_TRIGGER_1` | Gamepad top/back trigger right (first), it could be a trailing button |
| `GAMEPAD_BUTTON_RIGHT_TRIGGER_2` | Gamepad top/back trigger right (second), it could be a trailing button |
| `GAMEPAD_BUTTON_UNKNOWN` | Unknown button, for error checking |
| `GESTURE_DOUBLETAP` | Double tap gesture |
| `GESTURE_DRAG` | Drag gesture |
| `GESTURE_HOLD` | Hold gesture |
| `GESTURE_NONE` | No gesture |
| `GESTURE_PINCH_IN` | Pinch in gesture |
| `GESTURE_PINCH_OUT` | Pinch out gesture |
| `GESTURE_SWIPE_DOWN` | Swipe down gesture |
| `GESTURE_SWIPE_LEFT` | Swipe left gesture |
| `GESTURE_SWIPE_RIGHT` | Swipe right gesture |
| `GESTURE_SWIPE_UP` | Swipe up gesture |
| `GESTURE_TAP` | Tap gesture |
| `KEY_A` | Key: A \| a |
| `KEY_APOSTROPHE` | Key: ' |
| `KEY_B` | Key: B \| b |
| `KEY_BACK` | Key: Android back button |
| `KEY_BACKSLASH` | Key: '\' |
| `KEY_BACKSPACE` | Key: Backspace |
| `KEY_C` | Key: C \| c |
| `KEY_CAPS_LOCK` | Key: Caps lock |
| `KEY_COMMA` | Key: , |
| `KEY_D` | Key: D \| d |
| `KEY_DELETE` | Key: Del |
| `KEY_DOWN` | Key: Cursor down |
| `KEY_E` | Key: E \| e |
| `KEY_EIGHT` | Key: 8 |
| `KEY_END` | Key: End |
| `KEY_ENTER` | Key: Enter |
| `KEY_EQUAL` | Key: = |
| `KEY_ESCAPE` | Key: Esc |
| `KEY_F` | Key: F \| f |
| `KEY_F1` | Key: F1 |
| `KEY_F10` | Key: F10 |
| `KEY_F11` | Key: F11 |
| `KEY_F12` | Key: F12 |
| `KEY_F2` | Key: F2 |
| `KEY_F3` | Key: F3 |
| `KEY_F4` | Key: F4 |
| `KEY_F5` | Key: F5 |
| `KEY_F6` | Key: F6 |
| `KEY_F7` | Key: F7 |
| `KEY_F8` | Key: F8 |
| `KEY_F9` | Key: F9 |
| `KEY_FIVE` | Key: 5 |
| `KEY_FOUR` | Key: 4 |
| `KEY_G` | Key: G \| g |
| `KEY_GRAVE` | Key: ` |
| `KEY_H` | Key: H \| h |
| `KEY_HOME` | Key: Home |
| `KEY_I` | Key: I \| i |
| `KEY_INSERT` | Key: Ins |
| `KEY_J` | Key: J \| j |
| `KEY_K` | Key: K \| k |
| `KEY_KB_MENU` | Key: KB menu |
| `KEY_KP_0` | Key: Keypad 0 |
| `KEY_KP_1` | Key: Keypad 1 |
| `KEY_KP_2` | Key: Keypad 2 |
| `KEY_KP_3` | Key: Keypad 3 |
| `KEY_KP_4` | Key: Keypad 4 |
| `KEY_KP_5` | Key: Keypad 5 |
| `KEY_KP_6` | Key: Keypad 6 |
| `KEY_KP_7` | Key: Keypad 7 |
| `KEY_KP_8` | Key: Keypad 8 |
| `KEY_KP_9` | Key: Keypad 9 |
| `KEY_KP_ADD` | Key: Keypad + |
| `KEY_KP_DECIMAL` | Key: Keypad . |
| `KEY_KP_DIVIDE` | Key: Keypad / |
| `KEY_KP_ENTER` | Key: Keypad Enter |
| `KEY_KP_EQUAL` | Key: Keypad = |
| `KEY_KP_MULTIPLY` | Key: Keypad * |
| `KEY_KP_SUBTRACT` | Key: Keypad - |
| `KEY_L` | Key: L \| l |
| `KEY_LEFT` | Key: Cursor left |
| `KEY_LEFT_ALT` | Key: Alt left |
| `KEY_LEFT_BRACKET` | Key: [ |
| `KEY_LEFT_CONTROL` | Key: Control left |
| `KEY_LEFT_SHIFT` | Key: Shift left |
| `KEY_LEFT_SUPER` | Key: Super left |
| `KEY_M` | Key: M \| m |
| `KEY_MENU` | Key: Android menu button |
| `KEY_MINUS` | Key: - |
| `KEY_N` | Key: N \| n |
| `KEY_NINE` | Key: 9 |
| `KEY_NULL` | Key: NULL, used for no key pressed |
| `KEY_NUM_LOCK` | Key: Num lock |
| `KEY_O` | Key: O \| o |
| `KEY_ONE` | Key: 1 |
| `KEY_P` | Key: P \| p |
| `KEY_PAGE_DOWN` | Key: Page down |
| `KEY_PAGE_UP` | Key: Page up |
| `KEY_PAUSE` | Key: Pause |
| `KEY_PERIOD` | Key: . |
| `KEY_PRINT_SCREEN` | Key: Print screen |
| `KEY_Q` | Key: Q \| q |
| `KEY_R` | Key: R \| r |
| `KEY_RIGHT` | Key: Cursor right |
| `KEY_RIGHT_ALT` | Key: Alt right |
| `KEY_RIGHT_BRACKET` | Key: ] |
| `KEY_RIGHT_CONTROL` | Key: Control right |
| `KEY_RIGHT_SHIFT` | Key: Shift right |
| `KEY_RIGHT_SUPER` | Key: Super right |
| `KEY_S` | Key: S \| s |
| `KEY_SCROLL_LOCK` | Key: Scroll down |
| `KEY_SEMICOLON` | Key: ; |
| `KEY_SEVEN` | Key: 7 |
| `KEY_SIX` | Key: 6 |
| `KEY_SLASH` | Key: / |
| `KEY_SPACE` | Key: Space |
| `KEY_T` | Key: T \| t |
| `KEY_TAB` | Key: Tab |
| `KEY_THREE` | Key: 3 |
| `KEY_TWO` | Key: 2 |
| `KEY_U` | Key: U \| u |
| `KEY_UP` | Key: Cursor up |
| `KEY_V` | Key: V \| v |
| `KEY_VOLUME_DOWN` | Key: Android volume down button |
| `KEY_VOLUME_UP` | Key: Android volume up button |
| `KEY_W` | Key: W \| w |
| `KEY_X` | Key: X \| x |
| `KEY_Y` | Key: Y \| y |
| `KEY_Z` | Key: Z \| z |
| `KEY_ZERO` | Key: 0 |
| `link_cocoa` | The frameworks raylib's bundled GLFW needs. |
| `link_dl` | GLFW and miniaudio load X11, OpenGL and the audio backends at run time, so no development libraries are linked. |
| `link_user32` | The Windows libraries raylib's bundled GLFW and audio code call. |
| `LOG_ALL` | Display all logs |
| `LOG_DEBUG` | Debug logging, used for internal debugging, it should be disabled on release builds |
| `LOG_ERROR` | Error logging, used on unrecoverable failures |
| `LOG_FATAL` | Fatal logging, used to abort program: exit(EXIT_FAILURE) |
| `LOG_INFO` | Info logging, used for program execution info |
| `LOG_NONE` | Disable logging |
| `LOG_TRACE` | Trace logging, intended for internal use only |
| `LOG_WARNING` | Warning logging, used on recoverable failures |
| `MATERIAL_MAP_ALBEDO` | Albedo material (same as: MATERIAL_MAP_DIFFUSE) |
| `MATERIAL_MAP_BRDF` | Brdf material |
| `MATERIAL_MAP_CUBEMAP` | Cubemap material (NOTE: Uses GL_TEXTURE_CUBE_MAP) |
| `MATERIAL_MAP_EMISSION` | Emission material |
| `MATERIAL_MAP_HEIGHT` | Heightmap material |
| `MATERIAL_MAP_IRRADIANCE` | Irradiance material (NOTE: Uses GL_TEXTURE_CUBE_MAP) |
| `MATERIAL_MAP_METALNESS` | Metalness material (same as: MATERIAL_MAP_SPECULAR) |
| `MATERIAL_MAP_NORMAL` | Normal material |
| `MATERIAL_MAP_OCCLUSION` | Ambient occlusion material |
| `MATERIAL_MAP_PREFILTER` | Prefilter material (NOTE: Uses GL_TEXTURE_CUBE_MAP) |
| `MATERIAL_MAP_ROUGHNESS` | Roughness material |
| `MOUSE_BUTTON_BACK` | Mouse button back (advanced mouse device) |
| `MOUSE_BUTTON_EXTRA` | Mouse button extra (advanced mouse device) |
| `MOUSE_BUTTON_FORWARD` | Mouse button forward (advanced mouse device) |
| `MOUSE_BUTTON_LEFT` | Mouse button left |
| `MOUSE_BUTTON_MIDDLE` | Mouse button middle (pressed wheel) |
| `MOUSE_BUTTON_RIGHT` | Mouse button right |
| `MOUSE_BUTTON_SIDE` | Mouse button side (advanced mouse device) |
| `MOUSE_CURSOR_ARROW` | Arrow shape |
| `MOUSE_CURSOR_CROSSHAIR` | Cross shape |
| `MOUSE_CURSOR_DEFAULT` | Default pointer shape |
| `MOUSE_CURSOR_IBEAM` | Text writing cursor shape |
| `MOUSE_CURSOR_NOT_ALLOWED` | The operation-not-allowed shape |
| `MOUSE_CURSOR_POINTING_HAND` | Pointing hand cursor |
| `MOUSE_CURSOR_RESIZE_ALL` | The omnidirectional resize/move cursor shape |
| `MOUSE_CURSOR_RESIZE_EW` | Horizontal resize/move arrow shape |
| `MOUSE_CURSOR_RESIZE_NESW` | The top-right to bottom-left diagonal resize/move arrow shape |
| `MOUSE_CURSOR_RESIZE_NS` | Vertical resize/move arrow shape |
| `MOUSE_CURSOR_RESIZE_NWSE` | Top-left to bottom-right diagonal resize/move arrow shape |
| `MOUSE_LEFT_BUTTON` | Add backwards compatibility support for deprecated names |
| `NPATCH_NINE_PATCH` | Npatch layout: 3x3 tiles |
| `NPATCH_THREE_PATCH_HORIZONTAL` | Npatch layout: 3x1 tiles |
| `NPATCH_THREE_PATCH_VERTICAL` | Npatch layout: 1x3 tiles |
| `PIXELFORMAT_COMPRESSED_ASTC_4x4_RGBA` | 8 bpp |
| `PIXELFORMAT_COMPRESSED_ASTC_8x8_RGBA` | 2 bpp |
| `PIXELFORMAT_COMPRESSED_DXT1_RGB` | 4 bpp (no alpha) |
| `PIXELFORMAT_COMPRESSED_DXT1_RGBA` | 4 bpp (1 bit alpha) |
| `PIXELFORMAT_COMPRESSED_DXT3_RGBA` | 8 bpp |
| `PIXELFORMAT_COMPRESSED_DXT5_RGBA` | 8 bpp |
| `PIXELFORMAT_COMPRESSED_ETC1_RGB` | 4 bpp |
| `PIXELFORMAT_COMPRESSED_ETC2_EAC_RGBA` | 8 bpp |
| `PIXELFORMAT_COMPRESSED_ETC2_RGB` | 4 bpp |
| `PIXELFORMAT_COMPRESSED_PVRT_RGB` | 4 bpp |
| `PIXELFORMAT_COMPRESSED_PVRT_RGBA` | 4 bpp |
| `PIXELFORMAT_UNCOMPRESSED_GRAY_ALPHA` | 8*2 bpp (2 channels) |
| `PIXELFORMAT_UNCOMPRESSED_GRAYSCALE` | 8 bit per pixel (no alpha) |
| `PIXELFORMAT_UNCOMPRESSED_R16` | 16 bpp (1 channel - half float) |
| `PIXELFORMAT_UNCOMPRESSED_R16G16B16` | 16*3 bpp (3 channels - half float) |
| `PIXELFORMAT_UNCOMPRESSED_R16G16B16A16` | 16*4 bpp (4 channels - half float) |
| `PIXELFORMAT_UNCOMPRESSED_R32` | 32 bpp (1 channel - float) |
| `PIXELFORMAT_UNCOMPRESSED_R32G32B32` | 32*3 bpp (3 channels - float) |
| `PIXELFORMAT_UNCOMPRESSED_R32G32B32A32` | 32*4 bpp (4 channels - float) |
| `PIXELFORMAT_UNCOMPRESSED_R4G4B4A4` | 16 bpp (4 bit alpha) |
| `PIXELFORMAT_UNCOMPRESSED_R5G5B5A1` | 16 bpp (1 bit alpha) |
| `PIXELFORMAT_UNCOMPRESSED_R5G6B5` | 16 bpp |
| `PIXELFORMAT_UNCOMPRESSED_R8G8B8` | 24 bpp |
| `PIXELFORMAT_UNCOMPRESSED_R8G8B8A8` | 32 bpp |
| `RL_ATTACHMENT_COLOR_CHANNEL0` | Framebuffer attachment type: color 0 |
| `RL_ATTACHMENT_COLOR_CHANNEL1` | Framebuffer attachment type: color 1 |
| `RL_ATTACHMENT_COLOR_CHANNEL2` | Framebuffer attachment type: color 2 |
| `RL_ATTACHMENT_COLOR_CHANNEL3` | Framebuffer attachment type: color 3 |
| `RL_ATTACHMENT_COLOR_CHANNEL4` | Framebuffer attachment type: color 4 |
| `RL_ATTACHMENT_COLOR_CHANNEL5` | Framebuffer attachment type: color 5 |
| `RL_ATTACHMENT_COLOR_CHANNEL6` | Framebuffer attachment type: color 6 |
| `RL_ATTACHMENT_COLOR_CHANNEL7` | Framebuffer attachment type: color 7 |
| `RL_ATTACHMENT_CUBEMAP_NEGATIVE_X` | Framebuffer texture attachment type: cubemap, -X side |
| `RL_ATTACHMENT_CUBEMAP_NEGATIVE_Y` | Framebuffer texture attachment type: cubemap, -Y side |
| `RL_ATTACHMENT_CUBEMAP_NEGATIVE_Z` | Framebuffer texture attachment type: cubemap, -Z side |
| `RL_ATTACHMENT_CUBEMAP_POSITIVE_X` | Framebuffer texture attachment type: cubemap, +X side |
| `RL_ATTACHMENT_CUBEMAP_POSITIVE_Y` | Framebuffer texture attachment type: cubemap, +Y side |
| `RL_ATTACHMENT_CUBEMAP_POSITIVE_Z` | Framebuffer texture attachment type: cubemap, +Z side |
| `RL_ATTACHMENT_DEPTH` | Framebuffer attachment type: depth |
| `RL_ATTACHMENT_RENDERBUFFER` | Framebuffer texture attachment type: renderbuffer |
| `RL_ATTACHMENT_STENCIL` | Framebuffer attachment type: stencil |
| `RL_ATTACHMENT_TEXTURE2D` | Framebuffer texture attachment type: texture2d |
| `RL_BLEND_ADD_COLORS` | Blend textures adding colors (alternative) |
| `RL_BLEND_ADDITIVE` | Blend textures adding colors |
| `RL_BLEND_ALPHA` | Blend textures considering alpha (default) |
| `RL_BLEND_ALPHA_PREMULTIPLY` | Blend premultiplied textures considering alpha |
| `RL_BLEND_COLOR` | GL_BLEND_COLOR |
| `RL_BLEND_CUSTOM` | Blend textures using custom src/dst factors (use rlSetBlendFactors()) |
| `RL_BLEND_CUSTOM_SEPARATE` | Blend textures using custom src/dst factors (use rlSetBlendFactorsSeparate()) |
| `RL_BLEND_DST_ALPHA` | GL_BLEND_DST_ALPHA |
| `RL_BLEND_DST_RGB` | GL_BLEND_DST_RGB |
| `RL_BLEND_EQUATION` | GL_BLEND_EQUATION |
| `RL_BLEND_EQUATION_ALPHA` | GL_BLEND_EQUATION_ALPHA |
| `RL_BLEND_EQUATION_RGB` | GL_BLEND_EQUATION_RGB // (Same as BLEND_EQUATION) |
| `RL_BLEND_MULTIPLIED` | Blend textures multiplying colors |
| `RL_BLEND_SRC_ALPHA` | GL_BLEND_SRC_ALPHA |
| `RL_BLEND_SRC_RGB` | GL_BLEND_SRC_RGB |
| `RL_BLEND_SUBTRACT_COLORS` | Blend textures subtracting colors (alternative) |
| `RL_COMPUTE_SHADER` | GL_COMPUTE_SHADER |
| `RL_CONSTANT_ALPHA` | GL_CONSTANT_ALPHA |
| `RL_CONSTANT_COLOR` | GL_CONSTANT_COLOR |
| `RL_CULL_DISTANCE_FAR` | Default far cull distance |
| `RL_CULL_DISTANCE_NEAR` | Default near cull distance |
| `RL_DEFAULT_BATCH_BUFFER_ELEMENTS` | This is the maximum amount of elements (quads) per batch NOTE: Be careful with text, every letter maps to a quad |
| `RL_DEFAULT_BATCH_BUFFERS` | Default number of batch buffers (multi-buffering) |
| `RL_DEFAULT_BATCH_DRAWCALLS` | Default number of batch draw calls (by state changes: mode, texture) |
| `RL_DEFAULT_BATCH_MAX_TEXTURE_UNITS` | Maximum number of textures units that can be activated on batch drawing (SetShaderValueTexture()) |
| `RL_DRAW_FRAMEBUFFER` | GL_DRAW_FRAMEBUFFER |
| `RL_DST_ALPHA` | GL_DST_ALPHA |
| `RL_DST_COLOR` | GL_DST_COLOR |
| `RL_DYNAMIC_COPY` | GL_DYNAMIC_COPY |
| `RL_DYNAMIC_DRAW` | GL_DYNAMIC_DRAW |
| `RL_DYNAMIC_READ` | GL_DYNAMIC_READ |
| `RL_FLOAT` | GL_FLOAT |
| `RL_FRAGMENT_SHADER` | GL_FRAGMENT_SHADER |
| `RL_FUNC_ADD` | GL_FUNC_ADD |
| `RL_FUNC_REVERSE_SUBTRACT` | GL_FUNC_REVERSE_SUBTRACT |
| `RL_FUNC_SUBTRACT` | GL_FUNC_SUBTRACT |
| `RL_LINES` | GL_LINES |
| `RL_LOG_ALL` | Display all logs |
| `RL_LOG_DEBUG` | Debug logging, used for internal debugging, it should be disabled on release builds |
| `RL_LOG_ERROR` | Error logging, used on unrecoverable failures |
| `RL_LOG_FATAL` | Fatal logging, used to abort program: exit(EXIT_FAILURE) |
| `RL_LOG_INFO` | Info logging, used for program execution info |
| `RL_LOG_NONE` | Disable logging |
| `RL_LOG_TRACE` | Trace logging, intended for internal use only |
| `RL_LOG_WARNING` | Warning logging, used on recoverable failures |
| `RL_MAX` | GL_MAX |
| `RL_MAX_MATRIX_STACK_SIZE` | Maximum size of Matrix stack |
| `RL_MAX_SHADER_LOCATIONS` | Maximum number of shader locations supported |
| `RL_MIN` | GL_MIN |
| `RL_MODELVIEW` | GL_MODELVIEW |
| `RL_ONE` | GL_ONE |
| `RL_ONE_MINUS_CONSTANT_ALPHA` | GL_ONE_MINUS_CONSTANT_ALPHA |
| `RL_ONE_MINUS_CONSTANT_COLOR` | GL_ONE_MINUS_CONSTANT_COLOR |
| `RL_ONE_MINUS_DST_ALPHA` | GL_ONE_MINUS_DST_ALPHA |
| `RL_ONE_MINUS_DST_COLOR` | GL_ONE_MINUS_DST_COLOR |
| `RL_ONE_MINUS_SRC_ALPHA` | GL_ONE_MINUS_SRC_ALPHA |
| `RL_ONE_MINUS_SRC_COLOR` | GL_ONE_MINUS_SRC_COLOR |
| `RL_OPENGL_11` | OpenGL 1.1 |
| `RL_OPENGL_21` | OpenGL 2.1 (GLSL 120) |
| `RL_OPENGL_33` | OpenGL 3.3 (GLSL 330) |
| `RL_OPENGL_43` | OpenGL 4.3 (using GLSL 330) |
| `RL_OPENGL_ES_20` | OpenGL ES 2.0 (GLSL 100) |
| `RL_OPENGL_ES_30` | OpenGL ES 3.0 (GLSL 300 es) |
| `RL_OPENGL_SOFTWARE` | Software rendering |
| `RL_PIXELFORMAT_COMPRESSED_ASTC_4x4_RGBA` | 8 bpp |
| `RL_PIXELFORMAT_COMPRESSED_ASTC_8x8_RGBA` | 2 bpp |
| `RL_PIXELFORMAT_COMPRESSED_DXT1_RGB` | 4 bpp (no alpha) |
| `RL_PIXELFORMAT_COMPRESSED_DXT1_RGBA` | 4 bpp (1 bit alpha) |
| `RL_PIXELFORMAT_COMPRESSED_DXT3_RGBA` | 8 bpp |
| `RL_PIXELFORMAT_COMPRESSED_DXT5_RGBA` | 8 bpp |
| `RL_PIXELFORMAT_COMPRESSED_ETC1_RGB` | 4 bpp |
| `RL_PIXELFORMAT_COMPRESSED_ETC2_EAC_RGBA` | 8 bpp |
| `RL_PIXELFORMAT_COMPRESSED_ETC2_RGB` | 4 bpp |
| `RL_PIXELFORMAT_COMPRESSED_PVRT_RGB` | 4 bpp |
| `RL_PIXELFORMAT_COMPRESSED_PVRT_RGBA` | 4 bpp |
| `RL_PIXELFORMAT_UNCOMPRESSED_GRAY_ALPHA` | 8*2 bpp (2 channels) |
| `RL_PIXELFORMAT_UNCOMPRESSED_GRAYSCALE` | 8 bit per pixel (no alpha) |
| `RL_PIXELFORMAT_UNCOMPRESSED_R16` | 16 bpp (1 channel - half float) |
| `RL_PIXELFORMAT_UNCOMPRESSED_R16G16B16` | 16*3 bpp (3 channels - half float) |
| `RL_PIXELFORMAT_UNCOMPRESSED_R16G16B16A16` | 16*4 bpp (4 channels - half float) |
| `RL_PIXELFORMAT_UNCOMPRESSED_R32` | 32 bpp (1 channel - float) |
| `RL_PIXELFORMAT_UNCOMPRESSED_R32G32B32` | 32*3 bpp (3 channels - float) |
| `RL_PIXELFORMAT_UNCOMPRESSED_R32G32B32A32` | 32*4 bpp (4 channels - float) |
| `RL_PIXELFORMAT_UNCOMPRESSED_R4G4B4A4` | 16 bpp (4 bit alpha) |
| `RL_PIXELFORMAT_UNCOMPRESSED_R5G5B5A1` | 16 bpp (1 bit alpha) |
| `RL_PIXELFORMAT_UNCOMPRESSED_R5G6B5` | 16 bpp |
| `RL_PIXELFORMAT_UNCOMPRESSED_R8G8B8` | 24 bpp |
| `RL_PIXELFORMAT_UNCOMPRESSED_R8G8B8A8` | 32 bpp |
| `RL_PROJECTION` | GL_PROJECTION |
| `RL_QUADS` | GL_QUADS |
| `RL_READ_FRAMEBUFFER` | GL_READ_FRAMEBUFFER |
| `RL_SHADER_ATTRIB_FLOAT` | Shader attribute type: float |
| `RL_SHADER_ATTRIB_VEC2` | Shader attribute type: vec2 (2 float) |
| `RL_SHADER_ATTRIB_VEC3` | Shader attribute type: vec3 (3 float) |
| `RL_SHADER_ATTRIB_VEC4` | Shader attribute type: vec4 (4 float) |
| `RL_SHADER_LOC_COLOR_AMBIENT` | Shader location: vector uniform: ambient color |
| `RL_SHADER_LOC_COLOR_DIFFUSE` | Shader location: vector uniform: diffuse color |
| `RL_SHADER_LOC_COLOR_SPECULAR` | Shader location: vector uniform: specular color |
| `RL_SHADER_LOC_MAP_ALBEDO` | Shader location: sampler2d texture: albedo (same as: RL_SHADER_LOC_MAP_DIFFUSE) |
| `RL_SHADER_LOC_MAP_BRDF` | Shader location: sampler2d texture: brdf |
| `RL_SHADER_LOC_MAP_CUBEMAP` | Shader location: samplerCube texture: cubemap |
| `RL_SHADER_LOC_MAP_EMISSION` | Shader location: sampler2d texture: emission |
| `RL_SHADER_LOC_MAP_HEIGHT` | Shader location: sampler2d texture: height |
| `RL_SHADER_LOC_MAP_IRRADIANCE` | Shader location: samplerCube texture: irradiance |
| `RL_SHADER_LOC_MAP_METALNESS` | Shader location: sampler2d texture: metalness (same as: RL_SHADER_LOC_MAP_SPECULAR) |
| `RL_SHADER_LOC_MAP_NORMAL` | Shader location: sampler2d texture: normal |
| `RL_SHADER_LOC_MAP_OCCLUSION` | Shader location: sampler2d texture: occlusion |
| `RL_SHADER_LOC_MAP_PREFILTER` | Shader location: samplerCube texture: prefilter |
| `RL_SHADER_LOC_MAP_ROUGHNESS` | Shader location: sampler2d texture: roughness |
| `RL_SHADER_LOC_MATRIX_MODEL` | Shader location: matrix uniform: model (transform) |
| `RL_SHADER_LOC_MATRIX_MVP` | Shader location: matrix uniform: model-view-projection |
| `RL_SHADER_LOC_MATRIX_NORMAL` | Shader location: matrix uniform: normal |
| `RL_SHADER_LOC_MATRIX_PROJECTION` | Shader location: matrix uniform: projection |
| `RL_SHADER_LOC_MATRIX_VIEW` | Shader location: matrix uniform: view (camera transform) |
| `RL_SHADER_LOC_VECTOR_VIEW` | Shader location: vector uniform: view |
| `RL_SHADER_LOC_VERTEX_COLOR` | Shader location: vertex attribute: color |
| `RL_SHADER_LOC_VERTEX_NORMAL` | Shader location: vertex attribute: normal |
| `RL_SHADER_LOC_VERTEX_POSITION` | Shader location: vertex attribute: position |
| `RL_SHADER_LOC_VERTEX_TANGENT` | Shader location: vertex attribute: tangent |
| `RL_SHADER_LOC_VERTEX_TEXCOORD01` | Shader location: vertex attribute: texcoord01 |
| `RL_SHADER_LOC_VERTEX_TEXCOORD02` | Shader location: vertex attribute: texcoord02 |
| `RL_SHADER_UNIFORM_FLOAT` | Shader uniform type: float |
| `RL_SHADER_UNIFORM_INT` | Shader uniform type: int |
| `RL_SHADER_UNIFORM_IVEC2` | Shader uniform type: ivec2 (2 int) |
| `RL_SHADER_UNIFORM_IVEC3` | Shader uniform type: ivec3 (3 int) |
| `RL_SHADER_UNIFORM_IVEC4` | Shader uniform type: ivec4 (4 int) |
| `RL_SHADER_UNIFORM_SAMPLER2D` | Shader uniform type: sampler2d |
| `RL_SHADER_UNIFORM_UINT` | Shader uniform type: unsigned int |
| `RL_SHADER_UNIFORM_UIVEC2` | Shader uniform type: uivec2 (2 unsigned int) |
| `RL_SHADER_UNIFORM_UIVEC3` | Shader uniform type: uivec3 (3 unsigned int) |
| `RL_SHADER_UNIFORM_UIVEC4` | Shader uniform type: uivec4 (4 unsigned int) |
| `RL_SHADER_UNIFORM_VEC2` | Shader uniform type: vec2 (2 float) |
| `RL_SHADER_UNIFORM_VEC3` | Shader uniform type: vec3 (3 float) |
| `RL_SHADER_UNIFORM_VEC4` | Shader uniform type: vec4 (4 float) |
| `RL_SRC_ALPHA` | GL_SRC_ALPHA |
| `RL_SRC_ALPHA_SATURATE` | GL_SRC_ALPHA_SATURATE |
| `RL_SRC_COLOR` | GL_SRC_COLOR |
| `RL_STATIC_COPY` | GL_STATIC_COPY |
| `RL_STATIC_DRAW` | GL_STATIC_DRAW |
| `RL_STATIC_READ` | GL_STATIC_READ |
| `RL_STREAM_COPY` | GL_STREAM_COPY |
| `RL_STREAM_DRAW` | GL_STREAM_DRAW |
| `RL_STREAM_READ` | GL_STREAM_READ |
| `RL_TEXTURE` | GL_TEXTURE |
| `RL_TEXTURE_FILTER_ANISOTROPIC` | Anisotropic filter (custom identifier) |
| `RL_TEXTURE_FILTER_ANISOTROPIC_16X` | Anisotropic filtering 16x |
| `RL_TEXTURE_FILTER_ANISOTROPIC_4X` | Anisotropic filtering 4x |
| `RL_TEXTURE_FILTER_ANISOTROPIC_8X` | Anisotropic filtering 8x |
| `RL_TEXTURE_FILTER_BILINEAR` | Linear filtering |
| `RL_TEXTURE_FILTER_LINEAR` | GL_LINEAR |
| `RL_TEXTURE_FILTER_LINEAR_MIP_NEAREST` | GL_LINEAR_MIPMAP_NEAREST |
| `RL_TEXTURE_FILTER_MIP_LINEAR` | GL_LINEAR_MIPMAP_LINEAR |
| `RL_TEXTURE_FILTER_MIP_NEAREST` | GL_NEAREST_MIPMAP_NEAREST |
| `RL_TEXTURE_FILTER_NEAREST` | GL_NEAREST |
| `RL_TEXTURE_FILTER_NEAREST_MIP_LINEAR` | GL_NEAREST_MIPMAP_LINEAR |
| `RL_TEXTURE_FILTER_POINT` | No filter, pixel approximation |
| `RL_TEXTURE_FILTER_TRILINEAR` | Trilinear filtering (linear with mipmaps) |
| `RL_TEXTURE_MAG_FILTER` | GL_TEXTURE_MAG_FILTER |
| `RL_TEXTURE_MIN_FILTER` | GL_TEXTURE_MIN_FILTER |
| `RL_TEXTURE_MIPMAP_BIAS_RATIO` | Texture mipmap bias, percentage ratio (custom identifier) |
| `RL_TEXTURE_WRAP_CLAMP` | GL_CLAMP_TO_EDGE |
| `RL_TEXTURE_WRAP_MIRROR_CLAMP` | GL_MIRROR_CLAMP_EXT |
| `RL_TEXTURE_WRAP_MIRROR_REPEAT` | GL_MIRRORED_REPEAT |
| `RL_TEXTURE_WRAP_REPEAT` | GL_REPEAT |
| `RL_TEXTURE_WRAP_S` | GL_TEXTURE_WRAP_S |
| `RL_TEXTURE_WRAP_T` | GL_TEXTURE_WRAP_T |
| `RL_TRIANGLES` | GL_TRIANGLES |
| `RL_UNSIGNED_BYTE` | GL_UNSIGNED_BYTE |
| `RL_VERTEX_SHADER` | GL_VERTEX_SHADER |
| `RL_ZERO` | GL_ZERO |
| `SHADER_ATTRIB_FLOAT` | Shader attribute type: float |
| `SHADER_ATTRIB_VEC2` | Shader attribute type: vec2 (2 float) |
| `SHADER_ATTRIB_VEC3` | Shader attribute type: vec3 (3 float) |
| `SHADER_ATTRIB_VEC4` | Shader attribute type: vec4 (4 float) |
| `SHADER_LOC_COLOR_AMBIENT` | Shader location: vector uniform: ambient color |
| `SHADER_LOC_COLOR_DIFFUSE` | Shader location: vector uniform: diffuse color |
| `SHADER_LOC_COLOR_SPECULAR` | Shader location: vector uniform: specular color |
| `SHADER_LOC_MAP_ALBEDO` | Shader location: sampler2d texture: albedo (same as: SHADER_LOC_MAP_DIFFUSE) |
| `SHADER_LOC_MAP_BRDF` | Shader location: sampler2d texture: brdf |
| `SHADER_LOC_MAP_CUBEMAP` | Shader location: samplerCube texture: cubemap |
| `SHADER_LOC_MAP_EMISSION` | Shader location: sampler2d texture: emission |
| `SHADER_LOC_MAP_HEIGHT` | Shader location: sampler2d texture: heightmap |
| `SHADER_LOC_MAP_IRRADIANCE` | Shader location: samplerCube texture: irradiance |
| `SHADER_LOC_MAP_METALNESS` | Shader location: sampler2d texture: metalness (same as: SHADER_LOC_MAP_SPECULAR) |
| `SHADER_LOC_MAP_NORMAL` | Shader location: sampler2d texture: normal |
| `SHADER_LOC_MAP_OCCLUSION` | Shader location: sampler2d texture: occlusion |
| `SHADER_LOC_MAP_PREFILTER` | Shader location: samplerCube texture: prefilter |
| `SHADER_LOC_MAP_ROUGHNESS` | Shader location: sampler2d texture: roughness |
| `SHADER_LOC_MATRIX_BONETRANSFORMS` | Shader location: matrix attribute: bone transforms (animation) |
| `SHADER_LOC_MATRIX_MODEL` | Shader location: matrix uniform: model (transform) |
| `SHADER_LOC_MATRIX_MVP` | Shader location: matrix uniform: model-view-projection |
| `SHADER_LOC_MATRIX_NORMAL` | Shader location: matrix uniform: normal |
| `SHADER_LOC_MATRIX_PROJECTION` | Shader location: matrix uniform: projection |
| `SHADER_LOC_MATRIX_VIEW` | Shader location: matrix uniform: view (camera transform) |
| `SHADER_LOC_VECTOR_VIEW` | Shader location: vector uniform: view |
| `SHADER_LOC_VERTEX_BONEIDS` | Shader location: vertex attribute: bone indices |
| `SHADER_LOC_VERTEX_BONEWEIGHTS` | Shader location: vertex attribute: bone weights |
| `SHADER_LOC_VERTEX_COLOR` | Shader location: vertex attribute: color |
| `SHADER_LOC_VERTEX_INSTANCETRANSFORM` | Shader location: vertex attribute: instance transforms |
| `SHADER_LOC_VERTEX_NORMAL` | Shader location: vertex attribute: normal |
| `SHADER_LOC_VERTEX_POSITION` | Shader location: vertex attribute: position |
| `SHADER_LOC_VERTEX_TANGENT` | Shader location: vertex attribute: tangent |
| `SHADER_LOC_VERTEX_TEXCOORD01` | Shader location: vertex attribute: texcoord01 |
| `SHADER_LOC_VERTEX_TEXCOORD02` | Shader location: vertex attribute: texcoord02 |
| `SHADER_UNIFORM_FLOAT` | Shader uniform type: float |
| `SHADER_UNIFORM_INT` | Shader uniform type: int |
| `SHADER_UNIFORM_IVEC2` | Shader uniform type: ivec2 (2 int) |
| `SHADER_UNIFORM_IVEC3` | Shader uniform type: ivec3 (3 int) |
| `SHADER_UNIFORM_IVEC4` | Shader uniform type: ivec4 (4 int) |
| `SHADER_UNIFORM_SAMPLER2D` | Shader uniform type: sampler2d |
| `SHADER_UNIFORM_UINT` | Shader uniform type: unsigned int |
| `SHADER_UNIFORM_UIVEC2` | Shader uniform type: uivec2 (2 unsigned int) |
| `SHADER_UNIFORM_UIVEC3` | Shader uniform type: uivec3 (3 unsigned int) |
| `SHADER_UNIFORM_UIVEC4` | Shader uniform type: uivec4 (4 unsigned int) |
| `SHADER_UNIFORM_VEC2` | Shader uniform type: vec2 (2 float) |
| `SHADER_UNIFORM_VEC3` | Shader uniform type: vec3 (3 float) |
| `SHADER_UNIFORM_VEC4` | Shader uniform type: vec4 (4 float) |
| `TEXTURE_FILTER_ANISOTROPIC_16X` | Anisotropic filtering 16x |
| `TEXTURE_FILTER_ANISOTROPIC_4X` | Anisotropic filtering 4x |
| `TEXTURE_FILTER_ANISOTROPIC_8X` | Anisotropic filtering 8x |
| `TEXTURE_FILTER_BILINEAR` | Linear filtering |
| `TEXTURE_FILTER_POINT` | No filter, pixel approximation |
| `TEXTURE_FILTER_TRILINEAR` | Trilinear filtering (linear with mipmaps) |
| `TEXTURE_WRAP_CLAMP` | Clamps texture to edge pixel in tiled mode |
| `TEXTURE_WRAP_MIRROR_CLAMP` | Mirrors and clamps to border the texture in tiled mode |
| `TEXTURE_WRAP_MIRROR_REPEAT` | Mirrors and repeats the texture in tiled mode |
| `TEXTURE_WRAP_REPEAT` | Repeats texture in tiled mode |

## Procedures

| Name | Summary |
| --- | --- |
| `CheckCollisionRecs` | Basic shapes collision detection functions |
| `CheckCollisionSpheres` | Collision detection functions |
| `ClearBackground` | Drawing-related functions |
| `ColorIsEqual` | Color/pixel related functions |
| `CompressData` | Compression/Encoding functionality |
| `DrawFPS` | Text drawing functions |
| `DrawLine3D` | Basic geometric 3D shapes drawing functions |
| `DrawModel` | Model drawing functions |
| `DrawPixel` | Basic shapes drawing functions |
| `DrawSplineLinear` | Splines drawing functions |
| `DrawTexture` | Texture drawing functions |
| `GenImageColor` | Image generation functions |
| `GenMeshPoly` | Mesh generation functions |
| `GenTextureMipmaps` | Texture configuration functions |
| `GetFontDefault` | Font loading/unloading functions |
| `GetScreenToWorldRay` | Screen-space-related functions |
| `GetSplinePointLinear` | Spline segment point evaluation functions, for a provided t [0.0f .. 1.0f] |
| `GetTouchX` | Input-related functions: touch |
| `ImageClearBackground` | Image drawing functions NOTE: Image software-rendering functions (CPU) |
| `ImageCopy` | Image manipulation functions |
| `InitAudioDevice` | Audio device management functions |
| `InitWindow` | Window-related functions |
| `IsGamepadAvailable` | Input-related functions: gamepads |
| `IsKeyPressed` | Input-related functions: keyboard |
| `IsMouseButtonPressed` | Input-related functions: mouse |
| `LoadAudioStream` | AudioStream management functions |
| `LoadAutomationEventList` | Automation events functionality |
| `LoadFileData` | File system management functions |
| `LoadImage` | Image loading functions NOTE: These functions do not require GPU access |
| `LoadMaterials` | Material loading/unloading functions |
| `LoadModel` | Model management functions |
| `LoadModelAnimations` | Model animations loading/unloading functions |
| `LoadMusicStream` | Music management functions |
| `LoadShader` | Shader management functions NOTE: Shader functionality is not available on OpenGL 1.1 |
| `LoadTextLines` | Text strings management functions (no UTF-8 strings, only byte chars) WARNING 1: Most of these functions use internal static buffers[], it's recommended to store returned data on user-side for re-use... |
| `LoadTexture` | Texture loading functions NOTE: These functions require GPU access |
| `LoadUTF8` | Text codepoints management functions (unicode characters) |
| `LoadVrStereoConfig` | VR stereo config functions for VR simulator |
| `LoadWave` | Wave/Sound loading/unloading functions |
| `MemAlloc` | Memory management, using internal allocators |
| `PlaySound` | Wave/Sound management functions |
| `rlActiveTextureSlot` | Textures state |
| `rlBegin` | Functions Declaration - Vertex level operations |
| `rlBindImageTexture` | Buffer management |
| `rlComputeShaderDispatch` | Compute shader management |
| `rlCopyFramebuffer` | WARNING: Copy and resize framebuffer functionality only defined for software backend |
| `rlEnableColorBlend` | General render state |
| `rlEnableFramebuffer` | Framebuffer state |
| `rlEnableShader` | Shader state |
| `rlEnableVertexArray` | Vertex buffers state |
| `rlGetMatrixModelview` | Matrix state management |
| `rlglInit` | Functions Declaration - rlgl functionality rlgl initialization functions |
| `rlLoadDrawCube` | Quick and dirty cube/quad buffers load->draw->unload |
| `rlLoadFramebuffer` | Framebuffer management (fbo) |
| `rlLoadRenderBatch` | Render batch management NOTE: rlgl provides a default render batch to behave like OpenGL 1.1 immediate mode but this render batch API is exposed in case of custom batches are required |
| `rlLoadShader` | Shaders management |
| `rlLoadShaderBuffer` | Shader buffer storage object management (ssbo) |
| `rlLoadTexture` | Textures management |
| `rlLoadVertexArray` | Vertex buffers management |
| `SetGesturesEnabled` | Gestures and Touch Handling Functions (Module: rgestures) |
| `SetLoadFileDataCallback` | File access custom callbacks WARNING: Callbacks setup is intended for advanced users |
| `SetRandomSeed` | Random values generation functions |
| `SetShapesTexture` | Basic Shapes Drawing Functions (Module: shapes) Set texture and rectangle to be used on shapes drawing NOTE: It can be useful when using basic shapes and one single font, defining a font char white... |
| `SetTargetFPS` | Timing-related functions |
| `SetTextLineSpacing` | Text font info functions |
| `SetTraceLogLevel` | Logging system |
| `ShowCursor` | Cursor-related functions |
| `SwapScreenBuffer` | Custom frame control functions NOTE: Those functions are intended for advanced users that want full control over the frame processing By default EndDrawing() does this job: draws everything +... |
| `TakeScreenshot` | Misc. functions |
| `UpdateCamera` | Camera System Functions (Module: rcamera) |
| `UploadMesh` | Mesh management functions |

The docs site also lists 783 declarations that have no description.

---

Generated from [`stdlib/Extensions/Raylib/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Raylib/module.jai) and its doc comments.
