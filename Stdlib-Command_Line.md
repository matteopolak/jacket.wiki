# Command_Line

> **API reference:** [Command_Line on the docs site](https://jacket.matteopolak.com/api/Command_Line) has every declaration with its signature, examples and source link.

Reads the program's command line into a struct: `parse_arguments` makes each field an option and
returns the filled struct, which options were given and the arguments that were not options.

For new code use `Extensions/Args`, which generates its parser at compile time and reports what was
wrong with the command line. This module only says whether parsing worked.

| Feature | Command_Line | Extensions/Args |
| --- | --- | --- |
| Failure | `success = false`; nothing says why | an `Error` with a kind, a message, the usage and the nearest known name |
| Option names | the field name | the field name, plus `@short` and `@env` |
| Value checks | the field type | the field type, `@range` and `@required` |
| Relations between options | none | `@conflicts` and `@requires` |
| Subcommands | no | `@subcommand` |
| Help, version and shell completions | a list of the options | `--help`, `--version`, and completions for several shells |

## Import

```jai
#import "Command_Line";
```

## Types

| Name | Summary |
| --- | --- |
| `Argument_Flags` | How `parse_arguments` treats the command line. |

## Constants

| Name | Summary |
| --- | --- |
| `Default_Argument_Flags` | `.FREE_ARGUMENTS_ALLOWED`, `.SORT_HELP` and `.ALIGN_HELP`. |

## Procedures

| Name | Summary |
| --- | --- |
| `parse_arguments` | Reads the program's arguments into a struct. |
| `show_help` | Prints the options of `T` with their types and defaults, as `parse_arguments` does when asked for help. |

---

Generated from [`stdlib/Command_Line/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Command_Line/module.jai) and its doc comments. Fix the source, not this page.
