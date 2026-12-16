# ImGui

> **API reference:** [ImGui on the docs site](https://jacket.matteopolak.com/api/ImGui) has every declaration with its signature, examples and source link.

Bindings to Dear ImGui, an immediate-mode UI library with a C++ interface.

Create a context with `CreateContext`, call `NewFrame` each frame, build windows between `Begin` and
`End`, then call `Render` and draw the result of `GetDrawData`.

## Import

```jai
#import "ImGui";
```

## Types

| Name | Summary |
| --- | --- |
| `BackendFlags` | Backend capabilities flags stored in io.BackendFlags. |
| `ButtonFlags` | Flags for `InvisibleButton()` [extended in imgui_internal.h] |
| `ChildFlags` | Flags for ImGui::`BeginChild()` (Legacy: bit 0 must always correspond to `ImGuiChildFlags_Borders` to be backward compatible with old API using 'bool border = false'.) About using... |
| `Col` | Enumeration for `PushStyleColor()` / `PopStyleColor()` |
| `ColorEditFlags` | Flags for `ColorEdit3()` / `ColorEdit4()` / `ColorPicker3()` / `ColorPicker4()` / `ColorButton()` |
| `ComboFlags` | Flags for ImGui::`BeginCombo()` |
| `Cond` | Enumeration for ImGui::SetNextWindow***(), SetWindow***(), SetNextItem***() functions Represent a condition. |
| `ConfigFlags` | Configuration flags stored in io.ConfigFlags. |
| `Context` | Forward declarations: ImGui layer |
| `DataType` | A primary data type |
| `Dir` | A cardinal direction |
| `DragDropFlags` | Flags for ImGui::`BeginDragDropSource()`, ImGui::`AcceptDragDropPayload()` |
| `FocusedFlags` | Flags for ImGui::`IsWindowFocused()` |
| `HoveredFlags` | Flags for ImGui::`IsItemHovered()`, ImGui::`IsWindowHovered()` |
| `ID` | Scalar data types |
| `ImColor` | Helper: `ImColor()` implicitly converts colors to either `ImU32` (packed 4x1 byte) or ImVec4 (4x1 float) Prefer using `IM_COL32()` macros if you want a guaranteed compile-time... |
| `ImDrawChannel` | `[Internal]` For use by `ImDrawListSplitter` |
| `ImDrawCmd` | Typically, 1 command = 1 GPU draw call (unless command is a callback) |
| `ImDrawCmdHeader` | `[Internal]` For use by `ImDrawList` |
| `ImDrawData` | All draw data to render a Dear ImGui frame (NB: the style and the naming convention here is a little inconsistent, we currently preserve them for backward compatibility purpose, as this is one of the... |
| `ImDrawFlags` | Flags for `ImDrawList` functions |
| `ImDrawList` | Draw command list This is the low-level list of polygons that ImGui:: functions are filling. |
| `ImDrawListSplitter` | Split/Merge functions are used to split the draw list into different layers which can be drawn into out of order. |
| `ImFont` | Font runtime data and rendering |
| `ImFontAtlas` | Load and rasterize multiple TTF/OTF fonts into the same texture. |
| `ImFontAtlasCustomRect` | -- OBSOLETED in 1.92.0: ImFontAtlasCustomRect becomes `ImTextureRect` |
| `ImFontAtlasFlags` | Flags for `ImFontAtlas` build |
| `ImFontAtlasRect` | Output of `ImFontAtlas`::`GetCustomRect()` when using custom rectangles. |
| `ImFontAtlasRectId` | An opaque identifier to a rectangle in the atlas. -1 when invalid. |
| `ImFontBaked` | Font runtime data for a given size |
| `ImFontConfig` | A font input/source (we may rename this to ImFontSource in the future) |
| `ImFontFlags` | Font flags (in future versions as we redesign font loading API, this will become more important and better documented. for now please consider this as internal/advanced use) |
| `ImFontGlyph` | Hold rendering data for one glyph. |
| `ImFontGlyphRangesBuilder` | Helper to build glyph ranges from text/string data. |
| `ImGuiContext` | The type of the library's context, as the name `ImGuiContext` that public code gives it. |
| `ImNewWrapper` | `IM_MALLOC()`, `IM_FREE()`, `IM_NEW()`, `IM_PLACEMENT_NEW()`, `IM_DELETE()` We call C++ constructor on own allocated memory via the placement "new(ptr) `Type()`" syntax. |
| `ImTextureData` | Specs and pixel storage for a texture used by Dear ImGui. |
| `ImTextureFormat` | We intentionally support a limited amount of texture formats to limit burden on CPU-side code and extension. |
| `ImTextureRect` | Coordinates of a rectangle within a texture. |
| `ImTextureRef` | ImTextureRef = higher-level identifier for a texture. |
| `ImTextureStatus` | Status of a texture to communicate with Renderer Backend. |
| `ImVec2` | A 2D vector with fields `x` and `y`, also reachable as the array `component`. |
| `ImVec4` | A 4D vector with fields `x`, `y`, `z`, `w`, also reachable as the array `component`; `xy`, `yz`, `zw` view pairs as a `Vector2` and `xyz`, `yzw` triples as a `Vector3`. |
| `ImWchar32` | Character types (we generally use UTF-8 encoded string in the API. |
| `InputFlags` | Flags for `Shortcut()`, `SetNextItemShortcut()`, (and for upcoming extended versions of `IsKeyPressed()`, `IsMouseClicked()`, `Shortcut()`, `SetKeyOwner()`, `SetItemKeyOwner()` that are still in... |
| `InputTextCallback` | Callback and functions types |
| `InputTextCallbackData` | Shared state of `InputText()`, passed as an argument to your callback when a `ImGuiInputTextFlags_Callback`* flag is used. |
| `InputTextFlags` | Flags for ImGui::`InputText()` (Those are per-item flags. |
| `ItemFlags` | Flags for ImGui::`PushItemFlag()` (Those are shared by all submitted items) |
| `Key` | A key identifier (`ImGuiKey_XXX` or `ImGuiMod_XXX` value): can represent Keyboard, Mouse and Gamepad values. |
| `KeyData` | `[Internal]` Storage used by `IsKeyDown()`, `IsKeyPressed()` etc functions. |
| `ListClipper` | Helper: Manually clip large list of items. |
| `ListClipperFlags` | Flags for `ListClipper` (currently not fully exposed in function calls: a future refactor will likely add this to `ListClipper`::Begin function... |
| `MouseButton` | Identify a mouse button. |
| `MouseCursor` | Enumeration for `GetMouseCursor()` User code may request backend to display given cursor by calling `SetMouseCursor()`, which is why we have some cursors that are marked unused here |
| `MouseSource` | Enumeration for `AddMouseSourceEvent()` actual source of Mouse Input data. |
| `MultiSelectFlags` | Flags for `BeginMultiSelect()` |
| `MultiSelectIO` | Main IO structure returned by BeginMultiSelect()/EndMultiSelect(). |
| `OnceUponAFrame` | Helper: Execute a block of code at maximum once a frame. |
| `Payload` | Data payload for Drag and Drop operations: `AcceptDragDropPayload()`, `GetDragDropPayload()` |
| `PlatformImeData` | (Optional) Support for IME (Input Method Editor) via the platform_io.Platform_SetImeDataFn() function. |
| `PlatformIO` | Access via ImGui::`GetPlatformIO()` |
| `PopupFlags` | Flags for OpenPopup*(), BeginPopupContext*(), `IsPopupOpen()` functions. |
| `SelectableFlags` | Flags for ImGui::`Selectable()` |
| `SelectionBasicStorage` | Optional helper to store multi-selection state + apply multi-selection requests. |
| `SelectionExternalStorage` | Optional helper to apply multi-selection requests to existing randomly accessible storage. |
| `SelectionRequest` | Selection request item |
| `SelectionRequestType` | Selection request type |
| `SelectionUserData` | Multi-Selection item index or identifier when using `BeginMultiSelect()` |
| `SizeCallbackData` | Resizing callback data to apply custom constraint. |
| `SliderFlags` | Flags for `DragFloat()`, `DragInt()`, `SliderFloat()`, `SliderInt()` etc. |
| `SortDirection` | A sorting direction |
| `Storage` | Helper: Key->Value storage Typically you don't have to worry about this since a storage is held within each Window. |
| `StoragePair` | `[Internal]` Key+Value for `Storage` |
| `Style` | `[SECTION]` ImGuiStyle You may modify the ImGui::`GetStyle()` main instance during initialization and before `NewFrame()`. |
| `StyleVar` | Enumeration for `PushStyleVar()` / `PopStyleVar()` to temporarily modify the `Style` structure. |
| `TabBarFlags` | Flags for ImGui::`BeginTabBar()` |
| `TabItemFlags` | Flags for ImGui::`BeginTabItem()` |
| `TableBgTarget` | Enum for ImGui::`TableSetBgColor()` Background colors are rendering in 3 layers: |
| `TableColumnFlags` | Flags for ImGui::`TableSetupColumn()` |
| `TableColumnSortSpecs` | Sorting specification for one column of a table (sizeof == 12 bytes) |
| `TableFlags` | Flags for ImGui::`BeginTable()` |
| `TableRowFlags` | Flags for ImGui::`TableNextRow()` |
| `TableSortSpecs` | Sorting specifications for a table (often handling sort specs for a single column, occasionally more) Obtained by calling `TableGetSortSpecs()`. |
| `TextBuffer` | Helper: Growable text buffer for logging/accumulating text (this could be called 'ImGuiTextBuilder' / 'ImGuiStringBuilder') |
| `TextFilterItem` | Helper: Parse and apply text filters e.g. 'aaa bbb' (all), 'aaa,bbb' (any), '-aaa' (exclude), '"Hello, world"' (exact sequence) |
| `TreeNodeFlags` | Flags for ImGui::`TreeNodeEx()`, ImGui::CollapsingHeader*() |
| `Viewport` | ImGui windows. |
| `ViewportFlags` | Flags stored in `Viewport`::Flags, giving indications to the platform backends. |
| `WindowFlags` | Flags for ImGui::`Begin()` (Those are per-window flags. |

## Constants

| Name | Summary |
| --- | --- |
| `IM_COL32_BLACK` | Opaque black |
| `IM_COL32_BLACK_TRANS` | Transparent black = 0x00000000 |
| `IM_COL32_R_SHIFT` | Default |
| `IM_COL32_WHITE` | Opaque white = 0xFFFFFFFF |
| `IM_UNICODE_CODEPOINT_INVALID` | Invalid Unicode code point (standard value). |
| `IM_UNICODE_CODEPOINT_MAX` | Maximum Unicode code point supported by this build. |
| `ImDrawCallback_ResetRenderState` | OBSOLETED in 1.92.8: Use ImGui::GetPlatformIO().DrawCallback_ResetRenderState |
| `IMGUI_PAYLOAD_TYPE_COLOR_3F` | float[3]: Standard type for colors, without alpha. |
| `IMGUI_PAYLOAD_TYPE_COLOR_4F` | float[4]: Standard type for colors. |
| `IMGUI_VERSION` | Library Version (Integer encoded as XYYZZ for use in #if preprocessor conditionals, e.g. '#if `IMGUI_VERSION_NUM` >= 12345') |

## Procedures

| Name | Summary |
| --- | --- |
| `Begin` | Windows |
| `BeginChild` | Child Windows |
| `BeginCombo` | Widgets: Combo Box (Dropdown) |
| `BeginDisabled` | Disabling |
| `BeginDragDropSource` | Drag and Drop |
| `BeginItemTooltip` | Tooltips: helpers for showing a tooltip when hovering an item |
| `BeginListBox` | Widgets: List Boxes |
| `BeginMenuBar` | Widgets: Menus |
| `BeginMultiSelect` | Multi-selection system for `Selectable()`, `Checkbox()`, `TreeNode()` functions `[BETA]` |
| `BeginPopup` | Popups, Modals |
| `BeginPopupContextItem` | Popups: Open+Begin popup combined functions helpers to create context menus. |
| `BeginTabBar` | Tab Bars, Tabs |
| `BeginTable` | Tables |
| `BeginTooltip` | Tooltips |
| `Button` | Widgets: Main |
| `CalcTextSize` | Text Utilities |
| `ColorConvertU32ToFloat4` | Color Utilities |
| `ColorEdit3` | Widgets: Color Editor/Picker (tip: the ColorEdit* functions have a little color square that can be left-clicked to open a picker, and right-clicked to open an option menu.) |
| `Columns` | Legacy Columns API (prefer using Tables!) |
| `CreateContext` | Context creation and access |
| `DebugTextEncoding` | Debug Utilities |
| `DragFloat` | Widgets: Drag Sliders |
| `GetBackgroundDrawList` | Background/Foreground Draw Lists |
| `GetClipboardText` | Clipboard Utilities |
| `GetContentRegionMax` | OBSOLETED in 1.91.0 (from July 2024) You do not need those functions! |
| `GetCursorScreenPos` | Layout cursor positioning |
| `GetFontTexUvWhitePixel` | Style read access |
| `GetIO` | Main |
| `GetMainViewport` | Viewports |
| `GetScrollX` | Windows Scrolling |
| `Image` | Widgets: Images |
| `InputText` | Widgets: Input with Keyboard |
| `IsItemHovered` | Item/Widgets Utilities and Query Functions |
| `IsKeyDown` | Inputs Utilities: Raw Keyboard/Mouse/Gamepad Access |
| `IsMouseDown` | Inputs Utilities: Mouse |
| `IsPopupOpen` | Popups: query functions |
| `IsRectVisible` | Miscellaneous Utilities |
| `IsWindowAppearing` | Windows Utilities |
| `LoadIniSettingsFromDisk` | Settings/.Ini Utilities |
| `LogToTTY` | Logging/Capture |
| `OpenPopup` | Popups: open/close functions |
| `PlotLines` | Widgets: Data Plotting |
| `PushClipRect` | Clipping |
| `PushFont` | Parameters stacks (font) |
| `PushID` | ID stack/scopes Read the FAQ (docs/FAQ.md or http://dearimgui.com/faq) for more details about how IDs are handled in Dear ImGui. |
| `PushItemWidth` | Parameters stacks (current window) |
| `PushStyleColor` | Parameters stacks (shared) |
| `Selectable` | Widgets: Selectables |
| `Separator` | Other layout functions |
| `SetAllocatorFunctions` | Memory Allocators |
| `SetColorEditOptions` | OBSOLETED in 1.92.9 (from July 2026) |
| `SetItemDefaultFocus` | Focus, Activation |
| `SetItemKeyOwner` | Inputs Utilities: Key/Input Ownership `[BETA]` |
| `SetNavCursorVisible` | Keyboard/Gamepad Navigation |
| `SetNextItemAllowOverlap` | Overlapping mode |
| `SetNextWindowPos` | Window manipulation |
| `Shortcut` | Inputs Utilities: Shortcut Testing & Routing |
| `ShowDemoWindow` | Demo, Debug, Information |
| `SliderFloat` | Widgets: Regular Sliders |
| `StyleColorsDark` | Styles |
| `TableGetSortSpecs` | Tables: Sorting & Miscellaneous functions |
| `TableSetupColumn` | Tables: Headers & Columns declaration |
| `TextUnformatted` | Widgets: Text |
| `TreeNode` | Widgets: Trees |
| `TreeNodeEx` | The same with `flags`. |
| `Value` | Widgets: `Value()` Helpers. |

The docs site also lists 350 declarations that have no description.

---

Generated from [`stdlib/ImGui/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/ImGui/module.jai) and its doc comments.
