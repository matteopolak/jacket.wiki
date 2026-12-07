# Extensions/Args

> **API reference:** [Extensions/Args on the docs site](https://jacket.matteopolak.com/api/Extensions/Args) has every declaration with its signature, examples and source link.

Command-line parsing from a struct: each field is an option, notes like `@short=c` refine it.
`parse` handles `--help`, `--version` and bad input for you; `try_parse` returns the error
instead, which suits tests. `help_text` and `completions` render the same description.

```jai
Args :: #import "Extensions/Args";

Cli :: struct {
    paths: [..] string; @positional
    check: bool; @short=c
    jobs: int = 4; @short=j @env=TOOL_JOBS @range(1,64)
}

HELP :: Args.Help(Cli).{ about = "Does things.", paths = "Files to read", check = "Only check", jobs = "Parallel jobs" };

main :: () {
    cli, set := Args.parse(Cli, HELP); // --help, --version, errors (exit 2) are handled
    if set.jobs print("jobs: %\n", cli.jobs); // set.<field> is true when the user supplied it
}
```

The parser is generated from the struct at compile time, so parsing is plain string
comparisons and stores into the fields.

## Import

```jai
#import "Extensions/Args";
```

## Types

| Name | Summary |
| --- | --- |
| `Color_Mode` | Which output gets colour in help and errors. |
| `Error` | What went wrong (or what to print for `--help`), with enough detail to build your own message. |
| `Error_Kind` | Why parsing stopped. |
| `Shell` | The shells `completions` can write a script for. |
| `Stream` | The standard stream a piece of output goes to; colour is decided per stream. |

## Procedures

| Name | Summary |
| --- | --- |
| `color_enabled` | Whether output to `stream` should be coloured, by the colour mode and then the environment. |
| `completions` | The completion script for `shell`, to be saved where that shell loads completions from. |
| `help_text` | The help text of the whole program (what `--help` prints), for tools that show it themselves. |
| `parse` | Parses the process's arguments. |
| `report` | Prints a parse error the way the compilers print theirs: |
| `set_color_mode` | Sets the colour mode for help and error output from now on. |
| `try_parse` | Parses `argv` (element 0 is the program name) into a `T`. |

---

Generated from [`stdlib/Extensions/Args/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Args/module.jai) and its doc comments. Fix the source, not this page.
