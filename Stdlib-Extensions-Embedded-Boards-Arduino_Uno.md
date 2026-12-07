# Extensions/Embedded/Boards/Arduino_Uno

> **API reference:** [Extensions/Embedded/Boards/Arduino_Uno on the docs site](https://jacket.matteopolak.com/api/Extensions/Embedded/Boards/Arduino_Uno) has every declaration with its signature, examples and source link.

The Arduino Uno: an ATmega328P (8-bit AVR, 2-byte pointers) as QEMU models it
(`qemu-system-avr -M uno`): 32 KiB of flash that holds code and the initial values of data, and
2 KiB of RAM at data address 0x100. The console is USART0 (QEMU's first serial port), so a run
ends when the program stops printing: the emulator has no exit call.

AVR keeps code and data in separate address spaces. Constants cannot be read from flash by an
ordinary load, so the linker script puts `.rodata` in RAM beside `.data` and the reset code
copies both from flash, as avr-libc does.

```jai,ignore
// app.jai: builds only for the board (`OS == .NONE`).
#import "Basic";
Board :: #import "Extensions/Embedded/Boards/Arduino_Uno";

main :: () {
    print("hello\n");
}

#program_export "jai_start"
reset :: () #c_call #no_context {
    Board.start(main);
}
```

```sh
jaic app.jai +Extensions/Embedded/Boards/Arduino_Uno
qemu-system-avr -M uno -bios app.elf -nographic -serial stdio -monitor none
```

## Import

```jai
#import "Extensions/Embedded/Boards/Arduino_Uno";
```

## Types

| Name | Summary |
| --- | --- |
| `Program` | The procedure a board's start function runs: the program's `main`. |

## Constants

| Name | Summary |
| --- | --- |
| `memory_map` | Data memory starts at 0x100 (the registers and I/O come first); the linker places it at 0x800100, the address avr-ld and LLVM use for RAM so it never overlaps flash. |
| `runner` | The command that runs a built program in the emulator. |
| `triple` | The target triple, and the command `jacket test --target` and `jacket run --target` use to run a program on this board. |

## Procedures

| Name | Summary |
| --- | --- |
| `configure` | Makes the workspace build a freestanding ATmega328P program for this board. |
| `get_plugin` | `jaic app.jai +Extensions/Embedded/Boards/Arduino_Uno` builds the program for this board without a metaprogram of its own: the plugin runs `configure` on the workspace. |
| `start` | Runs `program` as the machine starts it: sets up the runtime, sends output and panics to USART0 (9600 baud for the Uno's 16 MHz clock), runs the program, and halts. |

---

Generated from [`stdlib/Extensions/Embedded/Boards/Arduino_Uno/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Embedded/Boards/Arduino_Uno/module.jai) and its doc comments. Fix the source, not this page.
