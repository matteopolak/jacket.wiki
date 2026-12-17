# Extensions/Pty

> **API reference:** [Extensions/Pty on the docs site](https://jacket.matteopolak.com/api/Extensions/Pty) has every declaration with its signature, examples and source link.

Nonblocking pseudoterminal sessions: a child process on a PTY on macOS and Linux, and on a pseudoconsole (ConPTY) on
Windows 10 version 1809 and later.

## Import

```jai
#import "Extensions/Pty";
```

## Types

| Name | Summary |
| --- | --- |
| `Session` | A child process and its PTY. |
| `Windows_Handles` | What a Windows session holds. |

## Procedures

| Name | Summary |
| --- | --- |
| `close_session` | Closes the master, terminates a remaining child and reaps it. |
| `open_session` | Starts `shell` as an interactive shell, or with `-c command` when command is nonempty (`/c command` when `shell` is `cmd` or `cmd.exe`). |
| `poll_exit` | Reaps the child without blocking. |
| `read_session` | Reads available output: positive byte count, zero for would-block, -1 for EOF/error. |
| `resize_session` | Changes the PTY size. |
| `write_session` | Writes as much input as fits without blocking. |

---

Generated from [`stdlib/Extensions/Pty/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Pty/module.jai) and its doc comments.
