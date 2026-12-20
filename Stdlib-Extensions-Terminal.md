# Extensions/Terminal

> **API reference:** [Extensions/Terminal on the docs site](https://jacket.matteopolak.com/api/Extensions/Terminal) has every declaration with its signature, examples and source link.

A terminal emulator without a window: a screen grid that a streaming VT parser fills, scrollback, and a `Session`
that runs a shell on a pseudoterminal, feeds its output to the grid and encodes keys back to it. A view (such as
`terminal_view` in Extensions/UI) paints the grid.

```jai,only(linux, macos)
#import "String";
Terminal :: #import "Extensions/Terminal";

session: Terminal.Session;
assert(Terminal.start_session(*session, "/bin/sh", "printf hi", 20, 4));
defer Terminal.close_session(*session);

for 0..999 {
    Terminal.pump(*session);
    if session.eof && session.child.exited break;
    sleep_milliseconds(2);
}

text := Terminal.row_text(*session.grid, 0);
defer free(text);
assert(begins_with(text, "hi"));
```

## Import

```jai
#import "Extensions/Terminal";
```

## Types

| Name | Summary |
| --- | --- |
| `Attr` | How a cell is drawn: its colours as 0xRRGGBB and the text styles the escape sequences switch on. |
| `Cell` | One character position on the screen. |
| `Child` | A child process and its PTY. |
| `Cursor_Shape` | The shape programs ask for with `CSI Ps SP q`; a new grid has a block. |
| `Grid` | The screen a parser fills: `rows` lines of `cols` cells, the cursor, the scrollback and the modes the program has set. |
| `Session` | One terminal: the screen grid, the child on its pseudoterminal, input waiting to be sent, and what a view needs to remember (the selection and how far it is scrolled back). |
| `Windows_Handles` | What a Windows child holds. |

## Procedures

| Name | Summary |
| --- | --- |
| `close_session` | Close the child and free the screen. |
| `feed` | Runs the bytes a program wrote through the escape sequence parser, drawing them on `g`. |
| `finished` | Whether the child has ended and everything it wrote has been read. |
| `free_grid` | Releases the cells, scrollback, queued replies and title of `g` and leaves it empty. |
| `history_cell` | A logical cell in scrollback, oldest first; storage is a row-aligned ring. |
| `make_grid` | A blank screen of `cols` by `rows` cells with the cursor at the top left. |
| `palette` | The colour of entry `index` in the 256 colour palette as 0xRRGGBB: the 16 named colours, the 6x6x6 colour cube, then 24 greys. |
| `paste_text` | Queue pasted text, in the bracketed-paste markers when the child asked for them. |
| `pump` | Write queued input to the child and read its output into the grid, a bounded amount each call so a noisy child cannot starve the program. |
| `resize` | Give the screen and the child's terminal another size. |
| `resize_grid` | Changes the screen to `cols` by `rows`, keeping the cells that still fit. |
| `row_text` | The text of one screen row, one character per cell (the trailing half of a wide character adds none). |
| `scroll_view` | Scroll the view back (positive `rows`) or forward through the history. |
| `selected_text` | The selected text, one line per row, in an allocation the caller frees; empty when nothing is selected. |
| `send_input` | Queue `text` for the child. |
| `send_key` | Send a key to the child as a terminal would: control letters (with `ctrl` held), Enter, Backspace, Tab, Escape, arrows, Home and End (application cursor mode when the child asked for it), Insert... |
| `start_session` | Start `shell` on a pseudoterminal of `cols` by `rows` cells (`command` is run with `-c` when it is not empty), in `directory` when one is given. |
| `visible_cell` | The cell shown at `at` (row * columns + column) of the visible screen, which scrolled back is partly history. |

---

Generated from [`stdlib/Extensions/Terminal/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Terminal/module.jai) and its doc comments.
