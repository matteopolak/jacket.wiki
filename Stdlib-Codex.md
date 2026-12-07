# Codex

> **API reference:** [Codex on the docs site](https://jacket.matteopolak.com/api/Codex) has every declaration with its signature, examples and source link.

Records facts about a build in a `.codex` file: the modules and files it loaded, and per-procedure code metrics such as call counts and loop depth. It can read the file back.

- `get_plugin` is the metaprogram plugin that writes the file when the build finishes (`-export_file <path>`, default `exported.codex`).
- `make_help` reads a file's bytes into a `Codex_Help` you can walk.
- `dump_file` prints a summary of a `.codex` file.

```jai
ok, help, error := make_help(.[]);
assert(!ok && error.count > 0);
```

## Import

```jai
#import "Codex";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `USAGE_MODE` | `Usage_Mode.WRITE` | `USAGE_MODE` says what an importer does with the module: record a build (`.WRITE`, the default) or read a recorded one back (`.READ`), or both. Every declaration is available in every mode. |

## Types

| Name | Summary |
| --- | --- |
| `Codex_Help` | A `.codex` file's bytes with its records indexed. |
| `File_Record` | A source file the build loaded, with the index of the module it belongs to. |
| `Header_Record` | Start of the file: describes the build and counts the records that follow. |
| `Metrics` | Code metrics for one procedure body: branch points and their depth, loop depth, call counts, allocations, and global reads and writes. |
| `Module_Record` | A module the build imported. |
| `Procedure_Record` | A typechecked procedure body: where it is, how large it is and its `Metrics`. |
| `Revision_Control_Type` | The version control system the build came from. |
| `Usage_Mode` | What an importer uses the module for: `READ` to read a recorded build, `WRITE` to record one. |

## Constants

| Name | Summary |
| --- | --- |
| `HELP_STRING` | The help text of the plugin. |
| `Math` | The `Math` module, re-exported so code that imports Codex can name it as `Codex.Math`. |

## Procedures

| Name | Summary |
| --- | --- |
| `collect_metrics` | Measures a typechecked procedure body: branch and loop depth, calls, allocations and global accesses. |
| `communication_proc` | Accepts the `project_name`, `comment` and `url_or_generation_command` keys, stores a copy of `value` for the header, and returns true. |
| `deinit` | Frees the index arrays of `help`. |
| `dump_file` | Prints the modules, files and procedures of the `.codex` file at `name`. |
| `get` | Reads a scalar from the front of `s` into `x` and advances `s` past it. |
| `get_file_and_module` | Returns the file a code node was loaded from and the module that file belongs to. |
| `get_plugin` | Returns the plugin that records the build. |
| `get_short_string` | Reads a string written by `put_short_string` from the front of `input` and advances `input` past it. |
| `init` | Reads the plugin options. |
| `is_global_ident` | Returns whether `ident` resolves to a global declaration. |
| `log_help` | Logs the plugin's command-line option. |
| `make_help` | Checks the bytes of a `.codex` file and indexes its records. |
| `put` | Appends the raw bytes of the scalar `x` (integer, float, bool or enum) to `builder`. |
| `put_short_string` | Appends the length of `s` as a `count_type`, then its bytes, then a zero byte when `zero_terminated` is set. |

---

Generated from [`stdlib/Codex/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Codex/module.jai) and its doc comments. Fix the source, not this page.
