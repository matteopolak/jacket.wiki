# File_Utilities

> **API reference:** [File_Utilities on the docs site](https://jacket.matteopolak.com/api/File_Utilities) has every declaration with its signature, examples and source link.

Asking about files, walking and copying folders, and taking paths apart.

Where `File` opens and reads single files, this module looks at the file system as a whole: `file_exists`,
`is_directory` and `file_modtime_and_size` examine a path, `visit_files` and `file_list` walk a folder,
`copy_file` and `copy_directory` copy, `delete_directory_tree` removes a folder with everything in it, and `parse_path` turns text into a `Path` of names that `reduce_path`,
`path_contains` and `path_to_string` work on without touching the disk. The procedures that take a path
answer `false` for one with a NUL byte in it. Strings that a procedure returns come from `context.allocator` and
are the caller's to free. On wasm only the directories the host pre-opened can be reached, and files have no owners or
permissions (see `docs/native/wasm-target.md`).

```jai
#import "Extensions/Environment";
#import "File";
base := environment_variable("TMPDIR");
if base == "" base = environment_variable("TEMP");
if base == "" base = "/tmp";
path := tprint("%/jai-doc-file-utilities.txt", base);
defer file_delete(path);

assert(!file_exists(path));
assert(write_entire_file(path, "x"));
assert(file_exists(path));
```

## Import

```jai
#import "File_Utilities";
```

## Types

| Name | Summary |
| --- | --- |
| `File_Visit_Info` | What `visit_files` reports about one directory entry, |
| `Path` | A path taken apart: its drive, how many slashes open it, whether one closes it, and the names between. |

## Procedures

| Name | Summary |
| --- | --- |
| `atomic_file_replace_or_just_rename_if_destination_file_does_not_exist` | Moves `old_filename` to `new_filename`, replacing a file already there. |
| `copy_directory` | Copies the folder `source` and everything in it to `dest`, including empty sub-folders. |
| `copy_file` | Copies the content of the file `source` to `dest`, which is created or, if it exists, replaced. |
| `copy_to_permanent` | A deep copy of `path`: the drive, every word and the array are new allocations from `context.allocator`, so the copy stays valid after the text it was parsed from is freed. |
| `delete_directory_tree` | Deletes the folder `path` and everything in it. |
| `file_exists` | Whether something exists at `path`: a file, a directory or anything else the system can examine. |
| `file_list` | The files below the folder `path`, as full paths: `path` joined with each name with `/`. |
| `file_modtime` | When the file was last written, and whether it exists; the same as `file_modtime_and_size` without the size. |
| `file_modtime_and_size` | When the file was last written, how many bytes it holds, and whether it exists: `(modtime, size, file_exists)`. |
| `free_permanent` | Frees a path made by `copy_to_permanent`: the drive, each word and the array. |
| `how_much_of_path_exists_on_the_local_filesystem` | How many leading words of `path` exist: `(fully_exists, how_much_exists)`. |
| `is_directory` | Whether `path` is a directory, as `(is_directory, success)`. |
| `parse_path` | Splits the text `_s` into a `Path`, and with `reduce` (the default) tidies it with `reduce_path`. |
| `path_contains` | Whether the names `words` appear next to each other, in that order, among the words of `path`; and where the first match starts. |
| `path_to_string` | Writes `path` back as text in a new string that the caller frees: the drive, the leading slashes, the words with the platform separator (`/`, or `\` on Windows) and a closing separator when... |
| `reduce_path` | A copy of `path` with the `.` words removed and each `..` cancelled against the word before it. |
| `visit_files` | Calls `proc` with `user_data` for each entry of the directory `dir_name`, and returns `true` if every entry could be examined. |

---

Generated from [`stdlib/File_Utilities/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/File_Utilities/module.jai) and its doc comments. Fix the source, not this page.
