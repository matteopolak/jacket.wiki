# Print_Vars

> **API reference:** [Print_Vars on the docs site](https://jacket.matteopolak.com/api/Print_Vars) has every declaration with its signature, examples and source link.

Prints expressions with their source text, value and type: `print_vars(x, y + 1)`.

`print_vars` writes to standard output, `log_vars` to the logger and `print_vars_to` to a string builder. A
`Print_Vars_Config` changes how a line is laid out.

## Import

```jai
#import "Print_Vars";
```

## Types

| Name | Summary |
| --- | --- |
| `Print_Vars_Config` | How a line of output is laid out. |

## Procedures

| Name | Summary |
| --- | --- |
| `append_indented` | Appends `field` to `builder` with `gap` spaces of padding before it when right-justified and after it when left-justified. |
| `get_code_name` | The source text of `code`, rendered at compile time. |
| `log_vars` | Like `print_vars`, but sends the lines through `log`. |
| `print_helper` | Appends one output line for a variable to `builder`, laid out by `config`. |
| `print_vars` | Prints each expression's source text, value and type, one line apiece. |
| `print_vars_helper` | Appends one line to `builder` for each expression in `args`, with the names and values lined up in columns. |
| `print_vars_to` | Appends one line per expression to `builder`, each with the expression's source text, its value and its type, lined up in columns. |

---

Generated from [`stdlib/Print_Vars/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Print_Vars/module.jai) and its doc comments. Fix the source, not this page.
