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
| `Child` | A child process and its PTY. |
| `Session` | One terminal: the screen grid, the child on its pseudoterminal, input waiting to be sent, and what a view needs to remember (the selection and how far it is scrolled back). |
| `Windows_Handles` | What a Windows child holds. |

## Procedures

| Name | Summary |
| --- | --- |
| `close_session` | Close the child and free the screen. |
| `finished` | Whether the child has ended and everything it wrote has been read. |
| `history_cell` | A logical cell in scrollback, oldest first; storage is a row-aligned ring. |
| `paste_text` | Queue pasted text, in the bracketed-paste markers when the child asked for them. |
| `pump` | Write queued input to the child and read its output into the grid, a bounded amount each call so a noisy child cannot starve the program. |
| `resize` | Give the screen and the child's terminal another size. |
| `scroll_view` | Scroll the view back (positive `rows`) or forward through the history. |
| `selected_text` | The selected text, one line per row, in an allocation the caller frees; empty when nothing is selected. |
| `send_input` | Queue `text` for the child. |
| `send_key` | Send a key to the child as a terminal would: control letters (with `ctrl` held), Enter, Backspace, Tab, Escape, arrows, Home and End (application cursor mode when the child asked for it), Insert... |
| `start_session` | Start `shell` on a pseudoterminal of `cols` by `rows` cells (`command` is run with `-c` when it is not empty), in `directory` when one is given. |
| `visible_cell` | The cell shown at `at` (row * columns + column) of the visible screen, which scrolled back is partly history. |

The docs site also lists 9 declarations that have no description.

---

Generated from [`stdlib/Extensions/Terminal/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Terminal/module.jai) and its doc comments.
