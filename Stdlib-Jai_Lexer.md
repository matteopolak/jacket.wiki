# Jai_Lexer

> **API reference:** [Jai_Lexer on the docs site](https://jacket.matteopolak.com/api/Jai_Lexer) has every declaration with its signature, examples and source link.

A lexer for Jai source text: the tokens a metaprogram can read, one at a time, with a few tokens of lookahead.

Point a `Lexer` at text with `set_input_from_string` or `set_input_from_file`, look at the next token with
`peek_next_token` or `token_ahead`, and move on with `eat_token`. A problem in the text is printed to standard error and
sets `reported_error`; lexing carries on.

```jai
lexer: Lexer;
set_input_from_string(*lexer, "count += 1;");
assert(peek_next_token(*lexer).ident_value.name == "count");
eat_token(*lexer);
assert(peek_next_token(*lexer).type == .PLUS_EQUALS);
```

## Import

```jai
#import "Jai_Lexer";
```

## Types

| Name | Summary |
| --- | --- |
| `Hex_Digit_Type` | What kind of escape sequence `read_hex_escape` is reading, which selects its error message. |
| `Lexer` | The state of a lexer: the text, the position in it, and a ring of tokens already read. |
| `Literal_Flags` | Properties of a `NUMBER` or `STRING` token's value. |
| `Token` | One token, with its place in the text: `l0`, `c0` is where it starts and `l1`, `c1` just after where it ends, counted from line 1 and column 1. |
| `Token_Type` | The kind of a token. |

## Procedures

| Name | Summary |
| --- | --- |
| `check_for_equals` | Lexes an operator that may be followed by `=`: returns `augmented` (such as `+=`) when it is, else `c`. |
| `check_for_keyword` | Turns an identifier token into its keyword type when its name is a keyword. |
| `eat_character` | Consumes one input byte and moves the line and column on. |
| `eat_token` | Consumes the next token. |
| `get_last_token` | Returns a copy of the token most recently consumed with `eat_token`, for reporting its position after you have moved on. |
| `make_one_character_token` | Consumes one byte and returns a token of type `c` for it. |
| `peek_next_character` | Returns the next input byte without consuming it, or -1 at the end of the input. |
| `peek_next_token` | Returns the next token without consuming it. |
| `report_parse_error` | Prints an error at the lexer's current position, formatted like `print`, and marks the lexer as having reported one. |
| `set_input_from_file` | Reads the file at `file_path` and lexes it. |
| `set_input_from_string` | Points `lexer` at `input` and resets its position. |

---

Generated from [`stdlib/Jai_Lexer/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Jai_Lexer/module.jai) and its doc comments. Fix the source, not this page.
