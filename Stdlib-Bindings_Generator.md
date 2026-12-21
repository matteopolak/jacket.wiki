# Bindings_Generator

> **API reference:** [Bindings_Generator on the docs site](https://jacket.matteopolak.com/api/Bindings_Generator) has every declaration with its signature, examples and source link.

Generates Jai declarations for C and C++ headers, parsed with libclang.

Fill a `Generate_Bindings_Options` with the headers in `source_files`, the include paths and the
libraries to bind against, then call `generate_bindings`: one overload returns the text in a
`String_Builder`, the other writes it to a file. Both return false when generation fails.
`generate_bridge` writes C-linkage C++ adapter source for the bound functions instead; compiling
and linking it is up to the caller.

```jai,only(linux, macos, windows) no_run
options: Generate_Bindings_Options;
array_add(*options.source_files, "mylib.h");
array_add(*options.libraries, .{ filename = "mylib" });
if !generate_bindings(options, "mylib.jai") exit(1);
```

`Bindings_Generator` hands one target triple to clang, and clang decides everything about it.

#### Choosing the triple

- Put `-target <triple>` or `--target=<triple>` in `Generate_Bindings_Options.extra_clang_arguments`. The last one wins, as in clang.
- Otherwise the generator derives a default from `options.os` and `options.cpu`. `internal/target-triple` holds that table and nothing else does; it names x64 and arm64 on Windows, Linux, macOS, iOS and Android. Any other combination needs an explicit triple, and the generator says so.
- The triple is always passed to clang, on every OS. Clang rejects a triple it does not know; the generator reports that error instead of checking against a list of its own.

```jai,ignore
options: Generate_Bindings_Options;
array_add(*options.source_files, "lvgl.h");
array_add(*options.extra_clang_arguments, "--target=thumbv7em-none-eabihf");
array_add(*options.system_include_paths, "arm-none-eabi/include");
```
#### What clang supplies

The pointer width (2, 4 or 8 bytes), the Apple/Windows/Linux family, the Debian multiarch directory (`clang -print-multiarch`) and the layout of every record come from clang's view of the triple. `size_t` is `u32` for `i686-linux-gnu` and `u16` for `avr`.

Passing a triple does not find headers: set `system_include_paths` for a freestanding target, or let the generator ask the C compiler for the include search list of the triple. A list with paths of its own replaces that search list; add `GENERATOR_DEFAULT_SYSTEM_INCLUDE_PATH` to it to keep the compiler's directories at that place.

#### Changing it

- A new default OS/CPU pair goes in `default_target_triple` (`stdlib/internal/target-triple/module.jai`).
- Do not read `OS`, `CPU` or `size_of(*void)` to learn about the target; use `clang_getTranslationUnitTargetInfo` (`gm_pointer_size` in `stdlib/internal/developer-tools/generator-special-construction.jai`).
- The native vtable metadata (`generator-vtable-abi.jai`) is only produced for 8-byte pointers on Itanium and MSVC triples; other targets get no vtable metadata.

Tests: `stdlib/Bindings_Generator/tests/targets`.

`Bindings_Generator` emits C++ virtual dispatch tables for single-inheritance classes on 64-bit macOS, Linux and MSVC Windows (x86-64 or arm64). Each slot is a `#type (...) #cpp_method` function pointer, called like a C function with the instance pointer first.

#### How the table is built

`stdlib/internal/developer-tools/generator-record-metadata.jai` builds the table from libclang declarations. It starts from the base's slots, replaces overridden ones, and appends new methods in declaration order (MSVC groups new same-name overloads in reverse). The object points at the first callable slot, after the Itanium offset-to-top and RTTI entries. Omitted methods keep opaque pointer slots so later offsets stay right.

- `<Record>_VTable` lists only the slots its record adds, after `using vtable: <Base>_VTable;`, so an overriding method is the base's slot.
- A record holds its base as `#as using,except(vtable) <base>: Base;` with `#overlay (<base>) vtable: *Record_VTable;`, so a derived pointer converts to a base pointer and the base's wrappers accept it.
- If the record's own fields start inside the base's tail padding, the base cannot be embedded (`gm_can_embed_parent`); the record repeats the base's fields and gets its own copy of each inherited wrapper.
- Only added slots get wrappers (`<Record>_<method>`). `print_struct_vtable` writes the table, the wrappers and `vtable(obj)`.
- An ancestor the output leaves out, such as the `IUnknown` that a COM interface's header takes from `unknwn.h`, has no wrappers in the file, so every record below it gets that ancestor's wrappers under the ancestor's name: `IUnknown_Release(device)` works with only `d3d11` imported (`stdlib/Bindings_Generator/tests/generator-vtable-omitted-parent.jai`).

Supported signatures are scalars, pointers and small trivial records (alignment at most eight; `stdlib/internal/developer-tools/generator-vtable-abi.jai`). Refused: unions, bitfields, packed or polymorphic record values, records with a user-provided constructor, copy or move constructor or destructor, extended floats, variadic methods, multiple inheritance and virtual bases. Destructors keep two opaque slots on Itanium and one on MSVC and are never callable. A record-returning slot keeps its natural signature on every target. MSVC returns every class or struct from an instance method through a hidden pointer after `this`, on x64 and arm64, whatever its size or shape, and `#cpp_method` supplies that pointer itself.

What is verified:

- Generated text for a Windows target, on any host: `stdlib/Bindings_Generator/tests/generator-windows-vtable-slots.jai` (natural signatures, no hidden parameter, a constructor-bearing record refused).
- Runtime dispatch of 4, 8, 16 and 24 byte records and float and double HFAs, on the host running the checker. CI runs it in the `programs` leg of the `windows-native` job on each Windows CPU of the tier (`windows_native_matrix` in `tools/ci/ci_changes.py`).

The target triple and the module's `TARGET_OS` must agree.

#### Changing the generator

Change metadata construction and its tests together. Declarations come from the constructed table, and optional helpers call the same slots. Methods flagged `.VIRTUAL` get `virtual_`-prefixed foreign labels in `stdlib/internal/developer-tools/binding-declaration-emission.jai`. Add native C++ fixtures under `stdlib/Bindings_Generator/tests/driven/` that call the generated slots, not only check the text.

#### Running the checker

The checker uses `JAIC` (default: the release build in the cargo target directory, else the debug build), `DEVELOPER_TOOLS_LLVM_PREFIX` (else the LLVM that `toolkit.llvm` finds) and `JACKET_OUTPUT_DIR`. It needs libclang and the checkout's binding helpers (`tools/developer_checks/build_generator_platform.py`, `build_developer_bindings.py`). On Windows it builds an import archive with `llvm-readobj` and `llvm-dlltool`.

```text
python3 tools/developer_checks/check_developer_tools.py ManifestChecks.test_check_developer_vtables
```
It generates for Linux and Windows on every host and runs real C++/Jai dispatch on the host at O0, O2 and in the interpreter. Cross-target generation does not exercise the ABI, so run it on each target host too.

## Import

```jai
#import "Bindings_Generator";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `TARGET_OS` | `xx OS` | The operating system the generated bindings are for. |

## Types

| Name | Summary |
| --- | --- |
| `Arg_Print_Mode` | Which spelling of a function's arguments `Get_Function_Arguments_For_Printing_Func` is asked for. |
| `CType` | A C or C++ type. |
| `Declaration` | A declaration in the model: a variable, field, argument or enum value. |
| `Declaration_Flags` | Properties of a declaration. |
| `Declaration_Visit_Result` | Returned by a declaration visitor. |
| `Enum` | An enum. |
| `Function` | A function, method, constructor or destructor. |
| `Function_Type` | The signature of a function: its result, its arguments and how it is declared. |
| `Generate_Bindings_Options` | Describes the headers to bind and how the bindings are written. |
| `Library` | A library for the bindings to link against, as it is given in the options. |
| `Library_Info` | A library found by `os_load_library`. |
| `Literal` | A constant. |
| `Mimic_Spacing_Flags` | Which kinds of declaration keep the blank lines of the header between them. |
| `Namespace` | A C++ namespace. |
| `Number_Flags` | How wide a type is and how it counts as a number. |
| `Strip_Flags` | Declarations that are left out of the output. |
| `Struct` | A struct, union or class, or an Objective-C interface, protocol or category. |
| `Typedef` | A `typedef` or `using` alias. |

## Constants

| Name | Summary |
| --- | --- |
| `GENERATOR_DEFAULT_SYSTEM_INCLUDE_PATH` | Stands for the system include directories of the C compiler when it is added to `system_include_paths`. |

## Procedures

| Name | Summary |
| --- | --- |
| `change_return_type` | Sets the return type of `function_type` to `new_return_type`. |
| `change_return_type_to_enum` | Sets the return type of `function_type` to a type that refers to `_enum`. |
| `change_type_to_enum` | Sets the type of `decl` to a new type that refers to `_enum`. |
| `compute_enum_names` | Sets the output name of `_enum` and of each of its values that is not omitted. |
| `create_enum` | Builds the `Enum` for `cur`. |
| `create_literal` | Builds the literal expression for the expression cursor `cur`. |
| `create_type_of_enum` | Returns a new type that refers to `_enum`, with the size, alignment and number flags of its underlying type. |
| `ensure_local_libclang_exists` | Copies the libclang bundled with the generator into the working directory when it is missing there. |
| `find_underlying_type` | Returns `type` with typedefs resolved to the first non-typedef type, or null on a typedef cycle. |
| `generate_bindings` | Generates the Jai bindings for `options` and returns them in a `String_Builder`, and whether that worked. |
| `get_default_system_include_paths` | Returns the directories that the C compiler searches for system headers when it targets `os` and `cpu`. |
| `get_enum_value_name` | Returns the name of the enum value `name` of `_enum` with the configured prefixes removed. |
| `get_int_type` | Returns a new integer type of `size` bytes, signed or unsigned. |
| `get_libc_paths` | Returns the generic and the target-specific libc include directories for `os` and `cpu`, and whether they were found. |
| `get_type_name` | Returns the name of the typedef, enum, struct or other declaration that `type` refers to. |
| `print_declaration_to_builder` | Appends the Jai source for the declaration `_decl` to `builder`. |
| `print_enum` | Appends the Jai source for the enum `_enum` to `builder`, and counts it. |
| `print_type_to_builder` | Appends the Jai spelling of the type `ty` to `builder`, with names relative to `current_scope`. |
| `size_from_number_flags` | Returns the size in bytes that the size flag in `flags` stands for, or 0 when there is none. |
| `stripped_name` | Returns `name` without the first of the options' `strip_prefixes` that it starts with. |
| `to_string` | Returns `location` written as `file:line:column`, with the file name in lowercase. |
| `type_to_string` | Returns the Jai spelling of the type `ty`, with names relative to `current_scope`. |
| `visit_declarations` | Calls `visitor` for `decl` and every declaration below it, depth first, passing each its parent and `data`. |

The docs site also lists 4 declarations that have no description.

---

Generated from [`stdlib/Bindings_Generator/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Bindings_Generator/module.jai) and its doc comments.
