# freetype

> **API reference:** [freetype on the docs site](https://jacket.matteopolak.com/api/freetype) has every declaration with its signature, examples and source link.

Bindings to FreeType, a font rasterizer.

Open the library with `FT_Init_FreeType`, load a font with `FT_New_Face`, choose a size with
`FT_Set_Pixel_Sizes`, then load and draw glyphs with `FT_Load_Glyph` and `FT_Render_Glyph`.

## Import

```jai
#import "freetype";
```

## Types

| Name | Summary |
| --- | --- |
| `FT_Alloc_Func` | functype: FT_Alloc_Func |
| `FT_BBox` | struct: FT_BBox |
| `FT_BBox_` | struct: FT_BBox |
| `FT_Bitmap` | struct: FT_Bitmap |
| `FT_Bitmap_` | struct: FT_Bitmap |
| `FT_Bitmap_Size` | struct: FT_Bitmap_Size |
| `FT_Bitmap_Size_` | struct: FT_Bitmap_Size |
| `FT_Bool` | type: FT_Bool |
| `FT_Byte` | type: FT_Byte |
| `FT_Bytes` | type: FT_Bytes |
| `FT_Char` | type: FT_Char |
| `FT_CharMap` | type: FT_CharMap |
| `FT_CharMapRec` | struct: FT_CharMapRec |
| `FT_CharMapRec_` | struct: FT_CharMapRec |
| `FT_Data` | struct: FT_Data |
| `FT_Data_` | struct: FT_Data |
| `FT_Driver` | type: FT_Driver |
| `FT_Encoding` | enum: FT_Encoding |
| `FT_Encoding_` | enum: FT_Encoding |
| `FT_Error` | type: FT_Error |
| `FT_F26Dot6` | type: FT_F26Dot6 |
| `FT_F2Dot14` | type: FT_F2Dot14 |
| `FT_Face` | type: FT_Face |
| `FT_Face_Internal` | type: FT_Face_Internal |
| `FT_FaceRec` | struct: FT_FaceRec |
| `FT_FaceRec_` | struct: FT_FaceRec |
| `FT_Fixed` | type: FT_Fixed |
| `FT_Free_Func` | functype: FT_Free_Func |
| `FT_FWord` | type: FT_FWord |
| `FT_Generic` | struct: FT_Generic |
| `FT_Generic_` | struct: FT_Generic |
| `FT_Generic_Finalizer` | functype: FT_Generic_Finalizer |
| `FT_Glyph_Format` | enum: FT_Glyph_Format |
| `FT_Glyph_Format_` | enum: FT_Glyph_Format |
| `FT_Glyph_Metrics` | struct: FT_Glyph_Metrics |
| `FT_Glyph_Metrics_` | struct: FT_Glyph_Metrics |
| `FT_GlyphSlot` | type: FT_GlyphSlot |
| `FT_GlyphSlotRec` | struct: FT_GlyphSlotRec |
| `FT_GlyphSlotRec_` | struct: FT_GlyphSlotRec |
| `FT_Int` | type: FT_Int |
| `FT_Int16` | type: FT_Int16 |
| `FT_Kerning_Mode` | enum: FT_Kerning_Mode |
| `FT_Kerning_Mode_` | enum: FT_Kerning_Mode |
| `FT_Library` | type: FT_Library |
| `FT_List` | type: FT_List |
| `FT_ListNode` | type: FT_ListNode |
| `FT_ListNodeRec` | struct: FT_ListNodeRec |
| `FT_ListNodeRec_` | struct: FT_ListNodeRec |
| `FT_ListRec` | struct: FT_ListRec |
| `FT_ListRec_` | struct: FT_ListRec |
| `FT_Long` | type: FT_Long |
| `FT_Matrix` | struct: FT_Matrix |
| `FT_Matrix_` | struct: FT_Matrix |
| `FT_Memory` | type: FT_Memory |
| `FT_MemoryRec_` | struct: FT_MemoryRec |
| `FT_Module` | type: FT_Module |
| `FT_Offset` | type: FT_Offset |
| `FT_Open_Args` | struct: FT_Open_Args |
| `FT_Open_Args_` | struct: FT_Open_Args |
| `FT_Outline` | struct: FT_Outline |
| `FT_Outline_` | struct: FT_Outline |
| `FT_Outline_ConicToFunc` | functype: FT_Outline_ConicToFunc |
| `FT_Outline_CubicToFunc` | functype: FT_Outline_CubicToFunc |
| `FT_Outline_Funcs` | struct: FT_Outline_Funcs |
| `FT_Outline_Funcs_` | struct: FT_Outline_Funcs |
| `FT_Outline_LineToFunc` | functype: FT_Outline_LineToFunc |
| `FT_Outline_MoveToFunc` | functype: FT_Outline_MoveToFunc |
| `FT_Parameter` | struct: FT_Parameter |
| `FT_Parameter_` | struct: FT_Parameter |
| `FT_Pixel_Mode` | enum: FT_Pixel_Mode |
| `FT_Pixel_Mode_` | enum: FT_Pixel_Mode |
| `FT_Pointer` | type: FT_Pointer |
| `FT_Pos` | type: FT_Pos |
| `FT_PtrDist` | type: FT_PtrDist |
| `FT_Raster` | type: FT_Raster |
| `FT_Raster_BitSet_Func` | functype: FT_Raster_BitSet_Func |
| `FT_Raster_BitTest_Func` | functype: FT_Raster_BitTest_Func |
| `FT_Raster_DoneFunc` | functype: FT_Raster_DoneFunc |
| `FT_Raster_Funcs` | struct: FT_Raster_Funcs |
| `FT_Raster_Funcs_` | struct: FT_Raster_Funcs |
| `FT_Raster_NewFunc` | functype: FT_Raster_NewFunc |
| `FT_Raster_Params` | struct: FT_Raster_Params |
| `FT_Raster_Params_` | struct: FT_Raster_Params |
| `FT_Raster_RenderFunc` | functype: FT_Raster_RenderFunc |
| `FT_Raster_ResetFunc` | functype: FT_Raster_ResetFunc |
| `FT_Raster_SetModeFunc` | functype: FT_Raster_SetModeFunc |
| `FT_Realloc_Func` | functype: FT_Realloc_Func |
| `FT_Render_Mode` | enum: FT_Render_Mode |
| `FT_Render_Mode_` | enum: FT_Render_Mode |
| `FT_Renderer` | type: FT_Renderer |
| `FT_Sfnt_Tag` | enum: FT_Sfnt_Tag |
| `FT_Sfnt_Tag_` | enum: FT_Sfnt_Tag |
| `FT_Short` | type: FT_Short |
| `FT_Size` | type: FT_Size |
| `FT_Size_Internal` | type: FT_Size_Internal |
| `FT_Size_Metrics` | struct: FT_Size_Metrics |
| `FT_Size_Metrics_` | struct: FT_Size_Metrics |
| `FT_Size_Request` | struct: FT_Size_Request |
| `FT_Size_Request_Type` | enum: FT_Size_Request_Type |
| `FT_Size_Request_Type_` | enum: FT_Size_Request_Type |
| `FT_Size_RequestRec` | struct: FT_Size_RequestRec |
| `FT_Size_RequestRec_` | struct: FT_Size_RequestRec |
| `FT_SizeRec` | struct: FT_SizeRec |
| `FT_SizeRec_` | struct: FT_SizeRec |
| `FT_Slot_Internal` | type: FT_Slot_Internal |
| `FT_Span` | struct: FT_Span |
| `FT_Span_` | struct: FT_Span |
| `FT_SpanFunc` | functype: FT_SpanFunc |
| `FT_Stream` | type: FT_Stream |
| `FT_Stream_CloseFunc` | functype: FT_Stream_CloseFunc |
| `FT_Stream_IoFunc` | functype: FT_Stream_IoFunc |
| `FT_StreamDesc` | struct: FT_StreamDesc |
| `FT_StreamDesc_` | struct: FT_StreamDesc |
| `FT_StreamRec` | struct: FT_StreamRec |
| `FT_StreamRec_` | struct: FT_StreamRec |
| `FT_String` | type: FT_String |
| `FT_SubGlyph` | struct: FT_SubGlyph |
| `FT_Tag` | type: FT_Tag |
| `FT_UFWord` | type: FT_UFWord |
| `FT_UInt` | type: FT_UInt |
| `FT_UInt16` | type: FT_UInt16 |
| `FT_ULong` | type: FT_ULong |
| `FT_UnitVector` | struct: FT_UnitVector |
| `FT_UnitVector_` | struct: FT_UnitVector |
| `FT_UShort` | type: FT_UShort |
| `FT_Vector` | struct: FT_Vector |
| `FT_Vector_` | struct: FT_Vector |
| `TT_Header` | struct: TT_Header |
| `TT_Header_` | struct: TT_Header |
| `TT_HoriHeader` | struct: TT_HoriHeader |
| `TT_HoriHeader_` | struct: TT_HoriHeader |
| `TT_MaxProfile` | struct: TT_MaxProfile |
| `TT_MaxProfile_` | struct: TT_MaxProfile |
| `TT_OS2` | struct: TT_OS2 |
| `TT_OS2_` | struct: TT_OS2 |
| `TT_PCLT` | struct: TT_PCLT |
| `TT_PCLT_` | struct: TT_PCLT |
| `TT_Postscript` | struct: TT_Postscript |
| `TT_Postscript_` | struct: TT_Postscript |
| `TT_VertHeader` | struct: TT_VertHeader |
| `TT_VertHeader_` | struct: TT_VertHeader |

## Constants

| Name | Summary |
| --- | --- |
| `CFF_CONFIG_OPTION_DARKENING_PARAMETER_X1` | Using `CFF_CONFIG_OPTION_DARKENING_PARAMETER_{X,Y}{1,2,3,4}` it is possible to set up the default values of the four control points that define the stem darkening behaviour of the (new) CFF engine. |
| `FREETYPE_MAJOR` | enum: FREETYPE_XXX |
| `FT_CURVE_TAG_ON` | see the `tags` field in `FT_Outline` for a description of the values |
| `FT_Curve_Tag_On` | these constants are deprecated; use the corresponding `FT_CURVE_TAG_XXX` values instead |
| `FT_CURVE_TAG_TOUCH_X` | reserved for TrueType hinter |
| `FT_Curve_Tag_Touch_X` | reserved for TrueType hinter |
| `FT_CURVE_TAG_TOUCH_Y` | reserved for TrueType hinter |
| `FT_Curve_Tag_Touch_Y` | reserved for TrueType hinter |
| `ft_encoding_none` | these constants are deprecated; use the corresponding `FT_Encoding` values instead |
| `FT_FACE_FLAG_SCALABLE` | enum: FT_FACE_FLAG_XXX |
| `FT_FSTYPE_INSTALLABLE_EMBEDDING` | enum: FT_FSTYPE_XXX |
| `ft_glyph_format_none` | these constants are deprecated; use the corresponding `FT_Glyph_Format` values instead. |
| `FT_INT_MAX` | The largest `s32`, 2147483647. |
| `FT_INT_MIN` | The smallest `s32`, -2147483648. |
| `ft_kerning_default` | these constants are deprecated; use the corresponding `FT_Kerning_Mode` values instead |
| `FT_LLONG_MAX` | The largest `s64`, 9223372036854775807. |
| `FT_LLONG_MIN` | The smallest `s64`, -9223372036854775808. |
| `FT_LOAD_ADVANCE_ONLY` | used internally only by certain font drivers |
| `FT_LOAD_COLOR` | Bits 16-19 are used by `FT_LOAD_TARGET_` |
| `FT_LOAD_DEFAULT` | FT_LOAD_NO_HINTING :: Disable hinting. |
| `FT_LONG_MAX` | The largest `s32`, 2147483647. |
| `FT_LONG_MIN` | The smallest `s32`, -2147483648. |
| `FT_MAX_MODULES` | FT_MAX_MODULES |
| `FT_OPEN_MEMORY` | enum: FT_OPEN_XXX |
| `ft_open_memory` | these constants are deprecated; use the corresponding `FT_OPEN_XXX` values instead |
| `FT_OUTLINE_CONTOURS_MAX` | Following limits must be consistent with FT_Outline.{n_contours,n_points} |
| `FT_OUTLINE_NONE` | enum: FT_OUTLINE_XXX |
| `ft_outline_none` | these constants are deprecated; use the corresponding `FT_OUTLINE_XXX` values instead |
| `FT_OUTLINE_POINTS_MAX` | The largest `u16`, 65535. |
| `ft_pixel_mode_none` | these constants are deprecated; use the corresponding `FT_Pixel_Mode` values instead. |
| `FT_RASTER_FLAG_DEFAULT` | enum: FT_RASTER_FLAG_XXX |
| `ft_raster_flag_default` | these constants are deprecated; use the corresponding `FT_RASTER_FLAG_XXX` values instead |
| `ft_render_mode_normal` | these constants are deprecated; use the corresponding `FT_Render_Mode` values instead |
| `FT_RENDER_POOL_SIZE` | The size in bytes of the render pool used by the scan-line converter to do all of its work. |
| `ft_sfnt_head` | these constants are deprecated; use the corresponding `FT_Sfnt_Tag` values instead |
| `FT_STYLE_FLAG_ITALIC` | enum: FT_STYLE_FLAG_XXX |
| `FT_SUBGLYPH_FLAG_ARGS_ARE_WORDS` | enum: FT_SUBGLYPH_FLAG_XXX |
| `FT_USHORT_MAX` | The largest `u16`, 65535. |
| `T1_MAX_CHARSTRINGS_OPERANDS` | `T1_MAX_CHARSTRING_OPERANDS` is the charstring stack's capacity. |
| `T1_MAX_DICT_DEPTH` | `T1_MAX_DICT_DEPTH` is the maximum depth of nest dictionaries and arrays in the Type~1 stream (see `t1load.c`). |
| `T1_MAX_SUBRS_CALLS` | `T1_MAX_SUBRS_CALLS` details the maximum number of nested sub-routine calls during glyph loading. |

## Procedures

| Name | Summary |
| --- | --- |
| `FT_Attach_File` | function: FT_Attach_File |
| `FT_Attach_Stream` | function: FT_Attach_Stream |
| `FT_CeilFix` | function: FT_CeilFix |
| `FT_DivFix` | function: FT_DivFix |
| `FT_Done_Face` | function: FT_Done_Face |
| `FT_Done_FreeType` | function: FT_Done_FreeType |
| `FT_Error_String` | function: FT_Error_String |
| `FT_Face_CheckTrueTypePatents` | function: FT_Face_CheckTrueTypePatents |
| `FT_Face_GetCharsOfVariant` | function: FT_Face_GetCharsOfVariant |
| `FT_Face_GetCharVariantIndex` | function: FT_Face_GetCharVariantIndex |
| `FT_Face_GetCharVariantIsDefault` | function: FT_Face_GetCharVariantIsDefault |
| `FT_Face_GetVariantSelectors` | function: FT_Face_GetVariantSelectors |
| `FT_Face_GetVariantsOfChar` | function: FT_Face_GetVariantsOfChar |
| `FT_Face_Properties` | function: FT_Face_Properties |
| `FT_Face_SetUnpatentedHinting` | function: FT_Face_SetUnpatentedHinting |
| `FT_FloorFix` | function: FT_FloorFix |
| `FT_Get_Char_Index` | function: FT_Get_Char_Index |
| `FT_Get_Charmap_Index` | function: FT_Get_Charmap_Index |
| `FT_Get_CMap_Format` | function: FT_Get_CMap_Format |
| `FT_Get_CMap_Language_ID` | function: FT_Get_CMap_Language_ID |
| `FT_Get_First_Char` | function: FT_Get_First_Char |
| `FT_Get_FSType_Flags` | function: FT_Get_FSType_Flags |
| `FT_Get_Glyph_Name` | function: FT_Get_Glyph_Name |
| `FT_Get_Kerning` | function: FT_Get_Kerning |
| `FT_Get_Name_Index` | function: FT_Get_Name_Index |
| `FT_Get_Next_Char` | function: FT_Get_Next_Char |
| `FT_Get_Postscript_Name` | function: FT_Get_Postscript_Name |
| `FT_Get_Sfnt_Table` | function: FT_Get_Sfnt_Table |
| `FT_Get_SubGlyph_Info` | function: FT_Get_SubGlyph_Info |
| `FT_Get_Track_Kerning` | function: FT_Get_Track_Kerning |
| `FT_Get_Transform` | function: FT_Get_Transform |
| `FT_HAS_COLOR` | The C macro `FT_HAS_COLOR(face)`, as a procedure. |
| `FT_HAS_KERNING` | The C macro `FT_HAS_KERNING(face)`, as a procedure. |
| `FT_Init_FreeType` | function: FT_Init_FreeType |
| `FT_Library_Version` | function: FT_Library_Version |
| `FT_Load_Char` | function: FT_Load_Char |
| `FT_Load_Glyph` | function: FT_Load_Glyph |
| `FT_Load_Sfnt_Table` | function: FT_Load_Sfnt_Table |
| `FT_MulDiv` | function: FT_MulDiv |
| `FT_MulFix` | function: FT_MulFix |
| `FT_New_Face` | function: FT_New_Face |
| `FT_New_Memory_Face` | function: FT_New_Memory_Face |
| `FT_Open_Face` | function: FT_Open_Face |
| `FT_Reference_Face` | function: FT_Reference_Face |
| `FT_Render_Glyph` | function: FT_Render_Glyph |
| `FT_Request_Size` | function: FT_Request_Size |
| `FT_RoundFix` | function: FT_RoundFix |
| `FT_Select_Charmap` | function: FT_Select_Charmap |
| `FT_Select_Size` | function: FT_Select_Size |
| `FT_Set_Char_Size` | function: FT_Set_Char_Size |
| `FT_Set_Charmap` | function: FT_Set_Charmap |
| `FT_Set_Pixel_Sizes` | function: FT_Set_Pixel_Sizes |
| `FT_Set_Transform` | function: FT_Set_Transform |
| `FT_Sfnt_Table_Info` | function: FT_Sfnt_Table_Info |
| `FT_Vector_Transform` | function: FT_Vector_Transform |

The docs site also lists 155 declarations that have no description.

---

Generated from [`stdlib/freetype/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/freetype/module.jai) and its doc comments. Fix the source, not this page.
