# Extensions/File

> **API reference:** [Extensions/File on the docs site](https://jacket.matteopolak.com/api/Extensions/File) has every declaration with its signature, examples and source link.

Files, folders and paths in one module.

Everything a program does with the file system is here: whole-file reads and writes that replace atomically, streams
with seek, cut and sync, metadata, copying, moving and removing, sorted listings and walks, paths as text, temporary
files and folders that clean up, and memory mapping. Code that imports this module never needs `File`,
`File_Utilities` or an `Extensions` file helper next to it.

A few rules hold throughout:

- A call that can fail returns an `Fs_Failure`: the kind of failure (`error`), the system's own number (`code`) and
  the path. `failed` tells whether it holds one, and `describe` writes it as a line. Nothing is logged.
- Paths are UTF-8 and use `/`. On Windows `\` is accepted in input; output uses `/`.
- Writing a whole file replaces it atomically unless you ask otherwise, so a reader finds the old content or the new,
  never half of each.
- Strings and arrays that a call allocates come from `context.allocator` and have a `free_` partner, except where the
  doc says "temporary storage".

```jai
#import "Extensions/File";

folder := make_temp_dir("jai-doc-file-");
defer remove_temp_dir(*folder);

path := join(folder.path, "notes.txt");
assert(!failed(write_text(path, "first line\nsecond line\n")));

text, failure := read_text(path);
defer free(text);
assert(!failed(failure) && text == "first line\nsecond line\n");
assert(stem(path) == "notes" && extension(path) == "txt");
```

## Import

```jai
#import "Extensions/File";
```

## Types

| Name | Summary |
| --- | --- |
| `Entry` | One item of a listing or a walk. |
| `Fs_Error` | Why a call failed. |
| `Fs_Failure` | What a failing call returns. |
| `Info` | What the system knows about a path. |
| `Kind` | What a path names. |
| `Lock_Mode` | Who else may hold a lock on the same file at once. |
| `Mapping` | A whole file in memory, made by `map`. |
| `Open_Mode` | How `open` opens a file. |
| `Place` | Which place `resolve_places` is asked for. |
| `Seek_From` | Where `seek` counts from. |
| `Space` | How much room a volume has, in bytes. |
| `Stream` | An open file. |
| `Temp_Dir` | A temporary folder made by `make_temp_dir`, removed with everything in it by `remove_temp_dir`. |
| `Temp_File` | A temporary file made by `make_temp_file`: open for writing and reading, and removed by `remove_temp_file`. |
| `Walk_Options` | What to list. |
| `Walk_Step` | What a `walk` callback tells the walk to do next. |
| `Write_Mode` | How `write_all` and `write_text` put the bytes down. |

## Procedures

| Name | Summary |
| --- | --- |
| `absolute` | `path` made absolute against the working folder and normalized, by text alone. |
| `cache_directory` | The folder for the user's caches, in temporary storage, or "" when there is no home to put it in. |
| `close` | Flushes and closes `stream` and leaves it closed. |
| `components` | The names of `path` in order, without the root: `components("/a/b/c")` is `a`, `b`, `c`. |
| `config_directory` | The folder for the user's settings, in temporary storage, or "" when there is no home to put it in. |
| `copy` | Copies the content of the file `from` to `to`. |
| `copy_tree` | Copies the folder `from` and everything in it to `to`, which is created (with its parents) and may already exist. |
| `describe` | A line for a log or a message, in temporary storage: `"NOT_FOUND: /tmp/x (system code 2)"`, or `"ok"`. |
| `disk_space` | How much room the volume holding `path` has, in bytes, for a file or a folder. |
| `erase` | Erases the file or link `path`, or the empty folder `path`. |
| `executable_path` | The path of the running program's own file, in temporary storage, or "" when the system does not say. |
| `exists` | Whether something is at `path` (a link to nothing counts as nothing). |
| `extension` | The extension of the last name, without the dot: `extension("a/b.tar.gz")` is `gz`. "" when there is none. |
| `failed` | Whether `failure` holds an error. |
| `file_name` | The last name of `path`, without its folder: `file_name("/a/b.txt")` is `b.txt`. |
| `flush` | Hands buffered bytes to the system, so other readers of the file see them. |
| `flush_mapping` | Writes a writable mapping's changes back to the file and waits until the system has them. |
| `free_entries` | Frees what `list` returned: each path and the array. |
| `free_lines` | Frees what `read_lines` returned. |
| `glob` | The files and folders below `folder` whose path (relative to `folder`) matches `pattern`, sorted as `list` sorts them, from `context.allocator`; free them with `free_entries`. |
| `glob_match` | Whether `path` matches `pattern`, both with `/` (a `\` in either counts as `/`). |
| `home_directory` | The user's home folder, in temporary storage, or "" when the system does not say: `HOME`, or `USERPROFILE` on Windows. |
| `is_absolute` | Whether `path` starts at a root, so the working folder does not matter: `/x` everywhere, and `C:/x` or `\x` on Windows. |
| `is_directory` | Whether `path` is a folder, after following links. |
| `is_file` | Whether `path` is a file, after following links. |
| `is_open` | Whether `stream` is open. |
| `is_within` | Whether `path` is `base` or below it, name by name, so `/ab` is not below `/a`. |
| `join` | Joins names with one `/` between them. |
| `list` | The entries of the folder `path` as relative paths in the order above, from `context.allocator`; free them with `free_entries`. |
| `lock` | Takes a lock on the file `stream` has open and waits for as long as another stream or program holds a conflicting one. |
| `make_dir` | Creates the folder `path`. |
| `make_hard_link` | Makes `path` a second name for the file `existing`: both then name one file, and `same_file` says so. |
| `make_link` | Makes a symbolic link at `path` that holds the text `target`. |
| `make_temp_dir` | Creates a new empty folder named like `make_temp_file`'s files, private to your user where the system has owners. |
| `make_temp_file` | Creates a new empty file named `prefix`, twelve random letters and digits, then `suffix`, in `folder` (`temp_root()` when empty), and returns it open for reading and writing. |
| `map` | Maps the whole file `path` into memory. |
| `move` | Moves `from` to `to`. |
| `normalize` | `path` with `.` names and repeated separators removed and `..` names applied to the name before them, by text alone: links are not looked at. |
| `open` | Opens `path`. |
| `parent` | Everything before the last name: `parent("/a/b.txt")` is `/a`. |
| `position` | The position, in bytes from the start. |
| `read` | Reads up to `into.count` bytes at the position and returns how many it got. 0 means the end of the file (or that `into` is empty). |
| `read_all` | The whole file `path`, from `context.allocator`; free it with `free`. |
| `read_at` | Reads up to `into.count` bytes starting at `offset`, then puts the position back. |
| `read_exact` | Fills `into` or fails with `SHORT`. |
| `read_line` | Reads the next line, without its `\n` or `\r\n`, as a string in temporary storage. |
| `read_lines` | The lines of the file `path` as strings without terminators (`\n` or `\r\n`), pointing into one block. |
| `read_link` | The text a symbolic link holds, from `context.allocator`; free it with `free`. |
| `read_text` | The whole file `path` as a string, from `context.allocator`; free it with `free`. |
| `relative_to` | The path from the folder `base` to `path`, as text: `relative_to("/a/b/c", "/a")` is `b/c`, and `relative_to("/a/x", "/a/b")` is `../x`. |
| `remove_temp_dir` | Deletes the folder and everything in it and frees its path. |
| `remove_temp_file` | Closes and deletes the file and frees its path. |
| `remove_tree` | Removes `path` and everything below it. |
| `replace` | Moves the file `from` to `to` in one step of the file system, replacing `to` when it exists: a reader finds the old content or the new. |
| `resolve_places` | The folder for `place` from the values the system gave: `home`, the Windows folder `windows_folder` (`APPDATA` or `LOCALAPPDATA`) and the `XDG_` value `xdg`. |
| `resolve_temp_root` | The temporary folder for given `TMPDIR` and `TEMP` values: the first that is not empty, else the platform default, without a trailing `/` or `\` (a bare root stays as it is). |
| `same_file` | Whether `a` and `b` name the same file: the same path, or a hard link, or a path through a link. |
| `seek` | Moves the position by `offset` counted `from` the start, the current position or the end, and returns the new position. |
| `set_modified` | Sets when the content of `path` was last changed, in nanoseconds since 1970-01-01 UTC, the unit of `Info.modified_ns`. |
| `set_permissions` | Sets the permission bits of `path`, as `chmod` writes them, in hex because Jai has no octal literal: `0x1A4` is `0o644`, `0x1ED` is `0o755`. |
| `size` | The length of the file, counting bytes written but not yet flushed. |
| `stat` | What the system knows about `path`. |
| `stem` | The last name without its extension: `stem("a/b.tar.gz")` is `b.tar`. |
| `strip_bom` | `text` without a leading UTF-8 byte order mark. |
| `sync` | Asks the device to keep every byte written so far (`fsync`, or `FlushFileBuffers` on Windows). |
| `sync_directory` | Makes the names in the folder `path` durable: call it after creating, renaming or removing a file you must not lose. |
| `temp_root` | The folder for temporary files: `TMPDIR` when it is set and not empty, else `TEMP`, else the platform default (`/tmp`, or `C:/Windows/Temp` on Windows). |
| `trash` | Moves `path` to the user's trash, where the user can still get it back. |
| `truncate` | Sets the length of the file to `length`. |
| `try_lock` | Takes the lock `lock` describes if nothing conflicts, and says whether it did: `false` with no failure means another stream or program holds one, and the stream has no lock. |
| `unlock` | Gives up the lock of `stream` so others can take it. |
| `unmap` | Releases a mapping and leaves `data` empty. |
| `walk` | Calls `visit` with `user_data` for each entry of the folder `path`, in the order above. |
| `with_extension` | `path` with its extension replaced by `new_extension` (given without the dot), or added when there is none. |
| `working_directory` | The folder the program runs in, as a string from `context.allocator`. |
| `write` | Writes all of `data` at the position (at the end for a stream opened with `.APPEND`). |
| `write_all` | Writes the bytes `data` to the file `path`. |
| `write_builder` | Writes the content of `builder` to `path` as `write_all` does, and resets the builder. |
| `write_string` | Writes all of `text`. |
| `write_text` | As `write_all`, for text. |

The docs site also lists 1 declaration that has no description.

---

Generated from [`stdlib/Extensions/File/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/File/module.jai) and its doc comments.
