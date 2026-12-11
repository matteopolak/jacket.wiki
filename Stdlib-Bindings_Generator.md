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
| `Function_Like_Macro_Types` | The types of the function-like macro `name`: a parameter type or the result that is empty is the one the body gives. |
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
| `gm_takes_printf_format` | Whether `cur`, a variadic function whose type is `type`, has a printf format attribute naming its last fixed argument as the format, as `void Text(const char *fmt, ...) __attribute__((format(printf... |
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
