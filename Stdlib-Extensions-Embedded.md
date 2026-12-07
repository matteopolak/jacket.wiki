# Extensions/Embedded

> **API reference:** [Extensions/Embedded on the docs site](https://jacket.matteopolak.com/api/Extensions/Embedded) has every declaration with its signature, examples and source link.

Freestanding programs: no operating system, no libc, no heap unless a board provides one
(`OS == .NONE`). The runtime is yours to start (`init_runtime`), and the board's console and
failure behaviour are hooks you set.

```jai,ignore
#import "Basic";
#import "Extensions/Embedded";

reset :: () #c_call #no_context {
    init_runtime(); // .data, .bss, the static Context
    set_console_hook(uart_write);
    push_context static_context().* {
        main();
    }
}
```

Only what runs on the target is declared when `OS == .NONE`; the memory map, linker script and
output-format procedures run in the metaprogram, on the host.

## Import

```jai
#import "Extensions/Embedded";
```

## Types

| Name | Summary |
| --- | --- |
| `Board_Plugin` | The metaprogram plugin every board offers (`jaic app.jai +Extensions/Embedded/Boards/<Board>`): it configures the workspace for the board and links it by the board's memory map. |
| `Console_Hook` | Receives everything `write_string` and `print` write, and the detail of failed checks. |
| `Exit_Hook` | Ends the run with a status: a debugger or an emulator reads it (semihosting's exit call). |
| `Heap` | An allocator over the RAM between `.bss` and the stack (`__heap_start` to `__heap_end`, which `link_for` defines). |
| `Memory_Map` | Where the program lives. |
| `Output_Formats` | The formats `write_binary` writes; combine them with `\|`. |
| `Panic_Hook` | Called when the program cannot continue: a failed assert or check, or an allocation through the default allocator, which has no heap. |
| `Program` | The procedure a board's start function runs: the program's `main`. |
| `Region` | A span of the address space. |
| `Segment` | Bytes the program places at an address. |

## Constants

| Name | Summary |
| --- | --- |
| `avr_code` | The start-up assembly for AVR. |
| `cortex_m_code` | The start-up assembly for Cortex-M: the vector table and the reset code that starts the program. |
| `hex_digits` | The upper-case hexadecimal digits. |
| `UBRR0H` | The address of the high byte of the USART0 baud rate register. |
| `UBRR0L` | The address of the low byte of the USART0 baud rate register. |
| `UCSR0A` | The ATmega328P's USART0 registers, in data space. |
| `UCSR0B` | The address of USART0 control and status register B. |
| `UCSR0C` | The address of USART0 control and status register C. |
| `UDR0` | The address of the USART0 data register. |
| `UF2_BLOCK` | The size in bytes of a UF2 block. |
| `UF2_PAYLOAD` | How many data bytes a UF2 block holds. |

## Procedures

| Name | Summary |
| --- | --- |
| `append_hex` | Appends `value` as `digits` upper-case hex digits, leading zeros kept. |
| `append_hex_record` | One Intel HEX record: its length, address, type and data, then the checksum that makes the bytes sum to zero. |
| `arguments` | The command line the board started the program with, the program's name first, as a hosted `get_command_line_arguments` gives it. |
| `avr_abort` | The C `abort` the compiled runtime's failure paths call: the core stops in a loop. |
| `binary_image` | The bytes from the lowest address of `segments` to the end of the highest, gaps zero. |
| `board_plugin` | The plugin of the board `board`, which `configure`s a workspace for itself, lays it out by `map` and has a `start` that runs a program. |
| `data_memory_barrier` | Orders memory accesses made before and after it (`dmb sy`). |
| `data_memory_instruction` | Runs `dmb` with the option `domain`; 15 is the whole system (`sy`). |
| `data_sync_barrier` | Waits until every earlier memory access has completed (`dsb sy`). |
| `data_sync_instruction` | Runs `dsb` with the option `domain`; 15 is the whole system (`sy`). |
| `describe_context` | Fills the static context's `context_info` with the type information of `Context`, which `Remap_Context` and code that reads the context by reflection need. |
| `elf_segments` | The loadable segments of a little-endian ELF32 or ELF64 file, and its entry address. |
| `exit` | Ends the run with `status` through the exit hook. |
| `exit_semihosted` | Ends the run with `status`. |
| `heap_allocator` | An `Allocator` over `heap`. |
| `hint_instruction` | Runs the hint instruction `number`, the immediate of `hint #number`: 2 is `wfe`, 4 is `sev`, and `wfi` is 5 on ARM64 and 3 on 32-bit ARM. |
| `init_runtime` | Starts the runtime: copies `.data` from its load address, zeroes `.bss`, and sets up the static `Context` (see `static_context`) with `TEMPORARY_STORAGE_SIZE` bytes of temporary storage. |
| `instruction_barrier` | Discards instructions fetched before it, so a change to system state applies (`isb`). |
| `instruction_sync_instruction` | Runs `isb` with the option `domain`; 15 is the whole system (`sy`). |
| `intel_hex` | Intel HEX for `segments`, with an extended linear address record whenever the upper 16 address bits change and a start address record for `entry`. |
| `link_for` | Writes the linker script for `map` and adds it to `options`' link line (`-T`), for a workspace whose `os_target` is `.NONE`. |
| `linker_script` | The linker script for `map`. |
| `make_heap` | A heap over the whole region the linker script reserves. |
| `multiply_32` | 32-bit multiply. |
| `put_le` | Writes `value` as 4 little-endian bytes at `offset` in `bytes`. |
| `read_le` | The `size`-byte little-endian integer at `offset` in `bytes`. |
| `send_event` | Raises the event `wait_for_event` waits for (`sev`). |
| `serial_exit` | Ends the run: the emulator has no exit call, so the core stops in a loop. |
| `serial_init` | Turns the transmitter on at `ubrr` (the baud-rate divisor: `F_CPU / (16 * baud) - 1`, 103 for 9600 baud at 16 MHz), 8 data bits, no parity, 1 stop bit. |
| `serial_write` | Sends `text` through USART0, waiting for the data register to empty before each byte. |
| `set_arguments` | Sets what `arguments` returns. |
| `set_console_hook` | Sends output to `hook` (a UART, semihosting, or nothing). |
| `set_exit_hook` | Ends the run through `hook` (see `Exit_Hook`). |
| `set_panic_hook` | Calls `hook` when the program cannot continue (see `Panic_Hook`). |
| `start_semihosted` | Runs `program` as the machine starts it: sets up the runtime, sends output and panics to the semihosting console, runs the program, and exits with status 0. |
| `start_serial` | Runs `program` as the machine starts it: sets up the runtime, sends output and panics to USART0, runs the program and halts. |
| `static_context` | The context `init_runtime` set up: `push_context static_context().* { ... }`. |
| `uf2_image` | UF2 blocks of 256 bytes each for `segments`, flagged with `family` when it is not 0. |
| `volatile_load` | Reads `pointer.*` exactly once, in program order with the other volatile accesses: for device registers, where the read itself has an effect. |
| `volatile_store` | Writes `value` to `pointer.*` exactly once, in program order with the other volatile accesses. |
| `wait_for_event` | Sleeps the core until an event, which `send_event` on any core also raises (`wfe`). |
| `wait_for_interrupt` | Sleeps the core until an interrupt (`wfi`). |
| `write_binary` | Writes `base.bin`, `base.hex` and `base.uf2` as `formats` asks, from the loadable segments of the ELF file `elf_path`, at their load addresses (`p_paddr`). |

---

Generated from [`stdlib/Extensions/Embedded/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Embedded/module.jai) and its doc comments. Fix the source, not this page.
