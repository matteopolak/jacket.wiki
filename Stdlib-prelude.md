# prelude

> **API reference:** [prelude on the docs site](https://jacket.matteopolak.com/api/prelude) has every declaration with its signature, examples and source link.

What every program has without importing anything: allocators, source locations, logging,
type information and the compiler's intrinsics.

Every program imports this module; there is no `#import` line to write.

## Types

| Name | Summary |
| --- | --- |
| `Allocator` | A procedure and the state it works on. |
| `Allocator_Caps` | What an allocator reports for `Allocator_Mode.CAPS`. |
| `Allocator_Mode` | What an `Allocator` procedure is asked to do. |
| `Allocator_Proc` | The procedure behind an `Allocator`. |
| `Any_Struct` | The layout of an `Any`: the value's type and a pointer to it. |
| `Architecture` | The CPU family `CPU_Tag` cannot name: every CPU it lacks is `.CUSTOM`. |
| `Array_View_64` | The layout of any `[] T` with the element type erased, for code that handles array views of every type through one pointer cast. |
| `CPU_Tag` | The CPU family a program is built for. |
| `Enum_Type_Flags` | Flags of an enum type. |
| `For_Flags` | How a `for` loop calls a `for_expansion` macro: `for *` sets `.POINTER` and `for <` sets `.REVERSE`. |
| `Log_Flags` | Flags on a log message, in `Log_Info.common_flags`. |
| `Log_Info` | What a `Logger` gets with each message. |
| `Log_Level` | How much a logger should print. |
| `Log_Section` | A named group of log messages, so a logger can filter or label them. |
| `Logger` | The procedure in `context.logger`. |
| `Name_Mapper` | A procedure that takes a list of names. |
| `Newstring` | The layout of a `string`: a byte count and a pointer to the bytes. |
| `Operating_System_Tag` | The operating system a program is built for. |
| `Procedure_Flags` | Properties of a procedure type or of a procedure's declaration. |
| `Procedure_With_Data` | A procedure pointer and the state to call it with, both untyped. |
| `Resizable_Array` | The layout of any `[..] T` with the element type erased. |
| `Source_Code_Location` | A point in a source file, as `#location` and `#caller_location` give it. |
| `Source_Code_Range` | A span of a source file, from the start line and character to the end ones. |
| `Stack_Trace_Node` | One call on the stack, newest first: `context.stack_trace` is the innermost call and `next` is its caller. |
| `Stack_Trace_Procedure_Info` | A procedure that can appear in a stack trace. |
| `Struct_Nontextual_Flags` | Properties of a struct the compiler works out. |
| `Struct_Status_Flags` | Flags of a struct type. |
| `Struct_Textual_Flags` | Properties of a struct set by its declaration. |
| `Type_Info` | The header of every type record. |
| `Type_Info_Array` | An array type: `[N] T`, `[] T` or `[..] T`. |
| `Type_Info_Enum` | An enum type. |
| `Type_Info_Float` | Type information for a floating-point type. |
| `Type_Info_Integer` | An integer type; `signed` is false for `u8` and the other unsigned types. |
| `Type_Info_Pointer` | A pointer type. |
| `Type_Info_Procedure` | A procedure type. |
| `Type_Info_String` | Type information for the `string` type. |
| `Type_Info_Struct` | A struct or union type. |
| `Type_Info_Struct_Member` | One field, or one constant, of a struct. |
| `Type_Info_Tag` | Which kind of type a `Type_Info` describes, and so which record follows the header. |
| `Type_Info_Tagged_Union_Binding` | Selects a member of a tagged union: the member at `member_index` is the one in use when the tag equals `constant_value`. |
| `Type_Info_Variant` | A type made with `#type,distinct` or `#type,isa`. |
| `Workspace` | Identifies one compilation workspace in a metaprogram. |

## Constants

| Name | Summary |
| --- | --- |
| `FIRST_ADD_CONTEXT` | The first member added to the context: the `Context_Base` every context starts with. |

## Procedures

| Name | Summary |
| --- | --- |
| `atomic_exchange` | Atomically writes `new` to `pointer.*` and returns the value it replaced. |
| `atomic_load` | Atomically reads `pointer.*`. |
| `atomic_store` | Atomically writes `new` to `pointer.*`. |
| `compare_and_swap` | Atomically replaces `pointer.*` with `new` if it equals `old`. |
| `get_current_workspace` | Returns the workspace the calling code is being compiled in. |
| `memcmp` | Compares `count` bytes of `a` and `b`: negative, 0 or positive as `a` sorts before, equal to or after `b`. |
| `memcpy` | Copies `count` bytes from `source` to `dest`. |
| `memset` | Sets `count` bytes at `dest` to `value`. |

The docs site also lists 1 declaration that has no description.

---

Generated from [`stdlib/prelude/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/prelude/module.jai) and its doc comments. Fix the source, not this page.
