# Debug_Info

> **API reference:** [Debug_Info on the docs site](https://jacket.matteopolak.com/api/Debug_Info) has every declaration with its signature, examples and source link.

The records and constants of the debug formats that executables carry: the DWARF line, frame and type tables, and
the CodeView data of a PDB (the MSF container, type streams, symbols and line tables), as the format documents define
them, plus a few queries over them.


```jai
line := Codeview_Line_Info.{ text_offset = 0x40, line_and_delta_and_flag = 0x80000007 };
assert(get_line_number(line) == 7);
```

## Import

```jai
#import "Debug_Info";
```

## Types

| Name | Summary |
| --- | --- |
| `Call_Frame_Address_Instruction_Type` | Call frame instruction opcodes (DWARF 5, table 7.29). |
| `Codeview_Access` | Member access of a field-list record (cvinfo.h, CV_access_e). |
| `Codeview_Address_Gap` | A hole inside an address range; `start_offset` is relative to the range's start. |
| `Codeview_Address_Range` | A code range, `range_bytes` long, that starts `start_offset` bytes into section `start_section`. |
| `Codeview_Alias` | A name for another type. |
| `Codeview_Arguments` | The argument types of a procedure type. |
| `Codeview_Array` | An array type of `element_type`, indexed by `index_type`, with its size in bytes and name. |
| `Codeview_Binary_Annotation_Opcode` | Opcodes of the compressed annotation stream of an inline site (cvinfo.h, CodeViewInfo::BinaryAnnotationOpcode). |
| `Codeview_Builtin` | A type below 0x1000: the index itself says what it is. |
| `Codeview_Builtin_Type` | Type indices below 0x1000 (cvinfo.h, CV_SPECIAL and the primitive types). |
| `Codeview_Enum` | An enum type: how many members it has, its properties, its underlying `type`, the list of members and its name. |
| `Codeview_Enumerate` | A member of an enum: its access, `value` and `name`. |
| `Codeview_File_Checksum` | A file named in the file checksum subsection. |
| `Codeview_Function_Id` | A function ID: the `scope` it is declared in, its `type` and `name`. |
| `Codeview_Inlinee_Line_Info` | Source position of an inlined function's body, from the inlinee lines subsection. |
| `Codeview_Inlinee_Source_Variant` | Layout of an inlinee lines entry: the plain form, or the form that lists extra files. |
| `Codeview_Leaf_Type` | The record kinds of a type or ID stream; the value is the 16-bit leaf tag. |
| `Codeview_Line_Info` | One code-offset to source-line entry. |
| `Codeview_Lines_File_Block` | Lines of one source file inside a line sequence. |
| `Codeview_List` | One field-list record. |
| `Codeview_Member` | A data member of a struct or class: its access, `type`, `offset` and `name`. |
| `Codeview_Method` | One member function: its attributes, its `procedure_type`, its offset in the virtual table and its name. |
| `Codeview_Method_Function` | The type of a member function: like a procedure type, with the class and the type of `this`. |
| `Codeview_Method_List` | A list of member functions. |
| `Codeview_Modifier` | A type with modifiers such as `const` applied to `type`. |
| `Codeview_Nested_Type` | A type declared inside another: its `type` and `name`. |
| `Codeview_Overloaded_Method` | A set of member functions that share a name: how many, the list that holds them and the name. |
| `Codeview_Pointer` | A pointer to `type`. |
| `Codeview_Pointer_Type` | Pointer kinds (cvinfo.h, CV_ptrtype_e). |
| `Codeview_Procedure` | A procedure type: its return type, calling convention, attributes and the list of its argument types. |
| `Codeview_String_Id` | A string in the ID stream: its `id` and the text. |
| `Codeview_Struct` | A struct, class or union type: how many fields it has, its properties, the list of fields and its size and name. |
| `Codeview_Symbol_Block` | A block symbol: a nested scope of a procedure with its `parent` and `end` symbols, `length` and position. |
| `Codeview_Symbol_Buildinfo` | A build info symbol: `id` names the record that lists how the module was built. |
| `Codeview_Symbol_Compile` | A compile symbol (`COMPILE`): the target CPU, source language, flags and the compiler version. |
| `Codeview_Symbol_Compile3` | A compile symbol (`COMPILE3`): the language, flags, target CPU and the compiler's version numbers and name. |
| `Codeview_Symbol_Constant` | A constant symbol: a `name` for a `value` of a `type`. |
| `Codeview_Symbol_Data` | A data symbol: a variable with a `type`, at `offset` in segment `segment_index`. |
| `Codeview_Symbol_Defrange_Framepointer_Rel` | Where a local variable lives at `frame_pointer_offset` from the frame pointer over an address `range`, except in the `gaps`. |
| `Codeview_Symbol_Defrange_Framepointer_Rel_Full_Scope` | Where a local variable lives at `frame_pointer_offset` from the frame pointer over the whole scope of the procedure. |
| `Codeview_Symbol_Defrange_Register` | Where a local variable lives in a register over an address `range`, except in the `gaps`. |
| `Codeview_Symbol_Defrange_Register_Rel` | `spilled_udt_member_and_offset_parent` packs a flag in bit 0 and the member offset in bits 4 and up; use `get_spilled_udt_member` and `get_offset_parent`. |
| `Codeview_Symbol_Frame_Proc` | The frame of a procedure: the bytes of its frame and of saved registers, where its exception handler is, and flags. |
| `Codeview_Symbol_Function_List` | A list of functions, each with the number of times it was invoked. |
| `Codeview_Symbol_Inline_Site` | A function that was inlined: its parent and end offsets, the inlinee's item ID and the annotations that map its code to source lines. |
| `Codeview_Symbol_Local` | A local variable of a procedure: its `type`, `flags` and `name`. |
| `Codeview_Symbol_Objname` | The name of the object file a module was built into, with its `signature`. |
| `Codeview_Symbol_Procedure` | A procedure symbol: where it lies, how long it is, where its body starts and ends for the debugger, its type and its name. |
| `Codeview_Symbol_Regrel` | A symbol for a variable at an offset from a register: `off` from `reg`, of type `typind`. |
| `Codeview_Symbol_Section` | Subsection kinds of the C13 debug-symbol stream (cvinfo.h, DEBUG_S_SUBSECTION_TYPE). |
| `Codeview_Symbol_Type` | The record kinds of a symbol stream; the value is the 16-bit symbol tag. |
| `Codeview_Symbol_Udt` | A user-defined type symbol: `name` is a name for `type`. |
| `Codeview_Symbol_Unamespace` | A using-namespace symbol: `name` is the namespace. |
| `Codeview_Typeserver2` | A reference to the type server that holds the types: its signature, age and name. |
| `Codeview_Udt_Source_Line` | The source file and line where a type is declared. |
| `Debug_Info` | The debug information of a program in DWARF form: its compilation units. |
| `Dwarf_Attribute_Format` | Attribute forms (DWARF 5, table 7.6), followed by the GNU forms. |
| `Dwarf_Attribute_Type` | Attribute names (DWARF 5, table 7.5), followed by the vendor ranges. |
| `Dwarf_Base_Type` | How a DWARF base type encodes its values: signed or unsigned integer, float, boolean, character and so on. |
| `Dwarf_Language` | The source language a DWARF compilation unit was written in. |
| `Dwarf_Registers_x64` | DWARF register numbers for x86-64 (System V ABI, figure 3.36). |
| `Dwarf_Tag` | What kind of entry a DWARF record is: a function, a variable, a type, a scope and so on. |
| `Frame_Common_Information_Entry` | A common information entry of `.eh_frame`; `offset` is its position in the section. |
| `Frame_Description_Entry` | A frame description entry of `.eh_frame`; `cie_offset` is the section offset of its CIE. |
| `Function_Attributes` | Attribute bits of a procedure or method record (cvinfo.h, CV_funcattr_t). |
| `Guid` | A 128-bit identifier in the Windows GUID layout. |
| `GUID` | A 128-bit identifier in the Windows GUID layout. |
| `Lexical_Block` | A lexical block: a range of code with the declarations made in it and the blocks nested in it. |
| `Line_Mapping` | One row of the line number matrix. |
| `Line_Program_Header` | The fixed fields of a 32-bit DWARF line number program header (DWARF 5, section 6.2.4), in file order. |
| `Numeric_Leaf_Value` | A numeric leaf: `type` tells which member of `value` holds it. |
| `Pdb_Header` | First fields of the PDB info stream. |
| `Pdb_Version` | Version stamps of the PDB info stream. |
| `Range_Attribute_Flags` | Attributes of an address range of a local variable. |
| `Struct_Properties` | Property bits of a class, struct, union or enum record (cvinfo.h, CV_prop_t). |
| `Tpi_Stream_Header` | Fixed 56-byte header at the start of a TPI or IPI stream. |
| `Tpi_Stream_Version` | The version of a type stream. |

## Procedures

| Name | Summary |
| --- | --- |
| `get_filename` | Returns the full path of `file_info`: its directory in `info` joined to its path, or the path alone when it is absolute. |
| `get_line_number` | Returns the line number of `info`: the low 24 bits of `line_and_delta_and_flag`. |
| `get_type` | Returns the type in `unit` with the given id, or null if there is none. |
| `is_set` | Returns whether `i` is a member of `set`; a negative or out-of-range `i` gives `false`. |
| `is_valid_page_number` | Returns whether `pn` is below the page count in the header of `msf`. |

---

Generated from [`stdlib/Debug_Info/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Debug_Info/module.jai) and its doc comments. Fix the source, not this page.
