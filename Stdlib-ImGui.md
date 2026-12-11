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
| `ButtonFlags` | Flags for InvisibleButton() [extended in imgui_internal.h] |
| `Col` | Enumeration for PushStyleColor() / PopStyleColor() |
| `ColorEditFlags` | Flags for ColorEdit3() / ColorEdit4() / ColorPicker3() / ColorPicker4() / ColorButton() |
| `ComboFlags` | Flags for ImGui::BeginCombo() |
| `Cond` | Enumeration for ImGui::SetWindow***(), SetNextWindow***(), SetNextItem***() functions Represent a condition. |
| `ConfigFlags` | Configuration flags stored in io.ConfigFlags. |
| `DataType` | A primary data type |
| `Dir` | A cardinal direction |
| `DragDropFlags` | Flags for ImGui::BeginDragDropSource(), ImGui::AcceptDragDropPayload() |
| `FocusedFlags` | Flags for ImGui::IsWindowFocused() |
| `HoveredFlags` | Flags for ImGui::IsItemHovered(), ImGui::IsWindowHovered() Note: if you are trying to check whether your mouse should be dispatched to Dear ImGui or to your app, you should use 'io.WantCaptureMouse'... |
| `ID` | Scalar data types |
| `ImColor` | Helper: ImColor() implicitly converts colors to either ImU32 (packed 4x1 byte) or ImVec4 (4x1 float) Prefer using IM_COL32() macros if you want a guaranteed compile-time ImU32 for usage with... |
| `ImDrawChannel` | `[Internal]` For use by ImDrawListSplitter |
| `ImDrawCmd` | Typically, 1 command = 1 GPU draw call (unless command is a callback) |
| `ImDrawCmdHeader` | `[Internal]` For use by ImDrawList |
| `ImDrawData` | All draw data to render a Dear ImGui frame (NB: the style and the naming convention here is a little inconsistent, we currently preserve them for backward compatibility purpose, as this is one of the... |
| `ImDrawFlags` | Flags for ImDrawList functions (Legacy: bit 0 must always correspond to ImDrawFlags_Closed to be backward compatible with old API using a bool. |
| `ImDrawList` | Draw command list This is the low-level list of polygons that ImGui:: functions are filling. |
| `ImDrawListFlags` | Flags for ImDrawList instance. |
| `ImDrawListSplitter` | Split/Merge functions are used to split the draw list into different layers which can be drawn into out of order. |
| `ImFont` | Font runtime data and rendering ImFontAtlas automatically loads a default embedded font for you when you call GetTexDataAsAlpha8() or GetTexDataAsRGBA32(). |
| `ImFontAtlas` | Load and rasterize multiple TTF/OTF fonts into a same texture. |
| `ImFontAtlasCustomRect` | See ImFontAtlas::AddCustomRectXXX functions. |
| `ImFontAtlasFlags` | Flags for ImFontAtlas build |
| `ImFontConfig` | `[SECTION]` Font API (ImFontConfig, ImFontGlyph, ImFontAtlasFlags, ImFontAtlas, ImFontGlyphRangesBuilder, ImFont) |
| `ImFontGlyph` | Hold rendering data for one glyph. |
| `ImFontGlyphRangesBuilder` | Helper to build glyph ranges from text/string data. |
| `ImGuiContext` | The type of the library's context, as the name `ImGuiContext` that public code gives it. |
| `ImNewWrapper` | IM_MALLOC(), IM_FREE(), IM_NEW(), IM_PLACEMENT_NEW(), IM_DELETE() We call C++ constructor on own allocated memory via the placement "new(ptr) Type()" syntax. |
| `ImVec2` | A 2D vector with fields `x` and `y`, also reachable as the array `component`. |
| `ImVec4` | A 4D vector with fields `x`, `y`, `z`, `w`, also reachable as the array `component`; `xy`, `yz`, `zw` view pairs as a `Vector2` and `xyz`, `yzw` triples as a `Vector3`. |
| `ImWchar` | Character types (we generally use UTF-8 encoded string in the API. |
| `ImWchar16` | Character types (we generally use UTF-8 encoded string in the API. |
| `InputTextCallback` | Callback and functions types |
| `InputTextCallbackData` | Shared state of InputText(), passed as an argument to your callback when a ImGuiInputTextFlags_Callback* flag is used. |
| `InputTextFlags` | Flags for ImGui::InputText() (Those are per-item flags. |
| `Key` | A key identifier (ImGuiKey_XXX or ImGuiMod_XXX value): can represent Keyboard, Mouse and Gamepad values. |
| `KeyData` | `[Internal]` Storage used by IsKeyDown(), IsKeyPressed() etc functions. |
| `ListClipper` | Helper: Manually clip large list of items. |
| `MouseButton` | Identify a mouse button. |
| `MouseCursor` | Enumeration for GetMouseCursor() User code may request backend to display given cursor by calling SetMouseCursor(), which is why we have some cursors that are marked unused here |
| `MouseSource` | Enumeration for AddMouseSourceEvent() actual source of Mouse Input data. |
| `NavInput` | OBSOLETED in 1.88 (from July 2022): ImGuiNavInput and io.NavInputs[]. |
| `OnceUponAFrame` | Helper: Execute a block of code at maximum once a frame. |
| `Payload` | Data payload for Drag and Drop operations: AcceptDragDropPayload(), GetDragDropPayload() |
| `PlatformImeData` | (Optional) Support for IME (Input Method Editor) via the io.SetPlatformImeDataFn() function. |
| `PopupFlags` | Flags for OpenPopup*(), BeginPopupContext*(), IsPopupOpen() functions. |
| `SelectableFlags` | Flags for ImGui::Selectable() |
| `SizeCallbackData` | Resizing callback data to apply custom constraint. |
| `SliderFlags` | Flags for DragFloat(), DragInt(), SliderFloat(), SliderInt() etc. |
| `SortDirection` | A sorting direction |
| `Storage` | Helper: Key->Value storage Typically you don't have to worry about this since a storage is held within each Window. |
| `Style` | `[SECTION]` ImGuiStyle You may modify the ImGui::GetStyle() main instance during initialization and before NewFrame(). |
| `StyleVar` | Enumeration for PushStyleVar() / PopStyleVar() to temporarily modify the ImGuiStyle structure. |
| `TabBarFlags` | Flags for ImGui::BeginTabBar() |
| `TabItemFlags` | Flags for ImGui::BeginTabItem() |
| `TableBgTarget` | Enum for ImGui::TableSetBgColor() Background colors are rendering in 3 layers: |
| `TableColumnFlags` | Flags for ImGui::TableSetupColumn() |
| `TableColumnSortSpecs` | Sorting specification for one column of a table (sizeof == 12 bytes) |
| `TableFlags` | Flags for ImGui::BeginTable() |
| `TableRowFlags` | Flags for ImGui::TableNextRow() |
| `TableSortSpecs` | Sorting specifications for a table (often handling sort specs for a single column, occasionally more) Obtained by calling TableGetSortSpecs(). |
| `TextBuffer` | Helper: Growable text buffer for logging/accumulating text (this could be called 'ImGuiTextBuilder' / 'ImGuiStringBuilder') |
| `TextFilter` | Helper: Parse and apply text filters. |
| `TreeNodeFlags` | Flags for ImGui::TreeNodeEx(), ImGui::CollapsingHeader*() |
| `Viewport` | ImGui windows. |
| `ViewportFlags` | Flags stored in ImGuiViewport::Flags, giving indications to the platform backends. |
| `WindowFlags` | Flags for ImGui::Begin() (Those are per-window flags. |

## Constants

| Name | Summary |
| --- | --- |
| `IM_COL32_BLACK` | Opaque black |
| `IM_COL32_BLACK_TRANS` | Transparent black = 0x00000000 |
| `IM_COL32_WHITE` | Opaque white = 0xFFFFFFFF |
| `IM_UNICODE_CODEPOINT_INVALID` | Invalid Unicode code point (standard value). |
| `IM_UNICODE_CODEPOINT_MAX` | Maximum Unicode code point supported by this build. |
| `ImDrawCallback_ResetRenderState` | Special Draw callback value to request renderer backend to reset the graphics/render state. |
| `IMGUI_PAYLOAD_TYPE_COLOR_3F` | float[3]: Standard type for colors, without alpha. |
| `IMGUI_PAYLOAD_TYPE_COLOR_4F` | float[4]: Standard type for colors. |
| `IMGUI_VERSION` | Library Version (Integer encoded as XYYZZ for use in #if preprocessor conditionals, e.g. '#if IMGUI_VERSION_NUM >= 12345') |

## Procedures

| Name | Summary |
| --- | --- |
| `Begin` | Windows |
| `BeginChild` | Child Windows |
| `BeginCombo` | Widgets: Combo Box (Dropdown) |
| `BeginDisabled` | Disabling [BETA API] |
| `BeginDragDropSource` | Drag and Drop |
| `BeginListBox` | Widgets: List Boxes |
| `BeginMenuBar` | Widgets: Menus |
| `BeginPopup` | Popups: begin/end functions |
| `BeginPopupContextItem` | Popups: open+begin combined functions helpers |
| `BeginTabBar` | Tab Bars, Tabs |
| `BeginTable` |  |
| `BeginTooltip` | Tooltips |
| `Button` | Widgets: Main |
| `CalcListClipping` | OBSOLETED in 1.86 (from November 2021) |
| `CalcTextSize` | Text Utilities |
| `CaptureKeyboardFromApp` | OBSOLETED in 1.88 (from May 2022) |
| `ColorConvertU32ToFloat4` | Color Utilities |
| `ColorEdit3` | Widgets: Color Editor/Picker (tip: the ColorEdit* functions have a little color square that can be left-clicked to open a picker, and right-clicked to open an option menu.) |
| `Columns` | Legacy Columns API (prefer using Tables!) |
| `CreateContext` | Context creation and access |
| `DebugTextEncoding` | Debug Utilities |
| `DragFloat` | Widgets: Drag Sliders |
| `GetBackgroundDrawList` | Background/Foreground Draw Lists |
| `GetClipboardText` | Clipboard Utilities |
| `GetContentRegionAvail` | Content region |
| `GetFont` | Style read access |
| `GetIO` | Main |
| `GetMainViewport` | Viewports |
| `GetScrollX` | Windows Scrolling |
| `GetWindowContentRegionWidth` | OBSOLETED in 1.85 (from August 2021) |
| `Image` | Widgets: Images |
| `ImageButton` | OBSOLETED in 1.89 (from August 2022) |
| `InputText` | Widgets: Input with Keyboard |
| `IsItemHovered` | Item/Widgets Utilities and Query Functions |
| `IsKeyDown` | Inputs Utilities: Keyboard/Mouse/Gamepad |
| `IsMouseDown` | Inputs Utilities: Mouse specific |
| `IsPopupOpen` | Popups: query functions |
| `IsRectVisible` | Miscellaneous Utilities |
| `IsWindowAppearing` | Windows Utilities |
| `LoadIniSettingsFromDisk` | Settings/.Ini Utilities |
| `LogToTTY` | Logging/Capture |
| `OpenPopup` | Popups: open/close functions |
| `PlotLines` | Widgets: Data Plotting |
| `PushAllowKeyboardFocus` | OBSOLETED in 1.89.4 (from March 2023) |
| `PushClipRect` | Clipping |
| `PushFont` | Parameters stacks (shared) |
| `PushID` | ID stack/scopes Read the FAQ (docs/FAQ.md or http://dearimgui.com/faq) for more details about how ID are handled in dear imgui. |
| `PushItemWidth` | Parameters stacks (current window) |
| `Selectable` | Widgets: Selectables |
| `Separator` | Cursor / Layout |
| `SetAllocatorFunctions` | Memory Allocators |
| `SetItemDefaultFocus` | Focus, Activation |
| `SetNextWindowPos` | Window manipulation |
| `ShowDemoWindow` | Demo, Debug, Information |
| `SliderFloat` | Widgets: Regular Sliders |
| `StyleColorsDark` | Styles |
| `TableGetSortSpecs` | Tables: Sorting & Miscellaneous functions |
| `TableSetupColumn` | Tables: Headers & Columns declaration |
| `TextUnformatted` | Widgets: Text |
| `TreeNode` | Widgets: Trees |
| `TreeNodeEx` | The same with `flags`. |
| `Value` | Widgets: Value() Helpers. |

The docs site also lists 324 declarations that have no description.

---

Generated from [`stdlib/ImGui/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/ImGui/module.jai) and its doc comments.
