# SDL

> **API reference:** [SDL on the docs site](https://jacket.matteopolak.com/api/SDL) has every declaration with its signature, examples and source link.

Bindings to SDL2, a library for windows, input events, audio and OpenGL contexts.

Start it with `SDL_Init`, make a window with `SDL_CreateWindow`, read events with `SDL_PollEvent`, and
finish with `SDL_Quit`.

`Extensions/SDL3` binds SDL 3, which also has the GPU API. This module stays on SDL 2.

## Import

```jai
#import "SDL";
```

## Types

| Name | Summary |
| --- | --- |
| `_SDL_AudioStream` | SDL_AudioStream is a new audio conversion interface. |
| `_SDL_GameController` | The gamecontroller structure used to identify an SDL game controller |
| `_SDL_Haptic` | typedef SDL_Haptic |
| `_SDL_Sensor` | SDL_sensor.h |
| `SDL_ArrayOrder` | Array component order, low byte -> high byte. !!! |
| `SDL_AssertionHandler` | A callback that fires when an SDL assertion fails. |
| `SDL_atomic_t` | A type representing an atomic integer value. |
| `SDL_AudioCallback` | This function is called when the audio device needs more data. |
| `SDL_AudioDeviceEvent` | Audio device event structure (event.adevice.*) |
| `SDL_AudioDeviceID` | SDL Audio Device IDs. |
| `SDL_AudioFormat` | Audio format flags. |
| `SDL_AudioSpec` | The calculated values in this structure are calculated by SDL_OpenAudio(). |
| `SDL_AudioStatus` | name Audio state |
| `SDL_AudioStream` | SDL_AudioStream is a new audio conversion interface. |
| `SDL_BitmapOrder` | Bitmap pixel order, high bit -> low bit. |
| `SDL_BlendFactor` | The normalized factor used to multiply pixel components |
| `SDL_BlendMode` | The blend mode used in SDL_RenderCopy() and drawing operations. |
| `SDL_BlendOperation` | The blend operation used when combining source and destination pixel components |
| `SDL_blit` | The type of function used for surface blitting functions. |
| `SDL_Color` | The bits of this structure can be directly reinterpreted as an integer-packed color which uses the SDL_PIXELFORMAT_RGBA32 format (SDL_PIXELFORMAT_ABGR8888 on little-endian systems and... |
| `SDL_CommonEvent` | Fields shared by every event |
| `SDL_cond` | The SDL condition variable structure, defined in SDL_syscond.c |
| `SDL_ControllerAxisEvent` | Game controller axis motion event structure (event.caxis.*) |
| `SDL_ControllerButtonEvent` | Game controller button event structure (event.cbutton.*) |
| `SDL_ControllerDeviceEvent` | Controller device event structure (event.cdevice.*) |
| `SDL_ControllerSensorEvent` | Game controller sensor event structure (event.csensor.*) |
| `SDL_ControllerTouchpadEvent` | Game controller touchpad event structure (event.ctouchpad.*) |
| `SDL_DisplayEvent` | Display state change event data (event.display.*) |
| `SDL_DisplayEventID` | Event subtype for display events |
| `SDL_DisplayMode` | The structure that defines a display mode |
| `SDL_DisplayOrientation` | Display orientation |
| `SDL_DollarGestureEvent` | Dollar Gesture Event (event.dgesture.*) |
| `SDL_DropEvent` | An event used to request a file open by the system (event.drop.*) |
| `SDL_DUMMY_ENUM` | TODO: include/SDL_stdinc.h:422: error: size of array 'SDL_dummy_enum' is negative |
| `SDL_Event` | General event structure |
| `SDL_eventaction` | { |
| `SDL_EventFilter` | A function pointer used for callbacks that watch the event queue. |
| `SDL_EventType` | The types of events that can be delivered. |
| `SDL_FingerID` | A signed 64-bit integer type. |
| `SDL_FlashOperation` | Window flash operation |
| `SDL_FPoint` | The structure that defines a point (floating point) |
| `SDL_FRect` | A rectangle, with the origin at the upper left (floating point). |
| `SDL_GameController` | The gamecontroller structure used to identify an SDL game controller |
| `SDL_GameControllerAxis` | The list of axes available from a controller |
| `SDL_GameControllerButton` | The list of buttons available from a controller |
| `SDL_GameControllerButtonBind` | Get the SDL joystick layer binding for this controller button/axis mapping |
| `SDL_GestureID` | A signed 64-bit integer type. |
| `SDL_GLattr` | OpenGL configuration attributes. |
| `SDL_GLContext` | An opaque handle to an OpenGL context. |
| `SDL_GUID` | An SDL_GUID is a 128-bit identifier. |
| `SDL_Haptic` | typedef SDL_Haptic |
| `SDL_HapticCondition` | A structure containing a template for a Condition effect. |
| `SDL_HapticConstant` | A structure containing a template for a Constant effect. |
| `SDL_HapticCustom` | A structure containing a template for the SDL_HAPTIC_CUSTOM effect. |
| `SDL_HapticDirection` | Structure that represents a haptic direction. |
| `SDL_HapticEffect` | The generic template for any haptic effect. |
| `SDL_HapticLeftRight` | A structure containing a template for a Left/Right effect. |
| `SDL_HapticPeriodic` | A structure containing a template for a Periodic effect. |
| `SDL_HapticRamp` | A structure containing a template for a Ramp effect. |
| `SDL_hid_device` | A handle representing an open HID device |
| `SDL_hid_device_` | A handle representing an open HID device |
| `SDL_hid_device_info` | Information about a connected HID device |
| `SDL_HintCallback` | Type definition of the hint callback function. |
| `SDL_HintPriority` | An enumeration of hint priorities |
| `SDL_HitTest` | Callback used for hit-testing. |
| `SDL_HitTestResult` | Possible return values from the SDL_HitTest callback. |
| `SDL_iconv_t` | SDL_iconv_* are now always real symbols/types, not macros or inlined. |
| `SDL_JoyAxisEvent` | Joystick axis motion event structure (event.jaxis.*) |
| `SDL_JoyBallEvent` | Joystick trackball motion event structure (event.jball.*) |
| `SDL_JoyBatteryEvent` | Joysick battery level change event structure (event.jbattery.*) |
| `SDL_JoyButtonEvent` | Joystick button event structure (event.jbutton.*) |
| `SDL_JoyDeviceEvent` | Joystick device event structure (event.jdevice.*) |
| `SDL_JoyHatEvent` | Joystick hat position change event structure (event.jhat.*) |
| `SDL_JoystickGUID` | A structure that encodes the stable unique id for a joystick device. |
| `SDL_JoystickID` | This is a unique ID for a joystick for the time it is connected to the system, and is never reused for the lifetime of the application. |
| `SDL_KeyboardEvent` | Keyboard button event structure (event.key.*) |
| `SDL_Keycode` | The SDL virtual key representation. |
| `SDL_KeyCode` | The possible values for keycodes. |
| `SDL_Keymod` | Enumeration of valid key mods (possibly OR'd together). |
| `SDL_Keysym` | The SDL keysym structure, used in key events. |
| `SDL_LogCategory` | The predefined log categories |
| `SDL_LogOutputFunction` | The prototype for the log output callback function. |
| `SDL_LogPriority` | The predefined log priorities |
| `SDL_main_func` | The prototype for the application's main() function |
| `SDL_MessageBoxButtonData` | Individual button data. |
| `SDL_MessageBoxButtonFlags` | Flags for SDL_MessageBoxButtonData. |
| `SDL_MessageBoxColor` | RGB value used in a message box color scheme |
| `SDL_MessageBoxColorScheme` | A set of colors to use for message box dialogs |
| `SDL_MessageBoxData` | MessageBox structure containing title, text, window, etc. |
| `SDL_MessageBoxFlags` | SDL_MessageBox flags. |
| `SDL_MetalView` | A handle to a CAMetalLayer-backed NSView (macOS) or UIView (iOS/tvOS). |
| `SDL_MouseButtonEvent` | Mouse button event structure (event.button.*) |
| `SDL_MouseMotionEvent` | Mouse motion event structure (event.motion.*) |
| `SDL_MouseWheelDirection` | Scroll direction types for the Scroll event |
| `SDL_MouseWheelEvent` | Mouse wheel event structure (event.wheel.*) |
| `SDL_MultiGestureEvent` | Multiple Finger Gesture Event (event.mgesture.*) |
| `SDL_mutex` | The SDL mutex structure, defined in SDL_sysmutex.c |
| `SDL_PackedLayout` | Packed component layout. |
| `SDL_PackedOrder` | Packed component order, high bit -> low bit. |
| `SDL_PixelFormat` | A structure that contains pixel format information. |
| `SDL_PixelFormatEnum` | Note: If you modify this list, update SDL_GetPixelFormatName() |
| `SDL_PixelType` | Pixel type. |
| `SDL_Point` | The structure that defines a point (integer) |
| `SDL_PowerState` | The basic state for the system's power supply. |
| `SDL_QuitEvent` | The "quit requested" event |
| `SDL_Rect` | A rectangle, with the origin at the upper left (integer). |
| `SDL_Renderer` | A structure representing rendering state |
| `SDL_RendererFlags` | Flags used when creating a rendering context |
| `SDL_RendererFlip` | Flip constants for SDL_RenderCopyEx |
| `SDL_RendererInfo` | Information on the capabilities of a render driver or context. |
| `SDL_RWops` | This is the read/write operation structure -- very basic. |
| `SDL_ScaleMode` | The scaling mode for a texture. |
| `SDL_Scancode` | The SDL keyboard scancode representation. |
| `SDL_sem` | The SDL semaphore structure, defined in SDL_syssem.c |
| `SDL_semaphore` | The SDL semaphore structure, defined in SDL_syssem.c |
| `SDL_Sensor` | SDL_sensor.h |
| `SDL_SensorEvent` | Sensor event structure (event.sensor.*) |
| `SDL_SensorID` | This is a unique ID for a sensor for the time it is connected to the system, and is never reused for the lifetime of the application. |
| `SDL_SensorType` | The different sensors defined by SDL. |
| `SDL_SpinLock` | name SDL AtomicLock |
| `SDL_Surface` | A collection of pixels used in software blitting. |
| `SDL_SystemCursor` | Cursor types for SDL_CreateSystemCursor(). |
| `SDL_SYSWM_TYPE` | These are the various supported windowing subsystems |
| `SDL_SysWMEvent` | A video driver dependent system event (event.syswm.*) |
| `SDL_SysWMinfo` | The custom window manager information structure. |
| `SDL_SysWMmsg` | The custom event structure. |
| `SDL_TextEditingEvent` | Keyboard text editing event structure (event.edit.*) |
| `SDL_TextEditingExtEvent` | Extended keyboard text editing event structure (event.editExt.*) when text would be truncated if stored in the text buffer SDL_TextEditingEvent |
| `SDL_TextInputEvent` | Keyboard text input event structure (event.text.*) |
| `SDL_Texture` | An efficient driver-specific representation of pixel data |
| `SDL_TextureAccess` | The access pattern allowed for a texture. |
| `SDL_TextureModulate` | The texture channel modulation used in SDL_RenderCopy(). |
| `SDL_Thread` | The SDL thread structure, defined in SDL_thread.c |
| `SDL_ThreadFunction` | The function passed to SDL_CreateThread(). |
| `SDL_threadID` | The SDL thread ID |
| `SDL_ThreadPriority` | The SDL thread priority. |
| `SDL_TimerCallback` | Function prototype for the timer callback function. |
| `SDL_TimerID` | Definition of the timer ID type. |
| `SDL_TLSID` | Thread local storage ID, 0 is the invalid ID |
| `SDL_TouchFingerEvent` | Touch finger event structure (event.tfinger.*) |
| `SDL_TouchID` | A signed 64-bit integer type. |
| `SDL_UserEvent` | A user-defined event type (event.user.*) |
| `SDL_version` | Information about the version of SDL in use. |
| `SDL_Vertex` | Vertex structure |
| `SDL_VirtualJoystickDesc` | The structure that defines an extended virtual joystick description |
| `SDL_WindowEvent` | Window state change event data (event.window.*) |
| `SDL_WindowEventID` | Event subtype for window events |
| `SDL_WindowFlags` | The flags on a window |
| `SDL_WindowShapeMode` | A struct that tags the SDL_WindowShapeParams union with an enum describing the type of its contents. |
| `SDL_WindowShapeParams` | A union containing parameters for shaped windows. |
| `SDL_YUV_CONVERSION_MODE` | The formula used for converting between YUV and RGB |
| `Sint16` | A signed 16-bit integer type. |
| `Sint32` | A signed 32-bit integer type. |
| `Sint64` | A signed 64-bit integer type. |
| `Sint8` | A signed 8-bit integer type. |
| `Uint16` | An unsigned 16-bit integer type. |
| `Uint32` | An unsigned 32-bit integer type. |
| `Uint64` | An unsigned 64-bit integer type. |
| `Uint8` | An unsigned 8-bit integer type. |
| `WindowShapeMode` | An enum denoting the specific type of contents present in an SDL_WindowShapeParams union. |

## Constants

| Name | Summary |
| --- | --- |
| `AUDIO_F32` |  |
| `AUDIO_F32LSB` |  |
| `AUDIO_F32MSB` |  |
| `AUDIO_F32SYS` |  |
| `AUDIO_S16` |  |
| `AUDIO_S16LSB` |  |
| `AUDIO_S16MSB` |  |
| `AUDIO_S16SYS` |  |
| `AUDIO_S32` |  |
| `AUDIO_S32LSB` |  |
| `AUDIO_S32MSB` |  |
| `AUDIO_S32SYS` |  |
| `AUDIO_S8` |  |
| `AUDIO_U16` |  |
| `AUDIO_U16LSB` |  |
| `AUDIO_U16MSB` |  |
| `AUDIO_U16SYS` |  |
| `AUDIO_U8` |  |
| `HAVE_DLOPEN` | C library functions |
| `KMOD_RESERVED` | This is for source-level compatibility with SDL 2.0.0. |
| `RW_SEEK_CUR` |  |
| `RW_SEEK_END` |  |
| `RW_SEEK_SET` |  |
| `SDL_ALPHA_OPAQUE` | name Transparency definitions |
| `SDL_APP_DIDENTERBACKGROUND` | Called on iOS in applicationDidEnterBackground() Called on Android in onPause() |
| `SDL_APP_DIDENTERFOREGROUND` | Called on iOS in applicationDidBecomeActive() Called on Android in onResume() |
| `SDL_APP_LOWMEMORY` | Called on iOS in applicationDidReceiveMemoryWarning() Called on Android in onLowMemory() |
| `SDL_APP_TERMINATING` | Called on iOS in applicationWillTerminate() Called on Android in onDestroy() |
| `SDL_APP_WILLENTERBACKGROUND` | Called on iOS in applicationWillResignActive() Called on Android in onPause() |
| `SDL_APP_WILLENTERFOREGROUND` | Called on iOS in applicationWillEnterForeground() Called on Android in onResume() |
| `SDL_ASSERTION_ABORT` |  |
| `SDL_ASSERTION_ALWAYS_IGNORE` |  |
| `SDL_ASSERTION_BREAK` |  |
| `SDL_ASSERTION_IGNORE` |  |
| `SDL_ASSERTION_RETRY` |  |
| `SDL_AUDIO_ALLOW_FREQUENCY_CHANGE` | name Allow change flags |
| `SDL_AUDIO_DRIVER_COREAUDIO` | Enable various audio drivers |
| `SDL_AUDIO_MASK_BITSIZE` | name Audio flags |
| `SDL_AUDIOCVT_MAX_FILTERS` | Upper limit of filters in SDL_AudioCVT |
| `SDL_AUDIODEVICEADDED` |  |
| `SDL_AUDIODEVICEREMOVED` |  |
| `SDL_BLENDFACTOR_DST_ALPHA` |  |
| `SDL_BLENDFACTOR_DST_COLOR` |  |
| `SDL_BLENDFACTOR_ONE` |  |
| `SDL_BLENDFACTOR_ONE_MINUS_DST_ALPHA` |  |
| `SDL_BLENDFACTOR_ONE_MINUS_DST_COLOR` |  |
| `SDL_BLENDFACTOR_ONE_MINUS_SRC_ALPHA` |  |
| `SDL_BLENDFACTOR_ONE_MINUS_SRC_COLOR` |  |
| `SDL_BLENDFACTOR_SRC_ALPHA` |  |
| `SDL_BLENDFACTOR_SRC_COLOR` |  |
| `SDL_BLENDFACTOR_ZERO` |  |
| `SDL_BLENDMODE_ADD` | dstRGB = (srcRGB * srcA) + dstRGB dstA = dstA |
| `SDL_BLENDMODE_BLEND` | dstRGB = (srcRGB * srcA) + (dstRGB * (1-srcA)) dstA = srcA + (dstA * (1-srcA)) |
| `SDL_BLENDMODE_MOD` | dstRGB = srcRGB * dstRGB dstA = dstA |
| `SDL_BLENDMODE_MUL` | dstRGB = (srcRGB * dstRGB) + (dstRGB * (1-srcA)) dstA = dstA |
| `SDL_BLENDMODE_NONE` | dstRGBA = srcRGBA |
| `SDL_BLENDOPERATION_ADD` |  |
| `SDL_BLENDOPERATION_MAXIMUM` |  |
| `SDL_BLENDOPERATION_MINIMUM` |  |
| `SDL_BLENDOPERATION_REV_SUBTRACT` |  |
| `SDL_BLENDOPERATION_SUBTRACT` |  |
| `SDL_BYTEORDER` | name The two types of endianness |
| `SDL_CACHELINE_SIZE` | This is a guess for the cacheline size used for padding. |
| `SDL_CLIPBOARDUPDATE` |  |
| `SDL_COMPILEDVERSION` | This is the version number macro for the current SDL version. |
| `SDL_CONTROLLER_BUTTON_MISC1` | Xbox Series X share button, PS5 microphone button, Nintendo Switch Pro capture button, Amazon Luna microphone button |
| `SDL_CONTROLLER_BUTTON_PADDLE1` | Xbox Elite paddle P1 (upper left, facing the back) |
| `SDL_CONTROLLER_BUTTON_PADDLE2` | Xbox Elite paddle P3 (upper right, facing the back) |
| `SDL_CONTROLLER_BUTTON_PADDLE3` | Xbox Elite paddle P2 (lower left, facing the back) |
| `SDL_CONTROLLER_BUTTON_PADDLE4` | Xbox Elite paddle P4 (lower right, facing the back) |
| `SDL_CONTROLLER_BUTTON_TOUCHPAD` | PS4/PS5 touchpad button |
| `SDL_CONTROLLERAXISMOTION` |  |
| `SDL_CONTROLLERBUTTONDOWN` |  |
| `SDL_CONTROLLERBUTTONUP` |  |
| `SDL_CONTROLLERDEVICEADDED` |  |
| `SDL_CONTROLLERDEVICEREMAPPED` |  |
| `SDL_CONTROLLERDEVICEREMOVED` |  |
| `SDL_CONTROLLERSENSORUPDATE` |  |
| `SDL_CONTROLLERSTEAMHANDLEUPDATED` |  |
| `SDL_CONTROLLERTOUCHPADDOWN` |  |
| `SDL_CONTROLLERTOUCHPADMOTION` |  |
| `SDL_CONTROLLERTOUCHPADUP` |  |
| `SDL_DISPLAYEVENT` |  |
| `SDL_DISPLAYEVENT_CONNECTED` |  |
| `SDL_DISPLAYEVENT_DISCONNECTED` |  |
| `SDL_DISPLAYEVENT_MOVED` |  |
| `SDL_DISPLAYEVENT_NONE` |  |
| `SDL_DISPLAYEVENT_ORIENTATION` |  |
| `SDL_DOLLARGESTURE` | Gesture events |
| `SDL_DONTFREE` |  |
| `SDL_DROPBEGIN` |  |
| `SDL_DROPCOMPLETE` |  |
| `SDL_DROPFILE` |  |
| `SDL_DROPTEXT` |  |
| `SDL_FILESYSTEM_COCOA` | enable filesystem support |
| `SDL_FINGERDOWN` | Touch events |
| `SDL_FIRSTEVENT` |  |
| `SDL_FLASH_BRIEFLY` |  |
| `SDL_FLASH_CANCEL` |  |
| `SDL_FLASH_UNTIL_FOCUSED` |  |
| `SDL_FLIP_HORIZONTAL` |  |
| `SDL_FLIP_NONE` |  |
| `SDL_FLIP_VERTICAL` |  |
| `SDL_FLOATWORDORDER` | By default, assume that floats words follow the memory system mode. |
| `SDL_GL_ACCELERATED_VISUAL` |  |
| `SDL_GL_ACCUM_ALPHA_SIZE` |  |
| `SDL_GL_ACCUM_BLUE_SIZE` |  |
| `SDL_GL_ACCUM_GREEN_SIZE` |  |
| `SDL_GL_ACCUM_RED_SIZE` |  |
| `SDL_GL_ALPHA_SIZE` |  |
| `SDL_GL_BLUE_SIZE` |  |
| `SDL_GL_BUFFER_SIZE` |  |
| `SDL_GL_CONTEXT_EGL` |  |
| `SDL_GL_CONTEXT_FLAGS` |  |
| `SDL_GL_CONTEXT_MAJOR_VERSION` |  |
| `SDL_GL_CONTEXT_MINOR_VERSION` |  |
| `SDL_GL_CONTEXT_PROFILE_ES` |  |
| `SDL_GL_CONTEXT_PROFILE_MASK` |  |
| `SDL_GL_CONTEXT_RELEASE_BEHAVIOR` |  |
| `SDL_GL_DEPTH_SIZE` |  |
| `SDL_GL_DOUBLEBUFFER` |  |
| `SDL_GL_FRAMEBUFFER_SRGB_CAPABLE` |  |
| `SDL_GL_GREEN_SIZE` |  |
| `SDL_GL_MULTISAMPLEBUFFERS` |  |
| `SDL_GL_MULTISAMPLESAMPLES` |  |
| `SDL_GL_RED_SIZE` |  |
| `SDL_GL_RETAINED_BACKING` |  |
| `SDL_GL_SHARE_WITH_CURRENT_CONTEXT` |  |
| `SDL_GL_STENCIL_SIZE` |  |
| `SDL_GL_STEREO` |  |
| `SDL_HAPTIC_AUTOCENTER` | Device can set autocenter. |
| `SDL_HAPTIC_CARTESIAN` | Uses cartesian coordinates for the direction. |
| `SDL_HAPTIC_CONSTANT` | Constant effect supported. |
| `SDL_HAPTIC_CUSTOM` | Custom effect is supported. |
| `SDL_HAPTIC_DAMPER` | Damper effect supported - uses axes velocity. |
| `SDL_HAPTIC_FRICTION` | Friction effect supported - uses axes movement. |
| `SDL_HAPTIC_GAIN` | Device can set global gain. |
| `SDL_HAPTIC_INERTIA` | Inertia effect supported - uses axes acceleration. |
| `SDL_HAPTIC_INFINITY` | Used to play a device an infinite number of times. |
| `SDL_HAPTIC_LEFTRIGHT` | Left/Right effect supported. |
| `SDL_HAPTIC_PAUSE` | Device can be paused. |
| `SDL_HAPTIC_POLAR` | Uses polar coordinates for the direction. |
| `SDL_HAPTIC_RAMP` | Ramp effect supported. |
| `SDL_HAPTIC_SAWTOOTHDOWN` | Sawtoothdown wave effect supported. |
| `SDL_HAPTIC_SAWTOOTHUP` | Sawtoothup wave effect supported. |
| `SDL_HAPTIC_SINE` | Sine wave effect supported. |
| `SDL_HAPTIC_SPHERICAL` | Uses spherical coordinates for the direction. |
| `SDL_HAPTIC_SPRING` | Spring effect supported - uses axes position. |
| `SDL_HAPTIC_STATUS` | Device can be queried for effect status. |
| `SDL_HAPTIC_STEERING_AXIS` | Use this value to play an effect on the steering wheel axis. |
| `SDL_HAPTIC_TRIANGLE` | Triangle wave effect supported. |
| `SDL_HAT_CENTERED` | name Hat positions |
| `SDL_HINT_ACCELEROMETER_AS_JOYSTICK` | A variable controlling whether the Android / iOS built-in accelerometer should be listed as a joystick device. |
| `SDL_HINT_ALLOW_ALT_TAB_WHILE_GRABBED` | Specify the behavior of Alt+Tab while the keyboard is grabbed. |
| `SDL_HINT_ALLOW_TOPMOST` | If set to "0" then never set the top most bit on a SDL Window, even if the video mode expects it. |
| `SDL_HINT_ANDROID_APK_EXPANSION_MAIN_FILE_VERSION` | Android APK expansion main file version. |
| `SDL_HINT_ANDROID_APK_EXPANSION_PATCH_FILE_VERSION` | Android APK expansion patch file version. |
| `SDL_HINT_ANDROID_BLOCK_ON_PAUSE` | A variable to control whether the event loop will block itself when the app is paused. |
| `SDL_HINT_ANDROID_BLOCK_ON_PAUSE_PAUSEAUDIO` | A variable to control whether SDL will pause audio in background (Requires SDL_ANDROID_BLOCK_ON_PAUSE as "Non blocking") |
| `SDL_HINT_ANDROID_TRAP_BACK_BUTTON` | A variable to control whether we trap the Android back button to handle it manually. |
| `SDL_HINT_APP_NAME` | Specify an application name. |
| `SDL_HINT_APPLE_RWFROMFILE_USE_RESOURCES` | Specify if SDL_RWFromFile should use the resource dir on Apple platforms. |
| `SDL_HINT_APPLE_TV_CONTROLLER_UI_EVENTS` | A variable controlling whether controllers used with the Apple TV generate UI events. |
| `SDL_HINT_APPLE_TV_REMOTE_ALLOW_ROTATION` | A variable controlling whether the Apple TV remote's joystick axes will automatically match the rotation of the remote. |
| `SDL_HINT_AUDIO_CATEGORY` | A variable controlling the audio category on iOS and Mac OS X |
| `SDL_HINT_AUDIO_DEVICE_APP_NAME` | Specify an application name for an audio device. |
| `SDL_HINT_AUDIO_DEVICE_STREAM_NAME` | Specify an application name for an audio device. |
| `SDL_HINT_AUDIO_DEVICE_STREAM_ROLE` | Specify an application role for an audio device. |
| `SDL_HINT_AUDIO_INCLUDE_MONITORS` | A variable that causes SDL to not ignore audio "monitors" |
| `SDL_HINT_AUDIO_RESAMPLING_MODE` | A variable controlling speed/quality tradeoff of audio resampling. |
| `SDL_HINT_AUDIODRIVER` | A variable that decides what audio backend to use. |
| `SDL_HINT_AUTO_UPDATE_JOYSTICKS` | A variable controlling whether SDL updates joystick state when getting input events |
| `SDL_HINT_AUTO_UPDATE_SENSORS` | A variable controlling whether SDL updates sensor state when getting input events |
| `SDL_HINT_BMP_SAVE_LEGACY_FORMAT` | Prevent SDL from using version 4 of the bitmap header when saving BMPs. |
| `SDL_HINT_DIRECTINPUT_ENABLED` | A variable that lets you disable the detection and use of DirectInput gamepad devices |
| `SDL_HINT_DISPLAY_USABLE_BOUNDS` | Override for SDL_GetDisplayUsableBounds() |
| `SDL_HINT_EMSCRIPTEN_ASYNCIFY` | Disable giving back control to the browser automatically when running with asyncify |
| `SDL_HINT_EMSCRIPTEN_KEYBOARD_ELEMENT` | override the binding element for keyboard inputs for Emscripten builds |
| `SDL_HINT_ENABLE_SCREEN_KEYBOARD` | A variable that controls whether the on-screen keyboard should be shown when text input is active |
| `SDL_HINT_EVENT_LOGGING` | A variable controlling verbosity of the logging of SDL events pushed onto the internal queue. |
| `SDL_HINT_FORCE_RAISEWINDOW` | A variable controlling whether raising the window should be done more forcefully |
| `SDL_HINT_FRAMEBUFFER_ACCELERATION` | A variable controlling how 3D acceleration is used to accelerate the SDL screen surface. |
| `SDL_HINT_GAMECONTROLLER_IGNORE_DEVICES` | A variable containing a list of devices to skip when scanning for game controllers. |
| `SDL_HINT_GAMECONTROLLER_IGNORE_DEVICES_EXCEPT` | If set, all devices will be skipped when scanning for game controllers except for the ones listed in this variable. |
| `SDL_HINT_GAMECONTROLLER_USE_BUTTON_LABELS` | If set, game controller face buttons report their values according to their labels instead of their positional layout. |
| `SDL_HINT_GAMECONTROLLERCONFIG` | A variable that lets you manually hint extra gamecontroller db entries. |
| `SDL_HINT_GAMECONTROLLERCONFIG_FILE` | A variable that lets you provide a file with extra gamecontroller db entries. |
| `SDL_HINT_GAMECONTROLLERTYPE` | A variable that overrides the automatic controller type detection |
| `SDL_HINT_GRAB_KEYBOARD` | A variable controlling whether grabbing input grabs the keyboard |
| `SDL_HINT_HIDAPI_IGNORE_DEVICES` | A variable containing a list of devices to ignore in SDL_hid_enumerate() |
| `SDL_HINT_IDLE_TIMER_DISABLED` | A variable controlling whether the idle timer is disabled on iOS. |
| `SDL_HINT_IME_INTERNAL_EDITING` | A variable to control whether certain IMEs should handle text editing internally instead of sending SDL_TEXTEDITING events. |
| `SDL_HINT_IME_SHOW_UI` | A variable to control whether certain IMEs should show native UI components (such as the Candidate List) instead of suppressing them. |
| `SDL_HINT_IME_SUPPORT_EXTENDED_TEXT` | A variable to control if extended IME text support is enabled. |
| `SDL_HINT_IOS_HIDE_HOME_INDICATOR` | A variable controlling whether the home indicator bar on iPhone X should be hidden. |
| `SDL_HINT_JOYSTICK_ALLOW_BACKGROUND_EVENTS` | A variable that lets you enable joystick (and gamecontroller) events even when your app is in the background. |
| `SDL_HINT_JOYSTICK_ARCADESTICK_DEVICES` | A variable containing a list of arcade stick style controllers. |
| `SDL_HINT_JOYSTICK_ARCADESTICK_DEVICES_EXCLUDED` | A variable containing a list of devices that are not arcade stick style controllers. |
| `SDL_HINT_JOYSTICK_BLACKLIST_DEVICES` | A variable containing a list of devices that should not be considerd joysticks. |
| `SDL_HINT_JOYSTICK_BLACKLIST_DEVICES_EXCLUDED` | A variable containing a list of devices that should be considered joysticks. |
| `SDL_HINT_JOYSTICK_DEVICE` | A comma separated list of devices to open as joysticks |
| `SDL_HINT_JOYSTICK_FLIGHTSTICK_DEVICES` | A variable containing a list of flightstick style controllers. |
| `SDL_HINT_JOYSTICK_FLIGHTSTICK_DEVICES_EXCLUDED` | A variable containing a list of devices that are not flightstick style controllers. |
| `SDL_HINT_JOYSTICK_GAMECUBE_DEVICES` | A variable containing a list of devices known to have a GameCube form factor. |
| `SDL_HINT_JOYSTICK_GAMECUBE_DEVICES_EXCLUDED` | A variable containing a list of devices known not to have a GameCube form factor. |
| `SDL_HINT_JOYSTICK_GAMECUBE_RUMBLE_BRAKE` | A variable controlling whether "low_frequency_rumble" and "high_frequency_rumble" is used to implement the GameCube controller's 3 rumble modes, Stop(0), Rumble(1), and StopHard(2) this is useful for... |
| `SDL_HINT_JOYSTICK_HAPTIC_AXES` | A variable containing a list of devices and their desired number of haptic (force feedback) enabled axis. |
| `SDL_HINT_JOYSTICK_HIDAPI` | A variable controlling whether the HIDAPI joystick drivers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_8BITDO` | A variable controlling whether the HIDAPI driver for 8BitDo controllers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_COMBINE_JOY_CONS` | A variable controlling whether Nintendo Switch Joy-Con controllers will be combined into a single Pro-like controller when using the HIDAPI driver |
| `SDL_HINT_JOYSTICK_HIDAPI_GAMECUBE` | A variable controlling whether the HIDAPI driver for Nintendo GameCube controllers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_JOY_CONS` | A variable controlling whether the HIDAPI driver for Nintendo Switch Joy-Cons should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_JOYCON_HOME_LED` | A variable controlling whether the Home button LED should be turned on when a Nintendo Switch Joy-Con controller is opened |
| `SDL_HINT_JOYSTICK_HIDAPI_LUNA` | A variable controlling whether the HIDAPI driver for Amazon Luna controllers connected via Bluetooth should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_NINTENDO_CLASSIC` | A variable controlling whether the HIDAPI driver for Nintendo Online classic controllers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_PS3` | A variable controlling whether the HIDAPI driver for PS3 controllers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_PS4` | A variable controlling whether the HIDAPI driver for PS4 controllers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_PS4_RUMBLE` | A variable controlling whether extended input reports should be used for PS4 controllers when using the HIDAPI driver. |
| `SDL_HINT_JOYSTICK_HIDAPI_PS5` | A variable controlling whether the HIDAPI driver for PS5 controllers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_PS5_PLAYER_LED` | A variable controlling whether the player LEDs should be lit to indicate which player is associated with a PS5 controller. |
| `SDL_HINT_JOYSTICK_HIDAPI_PS5_RUMBLE` | A variable controlling whether extended input reports should be used for PS5 controllers when using the HIDAPI driver. |
| `SDL_HINT_JOYSTICK_HIDAPI_SHIELD` | A variable controlling whether the HIDAPI driver for NVIDIA SHIELD controllers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_STADIA` | A variable controlling whether the HIDAPI driver for Google Stadia controllers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_STEAM` | A variable controlling whether the HIDAPI driver for Bluetooth Steam Controllers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_STEAMDECK` | A variable controlling whether the HIDAPI driver for the Steam Deck builtin controller should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_SWITCH` | A variable controlling whether the HIDAPI driver for Nintendo Switch controllers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_SWITCH_HOME_LED` | A variable controlling whether the Home button LED should be turned on when a Nintendo Switch Pro controller is opened |
| `SDL_HINT_JOYSTICK_HIDAPI_SWITCH_PLAYER_LED` | A variable controlling whether the player LEDs should be lit to indicate which player is associated with a Nintendo Switch controller. |
| `SDL_HINT_JOYSTICK_HIDAPI_VERTICAL_JOY_CONS` | A variable controlling whether Nintendo Switch Joy-Con controllers will be in vertical mode when using the HIDAPI driver |
| `SDL_HINT_JOYSTICK_HIDAPI_WII` | A variable controlling whether the HIDAPI driver for Nintendo Wii and Wii U controllers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_WII_PLAYER_LED` | A variable controlling whether the player LEDs should be lit to indicate which player is associated with a Wii controller. |
| `SDL_HINT_JOYSTICK_HIDAPI_XBOX` | A variable controlling whether the HIDAPI driver for XBox controllers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_XBOX_360` | A variable controlling whether the HIDAPI driver for XBox 360 controllers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_XBOX_360_PLAYER_LED` | A variable controlling whether the player LEDs should be lit to indicate which player is associated with an Xbox 360 controller. |
| `SDL_HINT_JOYSTICK_HIDAPI_XBOX_360_WIRELESS` | A variable controlling whether the HIDAPI driver for XBox 360 wireless controllers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_XBOX_ONE` | A variable controlling whether the HIDAPI driver for XBox One controllers should be used. |
| `SDL_HINT_JOYSTICK_HIDAPI_XBOX_ONE_HOME_LED` | A variable controlling whether the Home button LED should be turned on when an Xbox One controller is opened |
| `SDL_HINT_JOYSTICK_IOKIT` | A variable controlling whether IOKit should be used for controller handling. |
| `SDL_HINT_JOYSTICK_MFI` | A variable controlling whether GCController should be used for controller handling. |
| `SDL_HINT_JOYSTICK_RAWINPUT` | A variable controlling whether the RAWINPUT joystick drivers should be used for better handling XInput-capable devices. |
| `SDL_HINT_JOYSTICK_RAWINPUT_CORRELATE_XINPUT` | A variable controlling whether the RAWINPUT driver should pull correlated data from XInput. |
| `SDL_HINT_JOYSTICK_ROG_CHAKRAM` | A variable controlling whether the ROG Chakram mice should show up as joysticks |
| `SDL_HINT_JOYSTICK_THREAD` | A variable controlling whether a separate thread should be used for handling joystick detection and raw input messages on Windows |
| `SDL_HINT_JOYSTICK_THROTTLE_DEVICES` | A variable containing a list of throttle style controllers. |
| `SDL_HINT_JOYSTICK_THROTTLE_DEVICES_EXCLUDED` | A variable containing a list of devices that are not throttle style controllers. |
| `SDL_HINT_JOYSTICK_WGI` | A variable controlling whether Windows.Gaming.Input should be used for controller handling. |
| `SDL_HINT_JOYSTICK_WHEEL_DEVICES` | A variable containing a list of wheel style controllers. |
| `SDL_HINT_JOYSTICK_WHEEL_DEVICES_EXCLUDED` | A variable containing a list of devices that are not wheel style controllers. |
| `SDL_HINT_JOYSTICK_ZERO_CENTERED_DEVICES` | A variable containing a list of devices known to have all axes centered at zero. |
| `SDL_HINT_KMSDRM_DEVICE_INDEX` | A variable that decides what KMSDRM device to use. |
| `SDL_HINT_KMSDRM_REQUIRE_DRM_MASTER` | Determines whether SDL enforces that DRM master is required in order to initialize the KMSDRM video backend. |
| `SDL_HINT_LINUX_DIGITAL_HATS` | A variable controlling whether joysticks on Linux will always treat 'hat' axis inputs (ABS_HAT0X |
| `SDL_HINT_LINUX_HAT_DEADZONES` | A variable controlling whether digital hats on Linux will apply deadzones to their underlying input axes or use unfiltered values. |
| `SDL_HINT_LINUX_JOYSTICK_CLASSIC` | A variable controlling whether to use the classic /dev/input/js* joystick interface or the newer /dev/input/event* joystick interface on Linux |
| `SDL_HINT_LINUX_JOYSTICK_DEADZONES` | A variable controlling whether joysticks on Linux adhere to their HID-defined deadzones or return unfiltered values. |
| `SDL_HINT_LOGGING` | A variable controlling the default SDL log levels. |
| `SDL_HINT_MAC_BACKGROUND_APP` | When set don't force the SDL app to become a foreground process |
| `SDL_HINT_MAC_CTRL_CLICK_EMULATE_RIGHT_CLICK` | A variable that determines whether ctrl+click should generate a right-click event on Mac |
| `SDL_HINT_MAC_OPENGL_ASYNC_DISPATCH` | A variable controlling whether dispatching OpenGL context updates should block the dispatching thread until the main thread finishes processing |
| `SDL_HINT_MOUSE_AUTO_CAPTURE` | A variable controlling whether the mouse is captured while mouse buttons are pressed |
| `SDL_HINT_MOUSE_DOUBLE_CLICK_RADIUS` | A variable setting the double click radius, in pixels. |
| `SDL_HINT_MOUSE_DOUBLE_CLICK_TIME` | A variable setting the double click time, in milliseconds. |
| `SDL_HINT_MOUSE_FOCUS_CLICKTHROUGH` | Allow mouse click events when clicking to focus an SDL window |
| `SDL_HINT_MOUSE_NORMAL_SPEED_SCALE` | A variable setting the speed scale for mouse motion, in floating point, when the mouse is not in relative mode |
| `SDL_HINT_MOUSE_RELATIVE_CURSOR_VISIBLE` | A variable controlling whether the hardware cursor stays visible when relative mode is active. |
| `SDL_HINT_MOUSE_RELATIVE_MODE_CENTER` | A variable controlling whether relative mouse mode constrains the mouse to the center of the window |
| `SDL_HINT_MOUSE_RELATIVE_MODE_WARP` | A variable controlling whether relative mouse mode is implemented using mouse warping |
| `SDL_HINT_MOUSE_RELATIVE_SCALING` | A variable controlling whether relative mouse motion is affected by renderer scaling |
| `SDL_HINT_MOUSE_RELATIVE_SPEED_SCALE` | A variable setting the scale for mouse motion, in floating point, when the mouse is in relative mode |
| `SDL_HINT_MOUSE_RELATIVE_SYSTEM_SCALE` | A variable controlling whether the system mouse acceleration curve is used for relative mouse motion. |
| `SDL_HINT_MOUSE_RELATIVE_WARP_MOTION` | A variable controlling whether a motion event should be generated for mouse warping in relative mode. |
| `SDL_HINT_MOUSE_TOUCH_EVENTS` | A variable controlling whether mouse events should generate synthetic touch events |
| `SDL_HINT_NO_SIGNAL_HANDLERS` | Tell SDL not to catch the SIGINT or SIGTERM signals. |
| `SDL_HINT_OPENGL_ES_DRIVER` | A variable controlling what driver to use for OpenGL ES contexts. |
| `SDL_HINT_ORIENTATIONS` | A variable controlling which orientations are allowed on iOS/Android. |
| `SDL_HINT_POLL_SENTINEL` | A variable controlling the use of a sentinel event when polling the event queue |
| `SDL_HINT_PREFERRED_LOCALES` | Override for SDL_GetPreferredLocales() |
| `SDL_HINT_PS2_DYNAMIC_VSYNC` | A variable controlling if VSYNC is automatically disable if doesn't reach the enough FPS |
| `SDL_HINT_PS2_GS_HEIGHT` | Variable controlling the height of the PS2's framebuffer in pixels |
| `SDL_HINT_PS2_GS_MODE` | Variable controlling the video mode of the console |
| `SDL_HINT_PS2_GS_PROGRESSIVE` | Variable controlling whether the signal is interlaced or progressive |
| `SDL_HINT_PS2_GS_WIDTH` | Variable controlling the width of the PS2's framebuffer in pixels |
| `SDL_HINT_QTWAYLAND_CONTENT_ORIENTATION` | A variable describing the content orientation on QtWayland-based platforms. |
| `SDL_HINT_QTWAYLAND_WINDOW_FLAGS` | Flags to set on QtWayland windows to integrate with the native window manager. |
| `SDL_HINT_QUIT_ON_LAST_WINDOW_CLOSE` | A variable that decides whether to send SDL_QUIT when closing the final window. |
| `SDL_HINT_RENDER_BATCHING` | A variable controlling whether the 2D render API is compatible or efficient. |
| `SDL_HINT_RENDER_DIRECT3D11_DEBUG` | A variable controlling whether to enable Direct3D 11+'s Debug Layer. |
| `SDL_HINT_RENDER_DIRECT3D_THREADSAFE` | A variable controlling whether the Direct3D device is initialized for thread-safe operations. |
| `SDL_HINT_RENDER_DRIVER` | A variable specifying which render driver to use. |
| `SDL_HINT_RENDER_LINE_METHOD` | A variable controlling how the 2D render API renders lines |
| `SDL_HINT_RENDER_LOGICAL_SIZE_MODE` | A variable controlling the scaling policy for SDL_RenderSetLogicalSize. |
| `SDL_HINT_RENDER_METAL_PREFER_LOW_POWER_DEVICE` | A variable controlling whether the Metal render driver select low power device over default one |
| `SDL_HINT_RENDER_OPENGL_SHADERS` | A variable controlling whether the OpenGL render driver uses shaders if they are available. |
| `SDL_HINT_RENDER_SCALE_QUALITY` | A variable controlling the scaling quality |
| `SDL_HINT_RENDER_VSYNC` | A variable controlling whether updates to the SDL screen surface should be synchronized with the vertical refresh, to avoid tearing. |
| `SDL_HINT_RETURN_KEY_HIDES_IME` | A variable to control whether the return key on the soft keyboard should hide the soft keyboard on Android and iOS. |
| `SDL_HINT_ROG_GAMEPAD_MICE` | A variable containing a list of ROG gamepad capable mice. |
| `SDL_HINT_ROG_GAMEPAD_MICE_EXCLUDED` | A variable containing a list of devices that are not ROG gamepad capable mice. |
| `SDL_HINT_RPI_VIDEO_LAYER` | Tell SDL which Dispmanx layer to use on a Raspberry PI |
| `SDL_HINT_SCREENSAVER_INHIBIT_ACTIVITY_NAME` | Specify an "activity name" for screensaver inhibition. |
| `SDL_HINT_SHUTDOWN_DBUS_ON_QUIT` | Cause SDL to call dbus_shutdown() on quit. |
| `SDL_HINT_THREAD_FORCE_REALTIME_TIME_CRITICAL` | Specifies whether SDL_THREAD_PRIORITY_TIME_CRITICAL should be treated as realtime. |
| `SDL_HINT_THREAD_PRIORITY_POLICY` | A string specifying additional information to use with SDL_SetThreadPriority. |
| `SDL_HINT_THREAD_STACK_SIZE` | A string specifying SDL's threads stack size in bytes or "0" for the backend's default size |
| `SDL_HINT_TIMER_RESOLUTION` | A variable that controls the timer resolution, in milliseconds. |
| `SDL_HINT_TOUCH_MOUSE_EVENTS` | A variable controlling whether touch events should generate synthetic mouse events |
| `SDL_HINT_TRACKPAD_IS_TOUCH_ONLY` | A variable that treats trackpads as touch devices. |
| `SDL_HINT_TV_REMOTE_AS_JOYSTICK` | A variable controlling whether the Android / tvOS remotes should be listed as joystick devices, instead of sending keyboard events. |
| `SDL_HINT_VIDEO_ALLOW_SCREENSAVER` | A variable controlling whether the screensaver is enabled. |
| `SDL_HINT_VIDEO_DOUBLE_BUFFER` | Tell the video driver that we only want a double buffer. |
| `SDL_HINT_VIDEO_EGL_ALLOW_TRANSPARENCY` | A variable controlling whether the EGL window is allowed to be composited as transparent, rather than opaque. |
| `SDL_HINT_VIDEO_EXTERNAL_CONTEXT` | A variable controlling whether the graphics context is externally managed. |
| `SDL_HINT_VIDEO_FOREIGN_WINDOW_OPENGL` | When calling SDL_CreateWindowFrom(), make the window compatible with OpenGL. |
| `SDL_HINT_VIDEO_FOREIGN_WINDOW_VULKAN` | When calling SDL_CreateWindowFrom(), make the window compatible with Vulkan. |
| `SDL_HINT_VIDEO_HIGHDPI_DISABLED` | If set to 1, then do not allow high-DPI windows. |
| `SDL_HINT_VIDEO_MAC_FULLSCREEN_SPACES` | A variable that dictates policy for fullscreen Spaces on Mac OS X. |
| `SDL_HINT_VIDEO_MINIMIZE_ON_FOCUS_LOSS` | Minimize your SDL_Window if it loses key focus when in fullscreen mode. |
| `SDL_HINT_VIDEO_WAYLAND_ALLOW_LIBDECOR` | A variable controlling whether the libdecor Wayland backend is allowed to be used. |
| `SDL_HINT_VIDEO_WAYLAND_EMULATE_MOUSE_WARP` | Enable or disable mouse pointer warp emulation, needed by some older games. |
| `SDL_HINT_VIDEO_WAYLAND_MODE_EMULATION` | A variable controlling whether video mode emulation is enabled under Wayland. |
| `SDL_HINT_VIDEO_WAYLAND_PREFER_LIBDECOR` | A variable controlling whether the libdecor Wayland backend is preferred over native decorations. |
| `SDL_HINT_VIDEO_WIN_D3DCOMPILER` | A variable specifying which shader compiler to preload when using the Chrome ANGLE binaries |
| `SDL_HINT_VIDEO_WINDOW_SHARE_PIXEL_FORMAT` | A variable that is the address of another SDL_Window* (as a hex string formatted with "%p"). |
| `SDL_HINT_VIDEO_X11_FORCE_EGL` | A variable controlling whether X11 should use GLX or EGL by default |
| `SDL_HINT_VIDEO_X11_NET_WM_BYPASS_COMPOSITOR` | A variable controlling whether the X11 _NET_WM_BYPASS_COMPOSITOR hint should be used. |
| `SDL_HINT_VIDEO_X11_NET_WM_PING` | A variable controlling whether the X11 _NET_WM_PING protocol should be supported. |
| `SDL_HINT_VIDEO_X11_WINDOW_VISUALID` | A variable forcing the visual ID chosen for new X11 windows |
| `SDL_HINT_VIDEO_X11_XINERAMA` | A no-longer-used variable controlling whether the X11 Xinerama extension should be used. |
| `SDL_HINT_VIDEO_X11_XRANDR` | A variable controlling whether the X11 XRandR extension should be used. |
| `SDL_HINT_VIDEO_X11_XVIDMODE` | A no-longer-used variable controlling whether the X11 VidMode extension should be used. |
| `SDL_HINT_VIDEODRIVER` | A variable that decides what video backend to use. |
| `SDL_HINT_VITA_TOUCH_MOUSE_DEVICE` | A variable controlling which touchpad should generate synthetic mouse events |
| `SDL_HINT_WAVE_FACT_CHUNK` | Controls how the fact chunk affects the loading of a WAVE file. |
| `SDL_HINT_WAVE_RIFF_CHUNK_SIZE` | Controls how the size of the RIFF chunk affects the loading of a WAVE file. |
| `SDL_HINT_WAVE_TRUNCATION` | Controls how a truncated WAVE file is handled. |
| `SDL_HINT_WINDOW_FRAME_USABLE_WHILE_CURSOR_HIDDEN` | A variable controlling whether the window frame and title bar are interactive when the cursor is hidden |
| `SDL_HINT_WINDOW_NO_ACTIVATION_WHEN_SHOWN` | A variable controlling whether the window is activated when the SDL_ShowWindow function is called |
| `SDL_HINT_WINDOWS_DISABLE_THREAD_NAMING` | Tell SDL not to name threads on Windows with the 0x406D1388 Exception. |
| `SDL_HINT_WINDOWS_DPI_AWARENESS` | Controls whether SDL will declare the process to be DPI aware. |
| `SDL_HINT_WINDOWS_DPI_SCALING` | Uses DPI-scaled points as the SDL coordinate system on Windows. |
| `SDL_HINT_WINDOWS_ENABLE_MENU_MNEMONICS` | Controls whether menus can be opened with their keyboard shortcut (Alt+mnemonic). |
| `SDL_HINT_WINDOWS_ENABLE_MESSAGELOOP` | A variable controlling whether the windows message loop is processed by SDL |
| `SDL_HINT_WINDOWS_FORCE_MUTEX_CRITICAL_SECTIONS` | Force SDL to use Critical Sections for mutexes on Windows. |
| `SDL_HINT_WINDOWS_FORCE_SEMAPHORE_KERNEL` | Force SDL to use Kernel Semaphores on Windows. |
| `SDL_HINT_WINDOWS_INTRESOURCE_ICON` | A variable to specify custom icon resource id from RC file on Windows platform |
| `SDL_HINT_WINDOWS_INTRESOURCE_ICON_SMALL` | A variable to specify custom icon resource id from RC file on Windows platform |
| `SDL_HINT_WINDOWS_NO_CLOSE_ON_ALT_F4` | Tell SDL not to generate window-close events for Alt+F4 on Windows. |
| `SDL_HINT_WINDOWS_USE_D3D9EX` | Use the D3D9Ex API introduced in Windows Vista, instead of normal D3D9. |
| `SDL_HINT_WINRT_HANDLE_BACK_BUTTON` | Allows back-button-press events on Windows Phone to be marked as handled |
| `SDL_HINT_WINRT_PRIVACY_POLICY_LABEL` | Label text for a WinRT app's privacy policy link |
| `SDL_HINT_WINRT_PRIVACY_POLICY_URL` | A URL to a WinRT app's privacy policy |
| `SDL_HINT_X11_FORCE_OVERRIDE_REDIRECT` | Mark X11 windows as override-redirect. |
| `SDL_HINT_X11_WINDOW_TYPE` | A variable that forces X11 windows to create as a custom type. |
| `SDL_HINT_XINPUT_ENABLED` | A variable that lets you disable the detection and use of Xinput gamepad devices |
| `SDL_HINT_XINPUT_USE_OLD_JOYSTICK_MAPPING` | A variable that causes SDL to use the old axis and button mapping for XInput devices. |
| `SDL_HITTEST_DRAGGABLE` |  |
| `SDL_HITTEST_NORMAL` |  |
| `SDL_ICONV_ERROR` | The SDL implementation of iconv() returns these error codes |
| `SDL_INIT_GAMECONTROLLER` |  |
| `SDL_INIT_JOYSTICK` |  |
| `SDL_INIT_NOPARACHUTE` |  |
| `SDL_INIT_TIMER` | name SDL_INIT_* |
| `SDL_INIT_VIDEO` |  |
| `SDL_IPHONE_MAX_GFORCE` | Set max recognized G-force from accelerometer See src/joystick/uikit/SDL_sysjoystick.m for notes on why this is needed |
| `SDL_JOYAXISMOTION` |  |
| `SDL_JOYBALLMOTION` |  |
| `SDL_JOYBATTERYUPDATED` |  |
| `SDL_JOYBUTTONDOWN` |  |
| `SDL_JOYBUTTONUP` |  |
| `SDL_JOYDEVICEADDED` |  |
| `SDL_JOYDEVICEREMOVED` |  |
| `SDL_JOYHATMOTION` |  |
| `SDL_JOYSTICK_AXIS_MAX` | Limits for joystick axes... |
| `SDL_JOYSTICK_HIDAPI` | Enable various input drivers |
| `SDL_JOYSTICK_POWER_EMPTY` |  |
| `SDL_JOYSTICK_POWER_FULL` |  |
| `SDL_JOYSTICK_POWER_LOW` |  |
| `SDL_JOYSTICK_POWER_MEDIUM` |  |
| `SDL_KEYDOWN` |  |
| `SDL_KEYMAPCHANGED` | input language or keyboard layout change. |
| `SDL_KEYUP` |  |
| `SDL_LASTEVENT` | This last event is only for bounding internal arrays |
| `SDL_LIL_ENDIAN` | name The two types of endianness |
| `SDL_LOADSO_DLOPEN` | Enable various shared object loading systems |
| `SDL_LOCALECHANGED` |  |
| `SDL_LOG_CATEGORY_CUSTOM` | Beyond this point is reserved for application use, e.g. enum { MYAPP_CATEGORY_AWESOME1 = SDL_LOG_CATEGORY_CUSTOM, MYAPP_CATEGORY_AWESOME2, MYAPP_CATEGORY_AWESOME3, ... }; |
| `SDL_LOG_CATEGORY_RESERVED1` | Reserved for future SDL library use |
| `SDL_MAJOR_VERSION` | Printable format: "%d.%d.%d", MAJOR, MINOR, PATCHLEVEL |
| `SDL_MAX_LOG_MESSAGE` | The maximum size of a log message prior to SDL 2.0.24 |
| `SDL_MAX_SINT16` | 32767 |
| `SDL_MAX_SINT32` | 2147483647 |
| `SDL_MAX_SINT64` | 9223372036854775807 |
| `SDL_MAX_SINT8` | 127 |
| `SDL_MAX_UINT16` | 65535 |
| `SDL_MAX_UINT32` | 4294967295 |
| `SDL_MAX_UINT64` | 18446744073709551615 |
| `SDL_MAX_UINT8` | 255 |
| `SDL_MESSAGEBOX_BUTTON_ESCAPEKEY_DEFAULT` |  |
| `SDL_MESSAGEBOX_BUTTON_RETURNKEY_DEFAULT` |  |
| `SDL_MESSAGEBOX_BUTTONS_LEFT_TO_RIGHT` |  |
| `SDL_MESSAGEBOX_BUTTONS_RIGHT_TO_LEFT` |  |
| `SDL_MESSAGEBOX_ERROR` |  |
| `SDL_MESSAGEBOX_INFORMATION` |  |
| `SDL_MESSAGEBOX_WARNING` |  |
| `SDL_MIN_SINT16` | -32768 |
| `SDL_MIN_SINT32` | -2147483648 |
| `SDL_MIN_SINT64` | -9223372036854775808 |
| `SDL_MIN_SINT8` | -128 |
| `SDL_MIN_UINT16` | 0 |
| `SDL_MIN_UINT32` | 0 |
| `SDL_MIN_UINT64` | 0 |
| `SDL_MIN_UINT8` | 0 |
| `SDL_MIX_MAXVOLUME` | Maximum volume allowed in calls to SDL_MixAudio and SDL_MixAudioFormat. |
| `SDL_MOUSE_TOUCHID` | Used as the SDL_TouchID for touch events simulated with mouse input |
| `SDL_MOUSEBUTTONDOWN` |  |
| `SDL_MOUSEBUTTONUP` |  |
| `SDL_MOUSEMOTION` |  |
| `SDL_MOUSEWHEEL` |  |
| `SDL_MOUSEWHEEL_FLIPPED` |  |
| `SDL_MOUSEWHEEL_NORMAL` |  |
| `SDL_MUTEX_MAXWAIT` | This is the timeout value which corresponds to never time out. |
| `SDL_MUTEX_TIMEDOUT` | Synchronization functions which can time out return this value if they time out. |
| `SDL_NONSHAPEABLE_WINDOW` | file SDL_shape.h |
| `SDL_NUM_SCANCODES` | for array bounds |
| `SDL_ORIENTATION_LANDSCAPE` |  |
| `SDL_ORIENTATION_LANDSCAPE_FLIPPED` |  |
| `SDL_ORIENTATION_PORTRAIT` |  |
| `SDL_ORIENTATION_PORTRAIT_FLIPPED` |  |
| `SDL_ORIENTATION_UNKNOWN` |  |
| `SDL_PIXELFORMAT_EXTERNAL_OES` |  |
| `SDL_PIXELFORMAT_IYUV` |  |
| `SDL_PIXELFORMAT_NV12` |  |
| `SDL_PIXELFORMAT_NV21` |  |
| `SDL_PIXELFORMAT_UYVY` |  |
| `SDL_PIXELFORMAT_YUY2` |  |
| `SDL_PIXELFORMAT_YV12` |  |
| `SDL_PIXELFORMAT_YVYU` |  |
| `SDL_PIXELTYPE_INDEX2` | This must be at the end of the list to avoid breaking the existing ABI |
| `SDL_POLLSENTINEL` |  |
| `SDL_POWER_MACOSX` | Enable system power support |
| `SDL_POWERSTATE_CHARGED` |  |
| `SDL_POWERSTATE_CHARGING` |  |
| `SDL_POWERSTATE_NO_BATTERY` |  |
| `SDL_POWERSTATE_ON_BATTERY` |  |
| `SDL_POWERSTATE_UNKNOWN` |  |
| `SDL_PREALLOC` |  |
| `SDL_QUERY` | { |
| `SDL_QUIT` |  |
| `SDL_RELEASED` | General keyboard/mouse state definitions |
| `SDL_RENDER_DEVICE_RESET` |  |
| `SDL_RENDER_TARGETS_RESET` |  |
| `SDL_RENDERER_ACCELERATED` | acceleration |
| `SDL_RENDERER_PRESENTVSYNC` | with the refresh rate |
| `SDL_RENDERER_SOFTWARE` |  |
| `SDL_RENDERER_TARGETTEXTURE` | rendering to texture |
| `SDL_RLEACCEL` |  |
| `SDL_RWOPS_JNIFILE` |  |
| `SDL_RWOPS_MEMORY` |  |
| `SDL_RWOPS_MEMORY_RO` |  |
| `SDL_RWOPS_STDFILE` |  |
| `SDL_RWOPS_UNKNOWN` |  |
| `SDL_RWOPS_WINFILE` |  |
| `SDL_ScaleModeBest` |  |
| `SDL_ScaleModeLinear` |  |
| `SDL_ScaleModeNearest` |  |
| `SDL_SCANCODE_A` | name Usage page 0x07 |
| `SDL_SCANCODE_AC_BACK` |  |
| `SDL_SCANCODE_AC_BOOKMARKS` |  |
| `SDL_SCANCODE_AC_FORWARD` |  |
| `SDL_SCANCODE_AC_HOME` |  |
| `SDL_SCANCODE_AC_REFRESH` |  |
| `SDL_SCANCODE_AC_SEARCH` |  |
| `SDL_SCANCODE_AC_STOP` |  |
| `SDL_SCANCODE_AGAIN` |  |
| `SDL_SCANCODE_ALTERASE` |  |
| `SDL_SCANCODE_APPLICATION` |  |
| `SDL_SCANCODE_AUDIONEXT` | name Usage page 0x0C |
| `SDL_SCANCODE_AUDIOREWIND` | name Usage page 0x0C (additional media keys) |
| `SDL_SCANCODE_BACKSLASH` | row on ANSI keyboards. |
| `SDL_SCANCODE_BRIGHTNESSDOWN` | name Walther keys |
| `SDL_SCANCODE_CALCULATOR` |  |
| `SDL_SCANCODE_CALL` |  |
| `SDL_SCANCODE_CANCEL` |  |
| `SDL_SCANCODE_COPY` |  |
| `SDL_SCANCODE_CUT` |  |
| `SDL_SCANCODE_DISPLAYSWITCH` | switch, video mode switch |
| `SDL_SCANCODE_ENDCALL` |  |
| `SDL_SCANCODE_FIND` |  |
| `SDL_SCANCODE_GRAVE` | TILDE in a US Windows layout and in US and UK Mac layouts on ANSI keyboards, GRAVE ACCENT and NOT SIGN in a UK Windows layout, SECTION SIGN and PLUS-MINUS SIGN in US and UK Mac layouts on ISO... |
| `SDL_SCANCODE_HELP` |  |
| `SDL_SCANCODE_INSERT` | does send code 73, not 117) |
| `SDL_SCANCODE_INTERNATIONAL1` | footnotes in USB doc |
| `SDL_SCANCODE_INTERNATIONAL3` |  |
| `SDL_SCANCODE_KP_COMMA` | not sure whether there's a reason to enable these SDL_SCANCODE_LOCKINGCAPSLOCK = 130, SDL_SCANCODE_LOCKINGNUMLOCK = 131, SDL_SCANCODE_LOCKINGSCROLLLOCK = 132, |
| `SDL_SCANCODE_LALT` |  |
| `SDL_SCANCODE_LANG1` |  |
| `SDL_SCANCODE_LANG2` |  |
| `SDL_SCANCODE_LANG3` |  |
| `SDL_SCANCODE_LANG4` |  |
| `SDL_SCANCODE_LANG5` |  |
| `SDL_SCANCODE_LANG6` |  |
| `SDL_SCANCODE_LANG7` |  |
| `SDL_SCANCODE_LANG8` |  |
| `SDL_SCANCODE_LANG9` |  |
| `SDL_SCANCODE_LGUI` |  |
| `SDL_SCANCODE_MENU` |  |
| `SDL_SCANCODE_MODE` | KMOD_MODE for it I'm adding it here |
| `SDL_SCANCODE_NONUSBACKSLASH` | and Y. |
| `SDL_SCANCODE_NONUSHASH` | treat the two codes identically. |
| `SDL_SCANCODE_NUMLOCKCLEAR` |  |
| `SDL_SCANCODE_PASTE` |  |
| `SDL_SCANCODE_POWER` | have a power key. |
| `SDL_SCANCODE_RALT` |  |
| `SDL_SCANCODE_RGUI` |  |
| `SDL_SCANCODE_SLEEP` |  |
| `SDL_SCANCODE_SOFTLEFT` | used as a multi-function feature key for selecting a software defined function shown on the bottom left of the display. |
| `SDL_SCANCODE_SOFTRIGHT` | used as a multi-function feature key for selecting a software defined function shown on the bottom right of the display. |
| `SDL_SCANCODE_STOP` |  |
| `SDL_SCANCODE_UNDO` |  |
| `SDL_SCANCODE_WWW` |  |
| `SDL_SENSOR_ACCEL` |  |
| `SDL_SENSOR_ACCEL_L` |  |
| `SDL_SENSOR_ACCEL_R` |  |
| `SDL_SENSOR_DUMMY` | Enable the dummy sensor driver |
| `SDL_SENSOR_GYRO` |  |
| `SDL_SENSOR_GYRO_L` |  |
| `SDL_SENSOR_GYRO_R` |  |
| `SDL_SENSOR_INVALID` |  |
| `SDL_SENSOR_UNKNOWN` |  |
| `SDL_SENSORUPDATE` |  |
| `SDL_SIMD_ALIGNED` |  |
| `SDL_STANDARD_GRAVITY` | A constant to represent standard gravity for accelerometer sensors. |
| `SDL_SWSURFACE` |  |
| `SDL_SYSTEM_CURSOR_ARROW` |  |
| `SDL_SYSTEM_CURSOR_CROSSHAIR` |  |
| `SDL_SYSTEM_CURSOR_HAND` |  |
| `SDL_SYSTEM_CURSOR_IBEAM` |  |
| `SDL_SYSTEM_CURSOR_NO` |  |
| `SDL_SYSTEM_CURSOR_SIZEALL` |  |
| `SDL_SYSTEM_CURSOR_SIZENESW` |  |
| `SDL_SYSTEM_CURSOR_SIZENS` |  |
| `SDL_SYSTEM_CURSOR_SIZENWSE` |  |
| `SDL_SYSTEM_CURSOR_SIZEWE` |  |
| `SDL_SYSTEM_CURSOR_WAIT` |  |
| `SDL_SYSTEM_CURSOR_WAITARROW` |  |
| `SDL_SYSWM_MIR` | no longer available, left for API/ABI compatibility. |
| `SDL_SYSWMEVENT` |  |
| `SDL_TEXTEDITING` |  |
| `SDL_TEXTEDITING_EXT` |  |
| `SDL_TEXTINPUT` |  |
| `SDL_TEXTINPUTEVENT_TEXT_SIZE` | The maximum bytes of text that can be supplied in an SDL_TextInputEvent. |
| `SDL_TEXTUREACCESS_STATIC` |  |
| `SDL_TEXTUREACCESS_STREAMING` |  |
| `SDL_TEXTUREACCESS_TARGET` |  |
| `SDL_TEXTUREMODULATE_ALPHA` |  |
| `SDL_TEXTUREMODULATE_COLOR` |  |
| `SDL_TEXTUREMODULATE_NONE` |  |
| `SDL_THREAD_PTHREAD` | Enable various threading systems |
| `SDL_TIMER_UNIX` | Enable various timer systems |
| `SDL_TOUCH_DEVICE_DIRECT` | touch screen with window-relative coordinates |
| `SDL_TOUCH_DEVICE_INDIRECT_ABSOLUTE` | trackpad with absolute device coordinates |
| `SDL_TOUCH_DEVICE_INDIRECT_RELATIVE` | trackpad with screen cursor-relative coordinates |
| `SDL_TOUCH_MOUSEID` | Used as the device ID for mouse events simulated with touch input |
| `SDL_USEREVENT` | Events SDL_USEREVENT through SDL_LASTEVENT are for your use, and should be allocated with SDL_RegisterEvents() |
| `SDL_VIDEO_DRIVER_COCOA` | Enable various video drivers |
| `SDL_VIDEO_DRIVER_X11_XINPUT2` | No matter the versions targeted, this is the 10.8 or later SDK, so you have to use the external Xquartz, which is a more modern Xlib. |
| `SDL_VIRTUAL_JOYSTICK_DESC_VERSION` | The current version of the SDL_VirtualJoystickDesc structure |
| `SDL_WINDOW_ALLOW_HIGHDPI` | On macOS NSHighResolutionCapable must be set true in the application's Info.plist for this to have any effect. |
| `SDL_WINDOW_ALWAYS_ON_TOP` |  |
| `SDL_WINDOW_BORDERLESS` |  |
| `SDL_WINDOW_FOREIGN` |  |
| `SDL_WINDOW_FULLSCREEN` |  |
| `SDL_WINDOW_HIDDEN` |  |
| `SDL_WINDOW_INPUT_FOCUS` |  |
| `SDL_WINDOW_INPUT_GRABBED` |  |
| `SDL_WINDOW_KEYBOARD_GRABBED` |  |
| `SDL_WINDOW_MAXIMIZED` |  |
| `SDL_WINDOW_METAL` |  |
| `SDL_WINDOW_MINIMIZED` |  |
| `SDL_WINDOW_MOUSE_CAPTURE` |  |
| `SDL_WINDOW_MOUSE_FOCUS` |  |
| `SDL_WINDOW_MOUSE_GRABBED` |  |
| `SDL_WINDOW_OPENGL` |  |
| `SDL_WINDOW_POPUP_MENU` |  |
| `SDL_WINDOW_RESIZABLE` |  |
| `SDL_WINDOW_SHOWN` |  |
| `SDL_WINDOW_SKIP_TASKBAR` |  |
| `SDL_WINDOW_TOOLTIP` |  |
| `SDL_WINDOW_UTILITY` |  |
| `SDL_WINDOW_VULKAN` |  |
| `SDL_WINDOWEVENT` |  |
| `SDL_WINDOWEVENT_CLOSE` |  |
| `SDL_WINDOWEVENT_DISPLAY_CHANGED` |  |
| `SDL_WINDOWEVENT_ENTER` |  |
| `SDL_WINDOWEVENT_EXPOSED` | redrawn |
| `SDL_WINDOWEVENT_FOCUS_GAINED` |  |
| `SDL_WINDOWEVENT_FOCUS_LOST` |  |
| `SDL_WINDOWEVENT_HIDDEN` |  |
| `SDL_WINDOWEVENT_HIT_TEST` |  |
| `SDL_WINDOWEVENT_ICCPROF_CHANGED` |  |
| `SDL_WINDOWEVENT_LEAVE` |  |
| `SDL_WINDOWEVENT_MAXIMIZED` |  |
| `SDL_WINDOWEVENT_MINIMIZED` |  |
| `SDL_WINDOWEVENT_MOVED` |  |
| `SDL_WINDOWEVENT_NONE` |  |
| `SDL_WINDOWEVENT_RESIZED` |  |
| `SDL_WINDOWEVENT_RESTORED` | and position |
| `SDL_WINDOWEVENT_SHOWN` |  |
| `SDL_WINDOWEVENT_SIZE_CHANGED` | a result of an API call or through the system or user changing the window size. |
| `SDL_WINDOWEVENT_TAKE_FOCUS` |  |
| `SDL_WINDOWPOS_CENTERED_MASK` | Used to indicate that the window position should be centered. |
| `SDL_WINDOWPOS_UNDEFINED_MASK` | Used to indicate that you don't care what the window position is. |
| `SDL_YUV_CONVERSION_AUTOMATIC` |  |
| `SDL_YUV_CONVERSION_BT601` |  |
| `SDL_YUV_CONVERSION_BT709` |  |
| `SDL_YUV_CONVERSION_JPEG` |  |
| `SDLK_LEFTBRACKET` |  |
| `ShapeModeBinarizeAlpha` | A binarized alpha cutoff with a given integer value. |
| `ShapeModeColorKey` | A color key is applied. |
| `ShapeModeDefault` | The default mode, a binarized alpha cutoff of 1. |
| `ShapeModeReverseBinarizeAlpha` | A binarized alpha cutoff with a given integer value, but with the opposite comparison. |
| `STDC_HEADERS` | Useful headers |

## Procedures

| Name | Summary |
| --- | --- |
| `SDL_acos` | Use this function to compute arc cosine of `x`. |
| `SDL_AddEventWatch` | Add a callback to be triggered when an event is added to the event queue. |
| `SDL_AddHintCallback` | Add a function to watch a particular hint. |
| `SDL_AddTimer` | Call a callback function at a future time. |
| `SDL_AllocFormat` | Create an SDL_PixelFormat structure corresponding to a pixel format. |
| `SDL_AllocPalette` | Create a palette structure with the specified number of color entries. |
| `SDL_AllocRW` | Use this function to allocate an empty, unpopulated SDL_RWops structure. |
| `SDL_AtomicAdd` | Add to an atomic variable. |
| `SDL_AtomicCAS` | Set an atomic variable to a new value if it is currently an old value. |
| `SDL_AtomicCASPtr` | Set a pointer to a new value if it is currently an old value. |
| `SDL_AtomicGet` | Get the value of an atomic variable. |
| `SDL_AtomicGetPtr` | Get the value of a pointer atomically. |
| `SDL_AtomicLock` | Lock a spin lock by setting it to a non-zero value. |
| `SDL_AtomicSet` | Set an atomic variable to a value. |
| `SDL_AtomicSetPtr` | Set a pointer to a value atomically. |
| `SDL_AtomicTryLock` | Try to lock a spin lock by setting it to a non-zero value. |
| `SDL_AtomicUnlock` | Unlock a spin lock by setting it to 0. |
| `SDL_AudioInit` | Use this function to initialize a particular audio driver. |
| `SDL_AudioQuit` | Use this function to shut down audio if you initialized it with SDL_AudioInit(). |
| `SDL_AudioStreamAvailable` | Get the number of converted/resampled bytes available. |
| `SDL_AudioStreamClear` | Clear any pending data in the stream without converting it |
| `SDL_AudioStreamFlush` | Tell the stream that you're done sending data, and anything being buffered should be converted/resampled and made available immediately. |
| `SDL_AudioStreamGet` | Get converted/resampled data from the stream |
| `SDL_AudioStreamPut` | Add data to be converted/resampled to the stream. |
| `SDL_BuildAudioCVT` | Initialize an SDL_AudioCVT structure for conversion. |
| `SDL_BUTTON` | The C macro `SDL_BUTTON(X)`, as a procedure. |
| `SDL_CalculateGammaRamp` | Calculate a 256 entry gamma ramp for a gamma value. |
| `SDL_CaptureMouse` | Capture the mouse and to track input outside an SDL window. |
| `SDL_ClearComposition` | Dismiss the composition window/IME without disabling the subsystem. |
| `SDL_ClearError` | Clear any previous error message for this thread. |
| `SDL_ClearHints` | Clear all hints. |
| `SDL_ClearQueuedAudio` | Drop any queued audio data waiting to be sent to the hardware. |
| `SDL_CloseAudio` | This function is a legacy means of closing the audio device. |
| `SDL_CloseAudioDevice` | Use this function to shut down audio processing and close the audio device. |
| `SDL_ComposeCustomBlendMode` | Compose a custom blend mode for renderers. |
| `SDL_CondBroadcast` | Restart all threads that are waiting on the condition variable. |
| `SDL_CondSignal` | Restart one of the threads that are waiting on the condition variable. |
| `SDL_CondWait` | Wait until a condition variable is signaled. |
| `SDL_CondWaitTimeout` | Wait until a condition variable is signaled or a certain time has passed. |
| `SDL_ConvertAudio` | Convert audio data to a desired audio format. |
| `SDL_ConvertPixels` | Copy a block of pixels of one format to another format. |
| `SDL_ConvertSurface` | Copy an existing surface to a new surface of the specified format. |
| `SDL_ConvertSurfaceFormat` | Copy an existing surface to a new surface of the specified format enum. |
| `SDL_CreateColorCursor` | Create a color cursor. |
| `SDL_CreateCond` | Create a condition variable. |
| `SDL_CreateCursor` | Create a cursor using the specified bitmap data and mask (in MSB format). |
| `SDL_CreateMutex` | Create a new mutex. |
| `SDL_CreateRenderer` | Create a 2D rendering context for a window. |
| `SDL_CreateRGBSurface` | Allocate a new RGB surface. |
| `SDL_CreateRGBSurfaceFrom` | Allocate a new RGB surface with existing pixel data. |
| `SDL_CreateRGBSurfaceWithFormat` | Allocate a new RGB surface with a specific pixel format. |
| `SDL_CreateRGBSurfaceWithFormatFrom` | Allocate a new RGB surface with with a specific pixel format and existing pixel data. |
| `SDL_CreateSemaphore` | Create a semaphore. |
| `SDL_CreateShapedWindow` | Create a window that can be shaped with the specified position, dimensions, and flags. |
| `SDL_CreateSoftwareRenderer` | Create a 2D software rendering context for a surface. |
| `SDL_CreateSystemCursor` | Create a system cursor. |
| `SDL_CreateTexture` | Create a texture for a rendering context. |
| `SDL_CreateTextureFromSurface` | Create a texture from an existing surface. |
| `SDL_CreateThread` | Create a new thread with a default stack size. |
| `SDL_CreateThreadWithStackSize` | Create a new thread with a specific stack size. |
| `SDL_CreateWindow` | Create a window with the specified position, dimensions, and flags. |
| `SDL_CreateWindowAndRenderer` | Create a window and default renderer. |
| `SDL_CreateWindowFrom` | Create an SDL window from an existing native window. |
| `SDL_Delay` | Wait a specified number of milliseconds before returning. |
| `SDL_DelEventWatch` | Remove an event watch callback added with SDL_AddEventWatch(). |
| `SDL_DelHintCallback` | Remove a function watching a particular hint. |
| `SDL_DequeueAudio` | Dequeue more audio on non-callback devices. |
| `SDL_DestroyCond` | Destroy a condition variable. |
| `SDL_DestroyMutex` | Destroy a mutex created with SDL_CreateMutex(). |
| `SDL_DestroyRenderer` | Destroy the rendering context for a window and free associated textures. |
| `SDL_DestroySemaphore` | Destroy a semaphore. |
| `SDL_DestroyTexture` | Destroy the specified texture. |
| `SDL_DestroyWindow` | Destroy a window. |
| `SDL_DestroyWindowSurface` | Destroy the surface associated with the window. |
| `SDL_DetachThread` | Let a thread clean up on exit without intervention. |
| `SDL_DisableScreenSaver` | Prevent the screen from being blanked by a screen saver. |
| `SDL_DuplicateSurface` | Creates a new surface identical to the existing surface. |
| `SDL_EnableScreenSaver` | Allow the screen to be blanked by a screen saver. |
| `SDL_EncloseFPoints` | Calculate a minimal rectangle enclosing a set of points with float precision. |
| `SDL_EnclosePoints` | Calculate a minimal rectangle enclosing a set of points. |
| `SDL_Error` | SDL_Error() unconditionally returns -1. |
| `SDL_EventState` | Set the state of processing events by type. |
| `SDL_FillRect` | Perform a fast fill of a rectangle with a specific color. |
| `SDL_FillRects` | Perform a fast fill of a set of rectangles with a specific color. |
| `SDL_FilterEvents` | Run a specific filter function on the current event queue, removing any events for which the filter returns 0. |
| `SDL_FlashWindow` | Request a window to demand attention from the user. |
| `SDL_FlushEvent` | Clear events of a specific type from the event queue. |
| `SDL_FlushEvents` | Clear events of a range of types from the event queue. |
| `SDL_FreeAudioStream` | Free an audio stream |
| `SDL_FreeCursor` | Free a previously-created cursor. |
| `SDL_FreeFormat` | Free an SDL_PixelFormat structure allocated by SDL_AllocFormat(). |
| `SDL_FreePalette` | Free a palette created with SDL_AllocPalette(). |
| `SDL_FreeRW` | Use this function to free an SDL_RWops structure allocated by SDL_AllocRW(). |
| `SDL_FreeSurface` | Free an RGB surface. |
| `SDL_FreeWAV` | Free data previously allocated with SDL_LoadWAV() or SDL_LoadWAV_RW(). |
| `SDL_GameControllerAddMapping` | Add support for controllers that SDL is unaware of or to cause an existing controller to have a different binding. |
| `SDL_GameControllerAddMappingsFromRW` | Load a set of Game Controller mappings from a seekable SDL data stream. |
| `SDL_GameControllerClose` | Close a game controller previously opened with SDL_GameControllerOpen(). |
| `SDL_GameControllerEventState` | Query or change current state of Game Controller events. |
| `SDL_GameControllerFromInstanceID` | Get the SDL_GameController associated with an instance id. |
| `SDL_GameControllerFromPlayerIndex` | Get the SDL_GameController associated with a player index. |
| `SDL_GameControllerGetAppleSFSymbolsNameForAxis` | Return the sfSymbolsName for a given axis on a game controller on Apple platforms. |
| `SDL_GameControllerGetAppleSFSymbolsNameForButton` | Return the sfSymbolsName for a given button on a game controller on Apple platforms. |
| `SDL_GameControllerGetAttached` | Check if a controller has been opened and is currently connected. |
| `SDL_GameControllerGetAxis` | Get the current state of an axis control on a game controller. |
| `SDL_GameControllerGetAxisFromString` | Convert a string into SDL_GameControllerAxis enum. |
| `SDL_GameControllerGetBindForAxis` | Get the SDL joystick layer binding for a controller axis mapping. |
| `SDL_GameControllerGetBindForButton` | Get the SDL joystick layer binding for a controller button mapping. |
| `SDL_GameControllerGetButton` | Get the current state of a button on a game controller. |
| `SDL_GameControllerGetButtonFromString` | Convert a string into an SDL_GameControllerButton enum. |
| `SDL_GameControllerGetFirmwareVersion` | Get the firmware version of an opened controller, if available. |
| `SDL_GameControllerGetJoystick` | Get the Joystick ID from a Game Controller. |
| `SDL_GameControllerGetNumTouchpadFingers` | Get the number of supported simultaneous fingers on a touchpad on a game controller. |
| `SDL_GameControllerGetNumTouchpads` | Get the number of touchpads on a game controller. |
| `SDL_GameControllerGetPlayerIndex` | Get the player index of an opened game controller. |
| `SDL_GameControllerGetProduct` | Get the USB product ID of an opened controller, if available. |
| `SDL_GameControllerGetProductVersion` | Get the product version of an opened controller, if available. |
| `SDL_GameControllerGetSensorData` | Get the current state of a game controller sensor. |
| `SDL_GameControllerGetSensorDataRate` | Get the data rate (number of events per second) of a game controller sensor. |
| `SDL_GameControllerGetSensorDataWithTimestamp` | Get the current state of a game controller sensor with the timestamp of the last update. |
| `SDL_GameControllerGetSerial` | Get the serial number of an opened controller, if available. |
| `SDL_GameControllerGetSteamHandle` | Get the Steam Input handle of an opened controller, if available. |
| `SDL_GameControllerGetStringForAxis` | Convert from an SDL_GameControllerAxis enum to a string. |
| `SDL_GameControllerGetStringForButton` | Convert from an SDL_GameControllerButton enum to a string. |
| `SDL_GameControllerGetTouchpadFinger` | Get the current state of a finger on a touchpad on a game controller. |
| `SDL_GameControllerGetType` | Get the type of this currently opened controller |
| `SDL_GameControllerGetVendor` | Get the USB vendor ID of an opened controller, if available. |
| `SDL_GameControllerHasAxis` | Query whether a game controller has a given axis. |
| `SDL_GameControllerHasButton` | Query whether a game controller has a given button. |
| `SDL_GameControllerHasLED` | Query whether a game controller has an LED. |
| `SDL_GameControllerHasRumble` | Query whether a game controller has rumble support. |
| `SDL_GameControllerHasRumbleTriggers` | Query whether a game controller has rumble support on triggers. |
| `SDL_GameControllerHasSensor` | Return whether a game controller has a particular sensor. |
| `SDL_GameControllerIsSensorEnabled` | Query whether sensor data reporting is enabled for a game controller. |
| `SDL_GameControllerMapping` | Get the current mapping of a Game Controller. |
| `SDL_GameControllerMappingForDeviceIndex` | Get the mapping of a game controller. |
| `SDL_GameControllerMappingForGUID` | Get the game controller mapping string for a given GUID. |
| `SDL_GameControllerMappingForIndex` | Get the mapping at a particular index. |
| `SDL_GameControllerName` | Get the implementation-dependent name for an opened game controller. |
| `SDL_GameControllerNameForIndex` | Get the implementation dependent name for the game controller. |
| `SDL_GameControllerNumMappings` | Get the number of mappings installed. |
| `SDL_GameControllerOpen` | Open a game controller for use. |
| `SDL_GameControllerPath` | Get the implementation-dependent path for an opened game controller. |
| `SDL_GameControllerPathForIndex` | Get the implementation dependent path for the game controller. |
| `SDL_GameControllerRumble` | Start a rumble effect on a game controller. |
| `SDL_GameControllerRumbleTriggers` | Start a rumble effect in the game controller's triggers. |
| `SDL_GameControllerSendEffect` | Send a controller specific effect packet |
| `SDL_GameControllerSetLED` | Update a game controller's LED color. |
| `SDL_GameControllerSetPlayerIndex` | Set the player index of an opened game controller. |
| `SDL_GameControllerSetSensorEnabled` | Set whether data reporting for a game controller sensor is enabled. |
| `SDL_GameControllerTypeForIndex` | Get the type of a game controller. |
| `SDL_GameControllerUpdate` | Manually pump game controller updates if not using the loop. |
| `SDL_GetAssertionHandler` | Get the current assertion handler. |
| `SDL_GetAssertionReport` | Get a list of all assertion failures. |
| `SDL_GetAudioDeviceName` | Get the human-readable name of a specific audio device. |
| `SDL_GetAudioDeviceSpec` | Get the preferred audio format of a specific audio device. |
| `SDL_GetAudioDeviceStatus` | Use this function to get the current audio state of an audio device. |
| `SDL_GetAudioDriver` | Use this function to get the name of a built in audio driver. |
| `SDL_GetAudioStatus` | This function is a legacy means of querying the audio device. |
| `SDL_GetBasePath` | Get the directory where the application was run from. |
| `SDL_GetClipboardText` | Get UTF-8 text from the clipboard, which must be freed with SDL_free(). |
| `SDL_GetClipRect` | Get the clipping rectangle for a surface. |
| `SDL_GetClosestDisplayMode` | Get the closest match to the requested display mode. |
| `SDL_GetColorKey` | Get the color key (transparent pixel) for a surface. |
| `SDL_GetCPUCacheLineSize` | Determine the L1 cache line size of the CPU. |
| `SDL_GetCPUCount` | Get the number of CPU cores available. |
| `SDL_GetCurrentAudioDriver` | Get the name of the current audio driver. |
| `SDL_GetCurrentDisplayMode` | Get information about the current display mode. |
| `SDL_GetCurrentVideoDriver` | Get the name of the currently initialized video driver. |
| `SDL_GetCursor` | Get the active cursor. |
| `SDL_GetDefaultAssertionHandler` | Get the default assertion handler. |
| `SDL_GetDefaultAudioInfo` | Get the name and preferred format of the default audio device. |
| `SDL_GetDefaultCursor` | Get the default cursor. |
| `SDL_GetDesktopDisplayMode` | Get information about the desktop's display mode. |
| `SDL_GetDisplayBounds` | Get the desktop area represented by a display. |
| `SDL_GetDisplayDPI` | Get the dots/pixels-per-inch for a display. |
| `SDL_GetDisplayMode` | Get information about a specific display mode. |
| `SDL_GetDisplayName` | Get the name of a display in UTF-8 encoding. |
| `SDL_GetDisplayOrientation` | Get the orientation of a display. |
| `SDL_GetDisplayUsableBounds` | Get the usable desktop area represented by a display. |
| `SDL_GetError` | Retrieve a message about the last error that occurred on the current thread. |
| `SDL_GetErrorMsg` | Get the last error message that was set for the current thread. |
| `SDL_GetEventFilter` | Query the current event filter. |
| `SDL_GetGlobalMouseState` | Get the current state of the mouse in relation to the desktop. |
| `SDL_GetGrabbedWindow` | Get the window that currently has an input grab enabled. |
| `SDL_GetHint` | Get the value of a hint. |
| `SDL_GetHintBoolean` | Get the boolean value of a hint variable. |
| `SDL_GetJoystickGUIDInfo` | Get the device information encoded in a SDL_JoystickGUID structure |
| `SDL_GetKeyboardFocus` | Query the window which currently has keyboard focus. |
| `SDL_GetKeyboardState` | Get a snapshot of the current state of the keyboard. |
| `SDL_GetKeyFromName` | Get a key code from a human-readable name. |
| `SDL_GetKeyFromScancode` | Get the key code corresponding to the given scancode according to the current keyboard layout. |
| `SDL_GetKeyName` | Get a human-readable name for a key. |
| `SDL_GetMemoryFunctions` | Get the current set of SDL memory functions |
| `SDL_GetModState` | Get the current key modifier state for the keyboard. |
| `SDL_GetMouseFocus` | Get the window which currently has mouse focus. |
| `SDL_GetMouseState` | Retrieve the current state of the mouse. |
| `SDL_GetNumAllocations` | Get the number of outstanding (unfreed) allocations |
| `SDL_GetNumAudioDevices` | Get the number of built-in audio devices. |
| `SDL_GetNumAudioDrivers` | Use this function to get the number of built-in audio drivers. |
| `SDL_GetNumDisplayModes` | Get the number of available display modes. |
| `SDL_GetNumRenderDrivers` | Get the number of 2D rendering drivers available for the current display. |
| `SDL_GetNumTouchDevices` | Get the number of registered touch devices. |
| `SDL_GetNumTouchFingers` | Get the number of active fingers for a given touch device. |
| `SDL_GetNumVideoDisplays` | Get the number of available video displays. |
| `SDL_GetNumVideoDrivers` | Get the number of video drivers compiled into SDL. |
| `SDL_GetOriginalMemoryFunctions` | Get the original set of SDL memory functions |
| `SDL_GetPerformanceCounter` | Get the current value of the high resolution counter. |
| `SDL_GetPerformanceFrequency` | Get the count per second of the high resolution counter. |
| `SDL_GetPixelFormatName` | Get the human readable name of a pixel format. |
| `SDL_GetPlatform` | Get the name of the platform. |
| `SDL_GetPointDisplayIndex` | Get the index of the display containing a point |
| `SDL_GetPowerInfo` | Get the current power supply details. |
| `SDL_GetPreferredLocales` | Report the user's preferred locale. |
| `SDL_GetPrefPath` | Get the user-and-app-specific path where files can be written. |
| `SDL_GetPrimarySelectionText` | Get UTF-8 text from the primary selection, which must be freed with SDL_free(). |
| `SDL_GetQueuedAudioSize` | Get the number of bytes of still-queued audio. |
| `SDL_GetRectDisplayIndex` | Get the index of the display primarily containing a rect |
| `SDL_GetRelativeMouseMode` | Query whether relative mouse mode is enabled. |
| `SDL_GetRelativeMouseState` | Retrieve the relative state of the mouse. |
| `SDL_GetRenderDrawBlendMode` | Get the blend mode used for drawing operations. |
| `SDL_GetRenderDrawColor` | Get the color used for drawing operations (Rect, Line and Clear). |
| `SDL_GetRenderDriverInfo` | Get info about a specific 2D rendering driver for the current display. |
| `SDL_GetRenderer` | Get the renderer associated with a window. |
| `SDL_GetRendererInfo` | Get information about a rendering context. |
| `SDL_GetRendererOutputSize` | Get the output size in pixels of a rendering context. |
| `SDL_GetRenderTarget` | Get the current render target. |
| `SDL_GetRevision` | Get the code revision of SDL that is linked against your program. |
| `SDL_GetRevisionNumber` | Obsolete function, do not use. |
| `SDL_GetRGB` | Get RGB values from a pixel in the specified format. |
| `SDL_GetRGBA` | Get RGBA values from a pixel in the specified format. |
| `SDL_GetScancodeFromKey` | Get the scancode corresponding to the given key code according to the current keyboard layout. |
| `SDL_GetScancodeFromName` | Get a scancode from a human-readable name. |
| `SDL_GetScancodeName` | Get a human-readable name for a scancode. |
| `SDL_GetShapedWindowMode` | Get the shape parameters of a shaped window. |
| `SDL_GetSurfaceAlphaMod` | Get the additional alpha value used in blit operations. |
| `SDL_GetSurfaceBlendMode` | Get the blend mode used for blit operations. |
| `SDL_GetSurfaceColorMod` | Get the additional color value multiplied into blit operations. |
| `SDL_GetSystemRAM` | Get the amount of RAM configured in the system. |
| `SDL_GetTextureAlphaMod` | Get the additional alpha value multiplied into render copy operations. |
| `SDL_GetTextureBlendMode` | Get the blend mode used for texture copy operations. |
| `SDL_GetTextureColorMod` | Get the additional color value multiplied into render copy operations. |
| `SDL_GetTextureScaleMode` | Get the scale mode used for texture scale operations. |
| `SDL_GetTextureUserData` | Get the user-specified pointer associated with a texture |
| `SDL_GetThreadID` | Get the thread identifier for the specified thread. |
| `SDL_GetThreadName` | Get the thread name as it was specified in SDL_CreateThread(). |
| `SDL_GetTicks` | Get the number of milliseconds since SDL library initialization. |
| `SDL_GetTicks64` | Get the number of milliseconds since SDL library initialization. |
| `SDL_GetTouchDevice` | Get the touch ID with the given index. |
| `SDL_GetTouchDeviceType` | Get the type of the given touch device. |
| `SDL_GetTouchFinger` | Get the finger object for specified touch device ID and finger index. |
| `SDL_GetTouchName` | Get the touch device name as reported from the driver or NULL if the index is invalid. |
| `SDL_GetVersion` | Get the version of SDL that is linked against your program. |
| `SDL_GetVideoDriver` | Get the name of a built in video driver. |
| `SDL_GetWindowBordersSize` | Get the size of a window's borders (decorations) around the client area. |
| `SDL_GetWindowBrightness` | Get the brightness (gamma multiplier) for a given window's display. |
| `SDL_GetWindowData` | Retrieve the data pointer associated with a window. |
| `SDL_GetWindowDisplayIndex` | Get the index of the display associated with a window. |
| `SDL_GetWindowDisplayMode` | Query the display mode to use when a window is visible at fullscreen. |
| `SDL_GetWindowFlags` | Get the window flags. |
| `SDL_GetWindowFromID` | Get a window from a stored ID. |
| `SDL_GetWindowGammaRamp` | Get the gamma ramp for a given window's display. |
| `SDL_GetWindowGrab` | Get a window's input grab mode. |
| `SDL_GetWindowICCProfile` | Get the raw ICC profile data for the screen the window is currently on. |
| `SDL_GetWindowID` | Get the numeric ID of a window. |
| `SDL_GetWindowKeyboardGrab` | Get a window's keyboard grab mode. |
| `SDL_GetWindowMaximumSize` | Get the maximum size of a window's client area. |
| `SDL_GetWindowMinimumSize` | Get the minimum size of a window's client area. |
| `SDL_GetWindowMouseGrab` | Get a window's mouse grab mode. |
| `SDL_GetWindowMouseRect` | Get the mouse confinement rectangle of a window. |
| `SDL_GetWindowOpacity` | Get the opacity of a window. |
| `SDL_GetWindowPixelFormat` | Get the pixel format associated with the window. |
| `SDL_GetWindowPosition` | Get the position of a window. |
| `SDL_GetWindowSize` | Get the size of a window's client area. |
| `SDL_GetWindowSizeInPixels` | Get the size of a window in pixels. |
| `SDL_GetWindowSurface` | Get the SDL surface associated with the window. |
| `SDL_GetWindowTitle` | Get the title of a window. |
| `SDL_GetWindowWMInfo` | Get driver-specific information about a window. |
| `SDL_GetYUVConversionMode` | Get the YUV conversion mode |
| `SDL_GetYUVConversionModeForResolution` | Get the YUV conversion mode, returning the correct mode for the resolution when the current conversion mode is SDL_YUV_CONVERSION_AUTOMATIC |
| `SDL_GL_BindTexture` | Bind an OpenGL/ES/ES2 texture to the current context. |
| `SDL_GL_CreateContext` | Create an OpenGL context for an OpenGL window, and make it current. |
| `SDL_GL_DeleteContext` | Delete an OpenGL context. |
| `SDL_GL_ExtensionSupported` | Check if an OpenGL extension is supported for the current context. |
| `SDL_GL_GetAttribute` | Get the actual value for an attribute from the current context. |
| `SDL_GL_GetCurrentContext` | Get the currently active OpenGL context. |
| `SDL_GL_GetCurrentWindow` | Get the currently active OpenGL window. |
| `SDL_GL_GetDrawableSize` | Get the size of a window's underlying drawable in pixels. |
| `SDL_GL_GetProcAddress` | Get an OpenGL function by name. |
| `SDL_GL_GetSwapInterval` | Get the swap interval for the current OpenGL context. |
| `SDL_GL_LoadLibrary` | Dynamically load an OpenGL library. |
| `SDL_GL_MakeCurrent` | Set up an OpenGL context for rendering into an OpenGL window. |
| `SDL_GL_ResetAttributes` | Reset all previously set OpenGL context attributes to their default values. |
| `SDL_GL_SetAttribute` | Set an OpenGL window attribute before window creation. |
| `SDL_GL_SetSwapInterval` | Set the swap interval for the current OpenGL context. |
| `SDL_GL_SwapWindow` | Update a window with OpenGL rendering. |
| `SDL_GL_UnbindTexture` | Unbind an OpenGL/ES/ES2 texture from the current context. |
| `SDL_GL_UnloadLibrary` | Unload the OpenGL library previously loaded by SDL_GL_LoadLibrary(). |
| `SDL_GUIDFromString` | Convert a GUID string into a SDL_GUID structure. |
| `SDL_GUIDToString` | Get an ASCII string representation for a given SDL_GUID. |
| `SDL_HapticClose` | Close a haptic device previously opened with SDL_HapticOpen(). |
| `SDL_HapticDestroyEffect` | Destroy a haptic effect on the device. |
| `SDL_HapticEffectSupported` | Check to see if an effect is supported by a haptic device. |
| `SDL_HapticGetEffectStatus` | Get the status of the current effect on the specified haptic device. |
| `SDL_HapticIndex` | Get the index of a haptic device. |
| `SDL_HapticName` | Get the implementation dependent name of a haptic device. |
| `SDL_HapticNewEffect` | Create a new haptic effect on a specified device. |
| `SDL_HapticNumAxes` | Get the number of haptic axes the device has. |
| `SDL_HapticNumEffects` | Get the number of effects a haptic device can store. |
| `SDL_HapticNumEffectsPlaying` | Get the number of effects a haptic device can play at the same time. |
| `SDL_HapticOpen` | Open a haptic device for use. |
| `SDL_HapticOpened` | Check if the haptic device at the designated index has been opened. |
| `SDL_HapticOpenFromJoystick` | Open a haptic device for use from a joystick device. |
| `SDL_HapticOpenFromMouse` | Try to open a haptic device from the current mouse. |
| `SDL_HapticPause` | Pause a haptic device. |
| `SDL_HapticQuery` | Get the haptic device's supported features in bitwise manner. |
| `SDL_HapticRumbleInit` | Initialize a haptic device for simple rumble playback. |
| `SDL_HapticRumblePlay` | Run a simple rumble effect on a haptic device. |
| `SDL_HapticRumbleStop` | Stop the simple rumble on a haptic device. |
| `SDL_HapticRumbleSupported` | Check whether rumble is supported on a haptic device. |
| `SDL_HapticRunEffect` | Run the haptic effect on its associated haptic device. |
| `SDL_HapticSetAutocenter` | Set the global autocenter of the device. |
| `SDL_HapticSetGain` | Set the global gain of the specified haptic device. |
| `SDL_HapticStopAll` | Stop all the currently playing effects on a haptic device. |
| `SDL_HapticStopEffect` | Stop the haptic effect on its associated haptic device. |
| `SDL_HapticUnpause` | Unpause a haptic device. |
| `SDL_HapticUpdateEffect` | Update the properties of an effect. |
| `SDL_Has3DNow` | Determine whether the CPU has 3DNow! features. |
| `SDL_HasAltiVec` | Determine whether the CPU has AltiVec features. |
| `SDL_HasARMSIMD` | Determine whether the CPU has ARM SIMD (ARMv6) features. |
| `SDL_HasAVX` | Determine whether the CPU has AVX features. |
| `SDL_HasAVX2` | Determine whether the CPU has AVX2 features. |
| `SDL_HasAVX512F` | Determine whether the CPU has AVX-512F (foundation) features. |
| `SDL_HasClipboardText` | Query whether the clipboard exists and contains a non-empty text string. |
| `SDL_HasColorKey` | Returns whether the surface has a color key |
| `SDL_HasEvent` | Check for the existence of a certain event type in the event queue. |
| `SDL_HasEvents` | Check for the existence of certain event types in the event queue. |
| `SDL_HasIntersection` | Determine whether two rectangles intersect. |
| `SDL_HasIntersectionF` | Determine whether two rectangles intersect with float precision. |
| `SDL_HasLASX` | Determine whether the CPU has LASX (LOONGARCH SIMD) features. |
| `SDL_HasLSX` | Determine whether the CPU has LSX (LOONGARCH SIMD) features. |
| `SDL_HasMMX` | Determine whether the CPU has MMX features. |
| `SDL_HasNEON` | Determine whether the CPU has NEON (ARM SIMD) features. |
| `SDL_HasPrimarySelectionText` | Query whether the primary selection exists and contains a non-empty text string. |
| `SDL_HasRDTSC` | Determine whether the CPU has the RDTSC instruction. |
| `SDL_HasScreenKeyboardSupport` | Check whether the platform has screen keyboard support. |
| `SDL_HasSSE` | Determine whether the CPU has SSE features. |
| `SDL_HasSSE2` | Determine whether the CPU has SSE2 features. |
| `SDL_HasSSE3` | Determine whether the CPU has SSE3 features. |
| `SDL_HasSSE41` | Determine whether the CPU has SSE4.1 features. |
| `SDL_HasSSE42` | Determine whether the CPU has SSE4.2 features. |
| `SDL_HasSurfaceRLE` | Returns whether the surface is RLE enabled |
| `SDL_HasWindowSurface` | Return whether the window has a surface associated with it. |
| `SDL_hid_ble_scan` | Start or stop a BLE scan on iOS and tvOS to pair Steam Controllers |
| `SDL_hid_close` | Close a HID device. |
| `SDL_hid_device_change_count` | Check to see if devices may have been added or removed. |
| `SDL_hid_enumerate` | Enumerate the HID Devices. |
| `SDL_hid_exit` | Finalize the HIDAPI library. |
| `SDL_hid_free_enumeration` | Free an enumeration Linked List |
| `SDL_hid_get_feature_report` | Get a feature report from a HID device. |
| `SDL_hid_get_indexed_string` | Get a string from a HID device, based on its string index. |
| `SDL_hid_get_manufacturer_string` | Get The Manufacturer String from a HID device. |
| `SDL_hid_get_product_string` | Get The Product String from a HID device. |
| `SDL_hid_get_serial_number_string` | Get The Serial Number String from a HID device. |
| `SDL_hid_init` | Initialize the HIDAPI library. |
| `SDL_hid_open` | Open a HID device using a Vendor ID (VID), Product ID (PID) and optionally a serial number. |
| `SDL_hid_open_path` | Open a HID device by its path name. |
| `SDL_hid_read` | Read an Input report from a HID device. |
| `SDL_hid_read_timeout` | Read an Input report from a HID device with timeout. |
| `SDL_hid_send_feature_report` | Send a Feature report to the device. |
| `SDL_hid_set_nonblocking` | Set the device handle to be non-blocking. |
| `SDL_hid_write` | Write an Output report to a HID device. |
| `SDL_HideWindow` | Hide a window. |
| `SDL_iconv_string` | This function converts a buffer or string between encodings in one pass, returning a string that must be freed with SDL_free() or NULL on error. |
| `SDL_Init` | Initialize the SDL library. |
| `SDL_InitSubSystem` | Compatibility function to initialize the SDL library. |
| `SDL_IntersectFRect` | Calculate the intersection of two rectangles with float precision. |
| `SDL_IntersectFRectAndLine` | Calculate the intersection of a rectangle and line segment with float precision. |
| `SDL_IntersectRect` | Calculate the intersection of two rectangles. |
| `SDL_IntersectRectAndLine` | Calculate the intersection of a rectangle and line segment. |
| `SDL_IsGameController` | Check if the given joystick is supported by the game controller interface. |
| `SDL_IsScreenKeyboardShown` | Check whether the screen keyboard is shown for given window. |
| `SDL_IsScreenSaverEnabled` | Check whether the screensaver is currently enabled. |
| `SDL_IsShapedWindow` | Return whether the given window is a shaped window. |
| `SDL_IsTablet` | Query if the current device is a tablet. |
| `SDL_IsTextInputActive` | Check whether or not Unicode text input events are enabled. |
| `SDL_IsTextInputShown` | Returns if an IME Composite or Candidate window is currently shown. |
| `SDL_JoystickAttachVirtual` | Attach a new virtual joystick. |
| `SDL_JoystickAttachVirtualEx` | Attach a new virtual joystick with extended properties. |
| `SDL_JoystickClose` | Close a joystick previously opened with SDL_JoystickOpen(). |
| `SDL_JoystickCurrentPowerLevel` | Get the battery level of a joystick as SDL_JoystickPowerLevel. |
| `SDL_JoystickDetachVirtual` | Detach a virtual joystick. |
| `SDL_JoystickEventState` | Enable/disable joystick event polling. |
| `SDL_JoystickFromInstanceID` | Get the SDL_Joystick associated with an instance id. |
| `SDL_JoystickFromPlayerIndex` | Get the SDL_Joystick associated with a player index. |
| `SDL_JoystickGetAttached` | Get the status of a specified joystick. |
| `SDL_JoystickGetAxis` | Get the current state of an axis control on a joystick. |
| `SDL_JoystickGetAxisInitialState` | Get the initial state of an axis control on a joystick. |
| `SDL_JoystickGetBall` | Get the ball axis change since the last poll. |
| `SDL_JoystickGetButton` | Get the current state of a button on a joystick. |
| `SDL_JoystickGetDeviceGUID` | Get the implementation-dependent GUID for the joystick at a given device index. |
| `SDL_JoystickGetDeviceInstanceID` | Get the instance ID of a joystick. |
| `SDL_JoystickGetDevicePlayerIndex` | Get the player index of a joystick, or -1 if it's not available This can be called before any joysticks are opened. |
| `SDL_JoystickGetDeviceProduct` | Get the USB product ID of a joystick, if available. |
| `SDL_JoystickGetDeviceProductVersion` | Get the product version of a joystick, if available. |
| `SDL_JoystickGetDeviceType` | Get the type of a joystick, if available. |
| `SDL_JoystickGetDeviceVendor` | Get the USB vendor ID of a joystick, if available. |
| `SDL_JoystickGetFirmwareVersion` | Get the firmware version of an opened joystick, if available. |
| `SDL_JoystickGetGUID` | Get the implementation-dependent GUID for the joystick. |
| `SDL_JoystickGetGUIDFromString` | Convert a GUID string into a SDL_JoystickGUID structure. |
| `SDL_JoystickGetGUIDString` | Get an ASCII string representation for a given SDL_JoystickGUID. |
| `SDL_JoystickGetHat` | Get the current state of a POV hat on a joystick. |
| `SDL_JoystickGetPlayerIndex` | Get the player index of an opened joystick. |
| `SDL_JoystickGetProduct` | Get the USB product ID of an opened joystick, if available. |
| `SDL_JoystickGetProductVersion` | Get the product version of an opened joystick, if available. |
| `SDL_JoystickGetSerial` | Get the serial number of an opened joystick, if available. |
| `SDL_JoystickGetType` | Get the type of an opened joystick. |
| `SDL_JoystickGetVendor` | Get the USB vendor ID of an opened joystick, if available. |
| `SDL_JoystickHasLED` | Query whether a joystick has an LED. |
| `SDL_JoystickHasRumble` | Query whether a joystick has rumble support. |
| `SDL_JoystickHasRumbleTriggers` | Query whether a joystick has rumble support on triggers. |
| `SDL_JoystickInstanceID` | Get the instance ID of an opened joystick. |
| `SDL_JoystickIsHaptic` | Query if a joystick has haptic features. |
| `SDL_JoystickIsVirtual` | Query whether or not the joystick at a given device index is virtual. |
| `SDL_JoystickName` | Get the implementation dependent name of a joystick. |
| `SDL_JoystickNameForIndex` | Get the implementation dependent name of a joystick. |
| `SDL_JoystickNumAxes` | Get the number of general axis controls on a joystick. |
| `SDL_JoystickNumBalls` | Get the number of trackballs on a joystick. |
| `SDL_JoystickNumButtons` | Get the number of buttons on a joystick. |
| `SDL_JoystickNumHats` | Get the number of POV hats on a joystick. |
| `SDL_JoystickOpen` | Open a joystick for use. |
| `SDL_JoystickPath` | Get the implementation dependent path of a joystick. |
| `SDL_JoystickPathForIndex` | Get the implementation dependent path of a joystick. |
| `SDL_JoystickRumble` | Start a rumble effect. |
| `SDL_JoystickRumbleTriggers` | Start a rumble effect in the joystick's triggers |
| `SDL_JoystickSendEffect` | Send a joystick specific effect packet |
| `SDL_JoystickSetLED` | Update a joystick's LED color. |
| `SDL_JoystickSetPlayerIndex` | Set the player index of an opened joystick. |
| `SDL_JoystickSetVirtualAxis` | Set values on an opened, virtual-joystick's axis. |
| `SDL_JoystickSetVirtualButton` | Set values on an opened, virtual-joystick's button. |
| `SDL_JoystickSetVirtualHat` | Set values on an opened, virtual-joystick's hat. |
| `SDL_JoystickUpdate` | Update the current state of the open joysticks. |
| `SDL_LoadBMP` | The C macro `SDL_LoadBMP(file)`, as a procedure. |
| `SDL_LoadBMP_RW` | Load a BMP image from a seekable SDL data stream. |
| `SDL_LoadDollarTemplates` | Load Dollar Gesture templates from a file. |
| `SDL_LoadFile` | Load all the data from a file path. |
| `SDL_LoadFile_RW` | Load all the data from an SDL data stream. |
| `SDL_LoadFunction` | Look up the address of the named function in a shared object. |
| `SDL_LoadObject` | Dynamically load a shared object. |
| `SDL_LoadWAV_RW` | Load the audio data of a WAVE file into memory. |
| `SDL_LockAudio` | This function is a legacy means of locking the audio device. |
| `SDL_LockAudioDevice` | Use this function to lock out the audio callback function for a specified device. |
| `SDL_LockJoysticks` | Locking for multi-threaded access to the joystick API |
| `SDL_LockMutex` | Lock the mutex. |
| `SDL_LockSensors` | Locking for multi-threaded access to the sensor API |
| `SDL_LockSurface` | Set up a surface for directly accessing the pixels. |
| `SDL_LockTexture` | Lock a portion of the texture for **write-only** pixel access. |
| `SDL_LockTextureToSurface` | Lock a portion of the texture for **write-only** pixel access, and expose it as a SDL surface. |
| `SDL_Log` | Log a message with SDL_LOG_CATEGORY_APPLICATION and SDL_LOG_PRIORITY_INFO. |
| `SDL_LogCritical` | Log a message with SDL_LOG_PRIORITY_CRITICAL. |
| `SDL_LogDebug` | Log a message with SDL_LOG_PRIORITY_DEBUG. |
| `SDL_LogError` | Log a message with SDL_LOG_PRIORITY_ERROR. |
| `SDL_LogGetOutputFunction` | Get the current log output function. |
| `SDL_LogGetPriority` | Get the priority of a particular log category. |
| `SDL_LogInfo` | Log a message with SDL_LOG_PRIORITY_INFO. |
| `SDL_LogMessage` | Log a message with the specified category and priority. |
| `SDL_LogResetPriorities` | Reset all priorities to default. |
| `SDL_LogSetAllPriority` | Set the priority of all log categories. |
| `SDL_LogSetOutputFunction` | Replace the default log output function with one of your own. |
| `SDL_LogSetPriority` | Set the priority of a particular log category. |
| `SDL_LogVerbose` | Log a message with SDL_LOG_PRIORITY_VERBOSE. |
| `SDL_LogWarn` | Log a message with SDL_LOG_PRIORITY_WARN. |
| `SDL_LowerBlit` | Perform low-level surface blitting only. |
| `SDL_LowerBlitScaled` | Perform low-level surface scaled blitting only. |
| `SDL_MapRGB` | Map an RGB triple to an opaque pixel value for a given pixel format. |
| `SDL_MapRGBA` | Map an RGBA quadruple to a pixel value for a given pixel format. |
| `SDL_MasksToPixelFormatEnum` | Convert a bpp value and RGBA masks to an enumerated pixel format. |
| `SDL_MaximizeWindow` | Make a window as large as possible. |
| `SDL_MemoryBarrierReleaseFunction` | Memory barriers are designed to prevent reads and writes from being reordered by the compiler and being seen out of order on multi-core CPUs. |
| `SDL_Metal_CreateView` | Create a CAMetalLayer-backed NSView/UIView and attach it to the specified window. |
| `SDL_Metal_DestroyView` | Destroy an existing SDL_MetalView object. |
| `SDL_Metal_GetDrawableSize` | Get the size of a window's underlying drawable in pixels (for use with setting viewport, scissor & etc). |
| `SDL_Metal_GetLayer` | Get a pointer to the backing CAMetalLayer for the given view. |
| `SDL_MinimizeWindow` | Minimize a window to an iconic representation. |
| `SDL_MixAudio` | This function is a legacy means of mixing audio. |
| `SDL_MixAudioFormat` | Mix audio data in a specified format. |
| `SDL_MouseIsHaptic` | Query whether or not the current mouse has haptic capabilities. |
| `SDL_NewAudioStream` | Create a new audio stream. |
| `SDL_NumHaptics` | Count the number of haptic devices attached to the system. |
| `SDL_NumJoysticks` | Count the number of joysticks attached to the system. |
| `SDL_NumSensors` | Count the number of sensors attached to the system right now. |
| `SDL_OnApplicationWillTerminate` | Functions used by iOS application delegates to notify SDL about state changes |
| `SDL_OpenAudio` | This function is a legacy means of opening the audio device. |
| `SDL_OpenAudioDevice` | Open a specific audio device. |
| `SDL_OpenURL` | Open a URL/URI in the browser or other appropriate external application. |
| `SDL_PauseAudio` | This function is a legacy means of pausing the audio device. |
| `SDL_PauseAudioDevice` | Use this function to pause and unpause audio playback on a specified device. |
| `SDL_PeepEvents` | Check the event queue for messages and optionally return them. |
| `SDL_PixelFormatEnumToMasks` | Convert one of the enumerated pixel formats to a bpp value and RGBA masks. |
| `SDL_PollEvent` | Poll for currently pending events. |
| `SDL_PremultiplyAlpha` | Premultiply the alpha on a block of pixels. |
| `SDL_PumpEvents` | Pump the event loop, gathering events from the input devices. |
| `SDL_PushEvent` | Add an event to the event queue. |
| `SDL_QueryTexture` | Query the attributes of a texture. |
| `SDL_QueueAudio` | Queue more audio on non-callback devices. |
| `SDL_Quit` | Clean up all initialized subsystems. |
| `SDL_QuitSubSystem` | Shut down specific SDL subsystems. |
| `SDL_RaiseWindow` | Raise a window above other windows and set the input focus. |
| `SDL_ReadBE16` | Use this function to read 16 bits of big-endian data from an SDL_RWops and return in native format. |
| `SDL_ReadBE32` | Use this function to read 32 bits of big-endian data from an SDL_RWops and return in native format. |
| `SDL_ReadBE64` | Use this function to read 64 bits of big-endian data from an SDL_RWops and return in native format. |
| `SDL_ReadLE16` | Use this function to read 16 bits of little-endian data from an SDL_RWops and return in native format. |
| `SDL_ReadLE32` | Use this function to read 32 bits of little-endian data from an SDL_RWops and return in native format. |
| `SDL_ReadLE64` | Use this function to read 64 bits of little-endian data from an SDL_RWops and return in native format. |
| `SDL_ReadU8` | Use this function to read a byte from an SDL_RWops. |
| `SDL_RecordGesture` | Begin recording a gesture on a specified touch device or all touch devices. |
| `SDL_RegisterEvents` | Allocate a set of user-defined events, and return the beginning event number for that set of events. |
| `SDL_RemoveTimer` | Remove a timer created with SDL_AddTimer(). |
| `SDL_RenderClear` | Clear the current rendering target with the drawing color. |
| `SDL_RenderCopy` | Copy a portion of the texture to the current rendering target. |
| `SDL_RenderCopyEx` | Copy a portion of the texture to the current rendering, with optional rotation and flipping. |
| `SDL_RenderCopyExF` | Copy a portion of the source texture to the current rendering target, with rotation and flipping, at subpixel precision. |
| `SDL_RenderCopyF` | Copy a portion of the texture to the current rendering target at subpixel precision. |
| `SDL_RenderDrawLine` | Draw a line on the current rendering target. |
| `SDL_RenderDrawLineF` | Draw a line on the current rendering target at subpixel precision. |
| `SDL_RenderDrawLines` | Draw a series of connected lines on the current rendering target. |
| `SDL_RenderDrawLinesF` | Draw a series of connected lines on the current rendering target at subpixel precision. |
| `SDL_RenderDrawPoint` | Draw a point on the current rendering target. |
| `SDL_RenderDrawPointF` | Draw a point on the current rendering target at subpixel precision. |
| `SDL_RenderDrawPoints` | Draw multiple points on the current rendering target. |
| `SDL_RenderDrawPointsF` | Draw multiple points on the current rendering target at subpixel precision. |
| `SDL_RenderDrawRect` | Draw a rectangle on the current rendering target. |
| `SDL_RenderDrawRectF` | Draw a rectangle on the current rendering target at subpixel precision. |
| `SDL_RenderDrawRects` | Draw some number of rectangles on the current rendering target. |
| `SDL_RenderDrawRectsF` | Draw some number of rectangles on the current rendering target at subpixel precision. |
| `SDL_RenderFillRect` | Fill a rectangle on the current rendering target with the drawing color. |
| `SDL_RenderFillRectF` | Fill a rectangle on the current rendering target with the drawing color at subpixel precision. |
| `SDL_RenderFillRects` | Fill some number of rectangles on the current rendering target with the drawing color. |
| `SDL_RenderFillRectsF` | Fill some number of rectangles on the current rendering target with the drawing color at subpixel precision. |
| `SDL_RenderFlush` | Force the rendering context to flush any pending commands to the underlying rendering API. |
| `SDL_RenderGeometry` | Render a list of triangles, optionally using a texture and indices into the vertex array Color and alpha modulation is done per vertex (SDL_SetTextureColorMod and SDL_SetTextureAlphaMod are ignored). |
| `SDL_RenderGeometryRaw` | Render a list of triangles, optionally using a texture and indices into the vertex arrays Color and alpha modulation is done per vertex (SDL_SetTextureColorMod and SDL_SetTextureAlphaMod are ignored). |
| `SDL_RenderGetClipRect` | Get the clip rectangle for the current target. |
| `SDL_RenderGetIntegerScale` | Get whether integer scales are forced for resolution-independent rendering. |
| `SDL_RenderGetLogicalSize` | Get device independent resolution for rendering. |
| `SDL_RenderGetMetalCommandEncoder` | Get the Metal command encoder for the current frame |
| `SDL_RenderGetMetalLayer` | Get the CAMetalLayer associated with the given Metal renderer. |
| `SDL_RenderGetScale` | Get the drawing scale for the current target. |
| `SDL_RenderGetViewport` | Get the drawing area for the current target. |
| `SDL_RenderGetWindow` | Get the window associated with a renderer. |
| `SDL_RenderIsClipEnabled` | Get whether clipping is enabled on the given renderer. |
| `SDL_RenderLogicalToWindow` | Get real coordinates of point in window when given logical coordinates of point in renderer. |
| `SDL_RenderPresent` | Update the screen with any rendering performed since the previous call. |
| `SDL_RenderReadPixels` | Read pixels from the current rendering target to an array of pixels. |
| `SDL_RenderSetClipRect` | Set the clip rectangle for rendering on the specified target. |
| `SDL_RenderSetIntegerScale` | Set whether to force integer scales for resolution-independent rendering. |
| `SDL_RenderSetLogicalSize` | Set a device independent resolution for rendering. |
| `SDL_RenderSetScale` | Set the drawing scale for rendering on the current target. |
| `SDL_RenderSetViewport` | Set the drawing area for rendering on the current target. |
| `SDL_RenderSetVSync` | Toggle VSync of the given renderer. |
| `SDL_RenderTargetSupported` | Determine whether a renderer supports the use of render targets. |
| `SDL_RenderWindowToLogical` | Get logical coordinates of point in renderer when given real coordinates of point in window. |
| `SDL_ReportAssertion` | Never call this directly. |
| `SDL_ResetAssertionReport` | Clear the list of all assertion failures. |
| `SDL_ResetHint` | Reset a hint to the default value. |
| `SDL_ResetHints` | Reset all hints to the default values. |
| `SDL_ResetKeyboard` | Clear the state of the keyboard |
| `SDL_RestoreWindow` | Restore the size and position of a minimized or maximized window. |
| `SDL_RWclose` | Close and free an allocated SDL_RWops structure. |
| `SDL_RWFromConstMem` | Use this function to prepare a read-only memory buffer for use with RWops. |
| `SDL_RWFromFile` | Use this function to create a new SDL_RWops structure for reading from and/or writing to a named file. |
| `SDL_RWFromMem` | Use this function to prepare a read-write memory buffer for use with SDL_RWops. |
| `SDL_RWread` | Read from a data source. |
| `SDL_RWseek` | Seek within an SDL_RWops data stream. |
| `SDL_RWsize` | Use this function to get the size of the data stream in an SDL_RWops. |
| `SDL_RWtell` | Determine the current read/write offset in an SDL_RWops data stream. |
| `SDL_RWwrite` | Write to an SDL_RWops data stream. |
| `SDL_SaveAllDollarTemplates` | Save all currently loaded Dollar Gesture templates. |
| `SDL_SaveBMP_RW` | Save a surface to a seekable SDL data stream in BMP format. |
| `SDL_SaveDollarTemplate` | Save a currently loaded Dollar Gesture template. |
| `SDL_SemPost` | Atomically increment a semaphore's value and wake waiting threads. |
| `SDL_SemTryWait` | See if a semaphore has a positive value and decrement it if it does. |
| `SDL_SemValue` | Get the current value of a semaphore. |
| `SDL_SemWait` | Wait until a semaphore has a positive value and then decrements it. |
| `SDL_SemWaitTimeout` | Wait until a semaphore has a positive value and then decrements it. |
| `SDL_SensorClose` | Close a sensor previously opened with SDL_SensorOpen(). |
| `SDL_SensorFromInstanceID` | Return the SDL_Sensor associated with an instance id. |
| `SDL_SensorGetData` | Get the current state of an opened sensor. |
| `SDL_SensorGetDataWithTimestamp` | Get the current state of an opened sensor with the timestamp of the last update. |
| `SDL_SensorGetDeviceInstanceID` | Get the instance ID of a sensor. |
| `SDL_SensorGetDeviceName` | Get the implementation dependent name of a sensor. |
| `SDL_SensorGetDeviceNonPortableType` | Get the platform dependent type of a sensor. |
| `SDL_SensorGetDeviceType` | Get the type of a sensor. |
| `SDL_SensorGetInstanceID` | Get the instance ID of a sensor. |
| `SDL_SensorGetName` | Get the implementation dependent name of a sensor |
| `SDL_SensorGetNonPortableType` | Get the platform dependent type of a sensor. |
| `SDL_SensorGetType` | Get the type of a sensor. |
| `SDL_SensorOpen` | Open a sensor for use. |
| `SDL_SensorUpdate` | Update the current state of the open sensors. |
| `SDL_SetAssertionHandler` | Set an application-defined assertion handler. |
| `SDL_SetClipboardText` | Put UTF-8 text into the clipboard. |
| `SDL_SetClipRect` | Set the clipping rectangle for a surface. |
| `SDL_SetColorKey` | Set the color key (transparent pixel) in a surface. |
| `SDL_SetCursor` | Set the active cursor. |
| `SDL_SetError` | Set the SDL error message for the current thread. |
| `SDL_SetEventFilter` | Set up a filter to process all events before they change internal state and are posted to the internal event queue. |
| `SDL_SetHint` | Set a hint with normal priority. |
| `SDL_SetHintWithPriority` | Set a hint with a specific priority. |
| `SDL_SetMainReady` | Circumvent failure of SDL_Init() when not using SDL_main() as an entry point. |
| `SDL_SetMemoryFunctions` | Replace SDL's memory allocation functions with a custom set |
| `SDL_SetModState` | Set the current key modifier state for the keyboard. |
| `SDL_SetPaletteColors` | Set a range of colors in a palette. |
| `SDL_SetPixelFormatPalette` | Set the palette for a pixel format structure. |
| `SDL_SetPrimarySelectionText` | Put UTF-8 text into the primary selection. |
| `SDL_SetRelativeMouseMode` | Set relative mouse mode. |
| `SDL_SetRenderDrawBlendMode` | Set the blend mode used for drawing operations (Fill and Line). |
| `SDL_SetRenderDrawColor` | Set the color used for drawing operations (Rect, Line and Clear). |
| `SDL_SetRenderTarget` | Set a texture as the current rendering target. |
| `SDL_SetSurfaceAlphaMod` | Set an additional alpha value used in blit operations. |
| `SDL_SetSurfaceBlendMode` | Set the blend mode used for blit operations. |
| `SDL_SetSurfaceColorMod` | Set an additional color value multiplied into blit operations. |
| `SDL_SetSurfacePalette` | Set the palette used by a surface. |
| `SDL_SetSurfaceRLE` | Set the RLE acceleration hint for a surface. |
| `SDL_SetTextInputRect` | Set the rectangle used to type Unicode text inputs. |
| `SDL_SetTextureAlphaMod` | Set an additional alpha value multiplied into render copy operations. |
| `SDL_SetTextureBlendMode` | Set the blend mode for a texture, used by SDL_RenderCopy(). |
| `SDL_SetTextureColorMod` | Set an additional color value multiplied into render copy operations. |
| `SDL_SetTextureScaleMode` | Set the scale mode used for texture scale operations. |
| `SDL_SetTextureUserData` | Associate a user-specified pointer with a texture. |
| `SDL_SetThreadPriority` | Set the priority for the current thread. |
| `SDL_SetWindowAlwaysOnTop` | Set the window to always be above the others. |
| `SDL_SetWindowBordered` | Set the border state of a window. |
| `SDL_SetWindowBrightness` | Set the brightness (gamma multiplier) for a given window's display. |
| `SDL_SetWindowData` | Associate an arbitrary named pointer with a window. |
| `SDL_SetWindowDisplayMode` | Set the display mode to use when a window is visible at fullscreen. |
| `SDL_SetWindowFullscreen` | Set a window's fullscreen state. |
| `SDL_SetWindowGammaRamp` | Set the gamma ramp for the display that owns a given window. |
| `SDL_SetWindowGrab` | Set a window's input grab mode. |
| `SDL_SetWindowHitTest` | Provide a callback that decides if a window region has special properties. |
| `SDL_SetWindowIcon` | Set the icon for a window. |
| `SDL_SetWindowInputFocus` | Explicitly set input focus to the window. |
| `SDL_SetWindowKeyboardGrab` | Set a window's keyboard grab mode. |
| `SDL_SetWindowMaximumSize` | Set the maximum size of a window's client area. |
| `SDL_SetWindowMinimumSize` | Set the minimum size of a window's client area. |
| `SDL_SetWindowModalFor` | Set the window as a modal for another window. |
| `SDL_SetWindowMouseGrab` | Set a window's mouse grab mode. |
| `SDL_SetWindowMouseRect` | Confines the cursor to the specified area of a window. |
| `SDL_SetWindowOpacity` | Set the opacity for a window. |
| `SDL_SetWindowPosition` | Set the position of a window. |
| `SDL_SetWindowResizable` | Set the user-resizable state of a window. |
| `SDL_SetWindowShape` | Set the shape and parameters of a shaped window. |
| `SDL_SetWindowSize` | Set the size of a window's client area. |
| `SDL_SetWindowTitle` | Set the title of a window. |
| `SDL_SetYUVConversionMode` | Set the YUV conversion mode |
| `SDL_ShowCursor` | Toggle whether or not the cursor is shown. |
| `SDL_ShowMessageBox` | Create a modal message box. |
| `SDL_ShowSimpleMessageBox` | Display a simple modal message box. |
| `SDL_ShowWindow` | Show a window. |
| `SDL_SIMDAlloc` | Allocate memory in a SIMD-friendly way. |
| `SDL_SIMDFree` | Deallocate memory obtained from SDL_SIMDAlloc |
| `SDL_SIMDGetAlignment` | Report the alignment this system needs for SIMD allocations. |
| `SDL_SIMDRealloc` | Reallocate memory obtained from SDL_SIMDAlloc |
| `SDL_SoftStretch` | Perform a fast, low quality, stretch blit between two surfaces of the same format. |
| `SDL_SoftStretchLinear` | Perform bilinear scaling between two surfaces of the same format, 32BPP. |
| `SDL_StartTextInput` | Start accepting Unicode text input events. |
| `SDL_StopTextInput` | Stop receiving any text input events. |
| `SDL_ThreadID` | Get the thread identifier for the current thread. |
| `SDL_TLSCleanup` | Cleanup all TLS data for this thread. |
| `SDL_TLSCreate` | Create a piece of thread-local storage. |
| `SDL_TLSGet` | Get the current thread's value associated with a thread local storage ID. |
| `SDL_TLSSet` | Set the current thread's value associated with a thread local storage ID. |
| `SDL_TryLockMutex` | Try to lock a mutex without blocking. |
| `SDL_UnionFRect` | Calculate the union of two rectangles with float precision. |
| `SDL_UnionRect` | Calculate the union of two rectangles. |
| `SDL_UnloadObject` | Unload a shared object from memory. |
| `SDL_UnlockAudio` | This function is a legacy means of unlocking the audio device. |
| `SDL_UnlockAudioDevice` | Use this function to unlock the audio callback function for a specified device. |
| `SDL_UnlockJoysticks` | Unlocking for multi-threaded access to the joystick API |
| `SDL_UnlockMutex` | Unlock the mutex. |
| `SDL_UnlockSurface` | Release a surface after directly accessing the pixels. |
| `SDL_UnlockTexture` | Unlock a texture, uploading the changes to video memory, if needed. |
| `SDL_UpdateNVTexture` | Update a rectangle within a planar NV12 or NV21 texture with new pixels. |
| `SDL_UpdateTexture` | Update the given texture rectangle with new pixel data. |
| `SDL_UpdateWindowSurface` | Copy the window surface to the screen. |
| `SDL_UpdateWindowSurfaceRects` | Copy areas of the window surface to the screen. |
| `SDL_UpdateYUVTexture` | Update a rectangle within a planar YV12 or IYUV texture with new pixel data. |
| `SDL_UpperBlit` | Perform a fast blit from the source surface to the destination surface. |
| `SDL_UpperBlitScaled` | Perform a scaled surface copy to a destination surface. |
| `SDL_VERSION` | The C macro `SDL_VERSION(x)`, as a procedure. |
| `SDL_VideoInit` | Initialize the video subsystem, optionally specifying a video driver. |
| `SDL_VideoQuit` | Shut down the video subsystem, if initialized with SDL_VideoInit(). |
| `SDL_WaitEvent` | Wait indefinitely for the next available event. |
| `SDL_WaitEventTimeout` | Wait until the specified timeout (in milliseconds) for the next available event. |
| `SDL_WaitThread` | Wait for a thread to finish. |
| `SDL_WarpMouseGlobal` | Move the mouse to the given position in global screen space. |
| `SDL_WarpMouseInWindow` | Move the mouse cursor to the given position within the window. |
| `SDL_WasInit` | Get a mask of the specified subsystems which are currently initialized. |
| `SDL_WriteBE16` | Use this function to write 16 bits in native format to a SDL_RWops as big-endian data. |
| `SDL_WriteBE32` | Use this function to write 32 bits in native format to a SDL_RWops as big-endian data. |
| `SDL_WriteBE64` | Use this function to write 64 bits in native format to a SDL_RWops as big-endian data. |
| `SDL_WriteLE16` | Use this function to write 16 bits in native format to a SDL_RWops as little-endian data. |
| `SDL_WriteLE32` | Use this function to write 32 bits in native format to a SDL_RWops as little-endian data. |
| `SDL_WriteLE64` | Use this function to write 64 bits in native format to a SDL_RWops as little-endian data. |
| `SDL_WriteU8` | Use this function to write a byte to an SDL_RWops. |

The docs site also lists 1027 declarations that have no description.

---

Generated from [`stdlib/SDL/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/SDL/module.jai) and its doc comments. Fix the source, not this page.
