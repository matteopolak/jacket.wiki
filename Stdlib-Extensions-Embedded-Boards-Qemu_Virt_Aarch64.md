# Extensions/Embedded/Boards/Qemu_Virt_Aarch64

> **API reference:** [Extensions/Embedded/Boards/Qemu_Virt_Aarch64 on the docs site](https://jacket.matteopolak.com/api/Extensions/Embedded/Boards/Qemu_Virt_Aarch64) has every declaration with its signature, examples and source link.

QEMU's `virt` machine with an AArch64 core (`qemu-system-aarch64 -M virt`): 64 MiB of RAM at
0x4000_0000, and ARM semihosting for the console and the exit code, so it needs no device
drivers and a run's exit status is the program's.

```jai,ignore
// build.jai: the metaprogram, next to app.jai.
#import "Compiler";
Board :: #import "Extensions/Embedded/Boards/Qemu_Virt_Aarch64";
Embedded :: #import "Extensions/Embedded";

#run {
    w := compiler_create_workspace("app");
    options := get_build_options(w);
    Board.configure(*options);
    Embedded.link_for(*options, Board.memory_map);
    set_build_options(options, w);
    add_build_file("app.jai", w);
}
```

```jai,ignore
// app.jai: builds only for the board (`OS == .NONE`).
#import "Basic";
Board :: #import "Extensions/Embedded/Boards/Qemu_Virt_Aarch64";

main :: () {
    print("hello\n");
}

#program_export "jai_start"
reset :: () #c_call #no_context {
    Board.start(main);
}
```

Run the result with

```sh
qemu-system-aarch64 -M virt -cpu cortex-a53 -nographic -nic none \
    -semihosting-config enable=on,target=native -kernel app.elf
```

The console goes to QEMU's standard output and the process exits with the program's status (a
returning `main` is 0, a panic is 1).

## Import

```jai
#import "Extensions/Embedded/Boards/Qemu_Virt_Aarch64";
```

## Types

| Name | Summary |
| --- | --- |
| `Program` | The procedure a board's start function runs: the program's `main`. |

## Constants

| Name | Summary |
| --- | --- |
| `memory_map` | RAM is all there is: QEMU loads the ELF file's segments into it. |
| `reset_code` | The code the machine starts in: EL1 with no stack and floating point trapped. |
| `runner` | The command that runs a built program in the emulator. |
| `triple` | The target triple, and the command `jacket test --target` and `jacket run --target` use to run a program on this board. |

## Procedures

| Name | Summary |
| --- | --- |
| `configure` | Makes the workspace build a freestanding AArch64 program for this board. |
| `get_plugin` | `jaic app.jai +Extensions/Embedded/Boards/Qemu_Virt_Aarch64` builds the program for this board without a metaprogram of its own: the plugin runs `configure` on the workspace. |
| `start` | Runs `program` as the machine starts it: sets up the runtime, sends output and panics to the semihosting console, runs the program, and exits with status 0. |

---

Generated from [`stdlib/Extensions/Embedded/Boards/Qemu_Virt_Aarch64/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Embedded/Boards/Qemu_Virt_Aarch64/module.jai) and its doc comments. Fix the source, not this page.
