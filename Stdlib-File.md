# File

> **API reference:** [File on the docs site](https://jacket.matteopolak.com/api/File) has every declaration with its signature, examples and source link.

Opening, reading, writing and managing files and directories by path.

A `File` is a handle from `file_open`; `read_entire_file` and `write_entire_file` do a whole file in one call, and
`map_entire_file_start` borrows the content until `map_entire_file_end` gives it back. Names are UTF-8 paths, with `/` as separator on every target (Windows
accepts `\` as well). Every procedure reports failure by its result and does not stop the program. Memory a procedure
returns comes from `context.allocator` and the caller frees it. Walking directories, copying and metadata are in
`File_Utilities`.

```jai
Files :: #import "Extensions/File";
base := Files.temp_root();
path := tprint("%/jai-doc-file-module.txt", base);
defer file_delete(path);

assert(write_entire_file(path, "hello\n"));
text, ok := read_entire_file(path);
assert(ok && text == "hello\n");
free(text);
```

## Import

```jai
#import "File";
```

## Types

| Name | Summary |
| --- | --- |
| `File` | An open file. |
| `Map_File_Info` | A whole file's bytes, as `map_entire_file_start` returns them: `data` is the content, and `map_entire_file_end` gives it back. |

## Constants

| Name | Summary |
| --- | --- |
| `CSIDL_APPDATA` | The legacy folder id of the roaming application data folder, for Windows APIs that take one. |
| `DUMB_LINUX_FAILURE_NUMBER` | The largest `s64`, kept for programs that compare against it. |
| `FOLDERID_SavedGames_uid_string` | The text form of the known-folder id of the Saved Games folder. |
| `KF_FLAG_CREATE` | The known-folder flag that creates the folder when it is missing, as `get_path_os_program_data` and `get_path_os_saved_games` ask for. |
| `STORE_MAPPED_FILENAMES` | A switch kept for programs that mention it; it is always `false` and nothing in the module reads it. |
| `USE_MAP_FILE` | Whether `map_entire_file_start` maps the file into memory (Windows) or reads it into allocated memory (every other target). |

## Procedures

| Name | Summary |
| --- | --- |
| `delete_directory` | Removes the directory `dirname` if it is empty. |
| `file_close` | Closes `file` and sets it to the closed state. |
| `file_current_position` | The position of the next read or write, in bytes from the start of the file, and whether it could be read. |
| `file_delete` | Deletes the file `filename`; `false` if it does not exist, is a directory (see `delete_directory`) or is read-only. |
| `file_flush` | Asks the system to write the file's buffers to the device (`FlushFileBuffers`); returns `false` for a closed file or on an error. |
| `file_length` | The size of the file in bytes and whether it could be read. |
| `file_link` | Creates the hard link `link` to the existing file `filepath`, so both names are one file. |
| `file_move` | Renames the file `name_old` to `name_new`, which may be on another volume. |
| `file_open` | Opens the file `name` and returns it with `true`, or a closed file and `false` when that fails. |
| `file_read` | Reads up to `bytes_to_read` bytes from the current position into `vdata`, and returns `(success, total_read)`. |
| `file_seek` | Moves by `pos` bytes relative to `.START`, `.CURRENT` or `.END` of the file. |
| `file_set_position` | Moves to byte `pos` counted from the start of the file. |
| `file_tell` | The current position of `file` as `(success, position)`. |
| `file_write` | Writes all of `data` to `file`. |
| `get_absolute_path` | The absolute form of `relative_path`, in a new string from `context.allocator` that the caller frees, and whether it worked. |
| `get_path_os_program_data` | The path of the machine-wide application data folder (`ProgramData`), created if missing, in a new UTF-8 string the caller frees; `""` on failure. |
| `get_path_os_saved_games` | The path of the current user's Saved Games folder, created if missing, in a new UTF-8 string the caller frees; `""` on failure. |
| `is_valid` | Whether `file` is open: `false` for a zero `File`, for one `file_open` failed to open, and for one `file_close` closed. |
| `make_directory_if_it_does_not_exist` | Makes sure the directory `name` exists and returns whether it does afterwards: an existing directory is a success, a file of that name or (without `recursive`) a missing parent is a failure. |
| `map_entire_file_end` | Gives back what `map_entire_file_start` returned, and leaves `info` empty: on Windows the view and its file are closed; elsewhere the memory the content was read into is freed, with the allocator... |
| `map_entire_file_start` | Gives a file's whole content as `Map_File_Info.data`; returns `ok` as `false` and empty data when the file cannot be read. |
| `map_file` | Maps the whole file `name` for reading and returns `ok`; an empty file succeeds with empty `data`. |
| `read_entire_file` | Reads the rest of an open file, from its current position to its end, into a new string. |
| `write_entire_file` | Replaces the file `name` with `data`: it is created if missing and cut to nothing otherwise. |

---

Generated from [`stdlib/File/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/File/module.jai) and its doc comments.
