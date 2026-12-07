# Print_Color

> **API reference:** [Print_Color on the docs site](https://jacket.matteopolak.com/api/Print_Color) has every declaration with its signature, examples and source link.

Colored text on the console. `print_color` prints with a color and `with_console_color` colors a block of code. Colors are
ANSI codes, which Windows terminals understand too; its older console is driven through the console API instead.

```jai
print_color("all good\n", color = .GREEN);
with_console_color(.RED, #code print("%\n", "something failed"));
```

## Import

```jai
#import "Print_Color";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `SAVE_RESTORE_ON_WINDOWS` | `false` | Makes the outermost pop restore the console as it was just before its push, not as it was before the first color ever pushed. |
| `USE_ANSI_CODES_ON_WINDOWS` | `false` | Writes ANSI codes on Windows as well. |

## Types

| Name | Summary |
| --- | --- |
| `Console_Color` | A text color, or with a `BG_` prefix a background color; `HI_` ones are the bright shades. |
| `Console_Style` | How `apply_color` draws the text: `.NORMAL`, `.BOLD` or `.UNDERLINE`. |

## Procedures

| Name | Summary |
| --- | --- |
| `print_color` | Like `print`, with the text in `color`. |
| `with_console_color` | Runs `code` with the console set to `color`, and resets it afterwards. |

---

Generated from [`stdlib/Print_Color/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Print_Color/module.jai) and its doc comments. Fix the source, not this page.
