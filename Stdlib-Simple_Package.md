# Simple_Package

> **API reference:** [Simple_Package on the docs site](https://jacket.matteopolak.com/api/Simple_Package) has every declaration with its signature, examples and source link.

Packs named blobs into one file and reads them back: a simple archive for game assets.

- To write, `init` a `Create_Package`, `add` each entry and `write` the file.
- To read, `init_from_file` a `Load_Package` and look entries up by name in its `lookup` table.

```jai,no_run
#import "Hash_Table";

out: Create_Package;
init(*out);
add(*out, "hello.txt", cast([] u8) "hello");
assert(write(*out, "assets.pack"));
deinit(*out);

pack: Load_Package;
assert(init_from_file(*pack, "assets.pack"));
entry := table_find_pointer(*pack.lookup, "hello.txt");
assert(cast(string) entry.*.data == "hello");
```

The file starts with a 64-byte `Package_Header`, then the entry data, then a 64-byte
`Table_Of_Contents` followed by one record per entry. Readers log an error and return false on
a truncated or malformed file.

## Import

```jai
#import "Simple_Package";
```

## Types

| Name | Summary |
| --- | --- |
| `Create_Package` | A package being written. |
| `Entry_Info` | One entry of a package. |
| `Load_Package` | A package being read. |
| `Package_Header` | The first `KNOWN_HEADER_SIZE` bytes of a package file. |
| `Table_Of_Contents` | The start of a package's table of contents, before its entry records. |

## Constants

| Name | Summary |
| --- | --- |
| `KNOWN_HEADER_SIZE` | The size of a `Package_Header` in the file, in bytes. |
| `KNOWN_TABLE_OF_CONTENTS_SIZE` | The size of a `Table_Of_Contents` in the file, before the entry records, in bytes. |

## Procedures

| Name | Summary |
| --- | --- |
| `add` | Adds an entry. |
| `deinit` | Frees what `package` allocated, including its copies of entry names, and clears it. |
| `init` | Clears `package` and sets it up to take entries. |
| `init_from_file` | Reads the whole file into memory and reads a package from it, as `init_from_memory` does. |
| `init_from_memory` | Reads a package from `data`, which must stay valid while `package` is used: entry names and data point into it. |
| `load_table_of_contents_only` | Opens the package file `filename` and reads only its header and table of contents. |
| `write` | Writes the package to `filename`. |

---

Generated from [`stdlib/Simple_Package/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Simple_Package/module.jai) and its doc comments.
