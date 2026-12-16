# Extensions/File_Ops

> **API reference:** [Extensions/File_Ops on the docs site](https://jacket.matteopolak.com/api/Extensions/File_Ops) has every declaration with its signature, examples and source link.

File operations that `File` leaves out: cutting a file to a length, forcing its bytes to the device, and replacing a
file by renaming another over it.

These are what a program needs to survive a crash or a power cut. `file_write` only hands bytes to the system and
`file_flush` only makes other readers see them; `file_sync` is what asks the device to keep them. A change to a whole
file is safest as a new file synced to the device and then moved over the old one with `replace_file`, so a reader
finds the old content or the new, never half of each.

```jai
#import "File";
#import "Extensions/Environment";
#import "Extensions/File_Ops";
path := tprint("%/jai-doc-file-ops.txt", temp_directory());
beside := tprint("%.new", path);
defer file_delete(path);

file, ok := file_open(beside, for_writing = true);
assert(ok && file_write(*file, "new content"));
assert(file_sync(file)); // on the device before the name changes
file_close(*file);
assert(replace_file(beside, path));

text, read_ok := read_entire_file(path);
assert(read_ok && text == "new content");
free(text);
```

## Import

```jai
#import "Extensions/File_Ops";
```

## Procedures

| Name | Summary |
| --- | --- |
| `file_sync` | Asks the system to write everything of `file` to the device and returns whether that worked: `fsync` on Unix targets and `FlushFileBuffers` on Windows. |
| `file_truncate` | Sets the length of `file` to `length` bytes and returns whether it worked. |
| `replace_file` | Moves the file `from` to `to`, replacing `to` when it exists, and returns whether it worked. |
| `sync_directory` | Makes the directory `path` itself durable, so that a name just created, renamed or removed in it survives a power cut. |

---

Generated from [`stdlib/Extensions/File_Ops/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/File_Ops/module.jai) and its doc comments.
