# Extensions/Archive

> **API reference:** [Extensions/Archive on the docs site](https://jacket.matteopolak.com/api/Extensions/Archive) has every declaration with its signature, examples and source link.

Reads and writes ZIP and TAR archives within explicit size limits.

- `read_archive` indexes an archive from bytes or a seekable `Archive_Source`; `read_entry` and
  `copy_entry` read one entry's payload on demand, checking its size and CRC.
- `encode_archive` writes to a new buffer and `write_archive` to any `Archive_Writer`.
- `extract` unpacks files and directories into a folder without following or creating links.

Every call takes `Archive_Limits`, so a hostile archive fails with `.LIMIT` instead of exhausting
memory. Entry names are owned by the `Archive`; the input bytes or source must outlive it. Free
archives and owned payloads with `free`; errors own nothing.

```jai
#import "Extensions/Archive";

items := Archive_Item.[.{ name = "a.txt", data = cast([] u8) "hi" }];
bytes, error := encode_archive(items, .ZIP);
assert(error.kind == .NONE);
defer free(bytes.data);

a, e := read_archive(bytes, .ZIP);
assert(e.kind == .NONE);
defer free(*a);
assert(a.entries.count == 1 && a.entries[0].name == "a.txt");
```

## Import

```jai
#import "Extensions/Archive";
```

## Types

| Name | Summary |
| --- | --- |
| `Archive` | An open archive from `read_archive`: the entry index plus what is needed to read payloads. |
| `Archive_Data` | The bytes of one entry from `read_entry`. |
| `Archive_Entry` | One indexed archive entry. |
| `Archive_Error` | The outcome of an operation; `kind` is `.NONE` on success. |
| `Archive_Error_Kind` | Why an archive operation failed. |
| `Archive_Format` | The container format of an archive. |
| `Archive_Item` | An entry to write with `write_archive` or `encode_archive`. |
| `Archive_Kind` | What an entry is. |
| `Archive_Limits` | Bounds applied while indexing, reading, writing and extracting, to contain hostile input. |
| `Archive_Method` | How a ZIP entry's payload is stored. |
| `Archive_Source` | A seekable byte source for `read_archive`, such as a file read by offset. |
| `Archive_Write_Proc` | Receives output bytes; returns false when it cannot take them all. |
| `Archive_Writer` | A byte sink for `write_archive` and `copy_entry`. |

## Procedures

| Name | Summary |
| --- | --- |
| `copy_entry` | Writes the payload of the entry called `name` to `writer`. |
| `encode_archive` | Writes `items` as an archive into a new buffer, which the caller frees. |
| `error_text` | One line describing `error`: the message, led by the entry name when there is one. |
| `extract` | Writes the files, folders and links of `a` under the existing folder `dest_dir`. |
| `find_entry` | Returns the index of the entry called `name`, or -1 when there is none. |
| `for_expansion` | `for entry, index: archive {...}` visits every entry in order; `for *entry: archive` gives pointers. |
| `free` | Frees the entry index of `a` and, for `.TAR_GZIP`, the inflated bytes, then clears it. |
| `read_archive` | Indexes the archive in `bytes` without copying stored payloads. |
| `read_entry` | Returns the payload of entry `index`, checked against its size and, for ZIP, its CRC. |
| `write_archive` | Writes `items` as an archive to `writer`, in order and without seeking back. |

---

Generated from [`stdlib/Extensions/Archive/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Archive/module.jai) and its doc comments.
