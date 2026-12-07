# executable_formats

> **API reference:** [executable_formats on the docs site](https://jacket.matteopolak.com/api/executable_formats) has every declaration with its signature, examples and source link.

The binary layouts and constants of the executable formats Mach-O, PE/COFF and ELF: header and record structs
whose fields follow the on-disk bytes, and the enums and constants that name their values.


```jai
assert(size_of(mach_header_64) == 32);
```

## Import

```jai
#import "executable_formats";
```

## Types

| Name | Summary |
| --- | --- |
| `build_tool_version` | A tool that built a Mach-O file, with its version. |
| `build_version_command` | The Mach-O load command that holds the platform, the minimum OS version, the SDK version and the tools that built the file. |
| `Build_Version_Command` | The Mach-O load command that holds the platform, the minimum OS version, the SDK version and the tools that built the file. |
| `Coff_Data_Directory` | An entry of the data-directory table: a relative virtual address and a size. |
| `Coff_Data_Directory_Index` | Positions in the data-directory table. |
| `Coff_Debug_Directory_Entry` | An entry of the COFF debug directory: the kind of debug data and where it is. |
| `Coff_Debug_Type` | The `type` of a debug directory entry. |
| `Coff_Header` | The COFF file header, 20 bytes. |
| `Coff_Optional_Header_Pe32` | The PE32 standard fields: the PE32+ ones plus `base_of_data`. |
| `Coff_Optional_Header_Pe32_Plus` | Optional header, standard fields. |
| `Coff_Relocation` | A relocation record, 10 bytes. |
| `Coff_Relocation_Type_x64` | The `type` of a relocation for AMD64 images. |
| `Coff_Section_Header` | A section table entry, 40 bytes. |
| `Coff_Symbol` | A symbol table entry, 18 bytes. |
| `Coff_Symbol_Storage_Class` | The `storage_class` of a symbol. |
| `CPU_ARCH` | Bits of a CPU type that select the ABI. |
| `CPU_STATE` | Indexes of the per-state tick counts of a CPU. |
| `Cpu_Subtype` | The `cpusubtype` field. |
| `cpu_subtype_t` | A Mach-O CPU subtype. |
| `cpu_threadtype_t` | A Mach-O CPU thread type. |
| `Cpu_Type` | The `cputype` field of a Mach-O or universal-binary header. |
| `cpu_type_t` | A Mach-O CPU type. |
| `CPUFAMILY` | Identifiers of CPU families, as reported by the `hw.cpufamily` sysctl. |
| `CPUSUBFAMILY` | Identifiers of CPU sub-families. |
| `data_in_code_entry` | An entry of the Mach-O table of data inside code: where it starts, how long it is and what kind it is. |
| `dyld_info_command` | Locations of the dyld rebase, bind, weak-bind, lazy-bind and export streams, which use the opcodes below. |
| `dylib` | The name, timestamp and versions of a Mach-O dynamic library. |
| `dylib_command` | The Mach-O load command that names a dynamic library the file uses. |
| `dylib_module` | A 32-bit module of a dynamic library: where its names, symbols, references and initialization routines are. |
| `dylib_module_64` | A 64-bit module of a dynamic library: where its names, symbols, references and initialization routines are. |
| `dylib_reference` | The 24-bit symbol index and 8 flag bits are packed in `__bitfield`; see `get_isym` and `get_flags`. |
| `dylib_table_of_contents` | An entry of the table of contents of a dynamic library: which module defines a symbol. |
| `dylib_use_command` | The newer form of a dylib load command, with the flags in `DYLIB_USE_*`. |
| `dylinker_command` | The Mach-O load command that names the dynamic linker. |
| `dysymtab_command` | The Mach-O load command for the dynamic symbol table: the ranges of local, external and undefined symbols and the tables that point at them. |
| `Elf_Abi` | The OS ABI: `ident.os_abi`. |
| `Elf_Class` | The word size of the file: `ident.class`. |
| `Elf_Dynamic_64` | An entry of the dynamic section. |
| `Elf_Dynamic_Flags` | Values of the `FLAGS` dynamic entry. |
| `Elf_Dynamic_Tag` | The kind of an entry of the dynamic section of an ELF file. |
| `Elf_Endianness` | The byte order of the file: `ident.data`. |
| `Elf_Machine` | The `machine` field. |
| `Elf_Relocation_Type` | Relocation types of x86-64 and AArch64, under distinct prefixes. |
| `Elf_Section_Flags` | The `flags` of a section. |
| `Elf_Section_Header` | A section header of a 64-bit file, 64 bytes. |
| `Elf_Section_Type` | The `type` of a section. |
| `Elf_Segment_Flags` | The `flags` of a program header. |
| `Elf_Segment_Type` | The `type` of a program header. |
| `Elf_Special_Section_Indices` | Reserved values of a symbol's `section_index`. |
| `Elf_Symbol` | A symbol table entry of a 64-bit file, 24 bytes. |
| `Elf_Symbol_Binding` | How an ELF symbol is bound: local, global or weak. |
| `Elf_Symbol_Type` | What an ELF symbol stands for: an object, a function, a section, a file and so on. |
| `Elf_Symbol_Visibility` | How far an ELF symbol is visible outside its module. |
| `Elf_Type` | The file type: `type`. |
| `encryption_info_command` | The Mach-O load command for the encrypted range of a 32-bit file. |
| `encryption_info_command_64` | The Mach-O load command for the encrypted range of a 64-bit file. |
| `entry_point_command` | The Mach-O load command that holds where execution starts and the stack size. |
| `fileset_entry_command` | The Mach-O load command for one member of a file set: its address, its file offset and its name. |
| `fvmfile_command` | The Mach-O load command that names a file of a fixed VM shared library. |
| `fvmlib` | A fixed VM shared library: its name, minor version and header address. |
| `fvmlib_command` | The Mach-O load command that names a fixed VM shared library. |
| `Header_Characteristics` | The `characteristics` field of the COFF header. |
| `ident_command` | The Mach-O load command for an identification string. |
| `lc_str` | A string stored inside a load command: `offset` counts bytes from the start of the command. |
| `linkedit_data_command` | The Mach-O load command for a blob in the link-edit segment, such as a code signature or a function starts table. |
| `linker_option_command` | The Mach-O load command that holds linker options, which follow it as strings. |
| `load_command` | The two words every load command starts with; `cmdsize` includes them and is a multiple of the pointer size. |
| `Load_Command` | Start of every load command. |
| `Load_Command_Type` | The `cmd` value of a load command. |
| `mach_header` | The header of a 32-bit Mach-O file. |
| `mach_header_64` | The header of a 64-bit Mach-O file; `reserved` is padding that keeps the load commands 8-byte aligned. |
| `Mach_Header_Flags` | The `flags` of a Mach-O header. |
| `Mach_Platform` | The `platform` of a build-version command. |
| `Machine_Type` | The `machine` field of the COFF header. |
| `Ms_Dos_Header` | The classic MZ header; `lfanew` is the file offset of the `PE\0\0` signature. |
| `nlist` | A 32-bit symbol table entry. |
| `nlist_64` | A 64-bit symbol table entry. |
| `note_command` | The Mach-O load command for a note: its owner and where its data is in the file. |
| `Pdata_Entry` | A function table entry of the `.pdata` section (x64). |
| `prebind_cksum_command` | The Mach-O load command that holds the checksum of a prebound file. |
| `prebound_dylib_command` | The Mach-O load command that names a dynamic library the file is prebound to. |
| `reloc_type_arm64` | Relocation types of arm64. |
| `reloc_type_generic` | Relocation types of the i386 and generic ABI. |
| `reloc_type_x86_64` | Relocation types of x86-64. |
| `relocation_info` | Relocation entries (`<mach-o/reloc.h>`). |
| `routines_command` | The Mach-O load command for the 32-bit initialization routine of a shared library. |
| `routines_command_64` | The Mach-O load command for the 64-bit initialization routine of a shared library. |
| `rpath_command` | The Mach-O load command that adds a path to the run-time search path. |
| `scattered_relocation_info` | The form of an entry whose `R_SCATTERED` bit is set, with the accessors `get_r_address`, `get_r_type`, `get_r_length`, `get_r_pcrel` and `get_r_scattered`. |
| `section` | A section of a 32-bit Mach-O segment. |
| `section_64` | A section of a 64-bit Mach-O segment. |
| `Section_64` | A section of a 64-bit Mach-O segment. |
| `Section_Characteristics` | The `characteristics` of a section header. |
| `Section_Flags` | The `flags` of a section: the low byte is the section type (`SECTION_TYPE`), the rest are attribute bits. |
| `segment_command` | The Mach-O load command for a 32-bit segment: its name, where it sits in memory and in the file, its protections and its sections. |
| `segment_command_64` | The Mach-O load command for a 64-bit segment: its name, where it sits in memory and in the file, its protections and its sections. |
| `Segment_Command_64` | The Mach-O load command for a 64-bit segment, with the common load command fields in `base`. |
| `Segment_Flags` | Flags of a segment command. |
| `source_version_command` | The Mach-O load command that holds the version of the sources the file was built from. |
| `sub_client_command` | The Mach-O load command that names a client allowed to link this sub-library. |
| `sub_framework_command` | The Mach-O load command that names the umbrella framework this file is a sub-framework of. |
| `sub_library_command` | The Mach-O load command that names the umbrella library of this file. |
| `sub_umbrella_command` | The Mach-O load command that names the umbrella framework of this file. |
| `symseg_command` | The Mach-O load command for a symbol segment. |
| `symtab_command` | The Mach-O load command for the symbol table: where the symbols and their strings are in the file. |
| `Symtab_Command` | The Mach-O load command for the symbol table, with the common load command fields in `base`. |
| `target_triple_command` | The Mach-O load command that holds the target triple the file was built for. |
| `thread_command` | Followed by the thread state: a flavor word and a count, then the registers. |
| `tlv_descriptor` | A thread-local variable descriptor: the thunk that finds the variable, its key and its offset. |
| `twolevel_hint` | The 8-bit sub-image index and 24-bit table-of-contents index are packed in `__bitfield`. |
| `twolevel_hints_command` | The Mach-O load command for the two-level namespace hints table. |
| `Unwind_Code` | One unwind code slot; `code_info` holds the operation in its low 4 bits and its operand info in the high 4. |
| `Unwind_Info` | The decoded form of an unwind record. |
| `Unwind_Info_Exception_Handler` | The address of the exception handler of a Windows function, stored after its unwind codes. |
| `Unwind_Info_Flags` | Flags of the unwind information of a Windows function. |
| `Unwind_Info_Header` | The four fixed bytes of an UNWIND_INFO record; `version_flags` holds a 3-bit version and 5 flag bits. |
| `Unwind_Operation_Code` | The operation of an unwind code of a Windows function. |
| `Unwind_Operation_Info_Register` | Register numbers used by the unwind operations, in hardware encoding order. |
| `uuid_command` | LC_UUID: the 128-bit UUID that identifies this image. |
| `Uuid_Command` | The Mach-O load command that holds the UUID of the file. |
| `version_min_command` | The Mach-O load command that holds the minimum OS version and the SDK version. |
| `vm_prot_t` | Protection bits, CPU type, CPU subtype and thread type, as in `<mach/vm_prot.h>` and `<mach/machine.h>`. |
| `Windows_Dll_Characteristics` | The `dll_characteristics` field of the Windows-specific header. |
| `Windows_Subsystem_Type` | The `subsystem` field of the Windows-specific header. |

## Constants

| Name | Summary |
| --- | --- |
| `BIND_TYPE_POINTER` | Bind opcodes. |
| `EXPORT_SYMBOL_FLAGS_KIND_MASK` | Export trie flags. |
| `MH_MAGIC` | Magic numbers, as read in the host byte order; the `CIGAM` forms are the byte-swapped files. |
| `MH_NOUNDEFS` | Header flag bits (the same values as `Mach_Header_Flags`). |
| `MH_OBJECT` | File types, for the `filetype` field. |
| `MS_DOS_MAGIC_PREFIX` | The DOS stub header that starts a PE image, and the two signatures. |
| `N_GSYM` | `n_type` bits and values (`<mach-o/nlist.h>`, `<mach-o/stab.h>`): the debugging (stab) entries, then the masks and kinds of ordinary symbols. |
| `NO_SECT` | Section numbers, library ordinals and `n_desc` bits. |
| `PLATFORM_UNKNOWN` | Platforms and the tools that built the file, for `build_version_command`. |
| `REBASE_TYPE_POINTER` | Rebase opcodes. |
| `SEG_PAGEZERO` | Conventional segment and section names. |

The docs site also lists 235 declarations that have no description.

---

Generated from [`stdlib/executable_formats/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/executable_formats/module.jai) and its doc comments. Fix the source, not this page.
