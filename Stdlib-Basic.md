# Basic

> **API reference:** [Basic on the docs site](https://jacket.matteopolak.com/api/Basic) has every declaration with its signature, examples and source link.

The everyday toolbox: printing, strings and string builders, dynamic arrays, allocation and temporary storage,
`assert`, logging, time, and a few reflection helpers.

- Print with `print`, build text with `tprint` (temporary storage) or `sprint` (allocated), and write by hand with a
  `String_Builder`.
- Grow arrays with `array_add`; allocate with `New`, `NewArray` and `alloc`; scratch memory comes from `temp`.
- Time is an `Apollo_Time`; `current_time_monotonic` is the clock for timing.

```jai
numbers: [..] int;
defer array_free(numbers);
for 1..3 array_add(*numbers, it * it);
assert(tprint("%", numbers) == "[1, 4, 9]");
```

## Import

```jai
#import "Basic";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `MEMORY_DEBUGGER` | `false` | Tracks every allocation, so leaks can be reported. It also runs during compile-time execution, where it never connects to a viewer. Zero-byte ranges are not recorded. `Pool` and `Flat_Pool` are tracked like any other allocator: their reset and `fini` end every range they handed out, and a pool shows in leak reports as its blocks. |
| `ENABLE_ASSERT` | `true` | Compiles `assert` out when `false`. |
| `REPLACEMENT_INTERFACE` | `Memory_Debugger_Interface` | The memory debugger's implementation, to replace it with your own. |
| `VISUALIZE_MEMORY_DEBUGGER` | `true` | Lets the memory debugger draw its live view. It tries to connect to a separate viewer on Linux, macOS and Windows every half second; no viewer running is not an error, and tracking works either way. |
| `TEMP_ALLOCATOR_OVERWRITE_MEMORY` | `false` | Overwrites temporary storage when it is reset, to expose stale pointers. |
| `TEMP_ALLOCATOR_POISON_FREED_MEMORY` | `false` | Fills temporary storage with a recognizable byte (`0xda`) when it is freed. It has the same effect as `TEMP_ALLOCATOR_OVERWRITE_MEMORY`: either one turns the fill on. |

## Types

| Name | Summary |
| --- | --- |
| `Apollo_Time` | A point or span of time, stored as a 128-bit count of femtoseconds. |
| `Calendar_Time` | A time broken into year, month, day and time of day. |
| `FormatArray` | Print settings for one array: the separator and brackets, and how many elements to show before the output is cut with `...`. |
| `FormatFloat` | Print settings for one float. |
| `FormatInt` | Print settings for one integer: base, minimum digits, padding and digit separators. |
| `FormatStruct` | Print settings for one struct: the brackets, the separators, when to switch to the long form. |
| `Formatter` | The base of the `FormatInt`, `FormatFloat`, `FormatStruct` and `FormatArray` wrappers. |
| `Group_Info` | The leaks whose trace passes through one of `Leak_Report_Options.group_by_these_calls`. |
| `Leak_Report` | The leaks the memory debugger found, from `make_leak_report`. |
| `Leak_Report_Options` | What `make_leak_report` and `report_memory_leaks` count and how they print traces. |
| `Leak_Summary` | The leaked allocations made from one place: the same stack trace, after `Leak_Report_Options` trims it. |
| `Memory_Debugger` | The hooks the allocation calls go through when Basic's `MEMORY_DEBUGGER` parameter is on: Basic's own, or the `REPLACEMENT_INTERFACE` passed to Basic. |
| `Overflow_Page` | The header of an overflow page of temporary storage. |
| `Print_Style` | The defaults `print` uses when a value has no wrapper: one `FormatInt`, `FormatFloat`, `FormatStruct` and `FormatArray`, and how pointers are shown. |
| `Procedure_To_Elide` | Names a procedure in a stack trace, for the lists in `Leak_Report_Options`. |
| `S128` | A signed 128-bit integer as two 64-bit halves. |
| `String_Builder` | Builds a string from many pieces without copying it each time. |
| `Temporary_Storage_Paged_Alloc` | The layout of `context.temporary_storage` as Basic uses it: the first page is the storage the context starts with, and requests that do not fit go to overflow pages taken from `overflow_allocator`... |
| `Temporary_Storage_State` | A position in temporary storage, from `get_temporary_storage_mark`. |
| `Time_Zone` | Which clock `to_calendar` uses: `.UTC`, or `.LOCAL` for the computer's own time zone. |
| `U128` | An unsigned 128-bit integer as two 64-bit halves. |

## Constants

| Name | Summary |
| --- | --- |
| `__temporary_allocator` | The older name of `temp`. |
| `APOLLO_TIME_FOR_JAN_1_1970` | The `Apollo_Time` of 1970-01-01 00:00 UTC, the zero of the Unix clock. |
| `APOLLO_TIME_INVALID` | The `Apollo_Time` that functions return when they fail. |
| `get_time` | The older name of `seconds_since_init`. |
| `S128_ERROR` | What a failed `S128` operation returns, such as a division by zero: every bit set, which is -1. |
| `SET_STORAGE_MARK_STAMP` | The byte freed temporary storage is filled with by `set_temporary_storage_mark` when Basic's `TEMP_ALLOCATOR_OVERWRITE_MEMORY` or... |
| `STRING_BUILDER_BUFFER_SIZE` | The bytes of text a `String_Builder`'s own buffer holds: `STRING_BUILDER_BYTES` less the buffer's header. |
| `Swap` | The older name of `swap`. |
| `temp` | The temporary allocator: a scratch heap that is never freed piece by piece. |
| `temporary_allocator` | Another name for `temp`. |

## Procedures

| Name | Summary |
| --- | --- |
| `_check_alloc` | Records `size` bytes at `memory` from `allocator` as live. |
| `_check_create_heap` | Records the heap `a` as live. |
| `_check_destroy_heap` | Records the heap `a` as gone. |
| `_check_free` | Records the allocation at `memory` as freed. |
| `_check_realloc` | Records that the allocation of `old_size` bytes at `old_memory` moved to `new_memory`, now `new_size` bytes. |
| `add_allocation_to_table` | Records a new allocation with the memory debugger. |
| `advance` | Removes the first `amount` bytes (one by default) from the string `s` points to. |
| `advance_through_ensured_space` | Counts the first `bytes` of the space from `ensure_contiguous_space` as written. |
| `align_forward` | Rounds `orig_size` up to a multiple of `alignment`. |
| `alloc` | Allocates `size` bytes with `allocator`, the context allocator by default, and returns a pointer to them. |
| `alloc_string` | A string of `count` bytes in newly allocated memory, with `allocator`, the context allocator by default. |
| `allocations_before_this_call_will_not_be_considered_leaks` | Makes every allocation made so far exempt from leak reports, so a report lists only what leaked after this call. |
| `append` | Appends `length` bytes at `s` to `builder`. |
| `append_and_steal_buffers` | Appends everything in `steal_from` to `builder` and leaves `steal_from` empty. |
| `append_by_pointer` | Appends the raw bytes of the value `pointer` points to, as they sit in memory. |
| `append_indentation` | Appends the spaces for the current nesting depth of a struct printed with `format`. |
| `append_struct_info` | Prints the struct at `base_pointer`, of type `info`, to `builder` as `print` does. |
| `array_add` | Appends an element to a dynamic array and returns a pointer to it. |
| `array_add_if_unique` | Appends `item` unless the array already holds an equal element. |
| `array_copy` | A new array holding a copy of the elements, in memory from `context.allocator`. |
| `array_find` | Searches for `item`; returns whether it was found and the index of its first occurrence, or `-1`. |
| `array_free` | Frees the storage of an array. |
| `array_insert_at` | Inserts `item` so that it ends up at `index`, shifting the elements from there on up by one. |
| `array_ordered_remove_by_index` | Removes the element at `index` and shifts the later ones down, keeping their order. |
| `array_ordered_remove_by_value` | Removes the first element equal to `item` (by `==`), keeping the order of the rest. |
| `array_reserve` | Makes room for at least `desired_items` elements without changing the count. |
| `array_reset` | Frees the storage of an array (as `array_free` does) and sets the array to empty, so it can be reused. |
| `array_reset_keeping_memory` | Empties the array but keeps its storage, so refilling it up to the old capacity allocates nothing. |
| `array_resize` | Sets the count of an array to `new_count`, growing the storage if needed. |
| `array_unordered_remove_by_index` | Removes the element at `index` by moving the last element into its place, in constant time. |
| `array_unordered_remove_by_value` | Removes every element equal to `item`, each by moving the last element into its place; returns how many were removed. |
| `array_view` | A view of the elements of `array` from `index` on, or of `count` of them from `index`. |
| `assert` | Stops the program with a message when `arg` is false. |
| `assert_helper` | Calls `context.assertion_failed` with the formatted `message` and returns what it returns. |
| `auto_release_temp` | Rewinds temporary storage to where it is now when the enclosing scope ends. |
| `builder_string_length` | The number of bytes in `builder`. |
| `builder_to_string` | The text in `builder` as a new string, allocated with `allocator`, the context allocator by default (not the builder's). |
| `calendar_to_apollo` | The `Apollo_Time` for a `Calendar_Time`; the reverse of `to_calendar`. |
| `calendar_to_iso_string` | Spells `ct` in ISO 8601 form such as `1970-01-01T00:00:00.000Z`, in temporary storage. |
| `calendar_to_string` | Spells `ct` as text such as `1 January 1970, 00:00:00`, in temporary storage. |
| `clamp` | `x` limited to the range from `a` to `b`. |
| `clamp_to_another_integer_type` | Converts `value` to `TargetType`, using the nearest value that fits when it is out of range, where a plain cast would wrap. |
| `compare_apollo_times` | Returns -1, 0 or 1 when `a` is before, equal to or after `b`. |
| `consume_u8_and_length` | Copies the first `length` bytes of `input` to `s` and removes them from `input`. |
| `ConvertFromApollo` | Divides `t` by `divisor` femtoseconds. |
| `ConvertToApollo` | Scales `m` by `FACTOR` femtoseconds. |
| `copy_string` | A copy of `s` in newly allocated memory, with the context allocator. |
| `copy_temporary_string` | A copy of `s` in temporary storage. |
| `create_heap` | Asks the allocator `a` for a new, separate heap and returns an allocator for it. |
| `current_time_consensus` | The current wall-clock time. |
| `current_time_monotonic` | A clock that only moves forward and is not affected by the user changing the date. |
| `deinit` | Frees what `make_leak_report` allocated for `report` and clears it. |
| `destroy_heap` | Frees the heap `b` from `create_heap` and everything allocated from it. |
| `eat_spaces` | `_s` without its leading white space. |
| `ensure_contiguous_space` | Returns a pointer to `bytes` of free space at the end of `builder`, or null if the builder failed. |
| `ensure_contiguous_space_and_return_available_range` | Makes sure `builder` has at least `minimum_bytes` of free space in one piece and returns all of it as a slice. |
| `enum_highest_value` | The highest member value of the enum `t`. |
| `enum_names` | The names of the members of the enum `T`, in declaration order. |
| `enum_range` | The lowest and highest member value of the enum `t`. |
| `enum_range_given_info` | Like `enum_range`, for an enum whose `Type_Info_Enum` you already hold. |
| `enum_values_as_enum` | The members of the enum `T`, in declaration order. |
| `enum_values_as_s64` | The values of the members of the enum `T`, in declaration order, as `s64`. |
| `exit` | Ends the program now with `status` as its exit code. |
| `expand` | Adds a new buffer to the end of `builder`, of its buffer size, and makes it current. |
| `filetime_to_apollo` | Converts a Windows `FILETIME` (100 ns ticks since 1601) to an `Apollo_Time`. |
| `formatFloat` | Wraps a float for `print` so it comes out with a chosen width, number of decimals or notation. |
| `formatInt` | Wraps an integer for `print` so it comes out in another base, padded, or grouped. |
| `formatStruct` | Wraps a struct for `print` with its own layout instead of the default one. |
| `free` | Gives `memory` back to the context allocator. |
| `free_buffers` | Frees the memory `builder` took from its allocator and puts it back in its empty state, clearing a failure too. |
| `get_base_buffer` | The first buffer of `builder`, the one stored inside it. |
| `get_buffer_data` | The first byte of `buffer`'s text, which follows its header. |
| `get_capabilities` | What the allocator `b` can do (its `Allocator_Caps`) and its name. |
| `get_command_line_arguments` | The program's command-line arguments, starting with its own path. |
| `get_current_buffer` | The buffer `builder` appends to now, the last of its chain. |
| `get_field` | Finds the member called `name` in a struct, looking through `using` members too. |
| `get_integer_range` | The lowest and highest value of the integer type `T`. |
| `get_s64_from_void_pointer` | Reads a signed integer of `size_in_bytes` (1, 2, 4 or 8) from `pointer`, sign-extended. |
| `get_stack_trace_strings` | The frames of a stack trace (the current one by default) as strings, innermost first, in a dynamic array. |
| `get_temporary_storage_mark` | The current position in temporary storage. |
| `get_u64_from_void_pointer` | Reads an unsigned integer of `size_in_bytes` (1, 2, 4 or 8) from `pointer`. |
| `get_working_directory` | The current working directory of the program, as an absolute path in a new string from `context.allocator` that the caller frees. |
| `init_string_builder` | Prepares `builder` for use. |
| `Initialize` | Sets the value `memory` points to back to the default for its type. |
| `is_alnum` | Whether `c` is an ASCII letter or digit, or an underscore: whether it can appear in an identifier. |
| `is_alpha` | Whether `c` is an ASCII letter. |
| `is_digit` | Whether `c` is an ASCII digit, `0` to `9`. |
| `is_integer_type` | Tells whether `T` is an integer type, and if so whether it is signed and how many bits wide. |
| `is_print` | Whether `c` is a printable ASCII character, from the space to `~`. |
| `is_space` | Whether `c` is white space: a space, tab, line feed, vertical tab, form feed or carriage return. |
| `isFormatter` | The member of the struct `info` that is a `Formatter` included with `#as using`, or null. |
| `IsScalar` | Whether `T` is a number, pointer or enum, the types `min`, `max` and `clamp` accept. |
| `log` | Formats a message like `print` and hands it to `context.logger`. |
| `log_error` | Like `log`, with the `.ERROR` flag added. |
| `log_leak_report` | Logs each summary of `report` with its trace, then the totals, through `context.logger`. |
| `log_stack_trace` | Sends each frame of a stack trace (the current one by default) to the logger, one message per frame. |
| `make_leak_report` | Finds the live allocations nothing reachable points to and groups them by where they were made. |
| `Max` | The larger of `a` and `b`. |
| `max` | The larger of `a` and `b`. |
| `maybe_add_string` | Sends `s` to the memory viewer's table of names, if it is not there yet. |
| `maybe_grow` | Makes room for one more element in `array` when it is full, doubling its capacity (at least 8). |
| `memory_visualizer_per_frame_update` | Sends this frame's allocation counts to the memory viewer. |
| `microseconds_to_apollo` | An `Apollo_Time` of `m` microseconds. |
| `milliseconds_to_apollo` | An `Apollo_Time` of `m` milliseconds. |
| `Min` | The smaller of `a` and `b`. |
| `min` | The smaller of `a` and `b`. |
| `multiply_64bits_with_overflow` | Multiplies two 64-bit numbers without losing the top half: the 128-bit product comes back as `high` and `low`. |
| `my_is_digit` | Whether `c` is an ASCII digit, `0` to `9`. |
| `nanoseconds_to_apollo` | An `Apollo_Time` of `m` nanoseconds. |
| `New` | Allocates a `T` with `context.allocator` and returns a pointer to it. |
| `NewArray` | Allocates `count` elements of `T` with `allocator`, the context allocator by default. |
| `operator!` | Returns whether `a` is zero, as `if !t` asks of an `Apollo_Time` that was never set. |
| `operator*` | Multiplies `a` by `b`. |
| `operator+` | Adds `a` and `b`. |
| `operator-` | Subtracts `b` from `a`. |
| `operator/` | Divides `a` by `b`, rounding the quotient toward zero. |
| `operator<` | Returns whether `a` is less than `b`, comparing as signed values. |
| `operator<<` | Shifts `a` left by `count` bits. |
| `operator<=` | Returns whether `a` is less than or equal to `b`, comparing as signed values. |
| `operator==` | Returns whether `a` and `b` are the same 128-bit value. |
| `operator>` | Returns whether `a` is greater than `b`, comparing as signed values. |
| `operator>=` | Returns whether `a` is greater than or equal to `b`, comparing as signed values. |
| `operator>>` | Shifts `a` right by `count` bits, filling with zeros. |
| `pack_stack_trace` | Copies the current stack trace into a slice that stays valid after the call returns. |
| `parse_number` | Reads the decimal digits of `s` from `cursor` and returns the index after them and their value. |
| `peek` | The last element of the array, without removing it. |
| `peek_pointer` | A pointer to the last element, which stays valid until the array is changed. |
| `pop` | Removes the last element and returns it. |
| `Preamble` | The start of an allocator call when Basic's `MEMORY_DEBUGGER` parameter is on: it starts the memory debugger unless the call is from the debugger itself, for temporary storage, or in compile-time... |
| `print` | Writes the formatted text to standard output, or standard error when requested. |
| `print_array` | Prints the array in `any`, of type `info_array`, to `builder` with `format`, as `print` does. |
| `print_bytes` | Prints `length` bytes at `a` in hex, each written with `format_string`, then a newline. |
| `print_character` | Writes the byte `_c` to standard output. |
| `print_float` | Appends the float in `format` to `builder`, as `print` does with a `FormatFloat`. |
| `print_integer` | Appends the integer in `format` to `builder`, as `print` does with a `FormatInt`. |
| `print_item_to_builder` | Appends one value to `builder` the way `print` writes a `%`. |
| `print_sequence_to_builder` | Appends each of `args` to `builder` with nothing between them, written the way values print inside an array, so strings come out in quotes. |
| `print_stack_trace` | Prints each frame of the trace at `node` on its own line, after `prefix`, to standard error unless `to_standard_error` is `false`. |
| `print_to_builder` | Appends text to `builder` as `format_string` describes, and returns whether it worked. |
| `print_type_to_builder` | Appends the name of `info` to `builder`, as `type_to_string` writes it. |
| `print_u64_base_n` | Appends `v` in `format.base` (2 to 64), padded to `format.minimum_digits` (at most 64) and with the format's digit separators; `format.value` is not read. |
| `push_allocator` | Makes `allocator` the `context.allocator` until the end of the enclosing scope, then puts the old one back. |
| `realloc` | Resizes a block from `alloc` to `size` bytes and returns the block, which may have moved. |
| `remember_allocators` | Sets `data.allocator` to the context allocator, or the default allocator when the context has none, so later growth and frees use it. |
| `report_memory_leaks` | Makes a leak report, logs it and frees it: `make_leak_report`, then `log_leak_report`. |
| `reset` | Empties `builder` and frees its extra buffers so it can be used again. |
| `reset_temporary_storage` | Frees everything in the temporary storage `_ts`: its overflow pages are released and its first page is empty again. |
| `resizable` | A dynamic array that takes over the memory of `a`: same data, count and capacity, no copy. |
| `seconds_since_init` | Seconds since the first call to this procedure, from the monotonic clock. |
| `seconds_to_apollo` | An `Apollo_Time` of `m` seconds. |
| `set_initial_data` | Points the temporary storage `ts` at `size` bytes of memory at `data` and empties it. |
| `set_temporary_storage_mark` | Rewinds temporary storage to `state`, a value from `get_temporary_storage_mark`. |
| `set_working_directory` | Makes `s` the working directory of the whole program, for every thread, and returns whether it worked. |
| `signed_divide_with_remainder` | Divides `dividend` by `divisor`, rounding the quotient toward zero. |
| `simple_memcpy` | Appends the bytes of `x`, by value. |
| `sleep_milliseconds` | Pauses the calling thread for at least `milliseconds`. |
| `sprint` | The text `format_string` makes with `args`, in a new string. |
| `stb_print_float` | `print_float`, returning the number of bytes it appended. |
| `string_to_float` | Like `string_to_float64`, but the value is rounded to a `float`. |
| `string_to_float64` | Reads a number into a `float64` from the start of `_s`: leading white space, an optional sign, then a decimal number with an optional fraction and exponent (`-1.5e3`), a hexadecimal one (`0x1.8p1`)... |
| `string_to_float64_new` | Like `string_to_float64`, with the success flag first. |
| `string_to_int` | Reads a whole number of type `T` (`int` by default) in the given `base` (2 to 36) from the start of `t`. |
| `swap` | Exchanges the values `a` and `b` point to. |
| `talloc` | Allocates `size` bytes in temporary storage. |
| `talloc_string` | A string of `count` bytes in temporary storage. |
| `temp_c_string` | A copy of `s` in temporary storage followed by a zero byte, for passing to C. |
| `temporary_alloc` | Another name for `talloc`. |
| `temporary_allocator_proc` | The allocator procedure behind `temp`. |
| `this_allocation_does_not_propagate_leak_ownership` | Keeps the allocation at `memory` in leak reports but stops the report from following its pointers, so what it points to is judged on its own instead of as its child. |
| `this_allocation_is_not_a_leak` | Leaves the live allocation at `memory` out of leak reports, along with what it points to. |
| `this_allocation_leaks_todo` | Leaves `memory` out of leak reports as `this_allocation_is_not_a_leak` does, for a leak that is known and not fixed yet, so a search finds the place later. |
| `timespec_to_apollo` | Converts a C `timespec` to an `Apollo_Time`. |
| `to_apollo` | An `Apollo_Time` of `seconds`, a `float64`. |
| `to_c_string` | A copy of `s` in newly allocated memory, followed by a zero byte, for passing to C. |
| `to_calendar` | Breaks `at` into year, month, day and time of day. |
| `to_filetime` | Converts an `Apollo_Time` to a Windows `FILETIME`, with `false` and a zero value when the time lies before 1601 or beyond what a `FILETIME` can hold. |
| `to_float64_seconds` | `input` as seconds in a `float64`. |
| `to_integer` | Reads a decimal `int` from the start of `s`, as `string_to_int` does. |
| `to_lower` | The lower case letter for an ASCII capital `c`; any other byte is returned as it is. |
| `to_microseconds` | `t` in whole microseconds, truncated toward zero; see `to_seconds` for the success flag. |
| `to_milliseconds` | `t` in whole milliseconds; see `to_seconds` for the rounding and the success flag. |
| `to_nanoseconds` | `t` in whole nanoseconds, truncated toward zero; see `to_seconds` for the success flag. |
| `to_s128` | Widens any integer to an `S128`, with sign extension. |
| `to_seconds` | `t` in whole seconds. |
| `to_string` | A string that views `length` bytes at `s`, without copying them. |
| `to_u128` | Widens an unsigned integer (`u8` to `u64`) to a `U128`. |
| `to_upper` | The capital for an ASCII lower case letter `c`; any other byte is returned as it is, so non-ASCII text is not changed. |
| `tprint` | Like `sprint`, but the string is in temporary storage. |
| `type_to_string` | The name of a type as source code spells it, in temporary storage. |
| `vis_init` | Connects to the memory viewer. |
| `vis_update` | Sends the memory viewer a snapshot of live allocations now. |
| `vis_update_if_it_has_been_long_enough` | Sends the memory viewer a snapshot when the update interval has passed since the last one. |
| `write_builder` | Writes the text in `builder` to standard output, or standard error with `to_standard_error`, and returns the byte count. |

---

Generated from [`stdlib/Basic/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Basic/module.jai) and its doc comments.
