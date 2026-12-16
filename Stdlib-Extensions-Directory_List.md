# Extensions/Directory_List

> **API reference:** [Extensions/Directory_List on the docs site](https://jacket.matteopolak.com/api/Extensions/Directory_List) has every declaration with its signature, examples and source link.

Listing a folder as sorted, relative paths, with a way to stop early and a reason when it fails.

`File_Utilities` walks folders in the order the file system gives, hands out full names, cannot stop a walk, and only
says `false` when something went wrong. Programs that print or process a tree usually want the opposite: the same
order on every machine, paths relative to the folder they asked about, a stop once they have enough, and to know whether
the folder was missing, was a file, or could not be read.

The order is the same every time: paths are in byte order, so the files of a tree come out as `sort` in the C locale
would put them. A folder's own entry comes right before the paths inside it, in the place those paths sort (`a.txt`
comes before the folder `a`, because `a.txt` sorts before `a/b`). Paths use `/` on every target. Links to folders are
listed but not entered.

```jai
#import "File";
#import "Extensions/Environment";
#import "Extensions/Directory_List";
root := tprint("%/jai-doc-directory-list", temp_directory());
assert(make_directory_if_it_does_not_exist(tprint("%/b", root), recursive = true));
assert(write_entire_file(tprint("%/b/two.txt", root), "2"));
assert(write_entire_file(tprint("%/one.txt", root), "1"));
defer {
    file_delete(tprint("%/b/two.txt", root));
    delete_directory(tprint("%/b", root));
    file_delete(tprint("%/one.txt", root));
    delete_directory(root);
}

entries, error := list_directory(root, .{ recursive = true });
defer free_listing(entries);
assert(error == .NONE && entries.count == 2);
assert(entries[0] == "b/two.txt" && entries[1] == "one.txt");

_, missing := list_directory(tprint("%/nothing", root));
assert(missing == .NOT_FOUND);
```

## Import

```jai
#import "Extensions/Directory_List";
```

## Types

| Name | Summary |
| --- | --- |
| `Directory_Entry` | One entry as `visit_directory` shows it. |
| `Directory_Options` | What to list and how far to go. |
| `List_Error` | Why a listing did not complete. |

## Procedures

| Name | Summary |
| --- | --- |
| `free_listing` | Frees what `list_directory` returned: each path and the array. |
| `list_directory` | The entries of the folder `path` as relative paths, in the order described in the module, with why it stopped short and whether `options.limit` cut it. |
| `visit_directory` | Calls `proc` with `user_data` for each entry of the folder `path` in the order described in the module, and returns why the walk did not complete, or `.NONE`. |

---

Generated from [`stdlib/Extensions/Directory_List/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Directory_List/module.jai) and its doc comments.
