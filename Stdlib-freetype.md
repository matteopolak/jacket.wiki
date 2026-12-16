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
| `FT_Alloc_Func` | A function used to allocate `size` bytes from `memory`. |
| `FT_BBox` | A structure used to hold an outline's bounding box, i.e., the coordinates of its extrema in the horizontal and vertical directions. |
| `FT_BBox_` | A structure used to hold an outline's bounding box, i.e., the coordinates of its extrema in the horizontal and vertical directions. |
| `FT_Bitmap` | A structure used to describe a bitmap or pixmap to the raster. |
| `FT_Bitmap_` | A structure used to describe a bitmap or pixmap to the raster. |
| `FT_Bitmap_Size` | This structure models the metrics of a bitmap strike (i.e., a set of glyphs for a given point size and resolution) in a bitmap font. |
| `FT_Bitmap_Size_` | This structure models the metrics of a bitmap strike (i.e., a set of glyphs for a given point size and resolution) in a bitmap font. |
| `FT_Bool` | A typedef of unsigned char, used for simple booleans. |
| `FT_Byte` | A simple typedef for the _unsigned_ char type. |
| `FT_Bytes` | A typedef for constant memory areas. |
| `FT_Char` | A simple typedef for the _signed_ char type. |
| `FT_CharMap` | A handle to a character map (usually abbreviated to 'charmap'). |
| `FT_CharMapRec` | The base charmap structure. |
| `FT_CharMapRec_` | The base charmap structure. |
| `FT_Data` | Read-only binary data represented as a pointer and a length. |
| `FT_Data_` | Read-only binary data represented as a pointer and a length. |
| `FT_Driver` | A handle to a given FreeType font driver object. |
| `FT_Encoding` | An enumeration to specify character sets supported by charmaps. |
| `FT_Encoding_` | An enumeration to specify character sets supported by charmaps. |
| `FT_Error` | The FreeType error code type. |
| `FT_F26Dot6` | A signed 26.6 fixed-point type used for vectorial pixel coordinates. |
| `FT_F2Dot14` | A signed 2.14 fixed-point type used for unit vectors. |
| `FT_Face` | A handle to a typographic face object. |
| `FT_Face_Internal` | An opaque handle to an `FT_Face_InternalRec` structure that models the private data of a given `FT_Face` object. |
| `FT_FaceRec` | FreeType root face class structure. |
| `FT_FaceRec_` | FreeType root face class structure. |
| `FT_Fixed` | This type is used to store 16.16 fixed-point values, like scaling values or matrix coefficients. |
| `FT_Free_Func` | A function used to release a given block of memory. |
| `FT_FWord` | A signed 16-bit integer used to store a distance in original font units. |
| `FT_Generic` | Client applications often need to associate their own data to a variety of FreeType core objects. |
| `FT_Generic_` | Client applications often need to associate their own data to a variety of FreeType core objects. |
| `FT_Generic_Finalizer` | Describe a function used to destroy the 'client' data of any FreeType object. |
| `FT_Glyph_Format` | An enumeration type used to describe the format of a given glyph image. |
| `FT_Glyph_Format_` | An enumeration type used to describe the format of a given glyph image. |
| `FT_Glyph_Metrics` | A structure to model the metrics of a single glyph. |
| `FT_Glyph_Metrics_` | A structure to model the metrics of a single glyph. |
| `FT_GlyphSlot` | A handle to a given 'glyph slot'. |
| `FT_GlyphSlotRec` | FreeType root glyph slot class structure. |
| `FT_GlyphSlotRec_` | FreeType root glyph slot class structure. |
| `FT_Int` | A typedef for the int type. |
| `FT_Int16` | A typedef for a 16bit signed integer type. |
| `FT_Kerning_Mode` | An enumeration to specify the format of kerning values returned by `FT_Get_Kerning`. |
| `FT_Kerning_Mode_` | An enumeration to specify the format of kerning values returned by `FT_Get_Kerning`. |
| `FT_Library` | A handle to a FreeType library instance. |
| `FT_List` | A handle to a list record (see `FT_ListRec`). |
| `FT_ListNode` | Many elements and objects in FreeType are listed through an `FT_List` record (see `FT_ListRec`). |
| `FT_ListNodeRec` | A structure used to hold a single list element. |
| `FT_ListNodeRec_` | A structure used to hold a single list element. |
| `FT_ListRec` | A structure used to hold a simple doubly-linked list. |
| `FT_ListRec_` | A structure used to hold a simple doubly-linked list. |
| `FT_Long` | A typedef for signed long. |
| `FT_Matrix` | A simple structure used to store a 2x2 matrix. |
| `FT_Matrix_` | A simple structure used to store a 2x2 matrix. |
| `FT_Memory` | A handle to a given memory manager object, defined with an `FT_MemoryRec` structure. |
| `FT_MemoryRec_` | A structure used to describe a given memory manager to FreeType~2. |
| `FT_Module` | A handle to a given FreeType module object. |
| `FT_Offset` | This is equivalent to the ANSI~C `size_t` type, i.e., the largest _unsigned_ integer type used to express a file size or position, or a memory block size. |
| `FT_Open_Args` | A structure to indicate how to open a new font file or stream. |
| `FT_Open_Args_` | A structure to indicate how to open a new font file or stream. |
| `FT_Outline` | This structure is used to describe an outline to the scan-line converter. |
| `FT_Outline_` | This structure is used to describe an outline to the scan-line converter. |
| `FT_Outline_ConicToFunc` | A function pointer type used to describe the signature of a 'conic to' function during outline walking or decomposition. |
| `FT_Outline_CubicToFunc` | A function pointer type used to describe the signature of a 'cubic to' function during outline walking or decomposition. |
| `FT_Outline_Funcs` | A structure to hold various function pointers used during outline decomposition in order to emit segments, conic, and cubic Beziers. |
| `FT_Outline_Funcs_` | A structure to hold various function pointers used during outline decomposition in order to emit segments, conic, and cubic Beziers. |
| `FT_Outline_LineToFunc` | A function pointer type used to describe the signature of a 'line to' function during outline walking/decomposition. |
| `FT_Outline_MoveToFunc` | A function pointer type used to describe the signature of a 'move to' function during outline walking/decomposition. |
| `FT_Parameter` | A simple structure to pass more or less generic parameters to `FT_Open_Face` and `FT_Face_Properties`. |
| `FT_Parameter_` | A simple structure to pass more or less generic parameters to `FT_Open_Face` and `FT_Face_Properties`. |
| `FT_Pixel_Mode` | An enumeration type used to describe the format of pixels in a given bitmap. |
| `FT_Pixel_Mode_` | An enumeration type used to describe the format of pixels in a given bitmap. |
| `FT_Pointer` | A simple typedef for a typeless pointer. |
| `FT_Pos` | The type `FT_Pos` is used to store vectorial coordinates. |
| `FT_PtrDist` | This is equivalent to the ANSI~C `ptrdiff_t` type, i.e., the largest _signed_ integer type used to express the distance between two pointers. |
| `FT_Raster` | An opaque handle (pointer) to a raster object. |
| `FT_Raster_BitSet_Func` | Deprecated, unimplemented. |
| `FT_Raster_BitTest_Func` | Deprecated, unimplemented. |
| `FT_Raster_DoneFunc` | A function used to destroy a given raster object. |
| `FT_Raster_Funcs` | A structure used to describe a given raster class to the library. |
| `FT_Raster_Funcs_` | A structure used to describe a given raster class to the library. |
| `FT_Raster_NewFunc` | A function used to create a new raster object. |
| `FT_Raster_Params` | A structure to hold the parameters used by a raster's render function, passed as an argument to `FT_Outline_Render`. |
| `FT_Raster_Params_` | A structure to hold the parameters used by a raster's render function, passed as an argument to `FT_Outline_Render`. |
| `FT_Raster_RenderFunc` | Invoke a given raster to scan-convert a given glyph image into a target bitmap. |
| `FT_Raster_ResetFunc` | FreeType used to provide an area of memory called the 'render pool' available to all registered rasterizers. |
| `FT_Raster_SetModeFunc` | This function is a generic facility to change modes or attributes in a given raster. |
| `FT_Realloc_Func` | A function used to re-allocate a given block of memory. |
| `FT_Render_Mode` | Render modes supported by FreeType~2. |
| `FT_Render_Mode_` | Render modes supported by FreeType~2. |
| `FT_Renderer` | A handle to a given FreeType renderer. |
| `FT_Sfnt_Tag` | An enumeration to specify indices of SFNT tables loaded and parsed by FreeType during initialization of an SFNT font. |
| `FT_Sfnt_Tag_` | An enumeration to specify indices of SFNT tables loaded and parsed by FreeType during initialization of an SFNT font. |
| `FT_Short` | A typedef for signed short. |
| `FT_Size` | A handle to an object that models a face scaled to a given character size. |
| `FT_Size_Internal` | An opaque handle to an `FT_Size_InternalRec` structure, used to model private data of a given `FT_Size` object. |
| `FT_Size_Metrics` | The size metrics structure gives the metrics of a size object. |
| `FT_Size_Metrics_` | The size metrics structure gives the metrics of a size object. |
| `FT_Size_Request` | A handle to a size request structure. |
| `FT_Size_Request_Type` | An enumeration type that lists the supported size request types, i.e., what input size (in font units) maps to the requested output size (in pixels, as computed from the arguments of... |
| `FT_Size_Request_Type_` | An enumeration type that lists the supported size request types, i.e., what input size (in font units) maps to the requested output size (in pixels, as computed from the arguments of... |
| `FT_Size_RequestRec` | A structure to model a size request. |
| `FT_Size_RequestRec_` | A structure to model a size request. |
| `FT_SizeRec` | FreeType root size class structure. |
| `FT_SizeRec_` | FreeType root size class structure. |
| `FT_Slot_Internal` | An opaque handle to an `FT_Slot_InternalRec` structure, used to model private data of a given `FT_GlyphSlot` object. |
| `FT_Span` | A structure to model a single span of consecutive pixels when rendering an anti-aliased bitmap. |
| `FT_Span_` | A structure to model a single span of consecutive pixels when rendering an anti-aliased bitmap. |
| `FT_SpanFunc` | A function used as a call-back by the anti-aliased renderer in order to let client applications draw themselves the pixel spans on each scan line. |
| `FT_Stream` | A handle to an input stream. |
| `FT_Stream_CloseFunc` | A function used to close a given input stream. |
| `FT_Stream_IoFunc` | A function used to seek and read data from a given input stream. |
| `FT_StreamDesc` | A union type used to store either a long or a pointer. |
| `FT_StreamDesc_` | A union type used to store either a long or a pointer. |
| `FT_StreamRec` | A structure used to describe an input stream. |
| `FT_StreamRec_` | A structure used to describe an input stream. |
| `FT_String` | A simple typedef for the char type, usually used for strings. |
| `FT_SubGlyph` | The subglyph structure is an internal object used to describe subglyphs (for example, in the case of composites). |
| `FT_Tag` | A typedef for 32-bit tags (as used in the SFNT format). |
| `FT_UFWord` | An unsigned 16-bit integer used to store a distance in original font units. |
| `FT_UInt` | A typedef for the unsigned int type. |
| `FT_UInt16` | A typedef for a 16bit unsigned integer type. |
| `FT_ULong` | A typedef for unsigned long. |
| `FT_UnitVector` | A simple structure used to store a 2D vector unit vector. |
| `FT_UnitVector_` | A simple structure used to store a 2D vector unit vector. |
| `FT_UShort` | A typedef for unsigned short. |
| `FT_Vector` | A simple structure used to store a 2D vector; coordinates are of the `FT_Pos` type. |
| `FT_Vector_` | A simple structure used to store a 2D vector; coordinates are of the `FT_Pos` type. |
| `TT_Header` | A structure to model a TrueType font header table. |
| `TT_Header_` | A structure to model a TrueType font header table. |
| `TT_HoriHeader` | A structure to model a TrueType horizontal header, the 'hhea' table, as well as the corresponding horizontal metrics table, 'hmtx'. |
| `TT_HoriHeader_` | A structure to model a TrueType horizontal header, the 'hhea' table, as well as the corresponding horizontal metrics table, 'hmtx'. |
| `TT_MaxProfile` | The maximum profile ('maxp') table contains many max values, which can be used to pre-allocate arrays for speeding up glyph loading and hinting. |
| `TT_MaxProfile_` | The maximum profile ('maxp') table contains many max values, which can be used to pre-allocate arrays for speeding up glyph loading and hinting. |
| `TT_OS2` | A structure to model a TrueType 'OS/2' table. |
| `TT_OS2_` | A structure to model a TrueType 'OS/2' table. |
| `TT_PCLT` | A structure to model a TrueType 'PCLT' table. |
| `TT_PCLT_` | A structure to model a TrueType 'PCLT' table. |
| `TT_Postscript` | A structure to model a TrueType 'post' table. |
| `TT_Postscript_` | A structure to model a TrueType 'post' table. |
| `TT_VertHeader` | A structure used to model a TrueType vertical header, the 'vhea' table, as well as the corresponding vertical metrics table, 'vmtx'. |
| `TT_VertHeader_` | A structure used to model a TrueType vertical header, the 'vhea' table, as well as the corresponding vertical metrics table, 'vmtx'. |

## Constants

| Name | Summary |
| --- | --- |
| `CFF_CONFIG_OPTION_DARKENING_PARAMETER_X1` | Using `CFF_CONFIG_OPTION_DARKENING_PARAMETER_{X,Y}{1,2,3,4}` it is possible to set up the default values of the four control points that define the stem darkening behaviour of the (new) CFF engine. |
| `FREETYPE_MAJOR` | These three macros identify the FreeType source code version. |
| `FT_CURVE_TAG_ON` | see the `tags` field in `FT_Outline` for a description of the values |
| `FT_Curve_Tag_On` | these constants are deprecated; use the corresponding `FT_CURVE_TAG_XXX` values instead |
| `FT_CURVE_TAG_TOUCH_X` | reserved for TrueType hinter |
| `FT_Curve_Tag_Touch_X` | reserved for TrueType hinter |
| `FT_CURVE_TAG_TOUCH_Y` | reserved for TrueType hinter |
| `FT_Curve_Tag_Touch_Y` | reserved for TrueType hinter |
| `ft_encoding_none` | these constants are deprecated; use the corresponding `FT_Encoding` values instead |
| `FT_FACE_FLAG_SCALABLE` | A list of bit flags used in the `face_flags` field of the `FT_FaceRec` structure. |
| `FT_FSTYPE_INSTALLABLE_EMBEDDING` | A list of bit flags used in the `fsType` field of the OS/2 table in a TrueType or OpenType font and the `FSType` entry in a PostScript font. |
| `ft_glyph_format_none` | these constants are deprecated; use the corresponding `FT_Glyph_Format` values instead. |
| `FT_INT_MAX` | The largest `s32`, 2147483647. |
| `FT_INT_MIN` | The smallest `s32`, -2147483648. |
| `ft_kerning_default` | these constants are deprecated; use the corresponding `FT_Kerning_Mode` values instead |
| `FT_LLONG_MAX` | The largest `s64`, 9223372036854775807. |
| `FT_LLONG_MIN` | The smallest `s64`, -9223372036854775808. |
| `FT_LOAD_ADVANCE_ONLY` | used internally only by certain font drivers |
| `FT_LOAD_COLOR` | Bits 16-19 are used by `FT_LOAD_TARGET_` |
| `FT_LOAD_DEFAULT` | A list of bit field constants for `FT_Load_Glyph` to indicate what kind of operations to perform during glyph loading. |
| `FT_LONG_MAX` | The largest `s32`, 2147483647. |
| `FT_LONG_MIN` | The smallest `s32`, -2147483648. |
| `FT_MAX_MODULES` | `FT_MAX_MODULES` |
| `FT_OPEN_MEMORY` | A list of bit field constants used within the `flags` field of the `FT_Open_Args` structure. |
| `ft_open_memory` | these constants are deprecated; use the corresponding `FT_OPEN_XXX` values instead |
| `FT_OUTLINE_CONTOURS_MAX` | Following limits must be consistent with `FT_Outline`.{`n_contours`,`n_points`} |
| `FT_OUTLINE_NONE` | A list of bit-field constants used for the flags in an outline's `flags` field. |
| `ft_outline_none` | these constants are deprecated; use the corresponding `FT_OUTLINE_XXX` values instead |
| `FT_OUTLINE_POINTS_MAX` | The largest `u16`, 65535. |
| `ft_pixel_mode_none` | these constants are deprecated; use the corresponding `FT_Pixel_Mode` values instead. |
| `FT_RASTER_FLAG_DEFAULT` | A list of bit flag constants as used in the `flags` field of a `FT_Raster_Params` structure. |
| `ft_raster_flag_default` | these constants are deprecated; use the corresponding `FT_RASTER_FLAG_XXX` values instead |
| `ft_render_mode_normal` | these constants are deprecated; use the corresponding `FT_Render_Mode` values instead |
| `FT_RENDER_POOL_SIZE` | The size in bytes of the render pool used by the scan-line converter to do all of its work. |
| `ft_sfnt_head` | these constants are deprecated; use the corresponding `FT_Sfnt_Tag` values instead |
| `FT_STYLE_FLAG_ITALIC` | A list of bit flags to indicate the style of a given face. |
| `FT_SUBGLYPH_FLAG_ARGS_ARE_WORDS` | A list of constants describing subglyphs. |
| `FT_USHORT_MAX` | The largest `u16`, 65535. |
| `T1_MAX_CHARSTRINGS_OPERANDS` | `T1_MAX_CHARSTRING_OPERANDS` is the charstring stack's capacity. |
| `T1_MAX_DICT_DEPTH` | `T1_MAX_DICT_DEPTH` is the maximum depth of nest dictionaries and arrays in the Type~1 stream (see `t1load.c`). |
| `T1_MAX_SUBRS_CALLS` | `T1_MAX_SUBRS_CALLS` details the maximum number of nested sub-routine calls during glyph loading. |

## Procedures

| Name | Summary |
| --- | --- |
| `FT_Attach_File` | Call `FT_Attach_Stream` to attach a file. |
| `FT_Attach_Stream` | 'Attach' data to a face object. |
| `FT_CeilFix` | Compute the smallest following integer of a 16.16 fixed number. |
| `FT_DivFix` | Compute `(a*0x10000)/b` with maximum accuracy. |
| `FT_Done_Face` | Discard a given face object, as well as all of its child slots and sizes. |
| `FT_Done_FreeType` | Destroy a given FreeType library object and all of its children, including resources, drivers, faces, sizes, etc. |
| `FT_Error_String` | Retrieve the description of a valid FreeType error code. |
| `FT_Face_CheckTrueTypePatents` | Deprecated, does nothing. |
| `FT_Face_GetCharsOfVariant` | Return a zero-terminated list of Unicode character codes found for the specified variation selector. |
| `FT_Face_GetCharVariantIndex` | Return the glyph index of a given character code as modified by the variation selector. |
| `FT_Face_GetCharVariantIsDefault` | Check whether this variation of this Unicode character is the one to be found in the charmap. |
| `FT_Face_GetVariantSelectors` | Return a zero-terminated list of Unicode variation selectors found in the font. |
| `FT_Face_GetVariantsOfChar` | Return a zero-terminated list of Unicode variation selectors found for the specified character code. |
| `FT_Face_Properties` | Set or override certain (library or module-wide) properties on a face-by-face basis. |
| `FT_Face_SetUnpatentedHinting` | Deprecated, does nothing. |
| `FT_FloorFix` | Compute the largest previous integer of a 16.16 fixed number. |
| `FT_Get_Char_Index` | Return the glyph index of a given character code. |
| `FT_Get_Charmap_Index` | Retrieve index of a given charmap. |
| `FT_Get_CMap_Format` | Return the format of an SFNT 'cmap' table. |
| `FT_Get_CMap_Language_ID` | Return cmap language ID as specified in the OpenType standard. |
| `FT_Get_First_Char` | Return the first character code in the current charmap of a given face, together with its corresponding glyph index. |
| `FT_Get_FSType_Flags` | Return the `fsType` flags for a font. |
| `FT_Get_Glyph_Name` | Retrieve the ASCII name of a given glyph in a face. |
| `FT_Get_Kerning` | Return the kerning vector between two glyphs of the same face. |
| `FT_Get_Name_Index` | Return the glyph index of a given glyph name. |
| `FT_Get_Next_Char` | Return the next character code in the current charmap of a given face following the value `char_code`, as well as the corresponding glyph index. |
| `FT_Get_Postscript_Name` | Retrieve the ASCII PostScript name of a given face, if available. |
| `FT_Get_Sfnt_Table` | Return a pointer to a given SFNT table stored within a face. |
| `FT_Get_SubGlyph_Info` | Retrieve a description of a given subglyph. |
| `FT_Get_Track_Kerning` | Return the track kerning for a given face object at a given size. |
| `FT_Get_Transform` | Return the transformation that is applied to glyph images when they are loaded into a glyph slot through `FT_Load_Glyph`. |
| `FT_HAS_COLOR` | A macro that returns true whenever a face object contains tables for color glyphs. |
| `FT_HAS_KERNING` | A macro that returns true whenever a face object contains kerning data that can be accessed with `FT_Get_Kerning`. |
| `FT_Init_FreeType` | Initialize a new FreeType library object. |
| `FT_Library_Version` | Return the version of the FreeType library being used. |
| `FT_Load_Char` | Load a glyph into the glyph slot of a face object, accessed by its character code. |
| `FT_Load_Glyph` | Load a glyph into the glyph slot of a face object. |
| `FT_Load_Sfnt_Table` | Load any SFNT font table into client memory. |
| `FT_MulDiv` | Compute `(a*b)/c` with maximum accuracy, using a 64-bit intermediate integer whenever necessary. |
| `FT_MulFix` | Compute `(a*b)/0x10000` with maximum accuracy. |
| `FT_New_Face` | Call `FT_Open_Face` to open a font by its pathname. |
| `FT_New_Memory_Face` | Call `FT_Open_Face` to open a font that has been loaded into memory. |
| `FT_Open_Face` | Create a face object from a given resource described by `FT_Open_Args`. |
| `FT_Reference_Face` | A counter gets initialized to~1 at the time an `FT_Face` structure is created. |
| `FT_Render_Glyph` | Convert a given glyph image to a bitmap. |
| `FT_Request_Size` | Resize the scale of the active `FT_Size` object in a face. |
| `FT_RoundFix` | Round a 16.16 fixed number. |
| `FT_Select_Charmap` | Select a given charmap by its encoding tag (as listed in `freetype.h`). |
| `FT_Select_Size` | Select a bitmap strike. |
| `FT_Set_Char_Size` | Call `FT_Request_Size` to request the nominal size (in points). |
| `FT_Set_Charmap` | Select a given charmap for character code to glyph index mapping. |
| `FT_Set_Pixel_Sizes` | Call `FT_Request_Size` to request the nominal size (in pixels). |
| `FT_Set_Transform` | Set the transformation that is applied to glyph images when they are loaded into a glyph slot through `FT_Load_Glyph`. |
| `FT_Sfnt_Table_Info` | Return information on an SFNT table. |
| `FT_Vector_Transform` | Transform a single vector through a 2x2 matrix. |

The docs site also lists 155 declarations that have no description.

---

Generated from [`stdlib/freetype/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/freetype/module.jai) and its doc comments.
