# X11

> **API reference:** [X11 on the docs site](https://jacket.matteopolak.com/api/X11) has every declaration with its signature, examples and source link.

Bindings to Xlib, the X Window System client library, with helpers for windows, clipboard data, drag and
drop, and message boxes.

Open the connection with `XOpenDisplay`, or call `init_global_display` to open the one the helpers share.
Windows from `XCreateWindow` or `x_toolkit_create_simple_window` receive events through `XNextEvent`.

## Import

```jai
#import "X11";
```

## Types

| Name | Summary |
| --- | --- |
| `_XComposeStatus` | Compose sequence status structure, used in calling XLookupString. |
| `_XDisplay` | Information about the screen. |
| `_XEvent` | this union is defined so Xlib can always use the same sized event structure internally, to avoid memory fragmentation. |
| `_XExtData` | Extensions need a way to hang private data on some structures. |
| `_XImage` | Data structure for "image" data, used by image manipulation routines. |
| `_XkbBehavior` | Structures and access macros used primarily by the server |
| `_XkbComponentNames` | These data structures are used to construct a keymap from a set of components or to list components in the server database. |
| `_XkbDesc` | Tie it all together into one big keyboard description |
| `_XkbDeviceLedInfo` | The following data structures describe and track changes to a non-keyboard extension device |
| `_XkbMapChanges` | The following structures can be used to track changes to a keyboard device |
| `_XkbNamesRec` | Names for everything |
| `_XkbStateRec` | Common data structures and access macros |
| `_XkbSymInterpretRec` | Compatibility structures and access macros |
| `_XkbSymMapRec` | Structures and access macros used primarily by clients |
| `Bool` | The C macro `Bool`, another name for `int`. |
| `Depth` | Depth structure; contains information for each possible depth. |
| `Display` | Information about the screen. |
| `GC` | Graphics context. |
| `GLXFBConfig` | GLX 1.3 and later |
| `GLXPbufferClobberEvent` |  |
| `OSTimePtr` | OS independent time value XXX Should probably go in Xos.h |
| `Region` | opaque reference to Region data type |
| `ScreenFormat` | Format structure; describes ZFormat data the screen will understand. |
| `Status` | The C macro `Status`, another name for `int`. |
| `Visual` | Visual structure; contains information about colormapping possible. |
| `XCharStruct` | per character font metric information. |
| `XColor` | Data structure used by color operations |
| `XComposeStatus` | Compose sequence status structure, used in calling XLookupString. |
| `XEvent` | this union is defined so Xlib can always use the same sized event structure internally, to avoid memory fragmentation. |
| `XExtCodes` | This file contains structures used by the extension mechanism. |
| `XExtData` | Extensions need a way to hang private data on some structures. |
| `XFontProp` | To allow arbitrary information with fonts, there are additional properties returned. |
| `XGCValues` | Data structure for setting graphics context. |
| `XGenericEvent` | GenericEvent. |
| `XHostAddress` | Data structure for host setting; getting routines. |
| `XImage` | Data structure for "image" data, used by image manipulation routines. |
| `XkbBehavior` | Structures and access macros used primarily by the server |
| `XkbComponentNamesPtr` | These data structures are used to construct a keymap from a set of components or to list components in the server database. |
| `XkbComponentNamesRec` | These data structures are used to construct a keymap from a set of components or to list components in the server database. |
| `XkbDescPtr` | Tie it all together into one big keyboard description |
| `XkbDescRec` | Tie it all together into one big keyboard description |
| `XkbDeviceLedInfoPtr` | The following data structures describe and track changes to a non-keyboard extension device |
| `XkbDeviceLedInfoRec` | The following data structures describe and track changes to a non-keyboard extension device |
| `XkbMapChangesPtr` | The following structures can be used to track changes to a keyboard device |
| `XkbMapChangesRec` | The following structures can be used to track changes to a keyboard device |
| `XkbNamesPtr` | Names for everything |
| `XkbNamesRec` | Names for everything |
| `XkbStatePtr` | Common data structures and access macros |
| `XkbStateRec` | Common data structures and access macros |
| `XkbSymInterpretPtr` | Compatibility structures and access macros |
| `XkbSymInterpretRec` | Compatibility structures and access macros |
| `XkbSymMapPtr` | Structures and access macros used primarily by clients |
| `XkbSymMapRec` | Structures and access macros used primarily by clients |
| `XKeyboardControl` | Data structure for XChangeKeyboardControl |
| `XKeyboardState` | Data structure for XGetKeyboardControl |
| `XKeyEvent` | Definitions of specific events. |
| `XKeymapEvent` | generated on EnterWindow and FocusIn when KeyMapState selected |
| `XKeyPressedEvent` | Definitions of specific events. |
| `XKeyReleasedEvent` | Definitions of specific events. |
| `XModifierKeymap` | Data structure for X{Set,Get}ModifierMapping |
| `XOM` | unused: typedef void (*XOMProc)(); |
| `XPixmapFormatValues` | Data structure for retrieving info about pixmap formats. |
| `XrmBinding` | Conversion of Strings to Lists |
| `XrmBindingList` | Conversion of Strings to Lists |
| `XrmClass` | Quark Management |
| `XrmClassList` | Quark Management |
| `XrmHashBucket` | Resource Manager Functions |
| `XrmName` | Name and Class lists. |
| `XrmNameList` | Quark Management |
| `XrmOptionKind` | Command line option mapping to resource entries |
| `XrmQuark` | Quark Management |
| `XrmQuarkList` | Quark Management |
| `XrmRepresentation` | Resource Representation Types and Values |
| `XSegment` | Data structures for graphics operations. |
| `XServerInterpretedAddress` | Data structure for ServerFamilyInterpreted addresses in host routines |
| `XSetWindowAttributes` | Data structure for setting window attributes. |
| `XSizeHints` | new version containing base_width, base_height, and win_gravity fields; used with WM_NORMAL_HINTS. |
| `XStandardColormap` | This defines a window manager property that clients may use to share standard color maps of type RGB_COLOR_MAP: |
| `XTextItem` | PolyText routines take these as arguments. |
| `XTextProperty` | new structure for manipulating TEXT properties; used with WM_NAME, WM_ICON_NAME, WM_CLIENT_MACHINE, and WM_COMMAND. |
| `XTimeCoord` | Data structure for XGetMotionEvents. |
| `XVisualInfo` | Information used by the visual utility routines to find desired visual type from the many visuals a display may support. |
| `XWindowChanges` | Data structure for XReconfigureWindow |

## Constants

| Name | Summary |
| --- | --- |
| `BitmapSuccess` | return codes for XReadBitmapFile and XWriteBitmapFile |
| `DontCareState` | don't know or care |
| `GLX_BAD_SCREEN` | Error codes returned by glXGetConfig: |
| `GLX_CONFIG_CAVEAT` | GLX 1.3 and later: |
| `GLX_PbufferClobber` | helps initialization if the server supports the pbuffer * extension and the client doesn't. |
| `GLX_SAMPLE_BUFFERS` | 100000 |
| `GLX_SAMPLES` | 100001 |
| `GLX_USE_GL` | Tokens for glXChooseVisual and glXGetConfig: |
| `GLX_VENDOR` | GLX 1.1 and later: |
| `IconicState` | application wants to start as an icon |
| `InactiveState` | application believes it is seldom used; |
| `InputHint` | definition for flags of XWMHints |
| `NormalState` | most applications want to start this way |
| `NoValue` | Bitmask returned by XParseGeometry(). |
| `PAllHints` | obsolete |
| `PAspect` | program specified min and max aspect ratios |
| `PBaseSize` | program specified base for incrementing |
| `PMaxSize` | program specified maximum size |
| `PMinSize` | program specified minimum size |
| `PPosition` | program specified position |
| `PResizeInc` | program specified resize increments |
| `PSize` | program specified size |
| `PWinGravity` | program specified window gravity |
| `RectangleOut` | Return values from XRectInRegion() |
| `ReleaseByFreeingColormap` | for killid field above |
| `USPosition` | user specified x, y |
| `USSize` | user specified width, height |
| `WithdrawnState` | for windows that are not mapped |
| `X_HAVE_UTF8_STRING` | API mentioning "UTF8" or "utf8" is an XFree86 extension, introduced in November 2000. |
| `X_kbUseExtension` | XKB request codes, used in: |
| `XA_PRIMARY` | THIS IS A GENERATED FILE |
| `XCNOENT` | No entry in table |
| `XCNOMEM` | Out of memory |
| `XCompoundTextStyle` | COMPOUND_TEXT |
| `XCSUCCESS` | No error. |
| `XIMIsInvisible` | Disable caret feedback |
| `XIMIsPrimary` | UI defined caret feedback |
| `XIMIsSecondary` | UI defined caret feedback |
| `XkbAllStateEventsMask` | Miscellaneous event details: |
| `XkbAX_SKPressFBMask` | AccessX Options Mask |
| `XkbAXN_SKPress` | AccessXNotify event types: |
| `XkbAXN_SKPressMask` | AccessXNotify details: |
| `XkbClientMapMask` | Keyboard Components Mask: |
| `XkbDF_DisableLocks` | Debugging flags and controls |
| `XkbEventCode` | In the X sense, XKB reports only one event. |
| `XkbExplicitKeyTypesMask` | Explicit map components: |
| `XkbGBN_TypesMask` | GetByName components: |
| `XkbGroup1Index` | Group Index and Mask: |
| `XkbIM_NoExplicit` | Indicator map flags: |
| `XkbIM_UseBase` | Indicator map component specifications: |
| `XkbKB_Permanent` | Key Behavior Qualifier: KB_Permanent indicates that the behavior describes an unalterable characteristic of the keyboard, not an XKB software-simulation of the listed behavior. |
| `XkbKeyboard` | XKB reports one error: BadKeyboard A further reason for the error is encoded into to most significant byte of the resourceID for the error: XkbErr_BadDevice - the device in question was not found... |
| `XkbKeycodesNameMask` | Names component mask: |
| `XkbKeyTypesMask` | Map components masks: Those in AllMapComponentsMask: |
| `XkbLC_ForceLatin1Lookup` | Values for XlibFlags |
| `XkbLC_Hidden` | ListComponents flags |
| `XkbMinLegalKeyCode` | Various macros which describe the range of legal keycodes. |
| `XkbModifierStateMask` | State detail mask: |
| `XkbName` | Extension name and version information |
| `XkbNewKeyboardNotify` | XKB has a minor event code so it can use one X event code for multiple purposes. |
| `XkbNewKeyboardNotifyMask` | Event Mask: |
| `XkbNKN_KeycodesMask` | NewKeyboardNotify event details: |
| `XkbNumModifiers` | Assorted constants and limits. |
| `XkbOD_Success` | XkbOpenDisplay error codes |
| `XkbOneLevelIndex` | Key Type index and mask for the four standard key types. |
| `XkbPCF_DetectableAutoRepeatMask` | Per-Client Flags: |
| `XkbRepeatKeysMask` | Controls detail masks: The controls specified in XkbAllControlsMask: |
| `XkbSA_BreakLatch` | Specifies the key actions that clear latched groups or modifiers. |
| `XkbSA_ClearLocks` | Action flags: Reported in the 'flags' field of most key actions. |
| `XkbSA_IgnoreVal` | The following values apply to the SA_DeviceValuator action only. |
| `XkbSA_NoAction` | Action types: specifies the type of a key action. |
| `XkbSI_AutoRepeat` | Symbol interpretations flags: |
| `XkbSI_LevelOneOnly` | Symbol interpretations match specification: |
| `XkbSymInterpMask` | Compatibility Map Components: |
| `XkbUseCoreKbd` | XkbUseCoreKbd is used to specify the core keyboard without having to look up its X input extension identifier. |
| `XkbWrapIntoRange` | GroupsWrap values: |
| `XkbXI_KeyboardsMask` | X Input Extension Interactions |
| `XrmoptionIsArg` | Value is the option string itself |
| `XrmoptionNoArg` | Value is specified in OptionDescRec.value |
| `XrmoptionResArg` | Resource and value in next argument in argv |
| `XrmoptionSepArg` | Value is next argument in argv |
| `XrmoptionSkipArg` | Ignore this option and the next argument in argv |
| `XrmoptionSkipLine` | Ignore this option and the rest of argv |
| `XrmoptionSkipNArgs` | Ignore this option and the next OptionDescRes.value arguments in argv |
| `XrmoptionStickyArg` | Value is characters immediately following option |
| `XStdICCTextStyle` | STRING, else COMPOUND_TEXT |
| `XStringStyle` | STRING |
| `XTextStyle` | text in owner's encoding (current locale) |
| `XUTF8StringStyle` | UTF8_STRING |
| `ZoomState` | application wants to start zoomed |

## Procedures

| Name | Summary |
| --- | --- |
| `BlackPixel` | The C macro `BlackPixel(dpy, scr)`, as a procedure. |
| `DefaultGC` | The C macro `DefaultGC(dpy, scr)`, as a procedure. |
| `DefaultRootWindow` | The C macro `DefaultRootWindow(dpy)`, as a procedure. |
| `DefaultScreen` | The C macro `DefaultScreen(dpy)`, as a procedure. |
| `DefaultScreenOfDisplay` | The C macro `DefaultScreenOfDisplay(dpy)`, as a procedure. |
| `DefaultVisual` | The C macro `DefaultVisual(dpy, scr)`, as a procedure. |
| `enable_drag_and_drop` | Makes `window` and its ancestors accept drops of the data types named in `typelist`. |
| `glXChooseFBConfig` | GLX 1.3 and later |
| `glXGetCurrentDisplay` | GLX 1.2 and later |
| `glXGetProcAddress` | GLX 1.4 and later |
| `glXQueryExtensionsString` | GLX 1.1 and later |
| `init_global_display` | Xlib requests retain the connection's existing asynchronous error handler. |
| `ScreenOfDisplay` | The C macro `ScreenOfDisplay(dpy, scr)`, as a procedure. |
| `WhitePixel` | The C macro `WhitePixel(dpy, scr)`, as a procedure. |
| `x_color_to_pixel` | Returns the pixel value for `col` in `cmap`. |
| `x_demand_attention` | Asks the window manager to mark `win` as needing the user's attention. |
| `x_draw_button` | Draws a button in `w`: a rectangle at `x`, `y` of `width` by `height` pixels with `msg` centred in it. |
| `x_draw_textpanel` | Fills the rectangle at `x`, `y` of `width` by `height` pixels in `w` with white and draws `msg` in black. |
| `x_release_clipboard_data` | Frees the clipboard contents this process owns. |
| `x_toolkit_create_simple_window` | Creates an unmapped window of `width` by `height` pixels under `parent` and returns it. |
| `XActivateScreenSaver` | The following are given in alphabetical order |
| `XAllocClassHint` | The following declarations are alphabetized. |
| `XDestroyImage` | The C macro `XDestroyImage(ximage)`, as a procedure. |
| `xdnd_context_reset` | Resets `dnd` to the state of no drag in progress. |
| `XInitExtension` | routines for dealing with extensions |
| `XInitThreads` | multithread routines |
| `XOpenDisplay` | X function declarations. |
| `Xpermalloc` | Memory Management |
| `XReconfigureWMWindow` | ICCCM routines for things that don't require special include files; other declarations are given in Xutil.h |
| `XRegisterIMInstantiateCallback` | internal connections for IMs |
| `XrmQuarkToString` | find string for quark |
| `XrmStringToQuark` | find quark for string, create new quark if none already exists |
| `XRootWindow` | these are routines for which there are also macros |

The docs site also lists 4146 declarations that have no description.

---

Generated from [`stdlib/X11/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/X11/module.jai) and its doc comments.
